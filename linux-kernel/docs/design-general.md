# Kernel Development - General


## Table Of Contents
- [Notes](#notes)
- [Config. & Build](#config--build)
- [Modules](#modules)
- [Coding Guidelines](#coding-guidelines)
- [Boot Flow](#boot-flow)
- [System Calls](#system-calls)
- [Tasks](#tasks)
- [Synchronization Methods](#synchronization-methods)
- [Memory Addressing](#memory-addressing)
- [Memory Management](#memory-management)
- [Caches & Swap](#caches--swap)
- [Namespaces](#namespaces)
- [Control Group (cgroup)](#control-group-cgroup)
- [Logical Volume Management (LVM)](#logical-volume-management-lvm)
- [enhanced Berkeley Packet Filter (eBPF)](#enhanced-berkeley-packet-filter-ebpf)


## Notes

1. [The Linux Kernel Documentation](https://docs.kernel.org)
2. [Linux source code - Bootlin Elixir Cross Referencer](https://elixir.bootlin.com/linux/latest/source)
    - v6.18.X used as baseline.


## Config. & Build

1. Download kernel source tree (e.g. from [The Linux Kernel Archives](https://kernel.org)).
2. Setup the build environment.
3. Select a kernel defconfig. (see `arch/<ISA>/configs/`). E.g. to select the default defconfig for x86_64

    ```console
    make help    # if usage info is needed
    make ARCH=x86_64 defconfig
    make <menuconfig, nconfig>    # to make changes
    # .config file created at the end which contains finished defconfig.
    ```

    - To list available defconfigs: `make ARCH=x86_64 help | grep defconfig`
    - To load a specific defconfig via menuconfig: `export KBUILD_CONFIG=/path/to/file.config`
4. Compile the kernel.

    ```console
    make
    ```

5. See [Kernel Build System - The Linux Kernel Documentation](https://docs.kernel.org/kbuild/index.html).


## Modules

1. A module, once inserted, is part of the kernel and will run at the same privilege level.
2. `module_init()` and `module_exit()` defines the init (called upon module load) and exit (called upon module unload) functions.
    - A module w/o an exit function cannot be unloaded.
    - Built-in modules do not have functions referenced by `module_exit()` compiled in.
3. Functions marked with`__init` and data marked with `__initdata` are discarded after kernel initialization.
4. To compile modules out-of-tree (OOT), it requires a previously compiled kernel source tree.

    ```console
    make -C /path/to/kernel-tree M=/path/to/oot-module
    ```

5. Loading an OOT module taints the kernel.
6. Modules built as loadable can only access kernel interfaces exported via `EXPORT_*()`.
    - E.g. `EXPORT_SYMBOL()` , `EXPORT_SYMBOL_GPL()` (for modules with the corresponding licenses).
    - Can be done by modules for other modules too.
    - Symbol use by the kernel is resolved at boot. Therefore, it will not be able to access symbols exported by kernel modules which are loaded afterwards.
    - Symbol use by a module is resolved when it is loaded. This may introduce load dependencies across modules.
    - All exported symbols are present in `/proc/kallsyms` .
7. Use module utilies like `modprobe` , `insmod` , `lsmod` and `rmmod` to manage module use.


## Coding Guidelines

1. See [Linux Kernel Coding Style- The Linux Kernel Documentation](https://docs.kernel.org/process/coding-style.html).
2. Use `indent` to enforce coding style.
    - It has a built-in style for Linux Kernel use.

        ```console
        indent /path/to/file -linux
        ```

    - See [indent(1) - man](https://man7.org/linux/man-pages/man1/indent.1.html).
3. Use `sparse` for code static analysis (other tools may also be applicable).
    - See [sparse(1) - man](https://man7.org/linux/man-pages/man1/sparse.1.html).
    - Invoke during compilation of the kernel.

        ```console
        make C=1 ...    # only specific module
        make C=2 ...    # all files
        ```

4. Use `likely()` and `unlikely()` where possible, to aid in branch prediction.
5. User-space parameters (e.g. system call arguments) should not be trusted by default.
    - User-space pointers may be invalid, or the pages may have been swapped.
    - Use `copy_to_user()` and `copy_from_user()` instead.
        - Note that these functions may sleep.
    - Kernel never swaps out its own pages and always allocates its memory with urgency (i.e. no demand/lazy paging).
    - Page faults will result in panic, except in few places like the `copy_*()` functions shown above, which will result in demand-paging of those pages.
6. Do not assume page size, address lengths, etc.
    - Instead use general variable types and definitions that kernel provides.
    - E.g. Use `offset_t` for file offsets.
7. Always use generic kernel methods/utilities if they are available.
8. See [Working with Kernel Development - The Linux Kernel Documentation](https://docs.kernel.org/process/index.html).
9. Always ensure that deprecated features are not used in new kernel code.
    - See [Deprecated Features - The Linux Kernel Documentation](https://docs.kernel.org/process/deprecated.html).

### printk

1. Analogous to `printf()` in user-space.
2. Provides the means to log messages from kernel code into the kernel log buffer.
3. Supports toggle-able verbosity levels, along with convenience variants for each level (e.g. `pr_info()`).
4. Device drivers are recommended to use `dev_printk()` and its corresponding variants.
    - Network devices have their own version, see `netdev_printk()` and variants.
5. Kernel log buffer can typically be viewed in system logs (varies per distro).
    - `/dev/kmsg` typically always provides access to these logs.
    - `dmesg` uses `/dev/kmsg`, see [dmesg(1) - man](https://man7.org/linux/man-pages/man1/dmesg.1.html).


## Boot Flow

```
+----------------------+
|   Power On / Reset   |    (start execution from boot vector in boot ROM)
+----------------------+
  |---> +----------------------+
        |       Firmware       |
        |                      |    (can be several firmware steps/stages)
        | - Init hardware      |
        | - Find boot device   |
        | - Load bootloader    |
        +----------------------+
          |---> +----------------------+
                |      Bootloader      |
                |                      |    (can be several bootloaders steps/stages)
                | - Load kernel        |
                | - Load initramfs     |
                | - Pass boot args     |
                +----------------------+
                  |---> +----------------------+
                        |        Kernel        |
                        |                      |
                        | - CPU/MMU setup      |
                        | - Memory setup       |
                        | - Scheduler setup    |
                        | - Interrupt setup    |
                        | - Drivers setup      |
                        | - Virtual FS setup   |
                        +----------------------+
                          |---> +----------------------+
                                |   Mount initramfs    |
                                |      (optional)      |
                                |                      |
                                | - Start "initial"    |
                                |   PID 1              |
                                | - Prepare to mount   |
                                |   "real" rootfs      |
                                +----------------------+
                                  |---> +----------------------+
                                        |     Mount rootfs     |
                                        +----------------------+
                                          |---> +----------------------+
                                                |  Start "real" PID 1  |
                                                |                      |
                                                | - Setup user-space   |
                                                +----------------------+
```


## System Calls

1. Provides mechanism for user-space to invoke the kernel to get work done.
    - The work may be HW access or services provided by kernel infrastructure.
2. `syscall()` is the interface for user-space to make system-calls.
    - Normally wrapped by library functions. E.g. `open()` .
    - A user-space program may not necessarily know when a system call could result from a library function call.
    - See [syscall(2) - man](https://man7.org/linux/man-pages/man2/syscall.2.html).
3. System calls are typically implemented via exceptions (synchronous IRQs), but this is platform-specific.
    - System calls available for a platform may also be platform-specific.
4. In kernel, a new system call is typically defined via the `SYSCALL_DEFINE<n>()` macro.
    - `n` is the number of arguments to the system call.
    - There may be other variations of this macro, e.g. `COMPAT_SYSCALL_DEFINE<n>()` .


## Tasks

1. ID jargon is specified below.

    | User-space | Kernel-space |
    | ---------- | ------------ |
    | Process ID (PID, `getpid()` | Thread Group ID (TGID) |
    | Thread ID (TID), `gettid()` | Process ID (PID) |

2. Kernel does not make a distinction between processes and it's threads, or even kthreads.
    - Everything is a task with an associated `struct task_struct` with different settings.
    - The underlying kernel code to spawn processes and threads is the same as well, even though there are several multiple calls like `fork()` , `clone()` , etc.
    - See [fork(2) - man](https://man7.org/linux/man-pages/man2/fork.2.html).
    - See [clone(2) - man](https://man7.org/linux/man-pages/man2/clone.2.html).
3. Kernel can execute in 2 contexts:
    - Atomic/interrupt context: Cannot sleep.
    - Process context: Typically executing on behalf of a user-space process or a kthread. Can sleep.
4. Execution is transferred from user-space to kernel-space via synchronous IRQs (exceptions) or asynchronous IRQs.
5. Nested-handling of IRQs is not considered as "sleep" for a pre-empted IRQ.
6. Kernel may be configured to have its own code be preemptible or non-preemptible.
    - All kernel code must be written with this in mind.
    - Even if the kernel is configured to be non-preemptible, all kernel code must be fully-reentrant to allow safe execution in multi-core systems.
    - Code running in user-space is always preemptible.
7. Using `PREEMPT_RT` will alter scheduling behavior.
    - E.g. IRQ handlers may become threaded and critical sections guarded by spin-locks may become preemptible.
8. `current` points to the currently running task on a given CPU.
9. Maximum number of allowed tasks: `/proc/sys/kernel/threads-max`
10. Maximum allowed PID value: `/proc/sys/kernel/pid_max`
11. Common task states in `struct task_struct` include the following:

    | State | Purpose |
    | ---------- | ------------ |
    | `TASK_RUNNING` | Running, or waiting to be scheduled, on a CPU. |
    | `TASK_INTERRUPTIBLE` | Sleeping conditionally, i.e. can be woken up on signals (and become `TASK_RUNNING`). |
    | `TASK_UNINTERRUPTIBLE` | Sleeping unconditionally, i.e. cannot be woken up on signals (including fatal ones, there is `TASK_KILLABLE` for that). |
    | `TASK_STOPPED` | Stopped due to `SIGSTOP` , `SIGTSTP` , `SIGTTIN` , `SIGTTOU` . |
    | `TASK_TRACED` | Under tracing (`ptrace()`). |
    | `TASK_DEAD` | Exited. |

12. kthreads should not be created in atomic context as the creation code can sleep.

### User-Space Process Termination Handling

1. Child processes must have their exit code read by the parent process via `wait()` .
    - Until then, the `struct task_struct` for the child process will not be cleaned up (zombie).
2. Parent process is notified of child process exits based on the requested signal (`fork()` sets `SIGCHLD` , `clone()` allows one to choose).
3. If a parent process terminates itself, the child processes will generally be reparented to the init process, unless a grandparent process has set the subreaper attribute.
    - See [PR_SET_CHILD_SUBREAPER(2const) - man](https://man7.org/linux/man-pages/man2/PR_SET_CHILD_SUBREAPER.2const.html).
4. A process can exit either by calling `exit()` , return-from-main(), due to signals or an unrecoverable CPU exception.
5. For user-space threads, no signal is generated.
    - It may still be possible to monitor thread exits, e.g. `pthread_join()` .

### Symmetric Multi-Processing (SMP) & CPU Isolation

1. All CPUs are considered to have equal access to memory and I/O.
2. Kernel generally tries to keep tasks on the same CPU to avoid migration overhead.
    - Note that SMP support must be enabled in the kernel, see `CONFIG_SMP` .
3. A task can be assigned an affinity to constrain what CPUs it is allowed to be scheduled on.
    - Affinity is a per-process attribute typically specified as a bit mask of CPUs.
    - Can be done via `taskset` over command-line. See [taskset(1) - man](https://man7.org/linux/man-pages/man1/taskset.1.html).
    - Can be done via `sched_setaffinity()` in user-space code. See [sched_setaffinity(2) - man](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html).
    - CPU currently being used for execution can also be checked in code.
        - User-space code: See [sched_getcpu(3) - man](https://man7.org/linux/man-pages/man3/sched_getcpu.3.html).
        - Kernel-space code: See `smp_processor_id()` .
4. Affinity can also be applied to IRQs, to direct execution of their handler on specific CPUs.
    - Can be done via `/proc/irq/<irq-num>/smp_affinity` .
    - Requires support in HW.
    - A system may also be running a user-space daemon to balance IRQ handling load.
    - Only 1 CPU can handle an IRQ of a certain type at any given point (see driver design guide for details).
5. Kernel code (e.g drivers) can also recommend affinity behavior via `irq_set_affinity_and_hint()` and `irq_update_affinity_hint()` .
    - Not used very often, a user-space solution is preferred for this.
6. Cpuset cgroup controller can be used to constrain what CPUs a process is allowed to be scheduled on and which memory nodes (NUMA) it can access.
    - Can span a hierarichal group of processes, as defined by the cgroup hierarchy.
    - Allowed CPUs for a process = `affinity-mask & cpuset-mask`
7. Kernel also provides adaptive-tick (dyntick) scheduling to isolate workloads on specific CPUs.
    - See [NO_HZ - The Linux Kernel Documentation](https://docs.kernel.org/timers/no_hz.html).
8. Following guide shows how to combine all of the above-mentioned concepts to implement effective CPU Isolation:
    - [CPU Isolation by SUSE Labs #1](https://www.suse.com/c/cpu-isolation-introduction-part-1/).
    - [CPU Isolation by SUSE Labs #2](https://www.suse.com/c/cpu-isolation-full-dynticks-part2/).
    - [CPU Isolation by SUSE Labs #3](https://www.suse.com/c/cpu-isolation-nohz_full-part-3/).
    - [CPU Isolation by SUSE Labs #4](https://www.suse.com/c/cpu-isolation-housekeeping-and-tradeoffs-part-4/).
    - [CPU Isolation by SUSE Labs #5](https://www.suse.com/c/cpu-isolation-practical-example-part-5/).
9. Kernel also provides the means to define per-CPU variables (e.g. `DEFINE_PER_CPU()`).
10. Besides affinities, Linux also has the process limit mechanism (rlimit) and additional cgroup features for process resource management.
    - See [cgroup v2 - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html).
    - See [getrlimit(2) - man](https://man7.org/linux/man-pages/man2/getrlimit.2.html).
    - Note that some rlimit parameters apply to a user, instead of only applying to a process. E.g. `RLIMIT_SIGPENDING` .
11. Note that SMP should not be confused with Simultaneous Multi-Threading (SMT), e.g. Intel Hyper-Threading.
    - Individual CPUs are split into multiple logical cores for better utilization of internal processing resources.
    - Settings to enable or disable SMT is typically present in the firmware (e.g. UEFI).

### Scheduling Policies For User-Space Tasks

1. Tasks scheduling may be considered differently per-task depending on the *policy* selected for it.
    - `struct task_struct` for that task will keep track of this.
2. Common policies are mentioned below:
    - `SCHED_OTHER` : Default policy.
        - Tasks are assigned a time-slice and the scheduler will rotate among them.
        - Dynamic priority (`nice`) can be used to affect time slice length. See [setpriority(2) - man](https://man7.org/linux/man-pages/man3/setpriority.3p.html).
    -  `SCHED_FIFO` : Soft RT policy.
        - Uses static priority which is higher than dynamic priorities of `SCHED_OTHER` .
        - A running task will continue running (as long as its runnable) if no runnable task exists with higher-priority.
        - A running task will continue running (as long as its runnable) even if there are runnable tasks with same priority.
    - `SCHED_RR` : Soft RT policy.
        - Same as `SCHED_FIFO` except that the scheduler will rotate among `SCHED_RR` tasks of same priority.
        - Will not preempt a running `SCHED_FIFO` task of same priority.
3. To configure these policies, see [sched_setscheduler(2) - man](https://man7.org/linux/man-pages/man2/sched_setscheduler.2.html).

### Running User-Space Tasks From Kernel-Space

1. It is possible to run user-space processes from the kernel-space, but highly discouraged.
2. A valid use for this is `modprobe`.
3. Kernel provides `call_usermodehelper()` to do this, if needed.

### Signals

1. Short messages to tasks analogous to SW IRQs.
    - Typically applies to user-space processes.
    - Can be sent to kthreads in theory, but most signals may be ignored.
2. Signals can either be ignored/masked, handled via Linux default handler, or be handled via a process-installed handler.
    - Not all signals are blockable, or allow a process to install a handler. E.g. `SIGKILL` , `SIGSTOP` .
    - Many signals result in process termination.
3. Signals of the same type cannot be queued generally.
    - RT signals are an exception (`SIGRT*` between `SIGRTMIN` and `SIGRTMAX`).
    - Signal queue limits are specified via process limit (rlimit) mechanism.
4. Following behavior applies when there are multiple signals pending:
    - RT signals are delivered in FIFO order for the same signal number.
    - Lower numbered RT signals are prioritized first.
    - General signal handling is prioritized over RT signals.
    - For multiple pending general signals, order of delivery is non-deterministic.
5. Available signals on the system (platform-specific): `kill -l`
6. To send signals, one of the following system calls are common (there may be more):
    - `kill()` : See [kill(2) - man](https://man7.org/linux/man-pages/man2/kill.2.html).
    - `raise()` : See [raise(3) - man](https://man7.org/linux/man-pages/man3/raise.3.html).
7. Kernel typically checks for pending signals when:
    - The process is being scheduled in.
    - On return from IRQ (which is a scheduling point in general).
    - After return from a system call (which is a scheduling point in general) that was made by the process.
8. Following behavior applies for signal handling in multi-threaded processes:
    - Installed signal handlers are shared across all threads.
    - Each thread may have its own mask of allowed and blocked signals.
        - For pthreads, see [pthread_sigmask(3) - man](https://man7.org/linux/man-pages/man3/pthread_sigmask.3.html).
    - A termination signal will terminate all threads.
    - If a signal is sent via `kill()` , any thread (which is not blocking it) may receive it.
        - `tgkill()` can be used to send a signal to a specific thread. See [tgkill(2) - man](https://man7.org/linux/man-pages/man2/tgkill.2.html).
    - If a signal is sent via `raise()` , the calling thread receives it.
9. If signals are sent between processes across CPUs, an IPI may be used to internally invoke the scheduler so the signal can be dealt with.
10. Signal handling via own handler can be done in a process in 2 ways:
    - Asynchronous (SW IRQ style approach): Install signal handler as traditionally done.
    - Synchrounous (polled approach): Use `signalfd()` .
        - Can be used in conjunction with `epoll()`.
        - See [signalfd(2) - man](https://man7.org/linux/man-pages/man2/signalfd.2.html).
        - See [epoll(7) - man](https://man7.org/linux/man-pages/man7/epoll.7.html).
11. See [signal(7) - man](https://man7.org/linux/man-pages/man7/signal.7.html).


## Synchronization Methods

There are several methods available for synchronization.
The choice depends on context (process/atomic), number and nature of operations and expected resource contention.
Key synchronization mechanisms available in kernel are listed below:

1. Atomic operations:
    - Self-explanatory.
    - Also includes bit operations.
    - Never sleeps i.e. can be used in any context.
    - See:
        - [Atomic types - The Linux Kernel Documentation](https://docs.kernel.org/core-api/wrappers/atomic_t.html).
        - [Atomic bitops - The Linux Kernel Documentation](https://docs.kernel.org/core-api/wrappers/atomic_bitops.html).
2. Spinlocks:
    - Self-explanatory.
    - Will block, but never sleep i.e. can be used in any context.
    - Has variants that allow disabling IRQ handling (only on current CPU) while in the critical section.
    - See [Spinlocks - The Linux Kernel Documentation](https://docs.kernel.org/locking/spinlocks.html).
3. Rwlocks:
    - Spinlocks with reader/writer lock variants.
    - Readers can access the resource in parallel, while writers will be granted exclusive access to the resource.
    - Prone to cause writer starvation if there are many readers.
    - Same context constraints as spinlock.
    - Has variants that allow disabling IRQ handling (only on current CPU) while in the critical section.
    - See [Rwlocks - The Linux Kernel Documentation](https://docs.kernel.org/locking/spinlocks.html).
4. Seqlocks:
    - Spinlocks that are optimized to prevent writer starvation.
    - Writers take a lock (which updates a *sequence* value) to modify the data.
    - Readers do not take a lock, instead they simply read the data and check the *sequence* which indicates if the data was modified by a writer during the read.
        - If the data was modified during the read, the reader must re-try.
    - Same context constraints as spinlock.
    - Has variants that allow disabling IRQ handling (only on current CPU) while in the critical section.
    - As readers do not actually take a lock, it can result in reader starvation if there are too many writers, frequent writes or writers taking too much time within the lock.
    - No side effects should result from reads.
    - See [Sequential locks - The Linux Kernel Documentation](https://docs.kernel.org/locking/seqlock.html).
5. Mutexes:
    - Self-explanatory.
    - Will sleep i.e. can be used in process context only.
    - Owner of the mutex is the task in whose context the mutex was taken.
    - Usage violations (use in atomic context, unlocking done by task who is not the owner, etc) can only be detected when mutex debugging is enabled in kernel.
    - See [Mutex subsystem - The Linux Kernel Documentation](https://docs.kernel.org/locking/mutex-design.html).
6. Wait-Queues:
    - Tasks can be put to sleep (on a wait-queue) while waiting for a certain condition.
    - Tasks on a wait-queue are woken up if a wake notification was received AND the condition is satisfied.
        - Generally, all tasks on the wait-queue will wake up unless exclusive variants are used to wake up only some tasks (wake-up order is non-deterministic either way).
    - Will sleep i.e. can be used in process context only.
7. Completion:
    - Wait for notification of an event (e.g. *something* to complete).
    - Will sleep i.e. can be used in process context only.
    - See [Completions - The Linux Kernel Documentation](https://docs.kernel.org/scheduler/completion.html).
8. Read-Copy-Update (RCU):
    - Optimized for frequent low-overhead reads, and seldom writes.
    - Readers take a lock to *read* the data.
    - Writers modify a *copy* of the data in a temporary location.
    - Both the old and new data are retained for a period of time (*grace period*):
        - Readers already accessing the old data are allowed to finish their work.
        - Access from new readers is given to the new data.
    - When it is guaranteed (*quiescent state*) that no readers are accessing the old data, it is *updated* with the new data and the temporary location is cleaned up.
        - Essentially tracks certain events (context switch, system calls, etc) to infer if code running on any CPU is still using the old data.
        - Update and clean-up generally occur via call-backs.
        - Quiescent state tracking has considerations for nohz_full use.
    - Note that there is no mechanism provided on RCU-side to safely synchronize parallel writers (i.e. no "write" lock).
        - Another mechanism is needed on top of RCU in that case.
    - Suitable for either context, unless sleepable variants are used.
    - See [RCU subsystem - The Linux Kernel Documentation](https://docs.kernel.org/next/RCU/whatisRCU.html).

Note that the kernel also provides:

1. Reference counter utility (kref) for object life-cycle management.
    - See [kref - The Linux Kernel Documentation](https://docs.kernel.org/core-api/kref.html).
2. Memory barriers functions for controlling access reordering by the CPU.
    - One must include the platform-specific header to use it on a given platform. E.g. for x86, see `arch/x86/include/asm/barrier.h` .
    - There are barriers specific to controlling reordering of reads, writes and both reads and writes.
        - E.g. A read barrier would ensure that all reads before that point are complete.
        - These come with a performance cost, so it is important to use the appropriate one.
    - Note that there are SMP variants of the same as well, which only insert memory barriers on SMP systems.
    - See [Memory Barriers - The Linux Kernel Documentation](https://docs.kernel.org/core-api/wrappers/memory-barriers.html).

There also exists functions to enable and disable kernel preemption: `preempt_enable()`, `preempt_disable()`
Note that `preempt_disable()` has depth i.e. it may have been called several times (count can be obtained via `preempt_count()` ).
In that case, `preempt_enable()` should also be called a corresponding number of times to re-enable preemption.
Note that `preempt_enable()` is a scheduling point i.e. it may lead to a context switch when preemption actually gets re-enabled.
There is a `preempt_enable_no_resched()` to avoid that.

Note that taking a spinlock may disable kernel preemption while within the critical section.


## Memory Addressing

Presence of an MMU is one the minimum requirements to run Linux.

1. User-space tasks always execute in virtual address space.
2. The virtual address space for each task would be something like this.

    ```
    +================================+
    |                                |
    |        Kernel Addresses        | (mapping of physical RAM, kernel code + data, device memory mappings)
    |      (global, privileged)      |
    +================================+  address space boundary (PAGE_OFFSET in many architectures)
    |                                |
    |         User Addresses         |  (files, program code + data, some pages of physical RAM)
    |          (per-process)         |
    +================================+  0x00000000
    ```

    - Kernel virtual addresses are typically a linear map of physical addresses: Virtual Address = Physical Address + Address Space Boundary Offset
        - The mapping of kernel addresses is shared/global, i.e. the same mapping applies for all tasks.
    - The address space boundary offset is very high for 64-bit systems, making the effective user address space be unlimited.
3. Kernel-space tasks (like kthreads) have a similar address map model, but the user address range may be empty/unused.
4. Systems may divide kernel addressable memory into "high" and "low" (typical in 32-bit systems):
    - Low memory is permanently mapped in kernel address space.
    - High memory is not permanently mapped in kernel address space.
    - This is done since kernel only gets 1GB of address space, some of which may be used for stuff like device memory mapping.
        - Therefore remaining kernel address space may not be enough to map everthing else.
    - 64-bit systems do not contain a high memory, as the address space is large enough.
5. Linux divides memory into zones, which is used by memory management functions to decide how to allocate memory.

    | Zone | Meaning | 32-Bit Address Range | 64-Bit Address Range |
    | ----------- | ----------- | ----------- | ----------- |
    | DMA | DMA for ISAs with 24-bit address limitations. | 0 - 16MB | 0 - 16MB |
    | DMA32 | DMA for ISAs with 32-bit address limitations. | 16MB - 4GB | 16MB - 4GB |
    | Normal | Low memory. | 16MB - 896MB | 4GB - Remaining RAM |
    | High | High memory. | 896MB - Remaining RAM | - |

    - `/proc/zoneinfo` will show status of page usage per zone.
    - Note that the address ranges differ by architecture, the numbers shown above apply to x86.
6. Linux can be considered to be always NUMA-aware.
    - Note that there is also a `CONFIG_NUMA` setting, which enhances the NUMA-awareness for better HW utilization.
    - Non-NUMA systems can just be considered to be a single NUMA node.
    - Kernel view of the NUMA topology is exposed here: `/sys/devices/system/node`
7. The virtual address space of a task consists of one or more memory regions.
    - Virtual addresses may always be contiguous in this address space.
    - Each region consists of virtually addressed fixed-sized segments called pages (typical size is 4kB).
        - Tasks may share memory regions (e.g. for user-space threads).
        - Memory regions in a task's address space can be viewed here: `/proc/<PID>/maps`
            - Detailed statistics for each region can be viewed here: `/proc/<PID>/smaps`
        - Physical addresses are only guaranteed to be contiguous within a memory region.
    - Flags w.r.t memory is typically specified at page-level, not address-level.
        - Flags determine aspects like dirty state (page updated but not written to storage), update policies (write-back/write-through), etc.
        - `enum pageflags` defines page flags used by Linux.
    - `PAGE_SIZE` defines the size of a page in kernel code (should NEVER be assumed).
    - A page frame (physical memory page) is a fixed-size segment of physical memory.
        - A page will reside in a page frame.
    - Page tables (typically 3, 4 or 5 levels) are used to map virtual to physical addresses.
    - Each task has its own page table to translate for its address space.
        - Loaded into MMU during context switch.
    - E.g. A 5-level page table is shown below:

        ```
        Example for a 57-bit total addressable space:

        |  PGD  |  P4D  |  PUD  |  PMD  |  PTE  |  Page Offset  |
        |  9b   |  9b   |  9b   |  9b   |  9b   |      12b      |

        +-----------------------------+
        | Page Global Directory (PGD) |  <------------ Virtual Address
        +-----------------------------+
            |--->  +--------------------------------+
                   | Page 4th Level Directory (P4D) |
                   +--------------------------------+
                       |---> +----------------------------+
                             | Page Upper Directory (PUD) |
                             +----------------------------+
                                 |---> +-----------------------------+
                                       | Page Middle Directory (PMD) |
                                       +-----------------------------+
                                           |---> +------------------------+
                                                 | Page Table Entry (PTE) |
                                                 +------------------------+
                                                     |---> +------+
                                                           | Page |
                                                           +------+
                                                               |---> Physical Address
        ```

    - 3-level page tables lack P4D and PUD.
    - 4-level page tables lack P4D.
8. There are several system calls that involve manipulation of memory regions in process address space:

| System Call | Purpose |
| ---------- | ------------ |
| `brk()` , `sbrk()` | Change size of heap region in the address space. |
| `fork()` | Create a new address space as part of process creation. |
| `execve()` | Change the address space while starting a new process with the same PID. |
| `exit()` | Destroy the address space as part of process termination. |
| `mmap()` , `mremap()` , `munmap()` | Handle mapping of a memory region into the address space. |
| `shmat()` , `shmdt()` | Handle attachment of a System V IPC shared memory region into the address space. |

9. Each page frame has a `struct page` associated with it.
    - `pfn_to_page()` and `page_to_pfn()` can be used to map page frame numbers to `struct page` and vice versa.
    - `virt_to_page()` can be used to map a kernel virtual address to a `struct page` .
10. Each memory region has a `struct vm_area_struct` associated with it.
    - For memory regions shared between user-space processes, they may still have their own copies of `struct vm_area_struct` for a given memory region.
    - For memory regions shared between user-space threads, they may share the same `struct vm_area_struct` for a given memory region.
11. The address space of a task has a `struct mm_struct` associated with it.

### Page Fault Handling

1. For user-space allocations, kernel may assign pages to the task address space w/o page frames being actually assigned.
2. Page frames will be assigned when the memory is actually attempted to be used.
3. In-use page frames may also be swapped out.
4. When a user-space process attempts to access memory, the address is checked by the kernel:
    - If address is valid (access is allowed):
        - If page frames were assigned and not swapped out, the access will be allowed (no page fault).
        - If page frames were not assigned, page fault handling will assign page frames and allow access.
        - If page frames were assigned but are swapped out, page fault handling will bring them back into memory.
    - If address is invalid (access not allowed), page fault handling will result in `SIGSEGV` being sent back to the process.
5. For kernel-space allocations, page frames are always assigned when the memory was requested, and never swapped out.
    - Hence why page faults in kernel-space will generally cause a panic.


## Memory Management

Kernel stack size is limited (order of kBs), unlike the stack size in user-space (order of MBs).
Several mechanisms exist for allocating memory dynamically, as described below.

Depending on purpose of allocation and the context (atomic/process) the appropriate flags must be passed when requesting memory.
These also guide the kernel in assigning memory from an appropriate source. Common flags are shown below.

| State | Purpose |
| ---------- | ------------ |
| `GFP_KERNEL` | Most common approach. May sleep if memory is not available. |
| `GFP_ATOMIC` | Sleeping is not allowed. If memory is not available, allocation will be aborted. |
| `GFP_USER` | For allocating memory to user-space that needs to be accessible from kernel-space. May sleep if memory is not available. |
| `GFP_TRANSHUGE` | Transparent Huge Page (THP) allocations. May sleep if memory is not available. |

### Page Allocator

1. Physically contiguous memory allocated in multiple of pages.
2. Interfaces:
    - Allocate (pointer to 1st page returned):  `__get_free_page()`, `__get_free_pages()` (multiple pages specified in order of 2)
    - Free: `free_page()`, `free_pages()`
3. May result in allocation being done from high memory. Use following interfaces to map them into kernel virtual address space:
    - `kmap()` (may sleep), `kmap_atomic()` (will not sleep)
    - `kunmap()` (may sleep), `kunmap_atomic()` (will not sleep)
    - The above functions are safe to use on low memory allocations too (no effect).
    - The above functions can also be used to map user-space pages into kernel-space.
4. Buddy system used to prevent memory fragmentation due to frequent page allocation and freeing:
    - Fragmentation cannot be solved with MMU:
        - Frequent page table updates would be needed (overhead).
        - DMA bypasses memory paging.
    - Total memory split into multiple blocks of physically contiguous pages (done per zone).
    - Pages per-block are in increasing order of 2 (may be multiple blocks per order).
        - E.g. Blocks may have quantity of pages like so: 1, 2, 4, 8, 16, 32, ...
    - When pages are requested, kernel tries to fulfill the request (also in order of 2) from a block of that size.
    - If the block of that size is not available, it will move to the block in the next order.
        - This continues until a block is found which can satisfy the request.
        - The block may then be split into smaller blocks if needed.
    - When freeing memory, attempt is made to merge eligible blocks (buddies) into larger blocks.
    - `/proc/buddyinfo` will show number of free blocks per order.
5. User-space allocations (e.g. `malloc()`)  also go through page allocation.
    - Will result in pages being allocated to the process address space.
    - User-space libraries like libc will have their own allocator.
    - This will then break pages upto into smaller segments to allocate the requested memory sizes.
    - If more memory is needed, it will use `brk()` , `sbrk()` or `mmap()` to request from the kernel.

### Slab Allocator

1. For efficient handling of memory requests which are not a multiple of page size.
2. Blocks of memory (caches) assigned via the page allocator.
    - Divided internally into physically contiguous memory segments (slabs).
    - Slabs may not be physically contiguous between each other.
    - Slabs are sized in number of pages.
3. Requested memory (object) assigned from one of the slabs.
4. Freed memory goes back to the slab (i.e. does not result in a page free necessarily).
5. Only used for kernel-space allocations.
6. `/proc/slabinfo` shows current slab status.
    - `vmstat -m` is also another option.
7. Additional caches can be added if needed, see `struct kmem_cache` and its interfaces.
8. `kmalloc()` and its variants use caches underneath to provide a physically contiguous memory segment (object) of requested size.

### vmalloc()

1. Provided memory may not be physically contiguous.
2. Goes via page allocator (i.e. not slab allocator) for the assigned memory.
3. Unsuitable for DMA, as page tables are needed.
4. Useful for very large allocations (in theory, up to full size of physical memory), where memory access may be seldom.
5. `/proc/vmallocinfo` shows current `vmalloc()` allocations.
6. Only used for kernel-space allocations.
7. May sleep during allocation.

### Huge Pages

1. Larger than standard pages.
2. Used for memory-intensive applications.
    - To reduce page table size that would be needed for the memory (beneficial when there are many processes accessing that memory).
    - To reduce MMU pressure due to frequent address translation.
3. Traditional way of using huge pages requires that the pages be made available in the system first (e.g. during system initialization).
    - `echo <num-huge-pages> > /proc/sys/vm/nr_hugepages`
        - Can also be done via kernel command-line parameters.
    - After that, there are 3 ways to use the huge pages:
        - Use the huge pages via `mmap()` (`MAP_ANONYMOUS`) or files on a `hugetlbfs` mount.
            - Regular `read()` / `write()` on `hugetlbfs` will not work.
            - `hugetlbfs` can be mounted like so: `mount -t hugetlbfs none /path/to/mount/at -o size=<size-of-mount>`
        - Use the huge pages as System V shared memory. See [shmget(2) - man](https://man7.org/linux/man-pages/man2/shmget.2.html).
            - May require changes to shared memory settings.
                - `/proc/sys/vm/hugetlb_shm_group`
                - `/proc/sys/kernel/shmmax`
                - `/proc/sys/kernel/shmall`
                - `/proc/sys/kernel/shmmni`
        - Use libhugetlbfs.
4. Transparent Huge Pages makes it possible for applications to use huge pages on demand, w/o the administrative setup that is required otherwise.
    - Can be configured in 2 ways:
        - `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS` : Kernel will automatically assign huge pages for an application.
            - Can be toggled per process via `PR_SET_THP_DISABLE` . See [PR_SET_THP_DISABLE(2const) - man](https://man7.org/linux/man-pages/man2/PR_SET_THP_DISABLE.2const.html).
        - `CONFIG_TRANSPARENT_HUGEPAGE_MADVISE` : Kernel will assign huge pages if application requests it via `madvise()` .
            - See [madvise(2) - man](https://man7.org/linux/man-pages/man2/madvise.2.html).
    - Note that transparent huge page support may also enable memory compaction (defragmentation support in kernel).
    - See [Transparent Huge Pages - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/mm/transhuge.html).


## Caches & Swap

Besides HW caches, Linux uses several SW caches too.

1. Dentry cache: Keeps recently used mappings between pathnames and inodes.
2. Inode cache: Keeps recently used inodes.
3. Page cache: Keeps recently accessed storage-backed pages (e.g. files) in RAM.

The caches are shared by the entire system i.e. they are not per-task.
For page cache, the pages may not correspond to contiguous storage blocks.

### Page Cache

1. Storage-backed pages benefit from requiring fewer I/O transactions.
2. Storage device may physically store data in terms of fixed-size blocks.
    - An integral number of such blocks must fit into a page (the block size is typically also 4kB).
3. Modified data is written back to storage devices at regular intervals. Can be forced via:
    - `fsync()` : [fsync(2) - man](https://man7.org/linux/man-pages/man2/fsync.2.html).
    - `sync()` : See [sync(2) - man](https://man7.org/linux/man-pages/man2/sync.2.html).
    - Using `O_SYNC` with `open()` : See [open(2) - man](https://man7.org/linux/man-pages/man2/open.2.html).
4. Cache size is elastic, depending on memory pressure.

### Swap

1. Increases effective available system memory by using part of storage as an extension of physical memory (swap area).
    - Hence, swapping is the logical inverse of page caching.
    - Pages are *swapped out* due to memory pressure (also called page reclaim).
    - Pages are *swapped in* when access to their contents are required, and they are not present in memory (page fault handling).
    - Swapping is transparent to user-space, beside potential performance penalty from storage I/O.
2. A swap area may be a dedicated storage partition, or a special file residing on a partition alongside other files.
    - Currently deployed swap areas can be viewed here: `/proc/swaps`
    - Swap areas have priorities. Faster access => Higher priority.
        - Lower priority areas will only be used when higher priority areas are unavailable.
    - Maximum number of swap areas is set by `MAX_SWAPFILES` in kernel code.
    - Swap areas are divided into slots, each of which contains a single page.
        - Kernel prefers swapping pages into physically contiguous slots.
        - Kernel typically starts swap operations with the process which induced the swap.
3. Following types of user-space pages are targeted in swap operations:
    - Anonymous (i.e. not file-backed) memory regions (e.g. user-space stack, heap, etc).
    - Huge pages (transparent or otherwise).
    - Memory-backed filesystem based objects (tmpfs, System V or POSIX shared memory, etc).
4. Device-backed pages (e.g. files on storage) are never swapped out.
    - They are simply removed from page cache during memory pressure, since the device itself already contains contents of those pages.
5. As mentioned earlier, kernel-space pages are never swapped out either.
6. Swap mechanism has to balance between preferring to keep device-backed pages vs non-device-backed pages in memory.
    - Can be controlled: `/proc/sys/vm/swappiness`
    - Values are typically between 0 - 200.
    - 0 - 99: Kernel prefers to keep non-device-backed pages in memory.
    - 100: Kernel applies equal preference for both.
    - 100 - 200: Kernel prefers to keep device-backed pages in memory (typically worth it if the swap is fast e.g. zram/zswap).
    - See [swappiness - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness).
7. Swap use can be enabled/disabled from user-space.
    - See [swapon(8) - man](https://man7.org/linux/man-pages/man8/swapon.8.html).

#### User-Space Page Locking

1. Prevents pages of a user-space task from being swapped out.
    - Limit set by process limits (rlimit) mechanism.
2. See [mlock(2) - man](https://man7.org/linux/man-pages/man2/mlock.2.html).

### Out-Of-Memory (OOM) Killer

1. Linux will typically over-commit memory for user-space i.e. memory request may be granted, but actual memory is only allocated on use.
    - Based on the premise that not all requested memory may actually get used.
    - A process may call `fork()` which commits a copy of parent address space for the child, but the child may call `execve()` right after.
    - A process may heap-allocate a large buffer, but only use a few pages.
2. As mentioned before, kernel always allocates its own memory with urgency (i.e. no overcommit).
3. Over-commited memory may therefore exceed overall size of physical memory + swap areas.
4. Over-commit behavior can be tuned: `/proc/sys/vm/overcommit_memory`
    - See [overcommit-memory - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#overcommit-memory).
5. In connection with over-commit behavior, OOM-Killer is invoked to terminate user-space processes when available memory is exhausted.
6. Each process has a OOM kill score calculated for itself.
    - Higher score => Higher probablity of OOM kill.
    - Can be viewed in `/proc/<PID>/oom_score` (should be 0 for critical system processes).
    - OOM kill probablity for a process can be adjusted: `/proc/<PID>/oom_score_adj`
        - Values typically range from -1000 (nearly unkillable) to 1000 (most-preferred kill).
7. Kernel can be configured to panic on OOM kills: `/proc/sys/vm/panic_on_oom`


## Namespaces

1. Allows isolation of how system resources and states (filesystems, tasks, network, etc) are presented to a process.
2. Not a security mechanism itself, but can be used to implement security features.
3. Different namespaces will affect isolation for different resources/states.
    - Supported namespaces include: mount, IPC, network, user, PID, UTS, time, cgroup
    - For information on all supported namespaces, see [namespaces(7) - man](https://man7.org/linux/man-pages/man7/namespaces.7.html).
4. Namespaces are typically configured during process creation ( `clone()` ), or after-process creation ( `setns()` , `unshare()` ).
5. A given namespace can typically be shared by one or more processes/threads.
6. For multi-threaded processes, threads can typically be in separate namespaces but there are restrictions.
    - See [setns(2) - man](https://www.man7.org/linux/man-pages/man2/setns.2.html).
7. Each process has a `/proc/<PID>/ns` directory, which will have an entry for each supported namespace.
    - For threads of the same process, this can be checked in `/proc/<PID>/task/<TID>/ns` .
8. A namespace is generally torn down when the last process/thread using it gets terminated, but there are many exceptions.
    - One way is to keep a namespace alive by bind-mounting it elsewhere.
    - This can be used for containers to share pod-level namespaces w/o requiring a pause/infra container.
    - Note that a pod-level PID namespace cannot be kept alive like this as PID #1 in that namespace must always stay running or the namespace will become unusable.
    - For other options to do this, see [namespaces(7) - man](https://man7.org/linux/man-pages/man7/namespaces.7.html).


## Control Group (Cgroup)

1. Only cgroup v2 is considered in this section.
2. Cgroups are used to partition system resources (CPUs, memory, etc) among processes.
3. Different cgroup *controllers* are available, each allowing partitioning of a specific system resource.
    - Available cgroup controllers in the system are listed in `cgroup.controllers` of the root cgroup (mount point of `cgroup2` filesystem, typically `/sys/fs/cgroup` ).
    - To enable/disable a controller, it needs to be specified in `cgroup.subtree_control` with a `+` (enable) or a `-` (disable) prefix. E.g. `+cpuset`
    - Child cgroup nodes will be able use the controllers once they are enabled.
4. Each controller provides read-only (for status) and read-write (for config.) files named as `<controller>.<element>` .
    - The root cgroup may not show all controller files that will otherwise be shown in the child cgroup nodes.
    - Some controller files may be visible even if the controller was not enabled.
5. See [Control Group v2 - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html).


## Logical Volume Management (LVM)


## enhanced Berkeley Packet Filter (eBPF)

1. BPF was originally intended for network packet filtering, and developed at the Lawrence Berkeley lab (hence the name).
    - Executes specialized programs in a virtual machine running within the kernel.
    - Programs are written using its own conventions and interfaces (i.e. it is not regular kernel-space code).
    - Kernel will call the programs like a function.
2. The enhanced version of BPF is much more capable:
    - Programs can attach to various points within the kernel.
    - Programs can record information, modify information, cause side effects, etc.
3. eBPF programs are loaded from user-space.
    - It will be verified by the kernel to ensure that it cannot cause a panic (or the laoding will fail).
4. eBPF programs may be specific to a kernel version.
    - Using CO-RE (Compile Once - Run Everywhere) may not guarantee universal compatibility.
5. The eBPF project also provides program examples.
    - Check distro guidance for how to install and access the programs.
    - For Debian (as of Debian 13):
        - Many programs are part of the same package which provides the compiler ( `bpfcc-tools` ).
        - Additional programs (tracing-specific) are provided in ( `bpftrace` ).
        - Program binaries are available at `/usr/sbin` (contain `-bpfcc` suffix).
        - Documentation for each program is provided at `/usr/share/doc/bpfcc-tools/examples` .
    - Note that the programs need `sudo` to be used.
6. See [eBPF Docs](https://docs.ebpf.io).
