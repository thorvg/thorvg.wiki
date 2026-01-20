ThorVG v1.0 introduces significant changes focused on performance optimization, cleaner architecture, and API consistency. Below are the key updates:

- **Memory Management Refactored**: Replaced std::unique_ptr with raw pointers using reference counting for finer control and reduced overhead.
- **Simplified String Parameters**: All APIs now use const char* instead of std::string, improving performance and C-compatibility.
- **Class Structure Updated**: All public types have been converted from class to struct, promoting a data-oriented design.
- **Enumeration Adjustments**: Replaced enum class with enum struct to improve usability and consistency.
- **Canvas Engine Simplification**: The CanvasEngine enum has been removed, and initialization is now more straightforward.
- **Composite to Mask Transition**: CompositeMethod has been split into MaskMethod and a dedicated clip() API, clarifying masking behavior.
- **API Naming Improvements**: Many method names were revised for clarity and expressiveness. For example: stroke() → strokeWidth(), strokeFill(), etc.

## API Changes:

| Removed APIs (v0)                          | Corresponding APIs (v1)                   | Notes                                                   |
| ------------------------------------------ | ----------------------------------------- | ------------------------------------------------------- |
| Paint::composite(std::unique_ptr<Paint> target, CompositeMethod method)                | Paint::mask(Paint\* target, MaskMethod method)                                                                      | Composite methods converted to mask methods             |
| CompositeMethod::ClipPath                                                                | Paint::clip(Shape\* clipper)                                                                                        | Separated into dedicated clip API                       |
| CompositeMethod::AlphaMask                                                               | MaskMethod::Alpha                                                                                                   |                                                         |
| CompositeMethod::InvAlphaMask                                                            | MaskMethod::InvAlpha                                                                                                |                                                         |
| CompositeMethod::LumaMask                                                                | MaskMethod::Luma                                                                                                    |                                                         |
| CompositeMethod::InvLumaMask                                                             | MaskMethod::InvLuma                                                                                                 |                                                         |
| CompositeMethod::AddMask                                                                 | MaskMethod::Add                                                                                                     |                                                         |
| CompositeMethod::SubtractMask                                                            | MaskMethod::Subtract                                                                                                |                                                         |
| CompositeMethod::IntersectMask                                                           | MaskMethod::Intersect                                                                                               |                                                         |
| CompositeMethod::DifferenceMask                                                          | MaskMethod::Difference                                                                                              |                                                         |
| CompositeMethod::LightenMask                                                             | MaskMethod::Lighten                                                                                                 |                                                         |
| CompositeMethod::DarkenMask                                                              | MaskMethod::Darken                                                                                                  |                                                         |
| Paint::composite(const Paint\*\* target)                                                 | Paint::mask(const Paint\*\* target)                                                                                 | Getter method renamed                                   |
| Shape::stroke(float width)                                                               | Shape::strokeWidth(float width)                                                                                     | Renamed for clarity                                     |
| Shape::stroke(uint8_t r, uint8_t g, uint8_t b, uint8_t a)                                | Shape::strokeFill(uint8_t r, uint8_t g, uint8_t b, uint8_t a)                                                       | Renamed for clarity                                     |
| Shape::stroke(std::unique_ptr<Fill> f)                                                   | Shape::strokeFill(Fill\* f)                                                                                         | Changed to raw pointer                                  |
| Shape::stroke(const float\* dashPattern, uint32_t cnt)                                   | Shape::strokeDash(const float\* dashPattern, uint32_t cnt, float offset)                                            | Added offset parameter                                  |
| Shape::stroke(StrokeCap cap)                                                             | Shape::strokeCap(StrokeCap cap)                                                                                     | Renamed for clarity                                     |
| Shape::stroke(StrokeJoin join)                                                           | Shape::strokeJoin(StrokeJoin join)                                                                                  | Renamed for clarity                                     |
| Shape::fill(std::unique_ptr<Fill> f)                                                     | Shape::fill(Fill\* f)                                                                                               | Changed to raw pointer                                  |
| Shape::fill(FillRule r)                                                                  | Shape::fillRule(FillRule r)                                                                                         | Renamed for clarity                                     |
| Shape::pathCommands(const PathCommand\*\* cmds)                                          | Shape::path(const PathCommand\*\* cmds, uint32_t\* cmdsCnt, ...)                                                    | Combined into single method                             |
| Shape::pathCoords(const Point\*\* pts)                                                   | Shape::path(..., const Point\*\* pts, uint32_t\* ptsCnt)                                                            | Combined into single method                             |
| Shape::strokeDash(const float\*\* dashPattern)                                           | Shape::strokeDash(const float\*\* dashPattern, float\* offset)                                                      | Added offset parameter                                  |
| Shape::strokeTrim(float begin, float end, bool simultaneous)                             | Shape::trimpath(float begin, float end, bool simultaneous)                                                          | Renamed                                                 |
| Picture::load(const std::string& path)                                                   | Picture::load(const char\* filename)                                                                                | Changed to C-string                                     |
| Shape::appendRect(...)                                                                   | Shape::appendRect(..., bool cw)                                                                                     | Added Path direction                                    |
| Shape::appendCircle(...)                                                                 | Shape::appendCircle(..., bool cw)                                                                                   | Added Path direction                                    |
| Picture::load(const char\* data, uint32_t size, const std::string& mimeType, bool copy)  | Picture::load(const char\* data, uint32_t size, const char\* mimeType, const char\* rpath, bool copy)               | Changed to C-string, added rpath                        |
| Picture::load(uint32_t\* data, uint32_t w, uint32_t h, bool copy)                        | Picture::load(const uint32_t\* data, uint32_t w, uint32_t h, ColorSpace cs, bool copy)                              | Added ColorSpace parameter                              |
| Text::font(const char\* name, float size, const char\* style)                            | Text::font(const char\* name) + Text::size(float size)                                                              | Split into separate methods                             |
| Text::load(const std::string& path)                                                      | Text::load(const char\* filename)                                                                                   | Changed to C-string                                     |
| Text::unload(const std::string& path)                                                    | Text::unload(const char\* filename)                                                                                 | Changed to C-string                                     |
| Canvas::paints() (non-const)                                                             | Canvas::paints() const                                                                                              | Changed to const                                        |
| Canvas::push(std::unique_ptr<Paint> paint)                                               | Canvas::push(Paint\* target, Paint\* at)                                                                            | Changed to raw pointer, added insertion point           |
| Canvas::clear(bool free)                                                                 | Canvas::remove(Paint\* paint)                                                                                       | Renamed and changed behavior                            |
| Canvas::update(Paint\* paint)                                                            | Canvas::update()                                                                                                    | Removed parameter (updates all)                         |
| SwCanvas::Colorspace enum                                                                | ColorSpace enum (global)                                                                                            | Moved to global scope                                   |
| SwCanvas::gen()                                                                          | SwCanvas::gen(EngineOption op)                                                                                      | Added engine option parameter                           |
| GlCanvas::target(int32_t id, uint32_t w, uint32_t h)                                     | GlCanvas::target(void\* display, void\* surface, void\* context, int32_t id, uint32_t w, uint32_t h, ColorSpace cs) | Extended parameters                                     |
| WgCanvas::target(void\* instance, void\* surface, uint32_t w, uint32_t h, void\* device) | WgCanvas::target(void\* device, void\* instance, void\* target, uint32_t w, uint32_t h, ColorSpace cs, int type)    | Reordered and extended parameters                       |
| Scene::paints() (non-const)                                                              | Scene::paints() const                                                                                               | Changed to const                                        |
| Scene::push(std::unique_ptr<Paint> paint)                                                | Scene::push(Paint\* target, Paint\* at)                                                                             | Changed to raw pointer, added insertion point           |
| Scene::clear(bool free)                                                                  | Scene::remove(Paint\* paint)                                                                                        | Renamed and changed behavior                            |
| LinearGradient::gen() returning std::unique_ptr                                          | LinearGradient::gen() returning raw pointer                                                                         | Changed return type                                     |
| RadialGradient::radial(float cx, float cy, float radius)                                 | RadialGradient::radial(float cx, float cy, float r, float fx, float fy, float fr)                                   | Added focal point parameters                            |
| RadialGradient::gen() returning std::unique_ptr                                          | RadialGradient::gen() returning raw pointer                                                                         | Changed return type                                     |
| Fill::transform(const Matrix& m) (setter)                                                | Fill::transform(const Matrix& m) returning Matrix&                                                                  | Return type changed                                     |
| Initializer::init(CanvasEngine engine, uint32_t threads)                                 | Initializer::init(uint32_t threads)                                                                                 | Removed engine parameter                                |
| Initializer::term(CanvasEngine engine)                                                   | Initializer::term()                                                                                                 | Removed engine parameter                                |
| Saver::save(std::unique_ptr<Paint> paint, const std::string& path, bool compress)        | Saver::save(Paint\* paint, const char\* filename, uint32_t quality)                                                 | Changed to raw pointer, C-string, quality parameter     |
| Saver::save(std::unique_ptr<Animation> animation, ...)                                   | Saver::save(Animation\* animation, const char\* filename, ...)                                                      | Changed to raw pointer, C-string                        |
| Saver::background(std::unique_ptr<Paint> paint)                                          | Saver::background(Paint\* paint)                                                                                    | Changed to raw pointer                                  |
| Saver::gen() returning std::unique_ptr                                                   | Saver::gen() returning raw pointer                                                                                  | Changed return type                                     |
| Accessor::set(std::unique_ptr<Picture> picture, ...)                                     | Accessor::set(Paint\* paint, ...)                                                                                   | Changed to Paint and raw pointer                        |
| Accessor::gen() returning std::unique_ptr                                                | Accessor::gen() returning raw pointer                                                                               | Changed return type                                     |
| Animation::gen() returning std::unique_ptr                                               | Animation::gen() returning raw pointer                                                                              | Changed return type                                     |
| Shape::gen() returning std::unique_ptr                                                   | Shape::gen() returning raw pointer                                                                                  | Changed return type                                     |
| Picture::gen() returning std::unique_ptr                                                 | Picture::gen() returning raw pointer                                                                                | Changed return type                                     |
| Scene::gen() returning std::unique_ptr                                                   | Scene::gen() returning raw pointer                                                                                  | Changed return type                                     |
| Text::gen() returning std::unique_ptr                                                    | Text::gen() returning raw pointer                                                                                   | Changed return type                                     |
| Result Paint::bounds(float\* x, float\* y, float\* w, float\* h, bool transformed)       | Paint::bounds(float\* x, float\* y, float\* w, float\* h)<br>Paint::bounds(Point\* pt4)                             | Removed transformed parameter<br>Added OBB bounding box |
| FillRule::Winding                                                                        | FillRule::NonZero                                                                                                   | Renamed                                                 |
| StrokeCap::Square                                                                        | StrokeCap::Butt                                                                                                     | Reordered (Butt is now default)                         |
| StrokeJoin::Bevel                                                                        | StrokeJoin::Miter                                                                                                   | Reordered (Miter is now default)                        |
| Paint::identifier()                                                                      | Paint::type()                                                                                                       |                                                         |
| Fill::identifier()                                                                       | Fill::type()                                                                                                        |                                                         |
| Shape::identifier()                                                                      | Shape::type()                                                                                                       |                                                         |
| Picture::identifier()                                                                    | Picture::type()                                                                                                     |                                                         |
| Scene::identifier()                                                                      | Scene::type()                                                                                                       |                                                         |
| LinearGradient::identifier()                                                             | LinearGradient::type()                                                                                              |                                                         |
| RadialGradient::identifier()                                                             | RadialGradient::type()                                                                                              |                                                         |
| CompositeMethod enum                                                                     | MaskMethod enum                                                                                                     | CanvasEngine enum                                       |                                | Not necessary       |
| Canvas::reserve(uint32_t n)                             |                                | Not necessary       |
| Scene::reserve(uint32_t size)                           |                                | Not necessary       |
| SwCanvas::mempool(MempoolPolicy policy)                 |                                | Not necessary       |
| SwCanvas::MempoolPolicy enum                            |                                | Not necessary       |
| CanvasEngine enum                                       |                                | Not necessary       |
| Shape::appendArc(...)                                   |                                | User Responsibility |
| LottieAnimation::override(const char* slot)             | LottieAnimation::gen(const char* slot), LottieAnimation::apply(uint32_t id), LottieAnimation::del(uint32_t id) | thorvg_lottie.h |

