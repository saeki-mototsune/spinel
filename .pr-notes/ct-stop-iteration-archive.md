<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

`sp_raise_stop_iteration` was defined in `spinel_rt.h` as a plain external function, so every program compiled its own copy whether or not it ever calls `#next`: about a tenth of cc's work on `puts 1`. It reads nothing a program defines (the exception constructor, the reopened-`initialize` hook, the pending slot and `sp_raise_cls` are all in `lib/sp_exc.c` already), so the body now lives there beside `sp_raise_cls` and the header declares it. An extension host saw only the declaration before and still does.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`. The generated C is the same on both sides; only `lib/` differs. The programs: `puts 1`, `bm_ao_render`, `bm_binary_trees` and five from `test/`.

| program | master | this branch |
|---|---:|---:|
| `alias_visibility` | 4418 | 4352 (-1.5%) |
| `array_fill_string_alias` | 3544 | 3491 (-1.5%) |
| `bm_ao_render` | 7985 | 7931 (-0.7%) |
| `bm_binary_trees` | 5109 | 5061 (-0.9%) |
| `boolean_string_method_result` | 3538 | 3484 (-1.6%) |
| `boxed_each_with_index_items` | 4942 | 4887 (-1.1%) |
| `puts 1` | 572 | 513 (-10.2%) |
| `yield_receiver_builtin_shuffle` | 2220 | 2167 (-2.4%) |
| **total (8 programs)** | 32328 | 31887 (-1.4%) |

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
