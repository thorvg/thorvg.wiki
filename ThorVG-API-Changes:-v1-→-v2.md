| Change | Type | Description |
| --- | --- | --- |
| `LottieAnimation` → `Lottie` | <nobr>API</nobr> | Rename only; no behavioral change. |
| data load `copy` → `ownership` | <nobr>Concept</nobr> | Transfer data ownership to the engine. The engine is responsible for releasing the data when it owns it. |
| Promote `LottieAnimation` | <nobr>Header</nobr>  | https://github.com/thorvg/thorvg/issues/4752 |
| Remove Fill::~Fill() | <nobr>ABI break</nobr> | use _TVG_DECLARE_PUBLIC_BASE() |
| coordinates parameters (x, y) -> (Point/Size) | <nobr>API break</nobr> | optimal API design with uniform types. |
| GaussianBlur `border` removal | <nobr>API break</nobr> | Remove the unused parameter. |