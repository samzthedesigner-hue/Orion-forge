# Technical Investigation — Phase 02: Kernel Mechanisms from Source
**Date:** 2026-12-21  
**Focus:** Direct source examination of MIT xv6-RISC-V and the account's Lions UNIX V6 source copy.

This phase moves beyond README-level reconnaissance. It records concrete implementation mechanisms from the inspected source files and derives questions to carry into the larger OS repository reviews. The xv6 files were fetched from the official upstream `mit-pdos/xv6-riscv`; the Lions files were fetched from the account repository `samzthedesigner-hue/lions-unix-v6-source`.

## 1. Process lifecycle and synchronization — xv6 `kernel/proc.c`

### Concrete implementation
- A statically allocated `proc[NPROC]` table stores process records; each process has a lock.
- PID allocation is protected by a separate `pid_lock`.
- A separate `wait_lock` protects parent/child relationships and is documented as needing to be acquired before any process lock. This is a concrete lock-order invariant, not merely a coding convention.
- `allocproc()` scans for an `UNUSED` slot, acquires its lock, marks it `USED`, allocates a trapframe page and a user page table, and initializes a saved kernel context to begin at `forkret`.
- Failure paths call `freeproc()`, releasing partially allocated resources and restoring the slot to `UNUSED`.
- `proc_pagetable()` maps the trampoline and trapframe at fixed high virtual addresses. The trampoline is executable but not user-accessible; the trapframe is supervisor-managed.
- `kfork()` copies the parent's user memory with `uvmcopy`, copies saved registers, sets the child's saved return register `a0` to zero, duplicates open-file references, duplicates the current working directory, and only then makes the child runnable.
- A process that exits remains a zombie until its parent waits; child reparenting is explicit.

### Engineering lessons
1. **Partially constructed objects need rollback paths.** Process creation is a sequence of fallible allocations. Every failure path must return all earlier resources and restore a valid process-table state.
2. **Lock ordering is an architectural contract.** The `wait_lock`-before-process-lock rule exists to prevent lost wakeups and parent-pointer races. A future kernel should document lock hierarchy centrally and test it.
3. **Process state and resource lifetime are separate concerns.** Zombie state preserves exit information while the parent relationship and process slot are managed under locks.
4. **Fork semantics include more than memory copying.** File-description references, current directory, saved registers, and child return-value semantics are all part of the contract.

### Limitations / comparison questions
- The inspected `kfork()` copies the parent's address space; it is not copy-on-write fork. COW is a possible optimisation study, but requires page-fault, refcount, and write-protection invariants.
- A fixed process table is intentionally simple. Compare this with dynamic task structures and per-CPU run queues in Linux/FreeBSD.
- The process's kernel stack is separately allocated and mapped with a guard page. Measure the memory overhead per process and compare alternative stack designs.

## 2. Virtual memory — xv6 `kernel/vm.c`

### Concrete implementation
- xv6 implements RISC-V Sv39 page tables: three levels, 512 64-bit PTEs per page-table page, 4 KiB page granularity.
- `walk()` descends the page-table levels and optionally allocates missing intermediate tables.
- `mappages()` requires page-aligned virtual address and size, refuses remapping an already-valid PTE, and installs the physical address plus permission bits.
- Kernel mappings include UART, VirtIO MMIO, PLIC, kernel text (read/execute), kernel data and RAM (read/write), and the trampoline.
- The kernel page table is shared by CPUs. `kvminithart()` executes `sfence_vma()` before and after writing `satp`, making the page-table switch and TLB invalidation explicit.
- User memory growth allocates and zeroes physical pages before mapping them user-accessible. Shrink/unmap paths optionally free the physical pages.
- The page-table walker checks `MAXVA`; `walkaddr()` additionally checks the user permission bit before exposing a mapping.

### Engineering lessons
1. **Permission checks belong at every boundary.** A valid PTE is not sufficient; user access requires the user bit. Kernel/user mappings and executable/writable permissions are explicit.
2. **TLB coherence is part of page-table correctness.** Updating a page table without the appropriate translation fence can leave stale translations.
3. **Zero-on-allocation avoids data disclosure.** Newly allocated user pages are cleared before exposure.
4. **Guard regions are a low-cost fault detector.** Kernel stacks are separated by invalid guard pages to turn overflow into a fault instead of silent memory corruption.
5. **Allocation failure must unwind page-table construction.** Intermediate page-table pages and leaf data pages need distinct cleanup paths.

