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

It seems like tags don't survive syscalls for some reason (possibly context switches). This behavior is confirmed with a small test program.