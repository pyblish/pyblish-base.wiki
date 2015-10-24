A guide for starting fresh with Qt on Windows, using MSYS2.

> This will occupy ~5 GB of disk space once complete, and download about 500 MB.

**Update MSYS2**

```bash
pacman --needed -Sy bash pacman pacman-mirrors msys2-runtime msys2-runtime-devel
```

Close and reopen the shell if any packages were updated by that command.

```bash
pacman -Su
```

**Install dependencies and utilities**

```bash
pacman -S git mingw-w64-x86_64-libsamplerate mingw-w64-x86_64-SDL2 mingw-w64-x86_64-qt5 mingw-w64-x86_64-qt-creator mingw-w64-x86_64-gdb mingw-w64-x86_64-cmake mingw-w64-x86_64-clang make
```