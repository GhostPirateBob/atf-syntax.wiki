| Rule | Default | What it catches |
|---|---|---|
| `syntax` | error | A syntax error (see [Error Codes](Error-Codes)). |
| `too-deep` | warning | Nested more than 128 levels deep; the format isn't checked. |
| `unknown-function` | error | Function not in WACUP's function table. |
| `removed-function` | error | Documented but not callable: `$and`, `$greater`, `$fill`. |
| `dialect-function` | error | Function that only exists in the other dialect. |
| `arity-strict` | error | Wrong argument count for `$if`, `$if2`, `$ifgreater`, `$iflonger`, `$IfStrEqual*`. |
| `arity-min` / `arity-max` | warning | Too few / too many arguments; the function silently outputs nothing. |
| `too-many-args` | warning | More than 16 arguments; WACUP ignores the rest. |
| `empty-number` | warning | Empty numeric argument such as `$left(%artist%,)`, which counts as 0. |
| `replace-empty-search` | error | `$replace(%album%,,)`: an empty search string. **WACUP freezes.** |
| `replace-search-may-be-empty` | warning | A `$replace` search made only of fields or calls, e.g. `$replace(%title%,%artist%,)`; it freezes WACUP on any track where it is empty. |
| `negative-count` | error | `$tab(-1)` or `$directory(%filename%,-1)`. **WACUP freezes.** |
| `always-true-condition` | warning | WACUP: `$if($strstr(…),…)` and similar always take the first branch (`$strstr` returns `"0"`, not empty). |
| `always-false-condition` | warning | Winamp 5: a condition with no `%field%` always takes the else branch. |
| `get-before-put` | warning | `$get(x)` before any `$puts`/`$put` sets `x`. |
| `unknown-field` | hint | Field not known to WACUP; input plugins may still provide it. |
| `cond-without-field` | hint | `[…]` containing no `%field%`, so it never shows. |
