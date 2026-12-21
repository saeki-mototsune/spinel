## What this changes

Every program with a class compiled the default `#inspect` walk again: the generated `sp_obj_inspect_sw` inlined `sp_insp_walk_row`, `sp_insp_value` and `sp_insp_set`, generic code over the program's ivar rows, and with them an out-of-line copy of `sp_String_append` that the cold walk would not inline. The walk now lives in `lib/sp_poly_cold.c`; the row types and the `SP_INSP_SET_*` numbers are in `lib/sp_inspect.h`.

The program keeps what is its own: the rows, the pool, `sp_insp_tab`, the `sp_insp_fn_N` kind functions, the `sp_insp_walk` lookup and `sp_obj_inspect_sw` with its `sp_display_override` dispatch and per-class cases. It hands the walk a per-unit `static const sp_insp_unit`, so each unit of an extension host walks its own tables. The descriptor's pointers to `sp_poly_inspect`, `sp_ObjPtrArray_inspect` and the computed-ivar readers are set only where the old generated walk referenced them, so a program that never needed one does not link it: text grows 1 to 3.3 KB a binary. The recursion guard, the rooting, the order of operations and the `#<Name:0x... >` text are the same.

Fluxpinel's users (`fluxpinel/src/object.c` under `FX_KERNEL_IVARS`, `fluxpinel/tools/ivar_gen.rb`) keep working: `sp_insp_set` is an extern of the same signature, the types come from the header, and the emitted table format is unchanged. `make fluxpinel` and `make -C fluxpinel host` build.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`; master (62aa9bf25) against this branch.

| program | master | this branch |
|---|---:|---:|
| `puts 1` | 435 | 435 (+0.0%) |
| `yield_receiver_builtin_shuffle` | 2095 | 2096 (+0.0%) |
| `array_fill_string_alias` | 3427 | 3427 (+0.0%) |
| `alias_visibility` | 4261 | 4009 (-5.9%) |
| `bm_binary_trees` | 4978 | 4753 (-4.5%) |
| `bm_ao_render` | 7847 | 7556 (-3.7%) |
| `case_when_base_slot_subclass_eqq` (22 classes) | 10757 | 10568 (-1.8%) |

`sp_obj_inspect_sw` in `bm_binary_trees`: 1,221 RTL lines to 273, and the out-of-line `sp_String_append` (1,123) is gone.

## Run time

Instructions under cachegrind, master against this branch: a loop inspecting 2e5 objects with nested arrays, hashes and objects 4,952.0M and 4,943.7M (-0.17%); a 1e6 append and interpolation loop 428.5M both; `bm_csv_build` 2,887.4M both; `bm_gcbench` 2,955.0M both. optcarrot: checksum 59662, 2,449.36M and 2,449.28M.

## `make gate` (on this branch merged with current master)

```
GATE_PLACEHOLDER
```

- [x] No new tests: the inspect tests are the corpus's own; the generated walk changes and their answers do not
- [x] Values past 2^31: none
- [x] optcarrot's generated C: changed in the inspect preamble only; checksum 59662, instructions unchanged (above)
- [ ] Depends on: none
