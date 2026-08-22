# @chuks/qr

A pure-Chuks QR code generator. No native dependency, no FFI: the encoder is written
entirely in Chuks and produces identical output on the VM and the AOT compiler.

It covers byte mode for versions 1 through 10 (plenty for URLs and short text), all four
error-correction levels (L, M, Q, H), Reed-Solomon ECC with block interleaving, and the
full 8-pattern mask selection with penalty scoring. Output is verified module-for-module
against a reference encoder across every version, level, and mask.

## Install

```
chuks add @chuks/qr
```

## Usage

```chuks
import { terminal, matrix, svg } from "pkg/@chuks/qr"

// A scannable QR straight to the terminal (colours forced so it reads on any theme):
print(terminal("chuks://192.168.1.195:7799"))

// The raw module matrix (1 = dark, 0 = light) for your own rendering:
const m: [][]int = matrix("hello")
print(string(m.length) + "x" + string(m.length))

// An SVG string, 8 px per module:
const doc: string = svg("https://cleset.studio", 8)
```

## API

| Function                          | Returns   | Description                                                                                             |
| --------------------------------- | --------- | ------------------------------------------------------------------------------------------------------- |
| `matrix(text)`                    | `[][]int` | Module matrix at EC level M, smallest fitting version, best mask. `1` is dark, `0` is light.            |
| `matrixEc(text, level)`           | `[][]int` | Same, at an explicit EC level: `"L"`, `"M"`, `"Q"`, or `"H"`.                                           |
| `matrixMasked(text, level, mask)` | `[][]int` | Same, forcing a specific mask pattern `0`-`7` instead of the automatic choice. Mostly for testing.      |
| `terminal(text)`                  | `string`  | A scannable QR for the terminal (half-block rows, forced black/white, 2-module quiet zone), EC level M. |
| `terminalEc(text, level)`         | `string`  | Terminal QR at an explicit EC level.                                                                    |
| `svg(text, scale)`                | `string`  | A self-contained SVG document, `scale` pixels per module, 4-module quiet zone.                          |

Higher EC levels survive more damage but need a larger code for the same text: `L` recovers
about 7% of the code, `M` about 15%, `Q` about 25%, `H` about 30%.

If the text does not fit in versions 1 through 10 at the requested level, the `matrix*`
functions return an empty matrix and the render functions return an empty string.

## Notes

The encoder is deterministic: for a given text, level, and version it always picks the same
version (the smallest that fits) and the same mask (the one that minimises the QR penalty
score), so its output is reproducible and matches reference encoders.

## License

MIT
