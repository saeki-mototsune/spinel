<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

Every program installs `sp_at_exit_run`, so cc compiled the whole drain (the per-hook protect frame, the landing that prints a hook's error, the finalizer run) again for each program, though it runs once at exit. The drain now lives in `lib/sp_exc.c` as `sp_at_exit_drain`, beside the handler stacks it arms.

The hook table stays where it is: it is `static` in the header, one per unit (an extension host can hold several), and its lock follows the program's `SP_THREADS`. `sp_at_exit_run` is now a one-line wrapper that hands the drain the unit's own pop (`sp_at_exit_pop`, the old lock / pop / unlock) and the per-hook start (`sp_at_exit_begin`), so no state is duplicated or made extern. `sp_backtrace_captured`, which the landing reads and which uses only archive state, moves to `lib/sp_exc.c` with it.

The drain is now a named external frame, so `sp_bt_is_runtime` skips `at_exit_` frames: a `--debug` backtrace through a hook is byte for byte what it was (checked on the 78 tests that mention `at_exit`, stdout, stderr and status, baseline against this branch).

What is left per program is `sp_at_exit_begin` with the `sp_exc_take_backtrace` it inlines (about as much again); that is a separate change, since it touches the rescue path.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`. The generated C is the same on both sides; only `lib/` differs. The programs: `puts 1`, `bm_ao_render`, `bm_binary_trees` and five from `test/`.

| program | master | this branch |
|---|---:|---:|
| `alias_visibility` | 4418 | 4337 (-1.8%) |
| `array_fill_string_alias` | 3544 | 3478 (-1.9%) |
| `bm_ao_render` | 7985 | 7919 (-0.8%) |
| `bm_binary_trees` | 5109 | 5051 (-1.1%) |
| `boolean_string_method_result` | 3538 | 3469 (-2.0%) |
| `boxed_each_with_index_items` | 4942 | 4890 (-1.1%) |
| `puts 1` | 572 | 503 (-12.0%) |
| `yield_receiver_builtin_shuffle` | 2220 | 2154 (-3.0%) |
| **total (8 programs)** | 32328 | 31800 (-1.6%) |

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
