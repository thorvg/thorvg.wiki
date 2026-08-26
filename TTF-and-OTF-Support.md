ThorVG provides a lightweight SFNT font reader focused on converting Unicode code points into vector glyph outlines. The implementation currently prioritizes commonly used font features and practical rendering requirements, while broader OpenType specification coverage remains an ongoing effort. It is not yet a complete OpenType shaping engine.

The next tables describe the implementation in `src/loaders/sfnt`. Successful font loading does not guarantee correct rendering when a font relies on an unsupported outline operator, composite transform, shaping table, or variation feature.

Support is determined by the SFNT signature and internal tables, not only by the file extension.

## Support Levels

| Symbol | Meaning |
|---|---|
| ✅ | Supported |
| ⚠️ | Partially supported or subject to limitations |
| ❌ | Not supported |

## Font Formats

### TTF

| Format | Support | Notes |
|---|:---:|---|
| SFNT `0x00010000` | ✅ | TrueType outlines |
| SFNT `true` | ✅ | Legacy Apple TrueType signature |
| TrueType `glyf` outlines | ✅ | Requires `glyf` and `loca` |
| TrueType Collection (`.ttc`) | ❌ | `ttcf` container is not recognized |
| WOFF | ❌ | No WOFF container decoder |
| WOFF2 | ❌ | No WOFF2 container decoder |

### OTF

| Format | Support | Notes |
|---|:---:|---|
| SFNT `OTTO` | ✅ | OpenType with CFF outlines |
| CFF 1 outlines | ✅ | Requires the `CFF ` table |
| CFF2 outlines | ❌ | Explicitly rejected as unsupported |
| OpenType Collection (`.otc`) | ❌ | `ttcf` container is not recognized |
| WOFF | ❌ | No WOFF container decoder |
| WOFF2 | ❌ | No WOFF2 container decoder |
| Type 1 PFB/PFA | ❌ | Only SFNT containers are accepted |

## SFNT Table Support

TTF and OTF share the same SFNT container structure. The primary difference is
the glyph outline format:

- TrueType fonts use `glyf` and `loca`.
- CFF-based OpenType fonts use `CFF `.
- OpenType layout tables such as `GSUB`, `GPOS`, and `GDEF` are independent of
  the glyph outline format.

| Table or feature | Support | Scope | Notes |
|---|:---:|---|---|
| `head` | ✅ | Common | Reads `unitsPerEm` and `indexToLocFormat` |
| `hhea` | ✅ | Common | Reads ascent, descent, line gap, and horizontal metric count |
| `hmtx` | ✅ | Common | Reads advance width and left side bearing |
| `maxp` | ✅ | Common | Reads glyph count and limits TrueType composite depth |
| `cmap` | ⚠️ | Common | Supports selected Unicode formats only |
| `loca` | ✅ | TrueType outlines | Supports short and long glyph offsets |
| `glyf` | ⚠️ | TrueType outlines | Supports simple glyphs and limited composite glyphs |
| `CFF ` | ⚠️ | CFF outlines | Supports a subset of CFF 1 and Type 2 CharStrings |
| `CFF2` | ❌ | CFF outlines | Explicitly rejected as unsupported |
| `kern` | ⚠️ | TrueType layout | Supports legacy version 0, subtable format 0 only |
| `name` | ❌ | Metadata | Font naming records are not interpreted |
| `OS/2` | ❌ | Metadata and metrics | Typographic metrics, weight, width, and style metadata are ignored |
| `post` | ❌ | Metadata | Glyph names and PostScript metrics are ignored |
| `vhea` / `vmtx` | ❌ | Vertical layout | Vertical metrics are not supported |
| `GSUB` | ❌ | OpenType Layout | Glyph substitution, ligatures, and complex-script shaping are not implemented |
| `GPOS` | ❌ | OpenType Layout | OpenType positioning, modern kerning, and mark positioning are not implemented |
| `GDEF` | ❌ | OpenType Layout | Glyph classes and mark attachment data are not interpreted |
| `BASE` | ❌ | OpenType Layout | Baseline data is not interpreted |
| `JSTF` | ❌ | OpenType Layout | Justification data is not interpreted |
| `fvar` / `avar` | ❌ | Variable fonts | Variation axes are not supported |
| `gvar` | ❌ | TrueType variations | TrueType glyph variations are not supported |
| `HVAR` / `VVAR` / `MVAR` | ❌ | Variable fonts | Variable metric adjustments are not supported |
| `STAT` | ❌ | Variable-font metadata | Style attributes are not interpreted |
| `COLR` / `CPAL` | ❌ | Color fonts | Layered color glyphs are not supported |
| `CBDT` / `CBLC` | ❌ | Bitmap fonts | Embedded bitmap glyphs are not supported |
| `EBDT` / `EBLC` | ❌ | Bitmap fonts | Legacy embedded bitmap glyphs are not supported |
| `sbix` | ❌ | Bitmap fonts | Apple bitmap glyphs are not supported |
| `SVG ` | ❌ | Color fonts | Embedded SVG glyphs are not supported |

