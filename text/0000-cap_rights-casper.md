- Feature Name: cap_rights-casper
- Start Date: 2026-09-15
- RFC PR: (leave this empty)
- Redox Issue: (leave this empty)

# Summary
[summary]: #summary

This RFC proposes a Capsicum-inspired capability-based security framework and a Casper-like privilege separation model for Redox OS. The capability model introduces 64-bit fine-grained permission masks bound to file descriptors (FDs), divided into 16 generic bits verified by the kernel and 48 scheme-specific bits delegated to scheme providers via extended `schemev3` `Sqe/Cqe` (Submission/Completion Queue Entries). To support sandboxed processes that drop their namespace and CWD FDs, we propose an anonymous-scheme-based Casper architecture featuring a privileged broker daemon and isolated worker services (such as `fileargs`), enabling transactional and bulk resource delegation without requiring global namespace access.

# Motivation
[motivation]: #motivation

Currently in Redox OS, process sandboxing is primarily achieved via scheme namespaces. By dropping or isolating a namespace (e.g., closing the `namespace fd`), a process loses access to global scheme resolution, effectively mitigating ambient authority. 

The `contain` utility uses this mechanism by creating a dedicated namespace with a restricted set of visible schemes, mediating path resolution through an anonymous `contain` scheme that filters access according to a configuration file. However, `contain` only restricts which schemes and path prefixes a sandboxed application can open; once a descriptor is acquired, POSIX access flags cannot prevent fine-grained descriptor-level mutations (such as executing `std_fs_call` operations like `unlinkat` or `frename`, or changing file flags via `fcntl`). Furthermore, once an application completely drops its namespace to achieve full isolation, it loses the ability to dynamically open any additional resources.

FreeBSD addresses this architecture using Capsicum and the Casper daemon. Porting this security paradigm natively to Redox OS requires:
1. Granular capability restriction: Restricting standard descriptor rights (read, write, mmap, etc.) and domain-specific calls (such as filesystem link/unlink operations or custom scheme calls).
2. Efficient capability transfer: Seamlessly passing rights and descriptor metadata in a single round-trip via an extended `schemev3` packet format.
3. Privilege separation service (Casper): Providing a broker-worker IPC architecture that leverages Redox's scheme-based design, anonymous schemes, and native FD passing mechanisms, avoiding the complexity of Unix-domain socket passing (`SCM_RIGHTS`).

# Detailed design
[design]: #detailed-design

## 1. 64-Bit Capability Model

64-bit capability rights are added to every FD entry:

```

+-----------------------------------------------+---------------------------+
|         Scheme-Specific Rights (48 bits)      | Generic Rights (16 bits)  |
+-----------------------------------------------+---------------------------+
63                                            16 15                         0

```

### Generic Rights (16 bits)
- `CAP_MMAP`
- `CAP_MMAP_X`
- `CAP_READ`
- `CAP_WRITE`
- `CAP_SEEK`
- `CAP_CREATE`
- `CAP_LOOKUP`
- `CAP_FCNTL`
- `CAP_EVENT`
- `CAP_FD_READ`  (Redox-specific: permission to issue or receive fds using syscalls such as `SYS_DUP_INTO` or `SYS_CALL` etc.)
- `CAP_FD_WRITE` (Redox-specific: permission to send fds using syscalls such as `SYS_CALL`)

The kernel directly validates generic rights during corresponding system call dispatches.

### Scheme-Specific Rights (48 bits) and Capability Type
The upper 48 bits are reserved for scheme-defined semantics, such as `std_fs_call` operations (renaming, unlinking) or socket/device-specific commands.

Because the interpretation of these 48 bits depends on the underlying resource, each descriptor is also associated with an FD Type (e.g., file, process, net). This allows userland runtime libraries (`relibc`) to apply the correct bitmask when performing operations like `cap_rights_limit()`.

### Enforcement Flow via `schemev3` Extended Packets
`schemev3` expands the core packet layouts to carry capability rights and descriptor metadata directly in dedicated fields:

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default)]
pub struct Sqe {
    pub opcode: u8,
    pub sqe_flags: SqeFlags,
    pub _rsvd: u16, // TODO: priority
    pub tag: u32,
    pub caller: u64,
    pub caller_ctx: u64,
    pub args: [u64; 9],
    pub _rsvd2: [u64; 4],
}

