# xv6-pstree

A fork of [mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv) that adds a `pstree` command. It shows the parent-child relationships between xv6 processes, along with each process's state.

Built for NUST SEECS, CS-333 Operating Systems (Module 4: pstree Command), by Muhammad Fasih Ul Islam and Abdullah Jawad.

## What it does

`pstree` prints every live process as a tree. Each line shows the pid, the process name and its state, and each level of depth adds two spaces of indentation.

```
$ pstree
1 init SLEEPING
  2 sh SLEEPING
    33 pstree RUNNING
```

A process with children and a zombie looks like this:

```
1 init SLEEPING
  2 sh SLEEPING
    3 pstreetest SLEEPING
      11 pstreetest ZOMBIE
      12 pstree RUNNING
```

Possible states are `USED`, `SLEEPING`, `RUNNABLE`, `RUNNING` and `ZOMBIE`.

## Quick start

Requirements are the usual xv6-riscv ones: a RISC-V GCC toolchain and QEMU (`qemu-system-riscv64`).

```
make clean
make qemu CPUS=1
```

Then, in the xv6 shell:

```
$ pstree          # print the current process tree
$ pstreetest      # run all four test cases
```

Exit QEMU with `Ctrl-a` then `x`.

## How it works

**Kernel.** A new system call, `pstree(struct pstree_entry *buf, int max)`, copies a snapshot of the process table into a user buffer. It returns the number of entries copied, or `-1` for an invalid argument (for example a negative `max`).

```c
struct pstree_entry {
  int pid;
  int ppid;
  int state;
  char name[16];
};
```

`proctree()` makes a single pass over `proc[NPROC]` and skips `UNUSED` slots. It holds `wait_lock` for the whole walk, because `p->parent` is protected by it, and takes each `p->lock` briefly to read the state, pid and name. This gives one consistent snapshot instead of a torn one. `ppid` is `0` only for `init`.

**User space.** `user/pstree.c` rebuilds the tree from the flat snapshot and prints it with a recursive depth-first walk.

- The entry with `ppid == 0` is the root (always `init`).
- If an entry's parent is not in the snapshot, it is attached under the root, so no process is silently dropped.
- `statename[]` maps the kernel's `enum procstate` integer back to a label. It must stay in the same order as the enum in `kernel/proc.h`.

**Orphans.** No special handling is needed. xv6's `reparent()` already hands a dying parent's children to `init`, so an orphan's `ppid` is `1` by the time it is snapshotted and it appears under `init` like any other child.

## Files added or changed

| File | Status | Purpose |
|---|---|---|
| `kernel/pstree.h` | New | Shared `struct pstree_entry` |
| `kernel/pstree.c` | New | `proctree()` snapshot and `sys_pstree()` |
| `user/pstree.c` | New | Tree builder and printer |
| `user/pstreetest.c` | New | Test program |
| `kernel/syscall.h` | Modified | `SYS_pstree` number |
| `kernel/syscall.c` | Modified | Syscall table entry |
| `user/usys.pl` | Modified | User-space stub |
| `user/user.h` | Modified | Prototype and struct declaration |
| `Makefile` | Modified | Builds `kernel/pstree.o`, `_pstree`, `_pstreetest` |

## Tests

`pstreetest` runs four cases. It calls the real `pstree` binary (fork and exec) to capture a live snapshot in each one.

1. **Multi-level tree.** A parent with two children, one of which has its own child.
2. **Orphan.** A parent forks a child and exits at once; the child shows up under `init`.
3. **Process states.** A child exits and is left unreaped, so it shows as `ZOMBIE` next to `SLEEPING` and `RUNNING` processes.
4. **Invalid argument.** `pstree(entries, -1)` must return `-1`.

Each case was run three times on a fresh `make qemu CPUS=1` boot, and the results matched every time.

## Known limitations

- The user buffer holds 64 entries (`MAXENTRIES`). More live processes than that would be truncated.
- `statename[]` and `enum procstate` must be kept in sync by hand.
- The `pause(2)` in the test harness is a timing-based fix. It was reliable on one CPU but is not a hard guarantee.
- Testing was done with `CPUS=1` only. Behavior on multiple cores was not verified.

## Original xv6 notes

The original xv6 README is kept unchanged in [README](README). xv6 is licensed under the MIT license; see [LICENSE](LICENSE).
