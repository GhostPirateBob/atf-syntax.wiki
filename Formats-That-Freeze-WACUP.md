Some formats are valid but never finish evaluating, so WACUP stops responding and its crash reporter writes a report. The extension reports these as errors, and **Copy Format as Single Line** warns before you paste one:

- **`$replace` with an empty search**: an empty search matches without moving forward, so the loop never ends. Wrapping the call in `$if()` doesn't help, because ATF evaluates every argument before calling the function. Give a search that might be empty some literal text or a fallback such as `$if2(%artist%,¤)`.
- **A negative count for `$tab` or `$directory`**: they count down to zero with no check for negatives, so `-1` loops about 4 billion times. (`$repeat` and the `$path*` functions ignore negative counts.)

Winamp 5's title formatting has the same loops.
