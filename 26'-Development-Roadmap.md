### **Features**
- [ ] **Binary Format:** Introduce a new optimized binary format aligned with the Lottie Animation specification. [#4097](https://github.com/thorvg/thorvg/issues/4097) [#2647](https://github.com/thorvg/thorvg/issues/2647)
- [ ] **Text Emoji:** Introduce a text emoji format compatible with ThorVG Text. [#4092](https://github.com/thorvg/thorvg/issues/4092)
- [ ] **GIF Animation:** Introduce GIF animation playback with GIF loader. [#3453](https://github.com/thorvg/thorvg/issues/3453) [#3446](https://github.com/thorvg/thorvg/issues/3446)
- [ ] **SVG Text**: Improve the text support in SVG Spec. [#4107](https://github.com/thorvg/thorvg/issues/4107)
- [ ] **Advanced Text:** Enhance text feature support with glyph metrics, vertical layout, font names, hinting.[#3397](https://github.com/thorvg/thorvg/issues/3397)
- [ ] **Merge Path:** Introduce the Path interface and support path manipulations, including Lottie MergePath. [#3121](https://github.com/thorvg/thorvg/issues/3121) [#2769](https://github.com/thorvg/thorvg/issues/2769)
- [ ] **Metal Engine:** Support Metal backend renderer [#2039](https://github.com/thorvg/thorvg/issues/2039)
- [ ] **Voodoo Loader:** Support a brand new animation DSL format loader.
- [x] **Conic Gradient:** Support the conic gradient feature. [#4347](https://github.com/thorvg/thorvg/issues/4347)
- [x] **Lottie Spec:** Add feature extensions. (AudioLayer, Pucker/Bloat, ZigZag) [#4226](https://github.com/thorvg/thorvg/issues/4226) [#2681](https://github.com/thorvg/thorvg/issues/2681)
- [x] **OTF format:** Introduce OTF format support alongside the current TTF specification. [#3397](https://github.com/thorvg/thorvg/issues/3397) [#3258](https://github.com/thorvg/thorvg/issues/3258)
- [x] **CPU Stroker:** Improve the Stroke transformation to align with the general transformation order. [#3593](https://github.com/thorvg/thorvg/issues/3593) [#4081](https://github.com/thorvg/thorvg/issues/4081) [#954](https://github.com/thorvg/thorvg/issues/954)

### **Optimization**
- [ ] **SIMD Support:** Support AVX2/Neon optimization [#4844](https://github.com/thorvg/thorvg/issues/4844)
- [ ] **GPU Anti-Aliasing:** Replace MSAA with a more analytical approach to improve both performance and quality. [#4093](https://github.com/thorvg/thorvg/issues/4093)
- [ ] **GPU Multi-Threading:** Introduce multi-threading support for GPU backends.[#4524](https://github.com/thorvg/thorvg/issues/4524)
- [x] **GPU Drawing Calls:** Attempt optimization in heavy visual environments by batching GPU draw calls. [#4096](https://github.com/thorvg/thorvg/issues/4096)
- [x] **Binary Shader:** Store the initially baked shaders in a designated ThorVG folder and reuse them. [#2884](https://github.com/thorvg/thorvg/issues/2884)
- [x] **CPU Path Pipeline Tuning:** Fine-tune path data copying reduction.
 [#3100](https://github.com/thorvg/thorvg/issues/3100)
- [x] **CPU Floating-Point Revision:** Replace integer-based float simulation with native floating-point operations. [#4287](https://github.com/thorvg/thorvg/issues/4287)
- [x] **Lottie Expressions:** fine-tune the Jerryscript engine for allowing multi-threading, compact size and memory usage [#4256](https://github.com/thorvg/thorvg/issues/2256) [#2250](https://github.com/thorvg/thorvg/issues/2250) [#3136](https://github.com/thorvg/thorvg/issues/3136)

### **Web**
- [ ] **Web-SIMD:** Port the current SIMD implementation of the Sw engine to WebAssembly SIMD. [#399](https://github.com/thorvg/thorvg.web/issues/399)
- [ ] **Multi-Threading:** Enables the ThorVG multi-threading on WebCanvas. [#286](https://github.com/thorvg/thorvg.web/issues/286) [#356](https://github.com/thorvg/thorvg.web/issues/356)
- [x] **WebCanvas Unit-Test:** Introduce a new Unit-test for WebCanvas within ThorVG.Web CI. [#193](https://github.com/thorvg/thorvg.web/issues/193)
- [x] **System Font:** Support system fonts in WebCanvas. [#182](https://github.com/thorvg/thorvg.web/issues/182)

### **Platform**
- [ ] **SDL3 Upgrade:** Upgrade SDL (v2->v3) in ThorVG Example. [#15](https://github.com/thorvg/thorvg.example/issues/15)
- [x] **Toolkit Addition:** Support ThorVG App development toolkit. [
- [x] **Andorid GL:** Integrate ThorVG's OpenGL backend within the Android rendering pipeline. [#23](https://github.com/thorvg/thorvg.android/issues/23)
- [x] **Debian Package:** Support the official Debian package. [#1719](https://github.com/thorvg/thorvg/issues/1719)
- [x] **GPU Unit-Test:** Add GL/WGPU engines unit-tests & integrate to CI. [#4095](https://github.com/thorvg/thorvg/issues/4095)
- [x] **Unit Test Upgrade:** Replace the Unit Test framework with doctest  [#2165](https://github.com/thorvg/thorvg/issues/2165)

## Roadmap
<img width="3067" height="auto" alt="image" src="https://github.com/user-attachments/assets/6257ccb4-e87f-4e6a-962b-ce175f0f1939" />
