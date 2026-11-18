> **Status:** Work in progress. This document describes the proposed ThorVG DSL syntax and semantics. Features marked **TBD** are not yet specified.

## Overview

ThorVG DSL is a lightweight, declarative language for representing vector graphics, animation, and interactive graphics through a compact, structurally simple, engine-native model.

The language is built around ThorVG's **Scene/Paint** model. It minimizes unnecessary abstractions, repetitive declarations, and structural redundancy while preserving syntax and deterministic semantics that closely correspond to ThorVG's graphics APIs.

ThorVG DSL is particularly suited to AI-assisted graphics generation, programmatic manipulation, and runtime integration. Instead of embedding a scripting language, it allows applications to identify graphics objects and modify their properties directly through ThorVG APIs.

The DSL complements ThorVG's native graphics engine with a compact representation for constructing, animating, and manipulating graphics.

## Design Rationale

### Principles

| Principle | Description |
| --- | --- |
| **API Alignment** | Align with ThorVG's API, object model, and property definitions. Prefer native concepts over DSL-specific abstractions. |
| **Portability** | Remain platform-independent and compatible with all ThorVG rendering backends. |
| **Strict Validation** | Reject unknown keywords, invalid types, out-of-range values, duplicate properties, and conflicting declarations with explicit errors. |
| **Determinism** | Produce consistent scene graphs and property evaluations independently of implementation-specific behavior. |
| **Semantic Consistency** | Use consistent names, syntax, and behavior for equivalent concepts. |
| **Runtime Efficiency** | Minimize parsing overhead, memory use, and scene construction costs. |
| **AI Friendly** | Use predictable, concise syntax that is easy to generate, interpret, and modify. |
| **Simplicity** | Keep the grammar minimal and intuitive without sacrificing clarity. |
| **Extensibility** | Allow future capabilities to be added without breaking existing syntax. |

### Structural Simplicity

The DSL uses a minimal Scene/Paint hierarchy corresponding to ThorVG's native graphics model. Properties are declared directly on their corresponding graphics objects, rather than through separate transformation, animation, or styling layers. This makes documents easier to parse, validate, generate, and modify.

### Native Engine Alignment

Each DSL construct corresponds naturally to a ThorVG graphics object, property, or operation, reducing intermediate representations and format-specific translation. The design supports both declarative content generation and programmatic manipulation of the resulting graphics objects.

### AI-First Design

The DSL prioritizes compact representation, token efficiency, predictable structure, and deterministic semantics. Short keywords and shallow structures reduce textual overhead while retaining strict validation. Actual token savings depend on the tokenizer and the represented content.

### Runtime Programmability

The DSL separates declarative graphics representation from procedural application logic. Applications can locate named objects and update their properties through ThorVG APIs. Expressions, general-purpose control flow, and embedded scripting are not part of the DSL's core model.

### Frame-Independent Animation

Animation is defined in continuous time, using scene intervals in **seconds** and normalized keyframe timestamps rather than a fixed frame rate. The same animation can be evaluated at arbitrary timestamps and rendering rates. Tweening and interpolation determine intermediate property values.

## TVG Format

The document contains exactly one `tvg` root block:
- Exactly one `tvg` root block is required.
- The format version is mandatory and must be a positive integer.
- Unsupported format versions must produce an explicit error.
- The format version is independent of the ThorVG engine version.
- The `v`, `z`, and `d` properties must appear immediately after the opening `tvg` block, in that exact order, before any other declarations.
- `d` can be omitted if the TVG asset is static.
- Identifiers are declared in the block header using `type "id" { ... }` and must be unique within the same parent scope.
- Properties marked with an asterisk () support keyframe animation.

| API | Key | Type | Example | Note |
| --- | --- | --- | --- | --- |
| `DSL spec` | `v` | Integer | `v: 1` | DSL format version (positive integer) |
| `DSL spec` | `z` | Float[2] | `z: 800, 600` | Default resolution (width, height) |
| `DSL spec` | `d` | Float | `d: 5` | Duration in seconds |

