### Setup RISCV VM
1. Install VMware.
1. Acquire StarteROP virtual machine and login credentials from team member.
1. Import StarteROP from VMware Player.
1. Log into VM and run the command below to add RISCV to path. Note username is the name of the user you received the VM from.

     ``export PATH=/home/username/Documents/riscv-install/bin:$PATH``

### Test Spike
1. Create test program ``test.c``.
1. Compile with ``riscv-64-unknown-linux-gnu-gcc``.
1. Move to ``/home/username/Documents/riscv-tools/riscv-isa-sim/linux/`` and run ``./setup_disk.sh ./ ~/test``.
1. Then, inside the current directory, run ``spike +disk=root.bin vmlinux``. This will start spike with your test program inside the ``riscv-tests`` directory.