<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

Every program that uses Symbols emitted its own copy of the interner: the static-name probe, the dynamic pool's find and add, both grows, and the pool's marker, about 1,700-2,100 RTL lines whether or not it ever mints a Symbol at run time. That code now lives in `lib/sp_cold.c` (`sp_dsym_intern`, `sp_dsym_mark`) and works on a table the unit owns, `sp_DsymTab`: the unit's static names, their hash table and count, and the pool.

The table stays one per unit, since each unit of an extension host has its own ids. The threaded variant's memory ordering (acquire loads in the lookup, release stores to publish, the add's lock with the search repeated under it, old index blocks kept) is the `-DSP_THREADS` archive's, which a threaded program links; the mutex is a field of the table. `sp_sym_to_s` stays in the unit as it was. The runtime's callers reach the interner through the same hooks (`sp_sym_intern_n_fn`, `sp_json_sym_intern_fn`), which still point at the unit's functions.

Also: `src/csplit.c` drops the three names that no longer exist from its "sym" family, and `gc-none-test` checks for `sp_dsym_mark` where it checked for `sp_mark_dyn_syms`.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`; master's compiler and `lib/` against this branch's.

| program | master | this branch |
|---|---:|---:|
| `puts 1` | 571 | 572 (+0.0%, it emits no symbol runtime) |
| `yield_receiver_builtin_shuffle` | 2221 | 2069 (-6.8%) |
| a program with 400 static Symbols | 2473 | 2294 (-7.2%) |
| a threaded `to_sym` program | 3533 | 3354 (-5.1%) |
| `alias_visibility` | 4418 | 4237 (-4.1%) |
| `bm_binary_trees` | 5109 | 4938 (-3.3%) |
| `bm_ao_render` | 7985 | 7834 (-1.9%) |

## Run time

Instructions under cachegrind, master against this branch. Interning is one call further away, and the table's mask and count are fields where they were constants:

| program | master | this branch |
|---|---:|---:|
| 1e6 `String#to_sym` over 200k names (both grows) and `to_s` back | 2,082.2M | 2,090.3M (+0.39%) |
| `JSON.parse(s, symbolize_names: true)` x 100k, nothing else | 846.3M | 856.2M (+1.17%) |
| `bm_json_parse` | 506.56M | 506.56M |
| a Symbol-keyed Hash loop with `to_sym` | 1,154.3M | 1,155.8M (+0.13%) |
| `bm_hash_delete` | 11,830.9M | 11,830.9M |
| `bm_gcbench` | 2,954.1M | 2,954.1M |
| optcarrot (checksum 59662) | 2,440.3M | 2,441.6M (+0.05%) |

The +1.17% is the hop through the unit's one-line `sp_sym_intern_n` on the way from the runtime's hook to the archive; handing the hook the table would remove it, at the cost of changing the hook's signature in `sp_marshal`, `sp_cext_bridge`, `sp_cold` and `sp_poly_cold`. Say if you would rather have that.

## `make gate` (on this branch merged with current master)

```
GATE_PLACEHOLDER
```

- [x] No new tests: the Symbol tests are the corpus's own; `mk/test.mk`'s `gc-none-test` follows the marker's new name
- [x] Values past 2^31: none
- [x] optcarrot's generated C: changed in the symbol preamble only; checksum 59662, instructions +0.05% (above)
- [ ] Depends on: none

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01ScPEgj5GRr6rwRLD7oscxj
