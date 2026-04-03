First and foremost, this setup have only been tested on **Linux**, I don't know how it behaves on other platforms.

Secondly, this setup does not work for the moment as I encounter errors when building the project.

Here's the errors I get :

```
$ cmake --build --preset=debug

[2/2] Linking CXX executable run
FAILED: run 
: && /usr/bin/c++ -g -pthread -Wl,--dependency-file=CMakeFiles/run.dir/link.d CMakeFiles/run.dir/src/main.cpp.o -o run  vcpkg_installed/x64-linux/debug/lib/libSDL3.a  -lm && :
/usr/bin/ld: vcpkg_installed/x64-linux/debug/lib/libSDL3.a(SDL_ime.c.o): in function `InitIME':
/temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:75:(.text+0x25): undefined reference to `SDL_IBus_Init'
/usr/bin/ld: /temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:76:(.text+0x33): undefined reference to `SDL_IBus_Quit'
/usr/bin/ld: /temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:77:(.text+0x41): undefined reference to `SDL_IBus_SetFocus'
/usr/bin/ld: /temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:78:(.text+0x4f): undefined reference to `SDL_IBus_Reset'
/usr/bin/ld: /temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:79:(.text+0x5d): undefined reference to `SDL_IBus_ProcessKeyEvent'
/usr/bin/ld: /temp/vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:80:(.text+0x6b): undefined reference to `SDL_IBus_UpdateTextInputArea'
/usr/bin/ld: /vendor/vcpkg/buildtrees/sdl3/src/ease-3.4.2-7bb88eae14.clean/src/core/linux/SDL_ime.c:81:(.text+0x79): undefined reference to `SDL_IBus_PumpEvents'
collect2: error: ld returned 1 exit status
ninja: build stopped: subcommand failed.
```

## My setup

Commands that have runned to setup vcpkg :

```
./vendor/vcpkg/bootstrap-vcpkg.sh

alias vcpkg=./vendor/vcpkg/vcpkg

vcpkg new --application

vcpkg add port sdl3[wayland,x11]
```

## Build instructions

```
git submodule init
git submodule update --depth 1
cmake --preset=debug
cmake --build --preset=debug
```

## Troubleshooting

If you encounter an error like this:

```
CMake Error at vendor/vcpkg/scripts/buildsystems/vcpkg.cmake:908 (_find_package):
  Could not find a package configuration file provided by "SDL3" with any of
  the following names:

    SDL3.cps
    sdl3.cps
    SDL3Config.cmake
    sdl3-config.cmake
...
```

1. delete the file "build/CMakeCache.txt" 
2. call `cmake --preset=debug` again

*src: [How to fix vcpkg "Could not find a package configuration file provided by"?](https://stackoverflow.com/a/79628355)*
