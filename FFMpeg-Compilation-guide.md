# Linux

## Build configuration
`
PATH="$HOME/bin:$PATH" PKG_CONFIG_PATH="$HOME/ffmpeg_build/lib/pkgconfig" ./configure --prefix="$HOME/ffmpeg_build" --pkg-config-flags="--static" --extra-c
flags="-I$HOME/ffmpeg_build/include" --extra-ldflags="-L$HOME/ffmpeg_build/lib" --extra-libs="-lpthread -lm" --bindir="$HOME/bin" --enable-gpl --enable-gnutls --enable-libaom --enable-libass --enable-libf
dk-aac --enable-libfreetype --enable-libmp3lame --enable-libopus --enable-libdav1d --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libx265 --enable-libxeve --enable-libxevd --enable-nonfree &
& PATH="$HOME/bin:$PATH" make -j $(nproc) && make instal
`

## Compilation
bash```
PATH="$HOME/bin:$PATH" make -j $(nproc)
```

## Installation
`
make install
`

# Windows
## Prerequisites
This guide require MSYS2 installed in your system. Detailed manual can be found on MSYS2 website: https://www.msys2.org/

## MingGW 64 with MSVC compiler
Open “x64 Native Tools Command Prompt for VS 2019” then write in the opened command prompt the following command.

console```
c:\msys64>msys2_shell.cmd -mingw64
```
This will cause the MinGW shell configured to use it with MSVC compiler to open.
All subsequent commands must be executed in the open MinGW shell.

### Build configuration
bash```
PKG_CONFIG_PATH="c:/msys64/lib/pkgconfig" ./configure --target-os=win64 --arch=x86_64 --toolchain=msvc -disable-doc --enable-shared --disable-static --enable-libxeve --enable-libxevd --prefix=/c/ffmpeg
```

bash```
PKG_CONFIG_PATH="c:/msys64/lib/pkgconfig" ./configure --target-os=win64 --arch=x86_64 --toolchain=msvc -disable-doc --disable-shared --enable-static --enable-libxeve --enable-libxevd --prefix=/c/ffmpeg
```

### Compilation
bash```
make -j $(nproc)
```
### Installation
bash```
make install
```

# References

FFmpeg Compilation Guide https://trac.ffmpeg.org/wiki/CompilationGuide
CompilationGuide/MSVC  https://trac.ffmpeg.org/wiki/CompilationGuide/MSVC