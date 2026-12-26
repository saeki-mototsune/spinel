<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Another small step in the compile-time series (#17453, #17570, #18810, #19683). `sp_nomethod_msg`, the message of the NoMethodError a boxed dispatch's default arm raises (`default: sp_raise_nomethod(sp_nomethod_msg("head", _t5));`), was a `static` function in `spinel_rt.h`. About one program in four under test/ references it (611 of 2,580 sampled), and each of them compiled it again: about 3,250 lines of RTL, most of it the strcmp chain over Kernel's private names.

## What this changes

`sp_nomethod_msg`, its helpers `sp_nomethod_recv_desc` and `sp_nomethod_kernel_private`, and `sp_raise_private_call` move from the header into `lib/sp_poly_cold.c`. They depend on nothing the generated unit owns (every callee was already extern). The generated C is unchanged.

In a program's own copy gcc folded the Kernel private-name chain away when the method name was a literal. The archive sees a variable, so each name's first byte is tested ahead of `strcmp`.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind):

| program | before | after | |
|---|---:|---:|---:|
| test/nil_to_a_string_slot.rb | 745.9 | 537.5 | -27.9% |
| test/boxed_class_superclass_class.rb | 730.9 | 652.0 | -10.8% |
| benchmark/bm_micro_lisp.rb | 4074.5 | 3864.3 | -5.2% |
| test/prepend_reach_send.rb | 2556.6 | 2477.9 | -3.1% |
| test/poly_user_arm_handle_return.rb | 19169.8 | 18992.3 | -0.9% |
| benchmark/bm_ao_render.rb | 5259.2 | 5259.2 | 0 |
| `puts 1` | 178.4 | 178.4 | 0 |

## Run time

cachegrind instruction counts, outputs identical. bm_micro_lisp: 580,809 before, 580,697 after. A loop that raises and rescues 200,000 NoMethodErrors through a boxed default arm: 717.4M before, 744.2M after (+3.7%, 134 instructions per raise; the name chain is no longer folded at compile time). Nothing on a path that does not raise changes.

## Testing

- 4,429 tests from test/ (every test whose name touches nomethod, missing, private, undefined, respond, nil, dispatch or send, plus every 9th of the rest): 4,428 pass. `tcp_server_nil_host` fails the same way on master in the sandbox this ran in (EAFNOSUPPORT).
- Targets run separately: link-names-test, poly-cold-test, backtrace-test, gc-none-test, ext-test, incremental-test, infer-test, cext-build-test, cext-gc-test, cext-exceptions-test, cext-header-test, gen-respond-to-tables-test.
- Archive variants built: rt, mt, nogc, mt_nogc, noexc, noexc_report, pic, mt_pic, mt_tsan, cext, cext_mt. Fluxpinel builds without changes.
- Not built here: wasm, emscripten, newlib, PORTABLE, win32; no `#if` structure changes.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