```text
tvg {   // TVG format
   v: 1  // DSL version 1
   z: 800, 600  // default resolution
   d: 5.0  // duration in seconds
   shape "identifier" {
       ...
   }
}
```

## Paint

Paint objects may have optional identifiers and transformation properties. The properties for translation, rotation, scale, skew, and anchor can be combined.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Blend | `b` | Integer | `b: 1` | ThorVG `BlendMethod` |
| Opacity | `o*` | Integer (0–255) | `o: 255` | |
| Rotation | `r*` | Float | `r: 45` | Degrees; Z-axis rotation |
| Scale | `s*` | Float[1–2] | `s: 1.5, 1.0` | A single value applies to both axes |
| Translate | `t*` | Float[2] | `t: 100, 200` | X/Y translation |
| Anchor | `a*` | Float[2] | `a: 50, 50` | Local-space transformation origin |
| Skew | `k*` | Float[2] | `k: 15, 0` | X/Y skew angles in degrees |

The composed transformation is:

\[
M = T(t_x,t_y)\,R(r)\,K(k_x,k_y)\,S(s_x,s_y)\,T(-a_x,-a_y)
\]

The DSL does **not** expose a general transform matrix property in version 1.

```text
tvg {
    v: 1
    z: 300, 300 
    d: 5
    scene "main" {
        i: 0, 5
        shape "paint" {
            t: 100, 200
            r: 45
            s: 1.5
            o: 128
            b: 1
            rect {
                z: 100, 100
            }
        }
    }
}
```

## Scene

A `scene` groups Paint objects and nested scenes, and may define an active interval and a viewport.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Interval | `i` | Float[2] | `i: 0, 5` | Begin/end in seconds |
| Viewport | `z*` | Float[2] | `z: 600, 400` | Width/height |
| Child paint | Block | Paint | `shape` block | |
| Scene effect | `effect` | Block | `effect` block | |

- A scene interval must satisfy `0 <= begin < end`.
- A nested scene's interval must be contained within its parent's interval.
- If `i` is omitted, the scene inherits its parent's effective interval and is treated as static unless animated properties require that interval.
- Scene intervals use half-open ranges `[begin, end)`: at a shared boundary, the ending scene is excluded and the starting scene is included.
- The optional viewport is a rectangular clipping boundary with origin `(0, 0)`.
- Content extending outside the viewport is clipped, including the results of masking and visual effects.
- The viewport inherits its parent's transform but is not affected by the scene's own transform.

```text
scene "root" {
    i: 0, 3
    scene "first" {
        i: 0, 1.5
        shape {
            path {
                m: 0, 0
                l: 100, 0
                z
            }
        }
    }
    scene "second" {
        i: 1.5, 3
        shape {
            path {
                m: 0, 0
                c: 50, 0, 100, 50, 100, 100
                z
            }
        }
    }
}
```

## Clip

A `clip` block defines a clipping region for a scene using a `rect`, `circle`, or `path`, declared inline or referenced from an asset.

- Exactly one clipping object or asset reference is permitted per `clip` block.
- Multiple declarations, conflicting references, and unsupported referenced asset types are invalid.
- Clipping is scene-level in the current specification.

```text
tvg {
    v: 1
    z: 300, 300
    d: 5
    asset {
        path "clipper" {
            m: 10, 20
            l: 100, 20
            l: 100, 100
            z
        }
    }
    scene "main" {
        scene "clipped" {
            clip {
                path {
                    u: "clipper"
                }
            }
            shape {
                rect {
                    z: 200, 200
                }
                f: #ff3344
            }
        }
    }
}
```

## Mask

A `mask` block controls scene visibility using the alpha or luminance of a source Paint.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Source | `u` | String | `u: "mask-source"` | Reference to an asset |
| Mask method | `m` | Integer | `m: 0` | ThorVG `MaskMethod` |

- A mask must contain exactly one source Paint (`shape`, `text`, `picture`, or `scene`), inline or referenced with `u`.
- Direct and referenced source declarations are mutually exclusive.
- Missing, multiple, incompatible, or cyclic mask sources are invalid.
- Masks are attached to scenes in this version.

