Even with our simple call/return tagging discipline, we encounter situations where we would incorrectly trap even in simple programs. Here are documented some of these instances for the `echo` test program run with no input. Some guesses as to why the traps are occurring are also provided; if they're wrong, go ahead and change them.

- `ret` at `0x124e8` in `__register_exitproc()`  
  - was trying to return to 0x10030 in `_ftext()` (`jal atexit`)
  - reason: `atexit()` does a direct jump to the beginning of `__register_exitproc()` (`0x12438`)

- `ret` at `0x152a8` in `memset()`
  - was trying to return to `0x13d50` (right after `jal` to `memset()`...weird)
  - reason: unknown, but there's a big `jr` inside `memset()` (at `0x15268`)  which is to a different register (`a3`)

- `ret` at `0x18950` in `fstat()` (right after `__internal_syscall()` in disassembly)
  - was trying to return to `0x146b0`   (this is in `__smakebuf_r()`)
  - reason: there was a syscall, so there may be an issue with how we're handling syscalls

- `ret` at `0x18c50` in `sbrk()`
  - was trying to return to `0x14bac` in `mALLOc()`
  - reason: syscall!!!

- `ret` at `0x18c50` again
  - this time, returning to `0x14c20` (also in `mALLOc()`)
  - reason: syscall

- `ret` at `0x18afc` in `isatty()`
  - returning to `0x147dc` (in `__smakebuf_r()`)
  - reason: syscall calls `fstat()`

- `ret` at `0x18934` in `write()`
  - returning to `0x13b60` (after `jalr a5` in `_fflush_r()`)
  - reason: syscall!

- `ret` at `0x189ec` (three times) in `close()`
  - returning to `0x17854` (in `_flclose_r()`)
  - reason: syscall (also is a re-entrant function)

Return address tags don't survive syscall: this behavior is confirmed with a small test program. 

In detail:
This is due to how the `csrr*` instructions (control & status register instructions) behave. We set `TAG_CSR` to be 0 in `riscv/tagpolicy.h`, and this define is the problem: the `ra` register is involved in a `csrr` instruction that unsets its tag, which is otherwise preserved throughout the entire syscall. Setting `TAG_CSR` to 1 removes all notice of these traps (though this is too lenient).

Obviously, the desired behavior would be for the return address to be saved on context switches, and restored at the end of the syscall, but this behavior depends on the kernel running.  
We also need to consider what `csrr*` instructions do to the return address tag. Writing 0 would be fine if the tag bit weren't needed at all during a syscall, but otherwise `csrr*` instructions shouldn't touch the bit.

We should try running this on linux when it's easy to set up:  
https://github.com/riscv/riscv-linux/blob/master/arch/riscv/kernel/entry.S
shows that `%ra` is actually saved in the context (I think this is the syscall context?) and thus this may not be an issue on linux.