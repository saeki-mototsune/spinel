<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

A program that is not `SP_TU_NO_POLY_RENDER` installs `sp_sym_missing_name`, which inlines `sp_sym_name_handle`, which reaches the frozen-string table of `String#-@` / `#dedup`. So nearly every program compiled the table's lookup, insert and grow, its mark, and the string hash and compare slow paths under them: in a 7-line test (`yield_receiver_builtin_shuffle`) that was 9,400 of 24,500 RTL lines, none of it the program's own.

Two commits:

1. **The frozen-string table's code** (`sp_fstr_dedup`, `sp_fstr_intern`, `sp_fstr_mark`) moves to `lib/sp_string.c`. The lock protocol is the same: look up under the heap lock, build the copy outside it, look up again before inserting.
2. **The Symbol name cache's fill** (`sp_sym_name_handle_in`, `sp_sym_name_cache_mark`) moves beside it. The generated `sp_sym_missing_name` goes from 3,258 RTL lines to 275.

Both tables stay one per generated unit, owned by the header as before (`static sp_fstr_table sp_fstr_tab`, `static sp_sym_name_cache sp_sym_name_tab`) and handed to the archive by pointer. A single shared table would change answers in an extension host: each unit's frozen literals are its table's first entries (`"lit".equal?(-"lit")`), and the Symbol ids the cache is keyed by are each unit's own. The archive code holds no state and reads no per-unit define.

Run time, instructions under cachegrind, master against this branch: `bm_gcbench` 2,954.1M and 2,954.1M; a loop of `-"str#{i}"`, `to_sym` and `Symbol#name` 1,086.6M and 1,084.1M; a String-keyed Hash loop 975.7M and 978.1M (+0.25%, all of it in `_sp_main_body` from identical C: with one user fewer in the unit, cc inlines `sp_String_new_shared` there).

Not moved: `sp_str_hash_miss`, `sp_str_hash_miss_nul` and `sp_str_eq_slow`. Made extern they cost the archive's own callers 0.5% and saved little, since after this change few programs compile them.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`. The generated C is the same on both sides; only `lib/` differs. The programs: `puts 1`, `bm_ao_render`, `bm_binary_trees` and five from `test/`.

| program | master | this branch |
|---|---:|---:|
| `alias_visibility` | 4418 | 3455 (-21.8%) |
| `array_fill_string_alias` | 3544 | 2604 (-26.5%) |
| `bm_ao_render` | 7985 | 7022 (-12.1%) |
| `bm_binary_trees` | 5109 | 4152 (-18.7%) |
| `boolean_string_method_result` | 3538 | 2590 (-26.8%) |
| `boxed_each_with_index_items` | 4942 | 3977 (-19.5%) |
| `puts 1` | 572 | 569 (-0.4%) |
| `yield_receiver_builtin_shuffle` | 2220 | 1203 (-45.8%) |
| **total (8 programs)** | 32328 | 25571 (-20.9%) |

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