```text
scene "main" {
    scene "masked" {
        mask {
            m: 0
            shape {
                circle {
                    c: 150, 150
                    r: 80, 80
                }
                f: #ffffffff
            }
        }
        shape {
            rect {
                z: 300, 300
            }
            f: #4080ff
        }
    }
}
```

## Effect

An `effect` block defines visual effects on a Paint object. Effects are applied **sequentially in declaration order**.

### DropShadow — `shadow`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Angle | `a*` | Float | `a: 45` | Degrees, 0–360 |
| Color | `c*` | Color | `c: #00000080` | RGBA |
| Distance | `d*` | Float | `d: 10` | Shadow offset |
| Sigma | `s*` | Float | `s: 5` | Blur sigma, > 0 |
| Quality | `q` | Integer | `q: 100` | 0–100 |

### Fill — `fill`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Color | `c*` | Color | `c: #ff3344` |

Overlays the object with a specified color while preserving its original transparency.

### GaussianBlur — `blur`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Quality | `q` | Integer | `q: 100` | 0–100 |
| Sigma | `s*` | Float | `s: 5` | > 0 |
| Direction | `d` | Integer | `d: 0` | 0 both, 1 horizontal, 2 vertical |

### MotionBlur — `motion`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Angle | `a*` | Float | `a: 45` |
| Distance | `d*` | Float | `d: 20` |
| Quality | `q` | Integer | `q: 100` |

### Tint — `tint`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Black | `b*` | Color | `b: #000000` |
| White | `w*` | Color | `w: #ffffff` |
| Intensity | `i*` | Integer | `i: 50` |

### Tritone — `tritone`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Blend | `b*` | Integer | `b: 100` |
| Highlight | `h*` | Color | `h: #ffffff` |
| Midtone | `m*` | Color | `m: #808080` |
| Shadow | `s*` | Color | `s: #202020` |

```text
scene "main" {
    i: 0, 5
    z: 800, 600
    shape "ball" {
        circle {
            c: 100, 100
            r: 100, 100
        }
        f: #ff3344
    }
    effect {
        blur {
            s: 5
            d: 0
            q: 100
        }
        shadow {
            c: #00000080
            a: 45
            d: 10
            s: 5
            q: 100
        }
    }
}
```

## Asset

The optional global `asset` block contains reusable resources.

- At most one `asset` block may appear, at the global scope.
- Multiple resource declarations of different kinds are permitted.
- Explicit resource identifiers must be globally unique.
- The `u` property refers to an existing resource by identifier; unresolved, incompatible, or cyclic references are invalid.
- Referencing a resource creates a new instance; it does not inherit the referenced resource's identifier.
- Referenced resource properties cannot be overridden by inline properties, except for a referenced `scene` instance's interval (`i`).
- Scenes declared within `asset`, including nested scenes, must not declare an interval.
- Relative paths are resolved against the current working directory by default; an explicit `Picture::load(..., resourceRoot, ...)` base directory takes precedence.

### Embedded resources — `b64`

Base64 data can be declared using a `b64 "identifier"` block.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Data | `d` | String | `d: "iVBORw0KGgo..."` | Base64-encoded bytes |
| Format | `f` | String | `f: "png"` | Format or MIME type |

Invalid Base64 and unsupported data formats must produce errors.

### External resources — `src`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Path or URL | `d` | String | `d: "assets/background.svg"` |

Paths beginning with `http://` or `https://` are remote URLs; other values are local file paths.

```text
tvg {
    v: 1
    z: 300, 300
    d: 5
    asset {
        path "ref-path" {
            m: 10, 20
            l: 100, 20
            l: 100, 100
            z
        }
        b64 "ref-image" {
            d: "iVBORw0KGgo..."
            f: "png"
        }
        src "ref-file" {
            d: "assets/background.svg"
        }
        src "url-file" {
            d: "https://example.com/background.svg"
        }
    }
    scene {
        shape {
            path {
                u: "ref-path"
            }
            f: #ff3344
        }
        picture {
            u: "ref-image"
        }
    }
}
```

## Shape

