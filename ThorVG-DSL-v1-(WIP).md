## Principles

| Principle | Description | Priority |
|---|---|---|
| **API Alignment** | Closely align with ThorVG's API, object model, and property definitions. | Critical |
| **AI Friendly** | Provide predictable, consistent syntax that is easy for AI to generate, interpret, and modify. | Critical |
| **Text Efficiency** | Minimize file size and token usage through compact keywords and concise syntax. | Critical |
| **Simplicity** | Keep the grammar minimal, intuitive, and easy to parse, with few exceptions. | Critical |
| **Strict Validation** | Reject unknown keywords, invalid value types, out-of-range values, duplicate properties, and conflicting declarations with explicit errors. Never silently ignore or reinterpret invalid input. | Critical |
| **Hybrid Syntax** | Use braces `{}` to define hierarchical blocks and line breaks to terminate property declarations, eliminating the need for semicolons and indentation-based parsing. | Critical |
| **Hierarchical ID Uniqueness** | Require unique IDs among sibling objects while allowing identical IDs across different parent scopes. IDs are optional, and duplicates within the same scope must produce explicit errors. | High |
| **Determinism** | Ensure identical inputs consistently produce the same scene graph. | High |
| **Runtime Efficiency** | Minimize parsing overhead, memory consumption, and scene construction costs. | High |
| **Extensibility** | Support future capabilities such as animation, effects, and interaction without breaking existing syntax. | High |
| **Portability** | Remain platform-independent and compatible with all ThorVG rendering backends. | High |

## Example
```
tvg {
    v: 1     // dsl version
    scene {
        id: "main"
        fr: 0, 120   //begin, end frames
        o: 255   // opacity [0 - 255]
        scene {
            id: "group"
            p: 100, 100  // position
            r: 30   // rotate
            shape {
                id: "custom"
                path {
                    m, 0, 0   // moveTo
                    l, 100, 0    //lineTo
                    l, 50, 100   //lineTo
                    c, 30, 10, 40, 30, 100, 20  //cubicTo
                    c         // close  
                }
                f: #ff3243      // fill
            }
        }
    }
}
```

## Formats
### Paint

| API | Keyword | Value Type | Example | Note |
|---|---|---|---|---|
| `id` | `id` | String / Integer | `id: "box"` | |
| `visible()` | `v` | Boolean (0/1) | `v: 1` | |
| `translate()` | `p` | Float[2] | `p: 100, 200` | |
| `rotate()` | `r` | Float | `r: 45` | |
| `scale()` | `s` | Float | `s: 1.5` | |
| `transform()` | `t` | Matrix | `t: 1, 0, 0, 0, 1, 0, 0, 0, 1` | |
| `opacity()` | `o` | Integer (0–255) | `o: 255` | |
| `blend()` | `b` | Integer | `b: 1` | See `BlendMethod` |
| `clip()` | `clip` | Path / Reference | `clip { ... }` |
| `mask()` | `mask` | Paint / Reference | `mask { ... }` |

```
tvg {
    v: 1
    shape {
        id: "paint"
        v: 1
        p: 100, 200
        r: 45
        s: 1.5
        o: 128
        b: 1  // multiply
    }
    shape {
        id: "transformed"
        t: 1, 0, 100, 0, 1, 200, 0, 0, 1
    }
}
```
### Scene
| API | Keyword | Value Type | Example | Note |
|---|---|---|---|---|
| DSL Extension | `fr` | Float[2] | `fr: 0, 120` | frame begin, end |
| `add(Paint*)` | Child Block | Paint | `rect { ... }` | |
| `add(SceneEffect, ...)` | `effect` | Effect Block | `effect { ... }` | |

### Effect
| ThorVG API | DSL Keyword | Properties | Example | Note |
|---|---|---|---|---|
| `GaussianBlur` | `blur` | `s`, `d`, `q` | `s: 5` | see `SceneEffect` |
| `DropShadow` | `shadow` | `c`, `a`, `d`, `s`, `q` | `c: #00000080` | see `SceneEffect` |
| `Fill` | `fill` | `c` | `c: #ff3344` | see `SceneEffect` |
| `Tint` | `tint` | `b`, `w`, `i` | `i: 50` | see `SceneEffect` |
| `Tritone` | `tritone` | `s`, `m`, `h`, `b` | `b: 128` | see `SceneEffect` |
| `MotionBlur` | `motion` | `d`, `a`, `q` | `d: 20` | see `SceneEffect` |
```
tvg {
    v: 1
    scene {
        id: "main"
        f: 0, 120
        p: 100, 200
        o: 255
        scene {
            id: "group"
            p: 50, 50
            r: 30
            circle {
                id: "ball"
                p: 100, 100
                f: #ff3344
            }
        }
        effect {
            blur {
                s: 5       // Sigma (>= 0)
                d: 0       // Direction (0: both, 1: horizontal, 2: vertical)
                q: 100     // Quality (0–100)
            }
            shadow {
                c: #00000080  // Color (RGBA)
                a: 45         // Angle (0–360 degrees)
                d: 10         // Distance
                s: 5          // Blur sigma (> 0)
                q: 100        // Quality (0–100)
            }
        }
    }
}
```