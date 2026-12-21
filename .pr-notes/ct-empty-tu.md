## What this changes

A unit that only includes `spinel_rt.h` and defines an empty `main` still compiled about two dozen functions, because the header defines them as extern bridges for the archive or takes their address in a constructor. Every program paid for them, whether it used them or not. This series compiles four groups of them once, in `libspinel_rt.a`:

- **Global roots** (`sp_re_mark_globals`): the in-flight exceptions, proc homes, break values, fiber root storage and the global Strings are marked by a new `sp_mark_rt_late_roots()` in `lib/sp_exc.c`. `$0` and `$\` stay static in each unit and are passed in. The unit no longer emits its own out-of-line `sp_mark_string`.
- **JSON and inspect hooks**: the constructor installed `sp_poly_arr_get` and the two strhash builders by address, which forced an out-of-line copy of each into every program. `sp_json_install_rt_hooks()` in `lib/sp_poly_cold.c` installs them now. `sp_json_len_fn` and the `NO_POLY_RENDER` / `NO_POLY_VALUES` guard are unchanged.
- **Exception bridges**: `sp_exc_stage_recv/key/val/name`, `sp_exc_disarm` and `sp_exc_cur_cls/msg/obj` move to `lib/sp_exc.c`. The staging slots stay where they were.
- **`sp_bigint_raise_zerodiv`** moves to `lib/sp_bigint.c`, its only caller.

No per-unit state moves, the generated C is byte-identical, and the inlined hot paths (`sp_mark_string`, `sp_poly_arr_get`) are untouched. `sp_Kernel_require*` stay in the header on purpose: their frames appear in `--debug` backtraces and need the unit's debug info.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind):

| program | before | after | |
|---|---:|---:|---:|
| empty unit (plain) | 523.3 | 412.2 | -21.2% |
| empty unit (nopoly) | 383.1 | 301.7 | -21.2% |
| `puts 1` | 434.8 | 353.4 | -18.7% |
| yield_receiver_builtin_shuffle | 2095.2 | 2000.5 | -4.5% |
| array_fill_string_alias | 3426.8 | 3332.1 | -2.8% |
| bm_binary_trees | 4977.4 | 4881.4 | -1.9% |
| alias_visibility | 4262.2 | 4196.7 | -1.5% |
| bm_ao_render | 7847.1 | 7752.8 | -1.2% |

The saving is a fixed 65-110M instructions per program.

## Run time

cachegrind instruction counts, before and after, outputs identical: bm_gcbench 2,955,032,527 -> 2,955,032,509; bm_binary_trees -0.017%; bm_json_parse 0.000%; bm_json_lib_parse -0.114%; a JSON generate/parse loop and a raise/rescue loop +0.000%.

## Testing

- GATE_PLACEHOLDER
- Archive variants built: rt, mt, nogc, mt_nogc, cext, cext_mt, pic, mt_pic, noexc, noexc_report, mt_tsan.
- Targets run separately: backtrace, poly-cold, gc-stress, gc-none, gc-phases, gc-minor, exceptions-abort, cext-gc, cext-exceptions, ext, incremental, thread-exit-status, link-names, no-bigint.
- Fluxpinel builds. Every moved symbol was searched for in fluxpinel/, src/, lib/, tools/, mk/ and packages/.
- Not built here: wasm, newlib, PORTABLE and win32 targets.