A `shape` defines vector geometry composed of one or more geometric primitives. `path`, `rect`, and `circle` blocks can appear within the same shape; their geometry is appended in declaration order.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Fill color | `f*` | Color | `f: #ff3344` | RGBA; alpha optional |
| Fill rule | `w` | Enum | `w: 0` | ThorVG `FillRule` |

### Rectangle — `rect`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Position | `p` | Float[2] | `p: 10, 20` | X/Y |
| Size | `z` | Float[2] | `z: 100, 80` | Width/height |
| Radius | `r` | Float[2] | `r: 10, 10` | X/Y corner radii |
| Direction | `d` | Boolean | `d: 1` | Clockwise direction |

```text
shape "rectangle" {
    rect {
        p: 10, 20
        z: 100, 80
        r: 10, 10
        d: 1
    }
    f: #ff3344
}
```

### Circle — `circle`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Center | `c` | Float[2] | `c: 200, 100` | `cx, cy` |
| Radius | `r` | Float[2] | `r: 50, 30` | `rx, ry` |
| Direction | `d` | Boolean | `d: 1` | Clockwise direction |

```text
shape "ellipse" {
    circle {
        c: 200, 100
        r: 50, 30
        d: 1
    }
    f: #3366ff
}
```

### Path — `path`

| Command | Key | Values | Description |
| --- | --- | --- | --- |
| Move | `m` | Float[2] | Move to `(x, y)` |
| Line | `l` | Float[2] | Line to `(x, y)` |
| Cubic | `c` | Float[6] | Cubic Bézier: `(x1, y1, x2, y2, x, y)` |
| Close | `z` | None | Close the current subpath |
| Asset reference | `u` | String | Use an existing compatible path asset |

```text
shape {
    path "custom" {
        m: 10, 20
        l: 100, 200
        c: 10, 20, 30, 40, 50, 60
        z
    }
    f: #ff3344
}
```

#### Boolean Operations

Boolean operations can be applied to `path`, `rect`, and `circle` geometry.

| Operation | Keyword | Result |
| --- | --- | --- |
| Union | `add` | A ∪ B |
| Subtract | `sub` | A − B |
| Intersection | `int` | A ∩ B |
| Symmetric difference | `xor` | (A − B) ∪ (B − A) |

- Nested operations are evaluated first; sibling operations are applied sequentially in declaration order.
- Each shape or operation block must provide valid, nonempty geometry directly or through an asset reference.
- Operations combine geometry hierarchically, independently of the source primitive type.

```text
path "boolean-test" {
    m: 0, 0
    l: 1000, 0
    l: 1000, 1000
    l: 0, 1000
    z
    add {
        m: 10, 20
        l: 100, 200
        c: 10, 20, 30, 40, 50, 60
        z
        int {
            u: "intersect-asset"
        }
    }
    sub {
        u: "subtract-asset"
    }
}
```

### Stroke — `stroke`

The `stroke` block defines the outline properties of a shape, including its color, width, dash pattern, cap, and join styles.

- A `stroke` block is defined within a `shape` block.
- The `dash` block is optional and defines the stroke dash pattern and its offset.
- Properties marked with `*` support keyframe animation.

| API | Key | Type | Example | Note |
| --- | --- | --- | --- | --- |
| `order` | `o` | Integer | `o: 1` | Paint order: `stroke(0)`, `shape(1)` |
| `strokeCap` | `c` | Enum | `c: 1` | See `StrokeCap` |
| `strokeFill` | `f` | Color | `f: #ff0000` | RGBA color, alpha optional |
| `strokeJoin` | `j` | Enum | `j: 1` | See `StrokeJoin` |
| `strokeMiterlimit` | `m` | Float | `m: 4` | Miter limit for sharp joins |
| `strokeWidth` | `w*` | Float | `w: 2` | Stroke width |

#### StrokeDash — `dash`

The `dash` block defines a repeating pattern of dashes and gaps along the stroke.

- The `o` property specifies the offset into the dash pattern.
- The `p` property specifies alternating dash and gap lengths.
- Properties marked with `*` support keyframe animation.

