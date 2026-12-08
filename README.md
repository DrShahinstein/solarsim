# Solarsim

3D solar system simulator using OpenGL for graphics.

## Dependencies

Get [meson](https://mesonbuild.com/Getting-meson.html) first.  

### Linux

#### => pacman

```bash
$ sudo pacman -S mesa libx11 libxi libxrandr libxinerama libxcursor \
                 pkgconf base-devel
```

#### => apt

```bash
$ sudo apt install libgl1-mesa-dev libgl-dev \
                   libx11-dev libxi-dev libxrandr-dev libxinerama-dev \
                   libxcursor-dev libxkbcommon-dev build-essential \
                   pkg-config ninja-build
```

#### => dnf

```bash
$ sudo dnf install mesa-libGL-devel \
                   libX11-devel libXi-devel libXrandr-devel \
                   libXinerama-devel libXcursor-devel \
                   gcc-c++ pkgconf-pkg-config ninja-build
```

### Macos

Install the Xcode command line tools, then:

```bash
$ brew install meson ninja pkg-config
```

### Windows

Make sure you have meson installed and you are building from [w64devkit](https://github.com/skeeto/w64devkit) terminal. That is also what I did in my case for Windows which was easy enough. Have no knowledge about msys2 stuff.  

## Build

```
$ ./build.sh
$ ./build.sh --run
$ meson test -C build
```

## Screenshot

<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/c0dc562a-703f-46c0-b66f-1d64f529cc80" />

## Black Holes

https://github.com/user-attachments/assets/8ab6839f-e4c7-4e40-bde8-d585637cd8b7

<br/>

## Keys

| Key / Input       | Action                                    |
| ----------------- | ----------------------------------------- |
| <kbd>WASD</kbd>   | Move camera horizontally                  |
| <kbd>SPACE</kbd>  | Move camera upward                        |
| <kbd>LSHIFT</kbd> | Move camera downward                      |
| <kbd>ESC</kbd>    | Toggle mouse capture and GUI visibility   |
| <kbd>R</kbd>      | Reset simulation                          |
| <kbd>B</kbd>      | Add a custom celestial body at the cursor |
| <kbd>P</kbd>      | Toggle pause/resume simulation            |
| <kbd>C</kbd>      | Remove last celestial body                |

## License

[MIT](LICENSE)

