# toolchain-riscv (WCH GCC 15.2.0, Windows x86_64)

WCH's patched RISC-V GCC 15.2.0 (`riscv32-wch-elf-`), taken from MounRiver
Studio 3.0.0, packaged for PlatformIO.

Supports C++20 modules and C++23, and accepts WCH's
`__attribute__((interrupt("WCH-Interrupt-fast")))` as well as the `xw` and
bitmanip extensions.

## Known limitation: C++ exceptions do not work

`libstdc++.a` and `libsupc++.a` in this toolchain are built **without unwind
tables**: `eh_throw.o` has no `.eh_frame` section in any multilib. There is
therefore no FDE for `__cxa_throw`, unwinding stops at once, and every `throw`
reaches `std::terminate`. It links cleanly, so the failure appears only at run
time.

If you need working exceptions, use a stock `riscv-none-elf` GCC (xpack's
build has the unwind tables) or clang.

## Provenance

MounRiver Studio 3.0.0 (Windows installer),
`resources/app/resources/win32/components/WCH/Toolchain/RISC-V Embedded GCC15`,
compiler ident `GCC: (g5115c7e44-dirty) 15.2.0`. WCH builds it with the xPack
build scripts; its original README is `README.xpack.md`.

Changes: host executables and libraries are stripped of debug symbols, and
`share/info`, `share/man` and `share/doc` are removed. The target libraries
(newlib, libgcc, libstdc++) are WCH's files, unmodified.