### Design opportunity
A small kernel for constrained devices should make physical-page accounting, allocation provenance, and per-process memory limits visible. xv6's direct implementation is excellent for learning but not a substitute for stress-testing fragmentation, reclaim, overcommit, or large-scale NUMA behaviour.

## 3. Trap and syscall transition — xv6 `kernel/trap.c` + `kernel/syscall.c`

### Concrete implementation
- User traps arrive through the trampoline and enter `usertrap()`. The function verifies that the previous privilege mode was user mode.
- It switches the trap vector to the kernel handler before processing the event.
- The user program counter is saved from `sepc` into the process trapframe.
- For an `ecall` syscall, xv6 advances the saved PC by four bytes, checks whether the process was killed, enables interrupts only after critical trap registers have been saved, and calls `syscall()`.
- Device interrupts are handled separately. Timer interrupts can cause the current process to yield.
- Before returning to user mode, `prepare_return()` disables interrupts, points the trap vector back at the trampoline, fills the trapframe with kernel page-table/stack/trap-handler/hart information, sets the status bits for user-mode return, and restores `sepc`.
- `syscall()` reads the syscall number from saved register `a7`; arguments are read from `a0` through `a5`. A function-pointer table maps syscall numbers to implementations.
- `fetchaddr()`, `fetchstr()`, `copyin`, and `copyinstr` enforce user-memory bounds and copy data across the privilege boundary.

### Engineering lessons
1. **Trap entry is a controlled state transition.** The handler saves the interrupted state, changes the active vector, handles the event, and reconstructs the return state. These steps must not be casually reordered.
2. **Interrupt enablement is staged.** xv6 waits until the saved trap state is safe before enabling interrupts in the syscall path.
3. **User pointers are untrusted.** A syscall argument that looks like a valid address in user space must still be checked and copied through guarded kernel helpers.
4. **A syscall table separates ABI numbering from implementation.** This makes dispatch simple, but the ABI must remain stable and argument validation must be consistent.

### Practical test targets
- Add a syscall returning a stable kernel statistic; validate argument/return handling.
- Add negative tests for invalid user pointers and overlong strings.
- Trigger timer preemption while several user tasks run; confirm no saved-register corruption.
- Exercise page faults at valid lazy-allocation and invalid-address boundaries.

## 4. Spinlocks and interrupt discipline — xv6 `kernel/spinlock.c`

### Concrete implementation
- `acquire()` disables local interrupts using nested `push_off()`, checks for recursive acquisition, and loops on an atomic exchange with acquire memory ordering.
- On RISC-V the comments identify the expected atomic swap instruction.
- The lock records the owning CPU for diagnostics.
- `release()` verifies ownership, clears the owner, performs an atomic store with release ordering, then restores interrupt state through `pop_off()`.
- `push_off()`/ `pop_off()` are nesting-aware: the original interrupt-enable state is saved at the outermost acquisition and restored only when the nesting count returns to zero.

### Engineering lessons
- Mutual exclusion is not just a boolean. It needs atomicity, compiler/CPU memory-order semantics, interrupt discipline, ownership diagnostics, and a clear nesting contract.
- Disabling interrupts prevents the current CPU from being involuntarily rescheduled while it is manipulating per-CPU state. It does not replace inter-CPU atomic synchronisation.
- Spinlocks are appropriate only for short critical sections. Sleeping, blocking I/O, or long computations while holding one can stall a CPU and create deadlocks.
- The code offers a direct teaching example for acquire/release ordering. A future implementation must test lock contention and lock-order violations, not just single-thread correctness.

## 5. Filesystem and crash consistency — xv6 `kernel/fs.c`

The file documents a five-layer design:
1. raw disk block allocation,
2. logging for crash recovery of multi-step updates,
3. inode allocation and file data/metadata,
4. directories represented as special inode contents,
5. pathname resolution.

Concrete details:
- The block allocator scans the free-block bitmap, marks a block allocated through `log_write()`, then zeroes it.
- The filesystem validates a superblock magic value and initializes its log during startup.
- The in-memory inode table distinguishes the reference count (`ref`) from whether cached metadata is valid (`valid`).
- Inode identity/reference protection is separate from the sleep lock protecting mutable inode fields.
- The comments explicitly explain why `iget()` reference acquisition is separate from `ilock()`: long-lived references (such as open files) can survive while metadata locks are held only for short critical sections. This helps avoid races and deadlocks during path traversal.

