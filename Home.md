**Useful command-line invocations:**

regt and wregt in spike:

    : wregt 0 a0 0x2
    Tag write success
    : regt 0 a0
    0x00000000000101d0 tag: 0x0002

Disassemble a RISC-V program:

    $ riscv64-unknown-elf-objdump --disassemble-all --section=.text --section=.data /vagrant/riscv/riscv-elf/bin/pk > pk.asm

(--disassemble-zeroes option no longer works for me - j.g.)

or more simply:

    $ riscv64-unknown-linux-gnu-objdump -S a.tag.riscv > a.tag.riscv.asm

Capture spike debug output to a file:

    $ spike -d pk a.out 2>&1 | tee output.txt

N.B.: Spike debugging doesn't seem to work at all (registers print 0 consistently, disassembly seems incorrect). Caveat user...

**RISCV-instructions to GCC mapping:**

https://github.com/ucb-bar/riscv-gcc/blob/3b4f8bdb5a80df6c87eaec190719f64f484504fe/binutils-2.21.1/opcodes/riscv-opc.c

    : core   0: 0x0000000000008d44 (0xff288fa3) sb      s2, -1(a7)
    : core   0: 0x0000000000008d48 (0xff58e8e3) bltu    a7, s5, pc - 16
    : core   0: 0x0000000000008d4c (0x00008067) ret
    trap would have happened at pc 00008d50:

(oh, and :until does work but you _don't_ have to _r_ afterwards--it takes you right there!