### Required Tables

The common SFNT reader requires:

- `head`
- `hhea`
- `hmtx`
- `maxp`
- `cmap`

The selected outline reader additionally requires:

| Outline type | Required tables |
|---|---|
| TrueType outlines | `glyf` and `loca` |
| CFF 1 outlines | `CFF ` |

### Notes

The SFNT reader focuses on Unicode-to-glyph mapping, horizontal metrics, and
vector outline extraction. It does not provide a complete OpenType shaping
engine.

Unsupported OpenType Layout tables do not prevent basic glyph rendering.
However, fonts that depend on ligatures, contextual substitutions, mark
positioning, complex-script shaping, or GPOS kerning will not be laid out
correctly.



## Unicode Character Mapping

| `cmap` feature | Status | Notes |
|---|:---:|---|
| Format 4 | ✅ | Unicode BMP, U+0000 through U+FFFF |
| Format 6 | ✅ | Trimmed Unicode BMP range |
| Format 12 | ✅ | Full 32-bit Unicode repertoire |
| Format 13 | ❌ | A helper exists, but it is not dispatched |
| Format 0 | ❌ | Not supported |
| Format 2 | ❌ | Not supported |
| Format 8 | ❌ | Not supported |
| Format 10 | ❌ | Not supported |
| Format 14 | ❌ | Unicode variation sequences are not supported |
| Unicode platform `(0, 4)` | ✅ | Format 12 |
| Windows `(3, 10)` | ✅ | Format 12 |
| Unicode BMP `(0, 3)` | ✅ | Format 4 or 6 |
| Windows Unicode BMP `(3, 1)` | ✅ | Format 4 or 6 |
| Windows Symbol `(3, 0)` | ❌ | Not selected |
| Variation selectors | ❌ | Requires `cmap` format 14 |

A selected format 12 subtable does not fall back to another `cmap` subtable
when the requested code point is unavailable.

## TrueType Outlines

| Feature | Status | Notes |
|---|:---:|---|
| Simple glyph contours | ✅ | Supports on-curve and off-curve points |
| Compressed coordinate deltas | ✅ | Supports byte and word deltas |
| Repeated flags | ✅ | Supports `REPEAT_FLAG` |
| Quadratic Bézier outlines | ✅ | Converted internally to cubic Bézier paths |
| Empty glyphs | ✅ | Glyphs may have metrics without an outline |
| Composite glyph recursion | ✅ | Uses `maxComponentDepth`, with a default of 16 |
| Composite XY translation | ✅ | Supports byte and word component offsets |
| Parent-point alignment | ❌ | Components using point matching are placed at `(0, 0)` |
| Uniform component scale | ❌ | The value is consumed but not applied |
| Independent X/Y scale | ❌ | Values are consumed but not applied |
| Rotation, skew, and 2×2 transforms | ❌ | Transform values are consumed but not applied |
| Composite glyph instructions | ❌ | Instructions are not executed |
| TrueType hinting | ❌ | Glyph instructions are skipped |
| `fpgm`, `prep`, and `cvt ` | ❌ | No TrueType bytecode interpreter |

Simple TrueType fonts are generally supported. Composite glyphs that depend on
scaling, rotation, skew, or point-to-point alignment may load successfully but
produce incorrect outlines.

## TrueType Kerning

| Feature | Status | Notes |
|---|:---:|---|
| Legacy `kern` table version 0 | ✅ | Other table versions are rejected |
| `kern` subtable format 0 | ✅ | Pair-based kerning |
| Horizontal kerning | ✅ | Applied to the horizontal offset |
| Cross-stream kerning | ✅ | Applied to the vertical offset |
| Minimum kerning | ❌ | Subtables with the minimum flag are ignored |
| `kern` formats 1, 2, and 3 | ❌ | Only format 0 is implemented |
| GPOS kerning | ❌ | No GPOS parser |
| OTF/CFF kerning | ❌ | OTF positioning is not implemented |

## CFF 1 Support