### Engineering lessons
- A journal/log is a transaction mechanism for filesystem metadata updates, not merely a performance cache.
- Reference lifetime and data access locking solve different problems and should not be conflated.
- Layered filesystems expose clear invariants at each level: blocks, inodes, directories, names.
- The code is small enough to trace crash windows and test ordering of writes.

## 6. Lions V6: trap vectors and syscall table

### `low.s`
The inspected PDP-11 assembly installs trap vectors at fixed addresses. The system-entry trap is one vector among bus error, illegal instruction, trace/breakpoint, IOT, power fail, and emulator traps. Device vectors branch through small assembly stubs which invoke a common `call` bridge and then a named C handler (for example, terminal input/output, clock, line printer, and disk interrupt handlers).

**Engineering insight:** the CPU/architecture-specific entry layer is thin and explicit. It translates hardware trap/vector conventions into a common C-callable handler interface. This is a useful way to reason about a hardware abstraction boundary: assembly owns register/stack/vector mechanics; C owns the policy and device-specific service.

### `sysent.c`
The system-call table is a sequence of argument-count/function-pointer pairs. The table assigns stable syscall slots to operations such as exit, fork, read, write, open, close, wait, creat, link, exec, chdir, time, mount, ptrace, pipe, times, and signals. Unimplemented slots point to `nosys` or null handlers.

**Engineering insight:** the syscall ABI is encoded as data. The argument count is part of dispatch metadata, unlike the inspected xv6 implementation where the syscall number selects a handler and each handler obtains typed arguments through helpers. The two designs expose different trade-offs:
- V6 has a compact historical dispatcher with argument-count metadata.
- xv6 has explicit typed argument helpers and a function table indexed by syscall number.
- A modern design should make argument schemas machine-checkable and centralise pointer validation while retaining a stable ABI.

## 7. Direct comparison: V6 → xv6-RISC-V

| Concern | Lions UNIX V6 | xv6-RISC-V | Transferable lesson |
|---|---|---|---|
| Hardware entry | PDP-11 fixed trap vectors and assembly stubs | RISC-V privilege registers, trampoline, kernel/user trap vectors | Keep architecture-specific entry narrow and auditable |
| Syscall dispatch | Argument-count/function-pointer table | `a7` syscall number and function-pointer table; arguments from `a0-a5` | ABI metadata and validation should be explicit |
| Process model | Historically small process table and swapping model | Static process table, per-process lock, explicit lifecycle | Make state transitions and resource cleanup formal |
| Memory | PDP-11 segmentation/physical constraints | Sv39 page tables, PTE permissions, TLB fences | Hardware abstraction must encode permissions and translation invalidation |
| Synchronisation | Early uniprocessor assumptions and interrupt discipline | Atomic acquire/release spinlocks and multicore state | Memory ordering becomes a first-class correctness condition |
| Filesystem | Early UNIX filesystem structures | Layered inode/block/log design | Preserve clear separation between identity, references, locking and persistence |

## 8. What this teaches us for our own kernel work

These sources suggest a disciplined implementation sequence:
1. Define machine entry/exit and saved CPU state.
2. Define page allocation and address-space invariants.
3. Define process states and legal transitions.
4. Define locking hierarchy before introducing concurrency.
5. Define a syscall ABI with central argument and pointer validation.
6. Define device interrupt routing and deferred work boundaries.
7. Define filesystem transaction and crash-recovery rules.
8. Add tests for failure paths and races, not only successful boot.

The key lesson is that a small OS becomes understandable when each mechanism has explicit state, ownership, invariants, and rollback behaviour. We should extract those invariants and independently implement/test them rather than copying old code.

## 9. Files and upstream sources inspected

- xv6 `kernel/proc.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/proc.c
- xv6 `kernel/vm.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/vm.c
- xv6 `kernel/trap.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/trap.c
- xv6 `kernel/syscall.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/syscall.c
- xv6 `kernel/spinlock.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/spinlock.c
- xv6 `kernel/fs.c` — https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/fs.c
- Account Lions V6 `sysent.c` — https://github.com/samzthedesigner-hue/lions-unix-v6-source/blob/main/sysent.c
- Account Lions V6 `low.s` — https://github.com/samzthedesigner-hue/lions-unix-v6-source/blob/main/low.s

**Reproduction status:** source inspection complete for the files above; no QEMU build or runtime experiment has yet been executed in this phase.
