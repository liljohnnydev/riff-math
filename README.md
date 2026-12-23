# riff-math

Small integer helpers for [Riff](https://github.com/liljohnnydev/Riff) 0.1.

Install with `riff add liljohnnydev/riff-math FULL_COMMIT_SHA`, using the full commit hash shown on GitHub.

```riff
import "riff-math"

task main {
    say math_clamp(120, 0, 100)
}
```

Exports `math_min`, `math_max` and `math_clamp`. Clamp rejects inverted bounds with a runtime guard. All parameters and results are signed 64-bit integers.

MIT licensed; see LICENSE.
