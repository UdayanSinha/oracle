# Kernel Development - Security


## Table Of Contents
- [Notes](#notes)


## Notes

1. [The Linux Kernel Documentation](https://docs.kernel.org)
2. [Linux source code - Bootlin Elixir Cross Referencer](https://elixir.bootlin.com/linux/latest/source)
    - v6.18.X used as baseline.


## Aspects Of Security

Security can be classified into 3 areas:

1. Physical access to the system. Refers to securing physical access to the system.
2. Security controls/features in the system (HW or SW).
3. Security policies which utilizes the security controls/features.


## Address Space Layout Randomization (ASLR)

1. Can be done for both the kernel and user-space parts of a process address space.
2. For user-space ASLR:
    - Randomizes layout of memory regions (offsets of code, stack, heap, shared libraries, etc) in the address space of a process.
    - Allows mitigation of attacks which rely on memory regions being at known address offsets (e.g. stack overflow based attacks).
    - Note that a process must be compiled to be position-independent (PIC) for the code region to be placed randomly.
3. Support for user-space ASLR is typically enabled by default in kernel builds of most architectures, but can be disabled if needed at run-time.
    - Can be disabled system-wide:
        - Via `/proc/sys/kernel/randomize_va_space` . See [Randomize VA Space - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/sysctl/kernel.html#randomize-va-space).
        - Via kernel command-line parameters (see usage of `norandmaps` ).
    - Can be disabled for specific processes via use of the `ADDR_NO_RANDOMIZE` process personality flag. It can be set:
        - In the source code via `personality()` (see [personality(2) - man](https://man7.org/linux/man-pages/man2/personality.2.html)).
        - Over the command-line by `setarch` (see [setarch(8) - man](https://man7.org/linux/man-pages/man8/setarch.8.html)).
4. There is no direct option to generally disable user-space ASLR at build-time, but other config. options may affect the behavior:
    - `CONFIG_MMU` : Disabled if MMU is not available for an architecture. No MMU => No Virtual Addressing => No User-Space ASLR from kernel-side.
    - `CONFIG_COMPAT_BRK` : If disabled, then the heap region address offset is not randomized (equivalent to setting `/proc/sys/kernel/randomize_va_space` to 1).
5. Kernel ASLR (KASLR) is used to randomize address offsets of kernel-space memory regions (not all architectures are supported, or even enable it by default).
    - Address-space boundary ( `PAGE_OFFSET` in many architectures) is randomized.
    - Kernel code and data region address offsets are randomized.
    - Address where loaded modules are placed is randomized.
6. To enable KASLR:
    - Kernel must be built to be relocatable ( `CONFIG_RELOCATABLE` ).
    - KASLR is enabled via `CONFIG_RANDOMIZE_BASE` .
    - If enabled, it can still be disabled at run-time via kernel command-line parameters (see usage of `nokaslr` ).


## Kernel Structure Layout Randomization

1. Randomizes layout of members in a memory structure (e.g. C-structs).
2. Mitigates attacks where overwrites to a memory structure (e.g. a function pointer element) may allow malicious code to execute.
3. Implies that code must not rely on access to members of that structure based on positional offsets (forbidden in kernel code).
4. Can be enabled in the defconfig, but it is allowed to opt-out in code (see use of `__no_randomize_layout` ). Likewise, there is a `__randomize_layout` .
5. It is also possible to randomize a structure partially (used seldom, see use of `randomized_struct_fields_start` and `randomized_struct_fields_end` ).
6. Can be enabled in the defconfig (see `CONFIG_RANDSTRUCT`) if supported for an architecture.
    - This also requires support in the compiler (e.g. it is available as a GCC plugin).
7. Generally, this means that the randomization seed must be synchronized for both the kernel build, and the build of any out-of-tree (OOT) modules.
    - Unless it is a fully-locked down system, this is impractical as providing the seed to 3rd party module developers can be used to circumvent this protection.
    - Most regular distros disable structure layout randomization for this reason.
8. Can also be done for user-space programs using the same compiler features.
    - Should not be used for structures going across API and ABI boundaries (e.g. system calls, shared library interfaces, etc).
