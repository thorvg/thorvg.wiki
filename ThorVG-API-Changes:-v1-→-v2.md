| Change | Type | Description |
| --- | --- | --- |
| `LottieAnimation` → `Lottie` | API | Rename only; no behavioral change. |
| data load `copy` → `ownership` | Concept | Transfer data ownership to the engine. The engine is responsible for releasing the data when it owns it. |
| Promote `LottieAnimation` | Header  | https://github.com/thorvg/thorvg/issues/4752 |
| Remove Fill::~Fill() | ABI break | use _TVG_DECLARE_PUBLIC_BASE() |
| coordinates parameters (x, y) -> (Point/Size) | API break | optimal API design with uniform types. |
| GaussianBlur `border` removal | API break | Remove the unused parameter. |