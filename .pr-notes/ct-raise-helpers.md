<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
A follow-up to #19695 in the compile-time series: the remaining `static` raise helpers in `spinel_rt.h` that a program compiles again whenever it reaches one. None of them depends on anything the generated unit owns, and the generated C is unchanged.

## What this changes

Four commits, each moving one group from the header into the archive (extern declarations with the same attributes stay in the header):

1. **The exception-object raise.** `sp_raise_cls_handle` (about 900 RTL lines, referenced by about one program in six under test/), `sp_raise_exc` and `sp_raise_operand_type` go to `lib/sp_poly_cold.c` and `lib/sp_exc.c`. `sp_raise_exc` is declared `SP_NORETURN` but not `SP_COLD`: with cold, gcc moves the call into the caller's `.cold` piece and a `-g` build's backtrace loses the raising method's frame.
2. **The NoMethodError raisers.** `sp_raise_poly_nomethod`, `sp_raise_poly_nomethod0`, `sp_nil_recv_raise`, `sp_nil_recv_raise_args`, `sp_poly_plain_obj_raise` and the four `sp_raise_nomethod_call` wrappers (100 to 220 RTL lines each).
3. **The frozen Hash and typed-element raises.** `sp_raise_frozen_hash_at`, `sp_raise_typed_elem`, `sp_raise_typed_hash_part` (about 150 RTL lines each).
4. **The default signal raise.** `sp_sig_default_raise` is installed by every program, so every program compiled it.

Share of 2,093 sampled tests whose C references each: `sp_poly_plain_obj_raise` 17.2%, `sp_raise_cls_handle` 16.3%, `sp_nil_recv_raise` 9.6%, `sp_raise_frozen_hash_at` 9.3%, `sp_raise_poly_nomethod` 8.0%, `sp_raise_exc` 5.6%.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind), all four commits:

| program | before | after | |
|---|---:|---:|---:|
| test/builtin_reopen_const_ancestor.rb | 1467.0 | 1346.1 | -8.2% |
| test/frozen_exception_no_implicit_cause.rb | 1434.6 | 1354.4 | -5.6% |
| test/prepend_shadow_void_super_value.rb | 1585.9 | 1499.8 | -5.4% |
| `puts 1` | 176.2 | 167.2 | -5.1% |
| test/rescue_class_variable.rb | 2441.3 | 2379.6 | -2.5% |
| test/array_fill_block_boxed_raise_keeps.rb | 3931.2 | 3869.3 | -1.6% |
| test/json_parse_freeze_option_ignored.rb | 32131.1 | 32031.9 | -0.3% |
| benchmark/bm_ao_render.rb | 5258.0 | 5249.3 | -0.2% |

## Run time

cachegrind instruction counts for loops that raise and rescue 300,000 times, outputs identical: String message 552.7M to 563.2M (+1.9%), literal message 559.5M to 565.8M (+1.1%; a program's own copy was specialised on the class name), exception object +0.2%, frozen Hash write +0.3%, typed element +0.3%, NoMethodError +0.1%. bm_ao_render, bm_binary_trees and bm_fib are unchanged.

## Testing

- 3,075 tests from test/ (every test whose name touches raise, rescue, exception, frozen, backtrace, cause, nomethod or signal, plus every 10th of the rest): all pass.
- Targets run separately: link-names-test, poly-cold-test, backtrace-test, exceptions-abort-test, gc-none-test, gc-stress-test, incremental-test, infer-test, cext-build-test, cext-exceptions-test, cext-gc-test, cext-header-test, signal-default-test. Backtrace output with default flags, `-g` and `--debug` matches master for a program covering the raise paths.
- Archive variants built: rt, mt, nogc, mt_nogc, pic, mt_pic, noexc, noexc_report, cext, cext_mt. Fluxpinel builds without changes.
- Not built here: wasm, emscripten, newlib, PORTABLE, win32; no `#if` structure changes.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
