ThorVG is currently developing a WebGPU raster backend engine experimentally. For C++-based WebGPU development, we are utilizing the [wgpu-native](https://github.com/gfx-rs/wgpu-native) project library. Since wgpu-native is also a project in development, there are no distributed packages available. Therefore, we need to set up the development environment through some manual configurations. The following guide provides instructions on how to install wgpu-native for each operating system.

Note that we confirmed the latest compatible library version of webgpu is: [v0.22.1.0.5](https://github.com/gfx-rs/wgpu-native/releases/tag/v22.1.0.5)

### Ubuntu (Linux)

Please download the wgpu-linux-{architecture}-release(debug).zip file from [wgpu-native releases](https://github.com/gfx-rs/wgpu-native/releases) and unzip it. Move each of the following files to the system library folder:
```
libwgpu_native.so -> /usr/local/lib
webgpu.h -> /usr/local/include/webgpu
wgpu.h -> /usr/local/include/webgpu
```

Note that, you can also use `LD_LIBRARY_PATH`, instead of system folder `/usr/local/`, if you are familiar with it.

Next, please download the [wgpu_native.pc.zip](https://github.com/user-attachments/files/19824342/wgpu_native.pc.zip), unzip, copy the file to the specified location.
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

### Windows (MINGW64/MSYS2)

Please download the wgpu-windows-{architecture}-gnu-release.zip file from [wgpu-native releases](https://github.com/gfx-rs/wgpu-native/releases). Move each of the following files to the library folder (create the webgpu directory if it doesn't exist):

``` %MSYS64/MINGW64%
wgpu_native.dll -> %MINGW64%/bin
webgpu.h -> %MINGW64%/include/webgpu
wgpu.h   -> %MINGW64%/include/webgpu
```

Next, please download the [wgpu_native.pc.mingw.zip](https://github.com/user-attachments/files/19824381/wgpu_native.pc.mingw.zip), unzip, copy the file to the specified location.
```
wgpu_native.pc -> %MINGW64%/lib/pkgconfig
```
Please note that if you are using MSYS2, the destination folder %MINGW64% should be replaced with `ucrt64` or `ucrt32`, depending on your environment.

Please create Meson configuration to build the ThorVG engine on Windows by running command 
```
$ meson setup builddir --default-library static -Dloaders=all -Dexamples=true -Dengines="sw, wg"
```

### Build with the ThorVG WebGPU engine
Once you have installed `wgpu_native` following the above instructions, please enable `wg` in the Meson configuration when building the ThorVG engine.
```
$meson setup builddir -Dengines="wg" -Dexamples=true ...
```
Now, you can try to launch any examples with the WebGPU raster engine by adding the `wg` argument. For example:
```
$ thorvg/builddir/examples/Shape wg
```