| CFF feature | Status | Notes |
|---|:---:|---|
| CFF 1 header | ✅ | Basic header parsing |
| CFF INDEX structures | ✅ | Used for dictionaries, strings, and CharStrings |
| Top DICT `CharStrings` | ✅ | Locates the glyph CharString INDEX |
| Private DICT `Subrs` | ✅ | Supports local subroutines |
| Global Subrs | ✅ | Supports standard CFF subroutine bias |
| `callsubr` / `callgsubr` | ✅ | Supports local and global subroutine calls |
| Subroutine nesting | ⚠️ | Limited to 10 levels |
| CID-keyed CFF | ⚠️ | Limited `FDArray` and `FDSelect` support |
| FDSelect format 0 | ✅ | One font dictionary index per glyph |
| FDSelect format 3 | ✅ | Range-based selection |
| Other FDSelect formats | ❌ | Not implemented |
| CFF charset and encoding | — | Glyph selection uses the SFNT `cmap` table |
| CFF2 | ❌ | Explicitly unsupported |
| CFF variation data | ❌ | Not supported |
| Multiple Master operators | ❌ | Not supported |

## Type 2 CharString Operators

### Drawing Operators

| Operator | Status |
|---|:---:|
| `vmoveto` | ✅ |
| `rmoveto` | ✅ |
| `hmoveto` | ✅ |
| `rlineto` | ✅ |
| `hlineto` | ✅ |
| `vlineto` | ✅ |
| `rrcurveto` | ✅ |
| `rcurveline` | ✅ |
| `rlinecurve` | ✅ |
| `vvcurveto` | ✅ |
| `hhcurveto` | ✅ |
| `vhcurveto` | ✅ |
| `hvcurveto` | ✅ |
| `endchar` | ⚠️ |

`endchar` closes the current ThorVG path. Deprecated `endchar` operands used for
accent composition are not interpreted.

### Subroutine Operators

| Operator | Status |
|---|:---:|
| `callsubr` | ✅ |
| `callgsubr` | ✅ |
| `return` | ✅ |

### Hinting Operators

| Operator | Status | Notes |
|---|:---:|---|
| `hstem` | ⚠️ | Stem count is tracked, but hinting is not applied |
| `vstem` | ⚠️ | Stem count is tracked, but hinting is not applied |
| `hstemhm` | ⚠️ | Stem count is tracked, but hinting is not applied |
| `vstemhm` | ⚠️ | Stem count is tracked, but hinting is not applied |
| `hintmask` | ⚠️ | Mask bytes are consumed, but hinting is not applied |
| `cntrmask` | ⚠️ | Mask bytes are consumed, but hinting is not applied |

### Escaped Operators

| Operator group | Status | Notes |
|---|:---:|---|
| `hflex` | ❌ | Escaped operator is skipped |
| `flex` | ❌ | Escaped operator is skipped |
| `hflex1` | ❌ | Escaped operator is skipped |
| `flex1` | ❌ | Escaped operator is skipped |
| Arithmetic operators | ❌ | `add`, `sub`, `div`, `mul`, etc. |
| Logical operators | ❌ | `and`, `or`, `not`, `eq`, etc. |
| Stack operators | ❌ | `drop`, `dup`, `exch`, `index`, `roll`, etc. |
| Conditional operators | ❌ | `ifelse` |
| Transient array operators | ❌ | `put`, `get` |
| Random operator | ❌ | `random` |
| Other `12 xx` operators | ❌ | Operands are cleared and the operator is skipped |

Fonts that use escaped flex or stack operators may load successfully but produce
missing or malformed outlines.

## Text Layout

| Feature | Status | Notes |
|---|:---:|---|
| UTF-8 decoding | ✅ | Supports one- through four-byte sequences |
| Unicode code point to glyph mapping | ⚠️ | Limited to the supported `cmap` formats |
| Horizontal advance | ✅ | Uses `hmtx` metrics |
| Line breaks | ✅ | Supports newline characters |
| Character wrapping | ✅ | Supported by the ThorVG text layout layer |
| Word wrapping | ✅ | Supported by the ThorVG text layout layer |
| Horizontal and vertical alignment | ✅ | Applied by the ThorVG text layout layer |
| Custom character and line spacing | ✅ | Supported |
| Legacy TTF pair kerning | ⚠️ | `kern` format 0 only |
| Ligatures | ❌ | Requires GSUB |
| Contextual substitutions | ❌ | Requires GSUB |
| Arabic and Indic shaping | ❌ | No script shaping engine |
| Combining-mark positioning | ❌ | Requires GPOS |
| Bidirectional text | ❌ | No Unicode bidi processing |
| Vertical writing | ❌ | No vertical metrics or vertical layout |
| Language-specific shaping | ❌ | Script and language systems are not interpreted |
| Font fallback | ❌ | Not handled by the SFNT reader |
| Hinting | ❌ | Outlines are rendered without font hinting |
| Variable fonts | ❌ | Variation axes are not evaluated |
| Color fonts | ❌ | Color and bitmap glyph tables are ignored |