<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Next in the compile-time series (#17453, #17570, #18810). With the runtime's own code mostly out of the generated unit, what is left is the program's code, and there one shape stands out: every `begin ... rescue` site costs about 1,010 lines of RTL (roughly 90M cc1 instructions), nearly all of it the same at every site.

## What this changes

Two commits:

1. **Compile a begin/rescue's landing once in the runtime.** Popping the frame, restoring the root and handled-exception depths, the non-local unwind and `Fiber#kill` tests, the class match, building the exception when the raise carried none, pushing it as `$!`, its backtrace and cause, and the re-raise when no clause takes it are now functions in `lib/sp_exc.c` (`sp_exc_rescue_land`, `sp_exc_rescue`, `sp_exc_rescue_as`, `sp_exc_pass`, and `sp_exc_rescue_rearm` / `sp_exc_rescue_left` for the clause frame beside an `ensure`). A clause whose classes are known by name passes them as one literal (`"KeyError\0Err\0"`). `sp_rescue_push` moves from the header into the archive.
2. **Push a protected region's frame in the runtime.** `sp_exc_enter()` replaces the entry stores (depth check, marks, cleared message and object, new depth). The `setjmp` stays in the generated function, with its text unchanged.

A site now looks like this:

```c
sp_exc_enter();
if (setjmp(sp_exc_stack[sp_exc_top-1]) == 0) {
  ...
  SP_EXC_POP(1);
}
else {
  sp_exc_rescue_land();
  sp_Exception *_ce_3 = sp_exc_rescue("ArgumentError\0", 1);
  lv_e = _ce_3;
  ...
  sp_rescue_sp--;
}
```

Left generated on purpose: a clause with a splat, a computed operand, an undefined constant or a constant whose read runs code still tests its operands in order in the generated C (they run Ruby code), and only the setup after a match goes through the runtime. Begin blocks past the ensure depth limit, statement-form `Kernel#loop`, the enumerator walk, `synchronize` and the ext try-frame keep their code; their stores differ slightly or they are not rescue sites.

One thing that had to follow: `src/codegen.c` splits a large top level by the size of its C text. The shorter text stopped some programs from being split while they kept every `setjmp` the split is there for (`test/rescue_operand_before_exception.rb` went from 14.5 to 44 billion cc1 instructions). The size now counts 1,500 bytes per `setjmp`, about what a site lost. Over 3,825 tests no program loses its split and 17 gain one.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind):

| program | before | after | |
|---|---:|---:|---:|
| 12 begin/rescue sites at the top level | 2104.3 | 1322.8 | -37.1% |
| test/rescued_body_may_not_run.rb | 3831.4 | 2546.6 | -33.5% |
| test/ensure_after_rescue_raise.rb | 7774 | 5392 | -30.6% |
| test/rescue_operand_before_exception.rb | 14548 | 10562 | -27.4% |
| a yielding method inlined at 8 rescue sites | 1844.3 | 1346.7 | -27.0% |
| test/endless_method_rescue.rb | 537 | 408 | -24.0% |
| test/retry_beside_ensure.rb | 862.0 | 700.4 | -18.7% |
| benchmark/bm_ao_render.rb (no rescue) | 5255 | 5253 | 0 |
| `puts 1` | 178.2 | 176.2 | -1.1% |

RTL per site: 1,010 lines before, 521 after the first commit, 410 after the second.

## Run time

cachegrind instruction counts, outputs identical:

- 5 million entries of a begin/rescue that does not raise: 465.5M before, 460.5M after (-1.1%). The depth is volatile, so the generated stores read it again each time where the function reads it once, which pays for the call.
- 300,000 raise + rescue: 545.9M before, 561.2M after (+2.8%, about 50 instructions per raise). Same ratio with an `ensure`.
- benchmark/bm_ao_render: unchanged. No program in benchmark/ uses `rescue` or `ensure`.

## Testing

- 4,219 tests from test/ (every test whose name touches rescue, ensure, retry, raise, exceptions, catch/throw, break/next/return, fibers, threads, signals, exit, backtraces, loop or defined?, plus every 10th of the rest): 4,218 pass. `exception_attr_writer_dispatch` fails the same way on master.
- Targets run separately: backtrace-test, exceptions-abort-test, gc-stress-test, gc-none-test, link-names-test, poly-cold-test, ext-test, incremental-test, infer-test, cext-exceptions, cext-build, thread-exit-status, thread-puts, threaded-render, main-split-required-return.
- Archive variants built: rt, mt, nogc, mt_nogc, noexc, noexc_report, pic, mt_pic, mt_tsan, cext, cext_mt, cext_rec. Fluxpinel builds without changes. `--debug` output of 13 rescue tests matches master.
- Not built here: wasm, emscripten, newlib, PORTABLE, win32; no `#if` structure changes.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
