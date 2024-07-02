ThorVG is currently developing a WebGPU raster backend engine experimentally. For C++-based WebGPU development, we are utilizing the [wgpu-native](https://github.com/gfx-rs/wgpu-native) project library. Since wgpu-native is also a project in development, there are no distributed packages available. Therefore, we need to set up the development environment through some manual configurations. The following guide provides instructions on how to install wgpu-native for each operating system.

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


### Build with the ThorVG WebGPU engine
Once you have installed `wgpu_native` following the above instructions, please enable `wg_beta` in the Meson configuration when building the ThorVG engine.
```
$meson setup builddir -Dengines="wg_beta, sw" -Dexamples=true ...
```
Now, you can try to launch any examples with the WebGPU raster engine by adding the `wg` argument. For example:
```
$ thorvg/builddir/examples/Shapes wg
```

### Blend/Composition mechanics
```
Ic - input color (.rgb of solid color, gradient result, image/scene pixel value)
Ia - input alpha (.a   of solid color, gradient result, image/scene pixel value)
So - input opacity value

Sc - source color (.rgb of input color after pre-contions transform)
Sa - source alpha (.a   of input color after pre-contions transform)
Dc - destination color (.rgb value to read from render target)
Da - destination alpha (.a   value to read from render target)
Rc - resulting color (.rgb value to write to render target, can be midifien by post-condition transfromation)
Ra - resulting alpha (.a value to write to render target, can be midifien by post-condition transfromation)

Normal shape blend:
Rc = Sc * Sa * So * 1.0 + Dc * (1.0 - Sa * So)
Ra =      Sa * So * 1.0 + Da * (1.0 - Sa * So)

Normal image/scene blend:
Rc = Sc * So * 1.0 + Dc * (1.0 - Sa * So)
Ra = Sa * So * 1.0 + Da * (1.0 - Sa * So)

// opengl blend func
glBlendFunc(GL_ONE, GL_ONE_MINUS_SRC_ALPHA)
// glsl shape shader output
return vec4(Sc * Sa * So, Sa * So);
// glsl image shader output
return vec4(Sc * So, Sa * So);

// webgpu blend state
blendState.color.operation = WGPUBlendOperation_Add;
blendState.color.srcFactor = WGPUBlendFactor_One;
blendState.color.dstFactor = WGPUBlendFactor_OneMinusSrcAlpha;
blendState.alpha = blendState.color;
// wgsl shape shader output
return vec4f(Sc * Sa * So, Sa * So);
// wgsl image shader output
return vec4f(Sc * So, Sa * So);
// wgsl blend shader output (compute)
Rc = Sc * So + Dc * (1.0 - Sa * So)
Ra = Sa * So + Da * (1.0 - Sa * So)
textureStore(imageDst, id.xy, vec4f(Rc, Ra));
```
### Blend pre-conditions
| Fill type | Source color (Sc) | Source alpha (Ra) |
| ------------- | ------------- |-------------  |
| Solid | `Sc = Ic * Ia * So` | `Sc = Ia * So` |
| Gradient | `Sc = Ic * Ia * So` | `Sc = Ia * So`   |
| Image | `Sc = Ic * So` | `Sc = Ia * So`  |

### Blend func

| Blend Method  | Result color (Rc) | Result alpha (Ra) |
| ------------- | ------------- |-------------  |
| Normal | `Rc = Sc + Dc * (1 - Sa) ` | Ra = Sa + Da * (1 - Sa)  |
| Add |  `Rc = Sc + Sd` | Ra = 1.0 |
| Screen |  `Rc = Sc + Dc - Sc * Dc` | Ra = 1.0 |
| Multiply | `Rc = Sc * Dc`  | Ra = 1.0 |
| Overlay | `if (Dc <  0.5) Rc =       2 * Sc * Dc`<br>`if (Dc >= 0.5) Rc = 1.0 - 2 * (1 - Sc) * (1 - Dc)` | Ra = 1.0 |
| Difference | `Rc = abs(Sc - Dc)` | Ra = 1.0 |
| Exclusion | `Rc = Sc + Dc - 2 * Sc * Dc` | Ra = 1.0 |
| SrcOver | `Rc = Sc` | Ra = **Sa** |
| Darken | `Rc = min(Sc, Dc`) | Ra = 1.0 |
| Lighten | `Rc = max(Sc, Dc)` | Ra = 1.0 |
| ColorDodge | `if (1.0 - Sc >  0.0) Rc = Dc / (1.0 - Sc)`<br>`if (1.0 - Sc >= 0.0) Rc = Dc` | Ra = 1.0 |
| ColorBurn | `if (Sc >  0.0) Rc = 1.0 - (1.0 - Dc) / Sc`<br>`if (Sc == 0.0) Rc = 1.0 - (1.0 - Dc)` | Ra = 1.0 |
| HardLight | `if (Sc <  0.5) Rc = 2 * Sc * Dc`<br>`if (Sc >= 0.5) Rc = 1.0 - 2 * (1 - Sc) * (1 - Dc)` | Ra = 1.0 |
| SoftLight | `Rc = (1.0 - 2 * Sc) * Dc * Dc + (2 * Sc * Dc)` | Ra = 1.0 |