# Paint Catalog Data (v1.0.0)

Static JSON paint color reference catalog powering [Paint Color Matcher](https://paintcolormatcher.org/).

## Coverage (14,134 shades across 5 North American brands)

| Brand | File | Shades | `hex_source` | `lrv_source` |
| :--- | :--- | ---: | :--- | :--- |
| Sherwin-Williams | `sw.json` | 1,526 | `official` | `estimated` (CIE Y; audited subset `official`) |
| Benjamin Moore | `bm.json` | 4,099 | `official` | `estimated` (CIE Y; audited subset `official`) |
| Behr | `behr.json` | 4,657 | `visual` (`PR-W15`: `official`) | `estimated` (`PR-W15`, `720C-3`: `official`) |
| PPG | `ppg.json` | 2,088 | `official` | `estimated` (CIE Y; audited subset `official`) |
| Valspar | `valspar.json` | 1,764 | `visual` | `estimated` |

## Row Schema

Each brand JSON file is an array of 8-element tuples:

```json
["code", "name", "hex", lrv, "family", "lrv_source", "hex_source", "status"]
```

- `lrv_source`: `"official"` | `"estimated"`
- `hex_source`: `"official"` | `"visual"`
- `status`: `"active"` | `"discontinued"`

## Sources & Notice

Compiled from open community paint color datasets (`jpederson/colornerd`, `wesbos/benjamin-moore-css`) with deduplication, normalization, and brand-site verification audits. Brand names and color names belong to their respective owners and are provided for color-matching reference only.