| API | Key | Type | Example | Note |
| --- | --- | --- | --- | --- |
| `strokeDash` | `o*` | Float | `o: 1` | Dash pattern offset |
| `strokeDash` | `p*` | Float[] | `p: 0 1 2 3 3 1` | Alternating dash and gap lengths |

### Example

```tvg
shape {
    path {
        m: 10, 20
        l: 100, 200
        c: 10, 20, 30, 40, 50, 60
        z
    }
    stroke {
        f: #ff0000
        w: 1.5
        j: 1
        c: 1
        m: 4
        dash {
            o: 1
            p: 0 1 2 3 3 3 1
        }
    }
}
```

### Trimming — `trim`

A `trim` block specifies the visible portion of a path.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Range | `r*` | Float[2] | `r: 0.2, 0.8` | Normalized start/end |
| Mode | `m` | Boolean | `m: 0` | 0 sequential; 1 simultaneous |

```text
shape {
    path {
        m: 10, 20
        l: 100, 20
        l: 100, 100
        z
    }
    trim {
        r: 0.2, 0.8
        m: 0
    }
    f: #ff3344
}
```

## Fill and Gradients

A fill may be declared as a reusable resource or inline within a `shape`. A fill identifier, when present, must be unique within the parent scope.

Solid color and gradient fills are mutually exclusive within a single shape. Different gradient types are also mutually exclusive. Duplicate or conflicting fill declarations are invalid.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Color stops | `c*` | ColorStop[] | See gradient examples | Offset and RGBA |
| Spread | `s` | Integer | `s: 1` | ThorVG `FillSpread` |
| Transform | `t` | Float[9] | `t: 1, 0, 0, 0, 1, 0, 0, 0, 1` | 3×3 fill transform |

The fill transform is distinct from the Paint transform: the DSL excludes general Paint matrices but retains the native fill transformation property.

### Linear Gradient — `linear`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Endpoints | `p*` | Float[4] | `p: 0, 0, 100, 100` |

```text
shape {
    // apply to the shape fill
    linear {
        p: 0, 0, 100, 100
        c {
            0, 255, 0, 0, 255
            1, 0, 0, 255, 255
        }
        s: 1
    }
    // apply to the stroke fill
    stroke {  
        linear {
	    p: 0, 0, 100, 100
	    c {  // 2 colorstops 
                 0, 255, 0, 0, 255
	         1, 0, 0, 255, 255
	    }
	    s: 1
	    t: 2, 0, 0, 0, 2, 0, 0, 0, 2
	}
    }
}
```

### Radial Gradient — `radial`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Center and radius | `p*` | Float[3] | `p: 50, 50, 50` |
| Focal point and radius | `f*` | Float[3] | `f: 50, 50, 0` |

```text
shape {
    circle {
        c: 50, 50
        r: 50, 50
    }
    radial "gradient" {
        p: 50, 50, 50
        f: 50, 50, 0
        c {
            0, 255, 0, 0, 255
            1, 0, 0, 255, 255
        }
    }
}
```

### Conic Gradient — `conic`

| Property | Key | Type | Example |
| --- | --- | --- | --- |
| Center | `p*` | Float[2] | `p: 50, 50` |
| Angle | `a*` | Float | `a: 45` |

```text
shape {
    circle {
        c: 50, 50
        r: 50, 50
    }
    conic "gradient" {
        p: 50, 50
        a: 45
        c {
            0, 255, 0, 0, 255
            1, 0, 0, 255, 255
        }
    }
}
```

## Picture

A `picture` loads and renders an external or embedded image resource, including supported vector, raster, and animation formats.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Accessible | `x` | Boolean | `x: 1` | Enables efficient access to internal vector nodes |
| Fit | `f` | Enum | `f: 1` | ThorVG `PictureFit` |
| Load | `u` | String | `u: "ref-image"` | Asset reference |
| Size | `z` | Float[2] | `z: 200, 100` | Width/height; preserves aspect ratio |

- Pictures may load from an inline source declaration or a reference (`u`), but not both.
- Unsupported formats and unresolved resources must produce explicit errors.

