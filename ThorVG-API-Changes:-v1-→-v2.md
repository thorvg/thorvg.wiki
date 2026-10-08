
| Change | Type | Description |
| --- | --- | --- |
| `LottieAnimation` → `Lottie` | API | Rename only; no behavioral change. |
| Data load `copy` → `ownership` | Concept | Transfer data ownership to the engine. The engine is responsible for releasing the data when it owns it. |
| Promote `LottieAnimation` | Header | https://github.com/thorvg/thorvg/issues/4752 |
| Remove `Fill::~Fill()` | ABI&nbsp;break | Use `_TVG_DECLARE_PUBLIC_BASE()`. |
| Coordinate parameters `(x, y)` → `(Point/Size)` | API&nbsp;break | Improve API consistency by using uniform types. |
| Remove GaussianBlur `border` | API&nbsp;break | Remove the unused parameter. |
