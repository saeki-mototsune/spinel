<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

Two pieces of the exception runtime that every program compiled again, in two commits:

1. **`sp_exc_take_backtrace`** was inlined into every generated rescue site that binds the exception and into `sp_at_exit_begin`, so every program compiled its ~670 RTL lines at least once. It reads and writes only archive-owned state (`sp_bt_buf`, `sp_raise_last_site`, the exception), so it moves to `lib/sp_exc.c` unchanged and the header declares it. It keeps its name, and it never captures a backtrace (the raise does), so a `--debug` backtrace has no new frame.
2. **The exception, break and proc-home markers** (`sp_mark_in_flight_exceptions`, `sp_mark_brk_vals`, `sp_mark_proc_homes`, and `sp_exc_clear_above_window`, which the threaded publish still calls) were static inline in the header and made up about 900 of `sp_re_mark_globals`'s 1,312 RTL lines. Everything they walk is owned by `lib/sp_exc.c`, so they move there beside it. `sp_re_mark_globals` itself is unchanged: the `SP_GLB_PHASE` names and their order are what they were. The at_exit table's marker and the marks of the header's own statics stay in the header.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`; the generated C is the same on both sides; only `lib/` differs.

| program | master | this branch |
|---|---:|---:|
| `puts 1` | 572 | 435 (-23.9%) |
| `yield_receiver_builtin_shuffle` | 2220 | 2095 (-5.6%) |
| `alias_visibility` | 4418 | 4262 (-3.5%) |
| `bm_binary_trees` | 5109 | 4978 (-2.6%) |
| `bm_ao_render` | 7985 | 7848 (-1.7%) |
| `main_body_split` (52 `rescue => e`) | 17111 | 16992 (-0.7%) |

## Run time

Instructions under cachegrind, master against this branch: `bm_gcbench` 2,954.1M and 2,955.0M (+0.03%); `bm_binary_trees` 29.75M and 29.92M; a loop that raises and rescues with a binding 1e6 times 3,466.9M and 3,487.1M (+0.58%). After the first commit alone that loop is +0.03% (one call per rescue). The rest comes with the second: compiled at `-O2` in the archive, `sp_exc_clear_above_window`'s two clearing loops become `memset` calls, once per collection, which cachegrind counts higher than the inlined loops it replaced for the same bytes cleared; wall time did not move in three runs each.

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