```text
asset {
    src "ref-file" {
        d: "assets/background.svg"
    }
}
scene {
    picture {
        u: "ref-file"
        z: 200, 100
        a: 100, 50
    }
}
```

## Text

A `text` block defines text content, typography, layout, fill, and outline properties.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Text content | `d*` | String | `d: "Hello ThorVG"` | UTF-8; hold-only interpolation |
| Text reveal | `q` | Float | `q: 0.5` | **Removed from current draft** |
| Fill color | `f*` | Color | `f: #ff3344` | |
| Outline | `l*` | Float, Color | `l: 2, #000000` | Width/color |
| Font reference | `u` | String | `u: "heading"` | References a font style |

Font properties may be specified directly in a `font` block or through a referenced style. Inline `font` and a font style reference are mutually exclusive within the same `text` block.

### Font — `font`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Family | `n` | String | `n: "Arial"` | Font family |
| Size | `s*` | Float | `s: 24` | Points |
| Italic | `i` | Float | `i: 0.1` | Shear factor (0–0.5) |
| Spacing | `g*` | Float[2] | `g: 1.0, 1.2` | Letter and line spacing |

### Layout — `layout`

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Size | `z` | Float[2] | `z: 200, 100` | Layout width/height |
| Wrap | `w` | Integer | `w: 1` | ThorVG `TextWrap` |
| Alignment | `a*` | Float[2] | `a: 0.5, 0.5` | Horizontal/vertical alignment in `[0, 1]` |

Layout properties apply only to the containing text object.

```text
tvg {
    v: 1
    z: 300, 300
    d: 5
    style {
        font "heading" {
            n: "Arial"
            s: 24
            i: 0.18
            g: 1.0, 1.2
        }
    }
    scene {
        text "title" {
            d: "Hello ThorVG!"
            u: "heading"
            layout {
                z: 200, 100
                w: 1
                a: 0.5, 0.5
            }
            f: #ffffff
        }
    }
}
```

## Keyframe and Interpolation

Keyframe animation changes supported properties over time using normalized timestamps and interpolation.

### Keyframes

- Animatable properties use a property block containing keyframes declared as `timestamp: values..., interpolator`
- Each keyframe sequence must contain at least two keyframes, starting at `0` or higher and ending at `1 and less than 1`
- Keyframe timestamps must be strictly increasing, unique, and normalized to `[0, 1]`. They are mapped to the containing scene's effective interval (`i`), inherited from its parent if omitted.
- Keyframe values must match the corresponding property's type, component count, and constraints, preserving structural consistency such as fixed path topology and matching color stop counts.
- Static and animated declarations of the same property are mutually exclusive.
- Any violation of these rules, including missing effective scene intervals, is a specification violation.

### Interpolators

| Syntax | Meaning |
| --- | --- |
| `linear` | Linear interpolation (default) |
| `hold` | Preserve the preceding value until the next keyframe |
| `c(x1, y1, x2, y2)` | Cubic Bézier easing |
| `"identifier"` | Named interpolator reference |

- Each interpolator controls the transition from its keyframe to the next keyframe.
- Supported interpolators are `linear` (default), `hold`, `i(x1, y1, x2, y2)`, and named references (`"name"`).
- The text content property (`d`) supports only `hold`, which is its default; any other interpolator is a specification violation.
- The final keyframe must not specify an interpolator.
- Integer properties are interpolated as floating-point values and rounded to the nearest integer. Halfway values are rounded away from zero.
- Interpolated values that exceed a property's valid range due to overshoot are clamped to that range.

