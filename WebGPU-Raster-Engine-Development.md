ThorVG is currently developing a WebGPU raster backend engine experimentally. For C++-based WebGPU development, we are utilizing the [wgpu-native](https://github.com/gfx-rs/wgpu-native) project library. Since wgpu-native is also a project in development, there are no distributed packages available. Therefore, we need to set up the development environment through some manual configurations. The following guide provides instructions on how to install wgpu-native for each operating system.

Note that we confirmed the latest compatible library version of webgpu is: [v0.19.4.1](https://github.com/gfx-rs/wgpu-native/releases/tag/v0.19.4.1)

### Ubuntu (Linux)

Please download the wgpu-linux-{architecture}-release(debug).zip file from [wgpu-native releases](https://github.com/gfx-rs/wgpu-native/releases) and unzip it. Move each of the following files to the system library folder:
```
libwgpu_native.so -> /usr/local/lib
webgpu.h -> /usr/local/include/webgpu
wgpu.h -> /usr/local/include/webgpu
```

Note that, you can also use `LD_LIBRARY_PATH`, instead of system folder `/usr/local/`, if you are familiar with it.

Next, please download the [wgpu_native.pc.zip](https://github.com/user-attachments/files/15900942/wgpu_native.pc.zip), unzip, copy the file to the specified location.
```
wgpu_native.pc -> /usr/local/lib/pkgconfig
```

### MacOS (Homebrew)

Please download the wgpu-macos-{architecture}-release(debug).zip file from [wgpu-native releases](https://github.com/gfx-rs/wgpu-native/releases) and unzip it. Move each of the following files to the system library folder (create the webgpu directory if it doesn't exist):
```
libwgpu_native.dylib -> /opt/homebrew/lib
webgpu.h -> /opt/homebrew/include/webgpu
wgpu.h -> /opt/homebrew/include/webgpu
```

Next, please download the [wgpu_native.pc.zip](https://github.com/user-attachments/files/15900787/wgpu_native.pc.zip), unzip, copy the file to the specified location.
```
wgpu_native.pc -> /opt/homebrew/lib/pkgconfig
```

Note that if your macOS has an Intel CPU chipset, please use the library directory prefix `/usr/local` instead of `/opt/homebrew` (also in the wgpu_native.pc file).

### Windows (mingw)
You must have standalone build of GCC and MinGW-w64 for Windows installed. [For example](https://winlibs.com)

Please download the wgpu-windows-{architecture}-release.zip file from [wgpu-native releases](https://github.com/gfx-rs/wgpu-native/releases) (version v0.19.x.x).

Please download the SDL2-devel-2.x.x-mingw.zip (latest SDL2 version) file from [sdl releases](https://github.com/libsdl-org/SDL/releases) (version v2.x.x).

In the root folder of the thorvg project please, compose build folder with necessary dependencies for sdl2 and webgpu (libraries and headers)

```
...
build
├───include
│   ├───SDL2
│   │       ....
│   │       SDL.h
│   │       ....
│   │
│   └───webgpu
│           webgpu.h
│           wgpu.h
│
└───lib
        libSDL2.dll.a
        libSDL2main.a
        wgpu_native.dll.lib
cross
docs
examples
...
```
Make sure the **wgpu_native.dll and SDL2.dll** files are accessible to the operating system via the PATH system variable

Please create Meson configuration to build the ThorVG engine on Windows by running command 
```
$ meson setup builddir --default-library static -Dloaders=all -Dexamples=true -Dengines="sw, wg" --cross-file ./cross/win32_wg.txt
```

### Build with the ThorVG WebGPU engine
Once you have installed `wgpu_native` following the above instructions, please enable `wg` in the Meson configuration when building the ThorVG engine.
```
$meson setup builddir -Dengines="wg, sw" -Dexamples=true ...
```
Now, you can try to launch any examples with the WebGPU raster engine by adding the `wg` argument. For example:
```
$ thorvg/builddir/examples/Shape wg
```