#[repr(C)]
#[derive(Clone, Copy, Debug, Default)]
pub struct Cqe {
    pub flags: u8, // bits 2:0 are CqeOpcode
    pub extra_raw: [u8; 3],
    pub tag: u32,
    pub result: u64,
    pub meta: [u64; 2],
}
```

1. Kernel to Scheme: When an application sends a syscall request (such as `OpenAt`, `Call`, `StdFsCall`, `Sendfd`, or `Recvfd`), the kernel verifies generic capabilities and stores the `CapRights` directly into the expanded `Sqe::args` array (e.g., `args[5]` for `OpenAt`, `args[6]` and `args[8]` for `Call/StdFsCall`, and `args[6]` for `Sendfd/Recvfd`). The caller context's UID/GID is moved to `Sqe::caller_ctx`.
2. Scheme to Kernel: When a scheme returns a new resource reference (`RespondRegular` or `RespondWithFd` upon `OpenAt/Dup`), it writes the capability rights into `Cqe::meta[0]` and the `FdType` into `Cqe::meta[1]`:
    - Scheme-Local Resource (`RespondRegular`): The kernel creates the local handle with the CapRights (`meta[0]`) and `FdType` (`meta[1]`) specified by the scheme.
    - External Resource (`RespondWithFd`): For `OpenAt`, the kernel validates `meta[1]` against the target descriptor's actual `FdType` (or `FdType::ANY`) and intersects the original rights with `meta[0]`. For `Dup`, the kernel preserves the target's scheme-specific bits while masking its generic rights with `meta[0]`.

### Setting and Getting Capability Rights by Syscall
`fcntl` with `F_SETCAP` and `F_GETCAP` allows a process to inspect and restrict descriptor capability rights without requiring `CAP_FCNTL`. Both commands pass a pointer to a capability rights structure pairing the descriptor's `FdType` with its `CapRights`:
```rust
fcntl(fd, F_SETCAP, *const cap_rights);
fcntl(fd, F_GETCAP, *mut cap_rights);
```


---

## 2. Casper Architecture on Redox OS

The Casper framework is composed of three actors:

```
[Client Process] (Before capmode: holds namespace_fd & cwd_fd in relibc)
   │
   │ 1. Spawns Casper Broker (inherits namespace_fd & cwd_fd), acquires casper_fd via initial pipe
   │ 2. openat(casper_fd, "fileargs") -> receives worker_fd
   v
[Casper Broker] (Privileged Namespace Daemon)
   │
   │ 3. Extracts namespace_fd from its own relibc into a private variable
   │ 4. Opens base dir_fd(s) explicitly via openat(namespace_fd, ...)
   │ 5. Spawns Worker with pre-opened scheme root FD(s) (and cwd_fd if needed)
   v
[Worker (e.g., fileargs)] (Sandboxed Worker) <--- 6. Direct IPC via worker_fd
   │
   ├ 7. Receives & locks policy
   └ 8. Validates path, openat(dirfd), truncates capabilities, returns FDs
```

### Components and Responsibilities

- Client: The application to be secured. Before entering capability mode, it spawns the Casper Broker, receives service channels (`worker_fd`), sets and locks service policies, and enters capability mode.
- Casper Broker: A privileged daemon maintaining full namespace access (`namespace_fd`). It takes `namespace_fd` out of its own `relibc` runtime state so it is never automatically inherited by child processes. On each service request, it explicitly uses `namespace_fd` to open the required base `dir_fd`(s) and spawns an isolated Worker passing only those handles.
- Worker Process (e.g., `fileargs`): An isolated instance of an anonymous scheme spawned by the Broker:
  - Holds only the base `dir_fd`(s) provided by the Broker (plus inherited `cwd_fd` if needed).
  - Receives and locks the client's whitelist (allowed paths, flag masks).
  - Handles client requests by resolving paths relative to `dir_fd` / `cwd_fd`.
  - Truncates capability rights and returns the FDs or payloads.


---

## 3. Worker Lifecycle and Operational Flow

### Step 1: Bootstrapping and Sandboxing

1. Broker Startup & Connection: The Client creates a pipe, spawns the Casper Broker, and receives `casper_fd` over the pipe. Upon startup, the Casper Broker extracts `namespace_fd` from its own `relibc` so child processes will not inherit it.
2. Worker Creation: The Client issues `openat(casper_fd, "fileargs")`. The Broker prepares base `dir_fd`(s), spawns the `fileargs` worker passing those FDs, and yields the worker's scheme handle (`worker_fd`) to the Client.
3. Policy Locking: The Client transmits its whitelist policies (allowed filenames, access flags) to the Worker.
4. Client Self-Isolation: Upon receiving policy confirmation from the Worker, the Client enters capability mode. The Client is now fully sandboxed.

### Step 2: Resource Acquisition

#### Single Resource Request

1. The Client invokes `openat(worker_fd, "test.txt", O_RDONLY)`.
2. The Worker verifies the path against its whitelist and asserts that the flags conform to the policy.
3. The Worker executes `openat(dir_fd, "test.txt", O_RDONLY)`.
4. The Worker truncates the 64-bit capabilities and returns the FD.

#### Bulk Resource Acquisition via `dup`

1. The Client calls `dup(worker_fd, batch_payload)` containing a list of paths and access flags, creating an isolated session FD within the Worker scheme.
2. The Worker validates all requested paths and flags and stores the pending request list without opening the files yet.
3. When the Client calls bulk FD receive on the session FD, the Worker lazily opens each file, truncates its capability rights, and transfers the FDs to the Client.

### Step 3: Teardown

When the Client closes `worker_fd`, the Worker scheme event loop receives a close event. The Worker exits.

# Drawbacks

- Increased Packet Size: Transitioning to `schemev3` increases the packet sizes of `Sqe` and `Cqe`.

# Alternatives

- Packet Chaining in `schemev2` by adding `NEXT_EXTRA`: We initially considered keeping the `schemev2` memory layout and passing capability metadata in subsequent `Sqe/Cqe` entries using a new `NEXT_EXTRA` chaining flag. However, we adopted the extended `schemev3` packet format instead to avoid state management complexity.

# Unresolved questions

1. Worker-per-Handle vs. Worker-per-Process: Should Casper Broker spawn a dedicated `fileargs` worker for each client session, or should it create a handle for it?
2. Place to store FD type: Should the in-kernel `FileDescriptor` struct store the FD type?
3. Necessity of `ENOTCAPABLE`: Should Redox introduce a dedicated `ENOTCAPABLE` error code, or reuse `EPERM` or `EACCES`?