## New APIs

| New APIs (v1)                                                 | Note                 |
| ------------------------------------------------------------- | -------------------- |
| Paint::parent() const                                         | Hierarchy            |
| Paint::visible(bool on)                                       | Visibility           |
| Paint::visible() const                                        | Visibility           |
| Paint::intersects(int32_t x, int32_t y, int32_t w, int32_t h) | Hit testing          |
| Paint::ref()                                                  | Memory management    |
| Paint::unref(bool free)                                       | Memory management    |
| Paint::refCnt() const                                         | Memory management    |
| Paint::rel(Paint\* paint)                                     | Memory management    |
| Picture::origin(float x, float y)                             | Transform origin     |
| Picture::origin(float\* x, float\* y) const                   | Transform origin     |
| Picture::resolver(...)                                        | Asset resolution     |
| Text::size(float size)                                        | Font size            |
| Text::align(float x, float y)                                 | Text alignment       |
| Text::layout(float w, float h)                                | Text layout          |
| Text::wrap(TextWrap mode)                                     | Text wrapping        |
| Text::italic(float shear)                                     | Text styling         |
| Text::outline(float width, uint8_t r, uint8_t g, uint8_t b)   | Text outline         |
| Text::spacing(float letter, float line)                       | Text spacing         |
| EngineOption enum                                             | Engine configuration |
| TextWrap enum                                                 | Text layout          |
| Type enum (moved from identifier)                             | Type checking        |
| BlendMethod::Hue                                              | Blending             |
| BlendMethod::Saturation                                       | Blending             |
| BlendMethod::Color                                            | Blending             |
| BlendMethod::Luminosity                                       | Blending             |
| BlendMethod::Composition                                      | Blending             |
| SceneEffect::Tritone (with blend parameter)                   | Scene effects        |
| LottieAnimation::quality(uint8_t value)                       | thorvg_lottie.h      |
| LottieAnimation::assign(const char* layer, uint32_t ix, const char* var, float val)      | thorvg_lottie.h |
| LottieAnimation::tween(float from, float to, float progress)   | thorvg_lottie.h |
| LottieAnimation::segment(const char* marker)   | thorvg_lottie.h |
| LottieAnimation::markersCnt()   | thorvg_lottie.h |
| LottieAnimation::marker(uint32_t idx)   | thorvg_lottie.h |