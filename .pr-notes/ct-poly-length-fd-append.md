<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

Two runtime functions that most programs compiled out of line, in two commits:

1. **`sp_poly_length`**: the JSON hook constructor takes its address in every program that is not `SP_TU_NO_POLY_RENDER` / `SP_TU_NO_POLY_VALUES`, so cc emitted all of it (1,543 RTL lines) even in a program that never asks a boxed value its length. The body moves, unchanged, to `lib/sp_poly_cold.c` beside `sp_poly_length_m`. Everything it reads is extern or an inline the cold unit already sees; a user object's `#each` / `#to_a` is reached through the same hooks as before.
2. **`sp_fd_grow`'s outside-payload arm** (malloc, copy, retire, GC accounting) inlined into `sp_fd_append_encoded` in every program that appends to a String (1,526 RTL lines). It becomes `sp_fd_grow_outside` in `lib/sp_string.c`, beside `sp_fd_grow_inline`. The room test, the inline-payload arm and the append itself stay inline.

Run time, instructions under cachegrind, master against this branch: `bm_csv_build` 2,887.0M and 2,877.0M (-0.35%); `bm_json_parse` 506.6M both; a `<<` loop 539.2M and 516.7M (-4.2%); a loop of nothing but boxed `.size` 97.19M and 97.69M (+0.5%, under one instruction a call: the call is no longer a sibling in the same unit).

`sp_stdout_put` was tried and left alone: out of line it costs `puts` 8% on a print-only loop.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`. The generated C is the same on both sides; only `lib/` differs. The programs: `puts 1`, `bm_ao_render`, `bm_binary_trees` and five from `test/`.

| program | master | this branch |
|---|---:|---:|
| `alias_visibility` | 4418 | 4386 (-0.7%) |
| `array_fill_string_alias` | 3544 | 3271 (-7.7%) |
| `bm_ao_render` | 7985 | 7848 (-1.7%) |
| `bm_binary_trees` | 5109 | 4974 (-2.6%) |
| `boolean_string_method_result` | 3538 | 3537 (-0.0%) |
| `boxed_each_with_index_items` | 4942 | 4855 (-1.7%) |
| `puts 1` | 572 | 571 (-0.0%) |
| `yield_receiver_builtin_shuffle` | 2220 | 2114 (-4.8%) |
| **total (8 programs)** | 32328 | 31556 (-2.4%) |

## `make gate` (on this branch merged with current master)

```
GATE_PLACEHOLDER
```

- [x] No new tests: the change is to `lib/` alone; the compiler and the generated C do not change
- [x] Values past 2^31: none
- [x] optcarrot's generated C: unchanged
- [ ] Depends on: none

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01ScPEgj5GRr6rwRLD7oscxj
