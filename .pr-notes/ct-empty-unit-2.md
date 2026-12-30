<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Next in the compile-time series (#20033, #20091). This one is about what every program pays, however small: `puts 1` compiled 990 RTL lines, and most of them were not the program's.

## What this changes

Two commits, neither changing the generated C:

1. **Keep the default SIGINT and SIGTERM handler in the runtime.** `sp_sig_default_handler` and `sp_sig_install_defaults` were `static` in `spinel_rt.h`; they read no per-unit state, and the install was inlined into every `_sp_main_body`. Both move to `lib/sp_cold.c`. The handler's name is added to the `--debug` backtrace skip list, so it stays hidden as before.
2. **Mark the runtime's roots with one call from the unit's hook.** `sp_re_mark_globals` made four calls with a verify-phase store between each; it is now one call of `sp_mark_rt_globals(&sp_fstr_tab, &sp_sym_name_tab, sp_program_name, sp_ors)` in `lib/sp_exc.c`, which keeps the order and the GC verify phase names and replaces `sp_mark_rt_late_roots`. The hook is still installed per unit, so units that share an archive behave as before.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind), master 2ac19a3ec:

| program | before | after | |
|---|---:|---:|---:|
| empty program | 141.1 | 97.8 | -30.7% |
| `puts 1` | 144.8 | 101.2 | -30.1% |
| 2 small classes | 411.5 | 363.1 | -11.8% |
| benchmark/bm_ao_render.rb | 4819.8 | 4770.9 | -1.0% |
| benchmark/bm_binary_trees.rb | 2291.0 | 2283.9 | -0.3% |

A fixed saving of up to about 45M instructions per program.

## Run time

`puts 1` runs 469,369 instructions before and 469,350 after. GC-heavy runs were measured on the branch before it was narrowed to these two commits and were unchanged (bm_ao_render 918.07M both ways; an allocation loop with 205 collections 257.55M both ways, same output under `SPINEL_GC_STRESS=1 SPINEL_GC_VERIFY=1`).

## Testing

- 2,519 tests from test/ (every test whose name touches signal, trap, exit, gc, interrupt, program_name, fstring or global, plus every 10th of the rest): all pass.
- Targets run separately: link-names-test, poly-cold-test, gc-stress-test, backtrace-test, signal-default-test. Default SIGINT and SIGTERM with `at_exit`, sleeping or busy, behave as on master.
- All archive variants the Makefile builds here build (rt, mt, pic, mt_pic, nogc, mt_nogc, noexc, noexc_report, cext, cext_mt). Fluxpinel builds without changes.
- Not built here: wasm, emscripten, newlib, win32; `SP_PORTABLE`, `SP_NO_SIGNALS`, `SP_THREADS` and `SP_GC_NONE` forms of the touched code were syntax-checked.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