```text

tvg {
    v: 1
    z: 300, 300
    d: 5
    style {
        interp "style-interpolator" {
            0.42, 0, 0.58, 1
        }
    }
    scene {
        i: 0, 3
        shape {
            rect {
                p {
                    0: 0, 0   // linear interpolation (default)
                    1: 200, 200
                }
                z {
                    0: 100, 100,
                    1: 200, 200
                }
                r: 5, 5
            }
            path {
                cmds: m, l, c, z
                pts: {
                    0: 10, 20, 100, 200, 10, 20, 30, 40, 50, 60, i(0.42, 0, 0.58, 1)
                    0.5: 10, 20, 100, 200, 10, 20, 30, 40, 50, 60, "style-interpolator"
                    1: 200, 200, 100, 200, 10, 20, 30, 40, 50, 60
                }
            }
            linear "gradient" {
                p: 0, 0, 100, 100
                // A different number of color stops across keyframes
                // is a spec violation
                c {
                    0: {
                        0, 255, 0, 0, 255
                        1, 0, 0, 255, 255
                    }, "style-interpolator"
                    1: {
                        0, 0, 255, 0, 255
                        1, 255, 255, 0, 255
                    }
                }
            }
        }
    }
}
```
```
text {
    // Text content supports only hold interpolation (default)
    d {
        0:        "A"
        0.142857: "B"
        0.285714: "C"
        0.428571: "D"
        0.571429: "E"
        0.714286: "G"
        0.857143: "H"
    }
}
```

> **Draft consistency note:** The source document shows animated geometry properties such as `p*` and `z*` in examples, but not every geometry reference table marks them as animatable. The final animatable-property matrix must be reconciled before freezing the specification.

## Animation

An `animation` block defines playback behavior for a referenced animated resource, including autoplay, audio, looping, and playback segments.

| Property | Key | Type | Example | Notes |
| --- | --- | --- | --- | --- |
| Autoplay | `p` | Boolean | `p: 1` | Default 0 |
| Audio | `m` | Boolean | `m: 1` | Default 0 |
| Loop count | `l` | Integer | `l: 0` | -1 infinite; 0 no repeat; N additional repeats |
| Segment | `s` | Float[2] | `s: 10, 60` | Begin/end |

- An animation's playback duration is constrained by its containing scene's effective interval.
- Playback extending beyond the scene interval is truncated when the scene ends.

```text
tvg {
    v: 1
    z: 300, 300
    d: 5
    asset {
        src "animated-resource" {
            d: "assets/animation.json"
        }
    }
    scene {
        animation "intro" {
            picture {
                u: "animated-resource"
                z: 300, 300
            }
            p: 1
            m: 1
            s: 10, 60
            l: 0
        }
    }
}
```

## State and Transitions (WIP)

A `state` defines a named set of property overrides for a Paint object, allowing its appearance and behavior to vary by active state.

- States inherit the Paint object's default properties and override only explicitly declared values.
- Each state identifier must be unique within its Paint object.
- Only one state can be active per Paint object at a time.
- Transitions are defined through `transition` and `tween` blocks, rather than embedding transition policy into each state.

```text
scene "button" {
    shape "bg" {
        rect {
            p: 0, 0
            z: 100, 40
        }
        f: #808080
        state "hover" {
            f: #4080ff
        }
        state "pressed" {
            f: #2050aa
        }
    }
    transition {
        tween {
            from: "*"
            to: "hover"
            d: 0.3
            c(0.42, 0, 0.58, 1)
        }
        tween {
            from: "hover"
            to: "default"
            d: 0.2
        }
    }
}
```

> **WIP:** State activation, transition resolution, property coverage, and full validation rules require further specification. The example illustrates the draft syntax rather than a finalized runtime contract.

## Media (TBD)

Media support has not yet been specified.

## Events (TBD)

Event declarations and event-dispatch semantics have not yet been specified.

## Validation and Compatibility

A conforming implementation must reject unsupported versions and invalid documents rather than silently reinterpret them. In particular:

- Unknown keywords, invalid property types, malformed values, and out-of-range values are errors.
- Duplicate declarations and mutually exclusive property combinations are errors.
- Unresolved references, incompatible asset types, and cyclic references are errors.
- Scene intervals, keyframe intervals, and property interpolation must follow their declared constraints.
- Rendering and evaluation must remain deterministic for the same document, timestamp, and supported runtime configuration.

The format is designed to remain independent of rendering backend and host platform. Support for a particular image, font, or animated resource remains subject to the capabilities of the ThorVG build and its enabled loaders.
