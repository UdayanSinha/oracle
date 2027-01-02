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

Linux Kernel will generally provide the controls/features (means to enforce security), but leave the policy (firewall rules, capability use, etc) to user-space.


## Discretionary Access Control (DAC)

1. Inherited from traditional UNIX.
2. Owner of a file (or file-like object, including directories) controls access permissions (read, write, execute).
3. Permissions are applied at 3 levels: owner, group (of the owner), world/other.
4. Executable files (programs) runs at the permission of the user, not the owner.
    - Set UID (SUID) is an exception, see [Advanced File Permissions - Geeks for Geeks](https://www.geeksforgeeks.org/linux-unix/advance-file-permissions-in-linux).
    - Gaining privileges (example EUID = 0) via SUID can be prevented by setting the no-new-privileges flag.
    - See [PR_SET_NO_NEW_PRIVS(2const) - man](https://man7.org/linux/man-pages/man2/PR_SET_NO_NEW_PRIVS.2const.html).
5. POSIX Access Control List (ACL) extends DAC to allow finer control (e.g. specific user in a group, rather than the entire group).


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


## Secure Computing (seccomp)

1. Enables restricting of allowed system calls by a process.
    - Based on the premise that a process needs very few system calls beyond the initialization stage.
    - Reducing available system calls will reduce the system-call attack surface of the kernel.
2. Using seccomp involves use of the corresponding system-call, see [seccomp(2) - man](https://man7.org/linux/man-pages/man2/seccomp.2.html).
    - For multi-threaded processes, seccomp is applied for the calling thread.
3. Has 2 modes of operation:
    - Strict mode:
        - Only a few system calls ( `read()` , `write()` , `exit()` , `sigreturn()`) permitted.
        - Even `send()` , `recv()` and its variants are not permitted. The thread must use `read()` and `write()` instead.
        - Thus, the thread:
            - Is only allowed to read/write files (or pseudo-files like pipes, devices, etc), handle signals and terminate.
            - Will not be allowed to increase the size of heap or stack regions.
            - Cannot open new files once seccomp is enabled.
        - Attempt to use any other system-call will result in `SIGKILL` being sent to the process.
    - Filter mode:
        - System calls to restrict/allow can be specified.
        - Actions to take (allow, kill, return error, etc) on restricted system-calls can also be specified.
        - Rules are specified via BPF (not the same as eBPF) instructions.
4. Note that some system-calls may have user-space-only implementations in certain architectures.
    - Will not trigger seccomp actions in such cases (behavior will vary across architectures).
    - E.g. `gettimeofday()` , `time()`, `clock_gettime()` .


## Verified Boot

1. Intended to ensure that only trusted SW can be run on a system.
    - Several SW components involved in a system: firmware, bootloader, kernel, rootfs.
    - As part of verified boot, each preceding component will ensure that the next component is trusted (*chain of trust*).
    - If the SW components are replaced with malicious ones, it should result in a boot failure.
2. Verification is based on Public Key Infrastructure (PKI):
    - Hash of the SW component image is signed with the private key.
    - A hash of the SW component image is measured/calculated by the verifier component.
    - The signature is verified using the public key, and the hashes are compared:
        - Signature verification passed => SW comes from a trusted source.
        - Hash values match => SW is untampered.
3. The *root of trust* is where the chain of trust starts.
    - Must be something that cannot be easily tampered via SW.
    - For SoCs targeting embedded devices, this may be some kind of secure storage (e.g. OTP fuses):
        - Provides the means to store public key information which can be used to verify the (1st stage) firmware image.
    - The code at the boot vector (usually ROM) will read the verified boot settings and the secure storage to perform the initial verification.
4. Secure Boot is the Universal Extensible Firmware Interface (UEFI) specification for verified boot.
5. For typical (desktop/server) distros, this represents a challenge as the UEFI in the system will not have the public keys for each possible distro:
    - A extra *shim* layer is added, which is signed by Microsoft Certificate Authority (CA).
        - Microsoft signatures are generally always recognized by UEFI.
    - In addition, a user may optionally enroll their own keys if they want to sign the kernel and modules (via MOK Manager) themselves.
        - MOK: Machine Owner Key.
    - Note that not all distros use the Microsoft-certified shim, in that case the user must sign and enroll the keys before enabling Secure Boot.
6. The diagram below shows how Secure Boot would function on a typical UEFI system using a distro with shim:

    ```
    +----------------------+
    |   Power On / Reset   |    (start execution from boot vector in boot ROM)
    |                      |
    | Contains:            |
    | - Root of trust      |    (root of trust implementation is vendor-defined)
    +----------------------+
      |---> +----------------------+
            |         UEFI         |
            |                      |    (signed by vendor key)
            | Contains:            |
            | - MS key             |
            +----------------------+
              |                                          Secure Boot Specification applies from here onwards
    ----------|----------------------------------------------------------------------------------------------
              |---> +-----------------------+
                    |         shim          |
                    |                       |    (signed by MS key)
                    | Contains:             |
                    | - MOK database access |
                    | - Distro key          |    (keys are being enrolled)
                    | - Temporary key       |------------------------------> +-------------+
                    +-----------------------+                                | MOK Manager |    (signed by
                      |                                                      |             |    temporary key)
                      | (no keys are being enrolled)                         +-------------+
                      |                                                        |---> Store key in MOK database
                      |                                                              (non-volatile storage)
                      |                                                              and reboot
                      |---> +-------------------+
                            |     Bootloader    |
                            |                   |    (signed by distro/MOK key)
                            | Contains:         |
                            | - Distro/MOK key  |
                            +-------------------+
                              |---> +------------------+
                                    |      Kernel      |
                                    |                  |    (signed by distro/MOK key)
                                    | Contains:        |
                                    | - Distro/MOK key |
                                    +------------------+
    ```

7. The flow below demonstrates how keys may be created and enrolled in UEFI:

    ```console
    # create a key-pair
    openssl req -new -x509 -newkey rsa:4096 -keyout /path/to/private-keyfile.priv \
    -outform DER -out /path/to/public-keyfile.der -days 36500 -subj "/CN=CA Name/"

    # prepare PEM file (needed for signing builds later)
    openssl x509 -inform DER -in /path/to/public-keyfile.der -out /path/to/public-keyfile.pem

    # request key enrollment with MOK Manager
    sudo mokutil --import /path/to/public-keyfile.der
    sudo mokutil --list-new    # list keys that are requested to be enrolled
    sudo mokutil --list-enrolled    # list keys that are already enrolled
    sudo mokutil --revoke-import    # if the key enrollment request should be aborted

    # finish key enrollment
    reboot    # MOK Manager screen will be displayed upon reboot to verify and complete enrollment

    # verify that key was found during kernel start-up
    sudo dmesg | grep cert
    ```

8. The flow below demonstrates how keys may be used to sign builds of the kernel:

    ```console
    # key-pair generated previously and enrolled with MOK Manager
    sbsign --key /path/to/private-keyfile.priv --cert /path/to/public-keyfile.pem /path/to/linux-image    # sign the build
    sbverify --list /path/to/linux-image.signed    # check for signature presence

    sudo mv /path/to/linux-image.signed /boot/linux-image

    # reboot into the new kernel
    # might need bootloader (e.g. GRUB) or similar changes before rebooting
    reboot
    ```

9. Note that the initrd (if present) and the rootfs, while part of the overall verified boot flow, is not covered in Secure Boot.
    - Initrd is possible to be covered by building and signing it as part of a Unified Kernel Image (UKI) for UEFI systems.
        - UKI combines a stub bootloader (like the EFI Stub), kernel, initrd and associated metadata like the kernel command-line into a single image.
        - If using initrd via UKI, the rootfs might further be verified via a user-space component in the initrd.
    - Loading of trusted kernel modules is supported by kernel module signing.


## Kernel Module Signing

1. Controls loading of untrusted kernel modules into a running kernel.
    - Intended to work as part of the overall verified boot flow by ensuring use of trusted loadable modules.
    - Relies upon signing modules at build-time and verifying the signatures during module loading.
    - Can be used in conjunction with LoadPin to ensure that the kernel modules are loaded from a trusted filesystem.
2. Signature enforcement may be:
    - Restrictive: Loading fails with an untrusted/missing signature.
    - Permissive: Loading is allowed even with an untrusted/missing signature, but will taint the kernel.
        - Can be done via the defconfig (see `CONFIG_MODULE_SIG_FORCE` ) or via kernel command-line parameters (see usage of `module.sig_enforce` ).
        - Other security features may affect this behavior even if a permissive behavior was specified in the defconfig or via kernel command-line parameters.
3. It can be configured to have the signing be done:
    - Automatically during the build (will be done during `modules_install` ).
    - Manually via kernel-provided signing script. Example of manual signing:

        ```console
        # key-pair generated previously
        export KBUILD_SIGN_PIN="key-passphrase"    # must also be set prior to kernel build

        /path/to/kernel-src/scripts/sign-file hash-algorithm \
        /path/to/private-keyfile.priv /path/to/public-keyfile.der /path/to/kernel-module.ko
        ```

4. Furthermore, the signing key may be automatically generated during the build, or be manually provided.
    - Key-pair does not need to be the same as the one used for Secure Boot.
5. See [Module Signing - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/module-signing.html).


## Integrity Measurement Architecture (IMA)

1. Provides an LSM to detect **offline** (not runtime) tampering of files in a filesystem.
    - Based on verifying *measured* hashes of specific files (can be configured) against known good values.
    - Action on detecting tampered files is configurable (prevent access or merely log).
2. All IMA functionality require:
    - Enabling of `CONFIG_IMA` in the defconfig.
        - Additional options may be used to configure the details (e.g. default hash algorithm).
    - Enabling of IMA in the kernel command-line parameters (see usage of `ima`).
        - Additional options may be used to configure the details (e.g. hash algorithm to use, which will override the default algorithm specified in the defconfig).
3. Note that IMA can make use of Trusted Platform Module (TPM) functionality if available.
4. IMA can operate in different modes:
    - Measurement:
        - Hashes of files are collected and stored within kernel memory. This is the list of known good hashes.
        - In addition to `ima` , `ima_policy` is used to specify which files should be monitored by IMA.
        - The measurements can be viewed at `/sys/kernel/security/ima/ascii_runtime_measurements` :
            - Entries will have the format: `<PCR-IDX> <metadata-hash> <template-name> <hash-algo>:<hash-of-file-content> /path/to/file`
                - `<PCR-IDX>` refers to the TPM Platform Configuration Register (PCR). The collected values will be anchored there (only valid if TPM is used).
                - `<metadata-hash>` is a hash over the length and value of the file hash and its path.
                - `<template-name>` dictates the format of the specified file hash. For `ima-ng` , this is `<hash-algo>:<hash-of-file-content>` .
            - E.g. `10 2ca7f609619066538b51f6482290aca86f6bb74b ima-ng sha1:d0d5900fa45b4c842ce9791fc26c67b4f3984729 /etc/inputrc`
    - Appraisal:
        - Has 2 steps (requires a reboot between each step):
            - Create known good hashes: Collected and stored as extended attributes (xattr) on the filesystem (see `security.ima` xattr).
                - Requires corresponding support in filesystems. Supported with filesystems like ext4 and btrfs.
                - Requires the necessary files to be accessed, to trigger xattr creation.
                - It may be possible to do this step offline during filesystem construction (e.g. Yocto supports this).
            - Logging of file hash mismatches OR restricting access to files with mismatched hashes:
                - Done based on the known good hashes stored in filesystem xattrs.
                - Files with no hashes or mismatched hashes will be treated the same way.
                - Note that the creation of known good hashes is disabled here.
                - For any **runtime** (not offline) changes on files with known good hashes, the measurements in the xattrs are kept up to date.
        - For both steps, the following are required in addition to those set for the collection mode:
            - `CONFIG_IMA_APPRAISE` and `CONFIG_IMA_APPRAISE_BOOTPARAM` in the defconfig.
            - Use of `ima_appraise` in the kernel command-line parameters.
                - Creating the known good hashes requires `ima_appraise=fix` .
                - Logging file hash mismatches while not preventing access requires `ima_appraise=log` .
                - Preventing access to files with hash mismatches (will log as well) requires `ima_appraise=enforce` .
5. See [Linux IMA - Red Hat](https://www.redhat.com/en/blog/how-use-linux-kernels-integrity-measurement-architecture).
6. Note that the Extended Verification Module (EVM) can be used to further protect against **offline** (not runtime) modification of security xattrs (including IMA xattrs).


## dm-verity

1. Part of the device-mapper functionality.
    - Allows mapping of physical block devices onto virtual/logical block devices.
    - Provides the foundation for features like Logical Volume Management (LVM).
2. Used to prevent tampering (online and offline) of filesystems which reside on a **writable storage**.
    - Filesystem will be mounted as RO (even if RO is not specified in mount options).
    - Mounting a filesystem directly as RW outside of dm-verity is enough for it to be rejected when using dm-verity to mount it afterwards (even if nothing was modified).
3. While dm-verity can be used with any filesystem, it is intended to work as part of the overall verified boot flow by preventing rootfs tampering.
    - Certain directories are typically needed to be writable (e.g. `/var` , `/tmp` ).
    - In that case, the dm-verity protected rootfs would be mounted first, followed by mounting other RW filesystems to these directories.
4. Relies on a Merkle tree of hashes for efficiency. See [Merkle Tree - Wikipedia](https://en.wikipedia.org/wiki/Merkle_tree).
    - When mounting the filesystem, the root hash needs to be provided (ideally from a trusted source) to perform the initial integrity check.
    - The lower-level hashes are stored with the data. Their integrity is checked on-demand i.e. when a block from the filesystem is read.
    - If access goes via the page cache, then the lower-level hashes are verified every time they are read into the page cache (including a read after eviction).
    - This protects againsts cases where there may be modifications outside Linux (e.g. malicious storage controller firmware).
5. To use dm-verity:
    - `CONFIG_DM_VERITY` (and potentially related options including hash algorithm support) needs to be enabled in the defconfig.
    - A block device containing a filesystem needs to be prepared. The sequence below demonstrates this with loop devices using `veritysetup` :

        ```console
        export MNT="/mnt"
        export DISK=${PWD}/data.ext4       # could be /dev/sdX
        export VERITY=${PWD}/verity.raw    # could be /dev/sdY

        # prepare block device + filesystem
        dd if=/dev/zero of=${DISK} bs=4k count=10000    # filesystem with data
        dd if=/dev/zero of=${VERITY} bs=4k count=1000    # hashes for the filesystem
        mkfs -t ext4 -b 4k ${DISK}

        sudo mount -o loop ${DISK} ${MNT}
        echo "Hello" > ${MNT}/test-file1
        echo "World" > ${MNT}/test-file2
        sudo umount ${MNT}

        # prepare hash tree
        sudo veritysetup -v --debug format ${DISK} ${VERITY}    # will print out the root hash

        # steps below need to be repeated before attempting use of the block device (e.g. every reboot)

        sudo veritysetup open ${DISK} <mapping-name> ${VERITY} <root-hash>
        sudo mount /dev/mapper/<mapping-name> ${MNT}
        ```

    - See [veritysetup(8) - man](https://man7.org/linux/man-pages/man8/veritysetup.8.html).

6. The root hash can be optionally signed to verify that it originates from a trusted source. To use this:
    - By default, this relies on the kernel trusted keyring. If using that, then the corresponding support needs to be enabled:
        - Enable `CONFIG_SYSTEM_TRUSTED_KEYRING` in defconfig.
        - Generate the key-pair and specify the `.pem` file in `CONFIG_SYSTEM_TRUSTED_KEYS`.
    - `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG` needs to be enabled in the defconfig.
    - The root-hash can be put in a file and signed. This file is passed to `veritysetup` when mounting the block device.
    - The sequence below demonstrates this:

        ```console
        export MNT="/mnt"
        export DISK=${PWD}/data.ext4       # could be /dev/sdX
        export VERITY=${PWD}/verity.raw    # could be /dev/sdY

        # prepare block device + filesystem (follow previous steps)

        # create a key-pair
        openssl req -new -x509 -newkey rsa:4096 -keyout /path/to/private-keyfile.priv \
        -outform DER -out /path/to/public-keyfile.der -days 36500 -subj "/CN=CA Name/"

        # prepare PEM file
        openssl x509 -inform DER -in /path/to/public-keyfile.der -out /path/to/public-keyfile.pem

        # prepare hash tree and sign the root hash
        veritysetup -v --debug format ${DISK} ${VERITY} --root-hash-file /path/to/root-hash

        openssl smime -sign -in /path/to/root-hash -inkey private-keyfile.priv \
        -signer public-keyfile.pem -outform DER -binary -noattr -out /path/to/root-hash.sig

        # steps below need to be repeated before attempting use of the block device (e.g. every reboot)

        sudo veritysetup open ${DISK} <mapping-name> ${VERITY} \
        --root-hash-file=/path/to/root-hash --root-hash-signature=/path/to/root-hash.sig

        sudo mount /dev/mapper/<mapping-name> ${MNT}
        ```

    - The hash partition does not require separate signing since it will not correspond to the root hash if tampered with.
7. Note that signature verification for root hashes can be done by other means too.
    - E.g. if using dm-verity for a rootfs with verified boot, this can also be achieved via custom user-space infrastructure in an initrd.
8. See [dm-verity - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/device-mapper/verity.html).


## fs-verity

1. Part of a filesystem's functionality (i.e. not possible to use on a filesystem which does not support it).
2. Used to prevent tampering (online and offline) of individual files on a **writeable filesystem**.
    - Differs from dm-verity which operates on the block-device level and requires the entire filesystem to be mounted as RO.
3. Relies on a Merkle tree of hashes for efficiency. See [Merkle Tree - Wikipedia](https://en.wikipedia.org/wiki/Merkle_tree).
    - Calculated for each file that is to use fs-verity.
    - Before accessing a file for the first time, an initial integrity check is needed:
        - fs-verity is enabled on that file (will make the file RO).
        - Root hash of the file is measured and compared against the reference root hash (ideally from a trusted source).
    - After this, fs-verity will verify hashes for each block of the file on-demand i.e. when it is read.
    - If the file access goes via the page cache, then the block hashes are verified every time (they are read into the page cache) including a read after eviction.
    - This protects againsts cases where the file may be modified outside Linux (e.g. malicious storage controller firmware).
4. To use fs-verity:
    - `CONFIG_FS_VERITY` (and potentially related options including hash algorithm support) needs to be enabled in the defconfig.
    - The filesystem super-block needs to contain `verity` . fs-verity is then used on the desired files via `ioctl()` .
    - The sequence below demonstrates usage via `fsverity` :

        ```console
        export DISK=${PWD}/fs.img    # could be /dev/sdX
        export MNT=/mnt

        # prepare an RW filesystem with some files
        dd if=/dev/zero of=${DISK} bs=4k count=100
        mkfs -t ext4 -b 4k -O verity ${DISK}
        mount -o loop ${DISK} ${MNT}
        echo "Hello" > ${MNT}/test-file

        # calculate reference root hash (store somewhere secure, SHA256 used as an example)
        fsverity digest --hash-alg=sha256 --block-size=4096 ${MNT}/test-file

        # steps below need to be repeated before use of the files (e.g. every reboot)

        # enable fs-verity (use same parameters as when calculating the reference root hash)
        fsverity enable --hash-alg=sha256 --block-size=4096 ${MNT}/test-file

        # read the measured root hash (and verify against the reference root-hash)
        fsverity measure ${MNT}/test-file
        ```

5. Kernel also has built-in support for signing the root-hash, and verifying this signature (but it is not considered to be the best approach overall).
6. Kernel generally recommends approaches like IMA or custom user-space infrastructure for hash verification (including signatures on root hashes).
7. See [fs-verity - The Linux Kernel Documentation](https://docs.kernel.org/filesystems/fsverity.html).


## Storage Encryption

1. Encryption of data in a storage typically protects against an **offline attack**.
    - If the data is in a decrypted state while the system is online and compromised, encryption will provide no protection.
        - E.g. if the entire rootfs is encrypted, then it will need to stay decrypted for the entire duration of the system being online.
    - An exception is if the data is in a storage that is accessed occasionally, and only decrypted when needed.
2. Encrytion will also not protect against data deletion or being forced to provide access to the data (coercion).
3. Support for storage encryption exists in the kernel at 2 primary levels: block device, filesystem.
    - There may be user-space solutions for encryption at additional levels.
4. Note that there is stacked/layered filesystem encryption also supported in the kernel (ecryptfs), which is not considered in this text.

### Block Device Encryption (dm-crypt)

1. Encryption and decryption of block I/O is handled via dm-crypt in the device-mapper.
2. Typically used together with Linux Unified Key Setup (LUKS).
    - LUKS defines an on-device header to:
        - Describe the encryption settings used to encrypt/decrypt the data.
        - Store the *volume key* that is used to encrypt/decrypt the data.
    - In the LUKS header, the volume key is essentially encrypted and stored in one or more *key-slots* along with supporting metadata.
        - The encrypted key in each key-slot can be decrypted via a (potentially different) passphrase/credential.
        - The passphrase/credential could be user-provided or stored securely in a trusted location like TPM.
    - The key-slot system enables adding/revoking credentials w/o needing to re-encrypt data on the entire device (since the underlying volume key remains the same).
3. `cryptsetup` can be used to configure dm-crypt with or w/o LUKS. See [cryptsetup(8) - man](https://man7.org/linux/man-pages/man8/cryptsetup.8.html).
4. `CONFIG_DM_CRYPT` needs to be enabled in the defconfig to allow use of block device encryption.
5. The sequence below shows how to setup and use block device encryption with a loop device:

    ```console
    export DISK=${PWD}/data.ext4    # could be /dev/sdX
    export MNT=/mnt

    # create a block device to encrypt
    dd if=/dev/zero of=${DISK} bs=4k count=10000

    # setup with encryption with LUKS (will ask to set a passphrase)
    sudo cryptsetup luksFormat --type=luks2 ${DISK}

    # decrypt and map encrypted block device with device-mapper (enter the passphrase selected above)
    sudo cryptsetup open ${DISK} <mapping-name>

    # prepare a filesystem on the device
    mkfs -t ext4 -b 4k /dev/mapper/<mapping-name>

    # mount mapped device and start using it
    sudo mount /dev/mapper/<mapping-name> ${MNT}
    echo "Hello" > ${MNT}/test-file1
    echo "World" > ${MNT}/test-file2
    ```

6. To use the block device, the following steps need to be repeated everytime (e.g. every reboot):

    ```console
    sudo cryptsetup open ${DISK} <mapping-name>
    sudo mount /dev/mapper/<mapping-name> ${MNT}
    ```

7. If the block-device containing the rootfs is to be encrypted, then the steps to decrypt, map and mount the device can typically be done by a program in the initrd.
8. Since the encryption is at block device level, it also encrypts all filesystem data structures.
9. See [dm-crypt - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/device-mapper/dm-crypt.html).

### Filesystem Encryption (fs-crypt)

1. Part of a filesystem's functionality (i.e. not possible to use on a filesystem which does not support it).
2. Typically only encrypts the data and file/directory names, i.e. filesystem data structures are not encrypted.
3. To use fs-crypt:
    - `CONFIG_FS_ENCRYPTION` needs to be enabled in the defconfig.
    - The filesystem super-block needs to be contain `encrypt` . fs-crypt is then used on the desired paths via `ioctl()` .
    - The sequence below demonstrates usage via `fscrypt` :

        ```console
        export DISK=${PWD}/disk.img
        export MNT=/mnt

        # prepare a filesystem with some files
        dd if=/dev/zero of=${DISK} bs=4k count=10000
        mkfs -t ext4 -b 4k -O encrypt ${DISK}
        sudo mount -o loop ${DISK} ${MNT}

        mkdir -p ${MNT}/hide

        # setup filesystem encryption
        sudo fscrypt setup ${MNT}    # one-time setup for the filesystem
        sudo fscrypt encrypt ${MNT}/hide    # add directories to encrypt (will ask to set a passphrase)

        # add data into the directories (encrypted directories must be empty before adding them for encryption above)
        echo "Hello" > ${MNT}/hide/test-file
        echo "World" > ${MNT}/no-hide/test-file

        # lock/unlock encrypted directories as needed
        sudo fscrypt lock ${MNT}/hide
        sudo fscrypt unlock ${MNT}/hide    # enter the passphrase selected above
        ```

4. See [fs-crypt- The Linux Kernel Documentation](https://docs.kernel.org/filesystems/fscrypt.html).


## Audit


## Linux Security Module (LSM)

1. Infrastructure for security mechanisms to control operations performed by tasks.
    - Can provide fine-grained or system-wide policy control, depending on the LSM used.
    - Addresses the gap with DAC, which relies on file-based access control (even with ACL).
2. Security mechanisms are hooked into specific functions of the kernel (e.g. system calls for file opening, task killing, etc) for policy enforcement.
    - Using the hooks, the LSMs are allowed to accept/reject the requested operation before it can execute.
3. LSMs work in conjunction with DAC and other security/isolation features. Multiple LSMs may also be used simultaneously.
4. Note that while there is "module" in the name, an LSM does not have to be a loadable kernel module.
5. Active LSMs may be viewed in securityfs: `/sys/kernel/security/lsm`
6. LSMs to be used can be specified:
    - Via `CONFIG_LSM` in the defconfig.
    - Via kernel command-line parameters (see usage of `lsm` ).
7. Overall support for LSMs is enabled via `CONFIG_SECURITY` in the defconfig.
8. See [Linux Security Module - The Linux Kernel Documentation](https://docs.kernel.org/admin-guide/LSM/index.html).

### POSIX Capabilities

1. Privilege management in traditional UNIX is coarse-grained:
    - Processes are divided into 2 categories: privileged (EUID == 0) and non-privileged (EUID != 0).
    - Privileged processes are exempt from nearly all privilege checks.
    - Non-privileged processes undergo privilege checking of their effective UID (EUID), effective GID (EGID) and supplementary GIDs.
2. Capabilities introduced as an LSM to allow for fine-grained privilege management.
3. Each capability allows the *privilege* to perform certain operations.
    - Even with EUID == 0, a process will not necessarily be able to perform these operations without the corresponding capability.
4. For a multi-threaded process, each thread may have its own capabilities.
5. Capabilities on a thread are divided into sets: permitted, inheritable, effective, bounded, ambient.
6. Capabilities can also be inherited from the executable file (program).
    - Can be prevented by setting the no-new-privileges flag.
    - See [PR_SET_NO_NEW_PRIVS(2const) - man](https://man7.org/linux/man-pages/man2/PR_SET_NO_NEW_PRIVS.2const.html).
7. Capability set inheritance from parent to child processes is configurable:
    - Capability sets are preserved across `fork()` / `clone()` .
    - Capability sets may or may not be preserved across `execve()` depending on how the capability sets are configured, and if file capabilities are present.
8. See [capabilities(7)- man](https://man7.org/linux/man-pages/man7/capabilities.7.html).
