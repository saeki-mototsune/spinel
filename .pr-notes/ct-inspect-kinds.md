<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Next in the compile-time series (#19897, #20033). After #20033 the per-class code is small; what stands out now is a fixed cost every program with at least one class pays for the default `inspect`, none of which depends on the program: two classes with an Integer and a String ivar compiled 599M cc1 instructions where `puts 1` compiles 167M.

## What this changes

Three commits:

1. **Compile the inspect walk's ivar renderers once in the runtime.** The walk (`sp_insp_walk_row`) renders an ivar through one function per kind, `sp_insp_fn_<k>`, which each program generated for the kinds its classes use (the Integer one alone was 825 RTL lines with `sp_int_to_s` inlined). Renderers for the kinds that depend on nothing of the program are now in `lib/sp_poly_cold.c`, declared in `lib/sp_inspect.h`, and the program's `sp_insp_fn[]` table holds their addresses: Integer (and untyped), Float, String, Symbol, bool, nil, boxed value, Bignum, Rational, Time, Regexp, the Int/Float/Str/Poly arrays, the nested Int and Float arrays, the seven Hash types and the `#<?>` fallback. Still generated: a Hash or String ivar's renderer in a program that redefines `Hash#inspect` or `String#inspect`. `fluxpinel/tools/ivar_gen.rb` parsed the `sp_insp_fn_N` definitions and reads the table now; its output is identical.
2. **Box the default inspect walk in the runtime.** The default arm of `sp_obj_inspect_sw` was `sp_box_str_new(sp_insp_walk(cls_id, p))` with the String construction inlined (705 RTL lines for the function); it is one call of `sp_insp_walk_box` now. `sp_String_adopt` is no longer emitted out of line in small programs as a result.
3. **Box NoMethodError's missing Symbol name in the runtime.** The body of the generated `sp_sym_missing_name` moves to `sp_sym_missing_name_in` (`lib/sp_string.c`).

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind), master 544865a73:

| program | before | after | |
|---|---:|---:|---:|
| 2 small classes | 599.2 | 434.8 | -27.4% |
| benchmark/bm_tree_walker.rb | 1239.6 | 1068.5 | -13.8% |
| 12 small classes | 1271.1 | 1106.8 | -12.9% |
| benchmark/bm_binary_trees.rb | 2397.2 | 2309.5 | -3.7% |
| benchmark/bm_ao_render.rb | 5003.6 | 4840.1 | -3.3% |
| benchmark/bm_micro_lisp.rb | 3668.0 | 3548.5 | -3.3% |
| `puts 1` | 167.4 | 167.4 | 0 |

The saving is a fixed 90 to 170M per program that has a class.

## Run time

cachegrind instruction counts, outputs identical apart from addresses: `inspect` 300,000 times on an object with Integer, Float, String, Symbol and nil ivars 1,873.9M to 1,883.1M (+0.5%); `p obj` 100,000 times 692.6M to 687.2M; bm_binary_trees and bm_ao_render unchanged.

## Testing

- 4,219 tests from test/ (every test whose name touches inspect, to_s, display, pp, struct, marshal, ivars, nomethod or missing, plus every 9th of the rest): all pass.
- A program with 50 ivars of every kind prints the same as master, also under GC stress.
- Targets run separately: link-names-test, poly-cold-test, incremental-test, unit-stability-test, infer-test, gc-stress-test, gc-none-test, cext-build-test.
- Archive variants built: rt, mt, nogc, mt_nogc, cext, cext_mt, noexc, noexc_report, pic, mt_pic, mt_tsan, rt-san. Fluxpinel builds; its generated kernel `ivars.c` is identical.
- Not built here: wasm, emscripten, newlib, win32.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
