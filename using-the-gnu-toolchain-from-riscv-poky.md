    ubuntu@riscv2:~/riscv-poky/build/tmp/sysroots/x86_64-linux/usr/bin/riscv-poky-linux$ export PATH=`pwd`:$PATH
    $ ln -s riscv-poky-linux-gcc riscv64-unknown-linux-gnu-gcc
    $ ln -s riscv-poky-linux-ld riscv64-unknown-linux-gnu-ld
    $ ln -s riscv-poky-linux-objcopy  riscv64-unknown-linux-gnu-objcopy
    $ ln -s riscv-poky-linux-ar  riscv64-unknown-linux-ar
    $ ln -s riscv-poky-linux-nm riscv64-unknown-linux-gnu-nm

    ubuntu@riscv2:~/riscv-poky/build/tmp/sysroots$ find . -type f -executable -name "*gcc*"
    ./x86_64-linux/usr/bin/riscv-poky-linux.gcc-cross-initial-riscv/riscv-poky-linux-gcc-4.9.1
    ./x86_64-linux/usr/bin/riscv-poky-linux.gcc-cross-initial-riscv/riscv-poky-linux-gcc
    ./x86_64-linux/usr/bin/riscv-poky-linux.gcc-cross-initial-riscv/riscv-poky-linux-gcc-ranlib
    ./x86_64-linux/usr/bin/riscv-poky-linux.gcc-cross-initial-riscv/riscv-poky-linux-gcc-ar
    ./x86_64-linux/usr/bin/riscv-poky-linux.gcc-cross-initial-riscv/riscv-poky-linux-gcc-nm
    ./x86_64-linux/usr/bin/riscv-poky-linux/riscv-poky-linux-gcc-4.9.1
    ./x86_64-linux/usr/bin/riscv-poky-linux/riscv-poky-linux-gcc
        ./x86_64-linux/usr/bin/riscv-poky-linux/riscv-poky-linux-gcc-ranlib
        ./x86_64-linux/usr/bin/riscv-poky-linux/riscv-poky-linux-gcc-ar
    ./x86_64-linux/usr/bin/riscv-poky-linux/riscv-poky-linux-gcc-nm
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/riscv-poky-linux-testgcc
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/gcc/gcc-ranlib
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/gcc/gcc-cross
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/gcc/xgcc
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/gcc/gcc-ar
    ./x86_64-linux/usr/include/gcc-build-internal-riscv-poky-linux/gcc/gcc-nm
    ./x86_64-linux/usr/include/gcc-build-internal-initial-riscv-poky-linux/gcc/gcc-ranlib
    ./x86_64-linux/usr/include/gcc-build-internal-initial-riscv-poky-linux/gcc/gcc-cross
    ./x86_64-linux/usr/include/gcc-build-internal-initial-riscv-poky-linux/gcc/xgcc
    ./x86_64-linux/usr/include/gcc-build-internal-initial-riscv-poky-linux/gcc/gcc-ar
    ./x86_64-linux/usr/include/gcc-build-internal-initial-riscv-poky-linux/gcc/gcc-nm