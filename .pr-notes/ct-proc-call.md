Follows #17540, where this was asked first. Sent now so it is ready; as agreed there it can wait until the 2026-12-23 release is out.

**Stacked on #17453.** This branch is #17453's branch plus one commit, so until #17453 is merged the diff here also shows its commits. Only the last commit ("Define sp_proc_call and sp_box_proc in lib/sp_proc.c") is new; I will rebase onto master once #17453 is in.

## What this changes

`sp_proc_call` and `sp_box_proc` were extern definitions in `spinel_rt.h`, so every program compiled both (291 + 45 RTL lines), including programs with no Proc, because the archive calls them. They are defined in `lib/sp_proc.c` now.

`sp_proc_call` is on the path of every `pr.call(x)`, so the header keeps its body as a gnu_inline `extern inline` (new `SP_ARCHIVE_INLINE` in `lib/sp_compat.h`): the optimizer still inlines it into the program, and the unit emits no copy of its own. Where the attribute is unavailable, or under `SP_PORTABLE`, the header only declares it. `sp_box_proc` becomes a plain call.

## Behaviour change (the subject of #17540)

In a `--debug` build (-O0) the unit now calls the archive's `sp_proc_call`, which tail-calls the proc, so the `proc_call` frame no longer appears in backtraces:

```
bt.rb:3:in `proc_call': boom (RuntimeError)     # before
	from bt.rb:3:in `run'
	from bt.rb:5:in `<main>'

bt.rb:3:in `run': boom (RuntimeError)           # after
	from bt.rb:5:in `<main>'
```

Answer in #17540: the frame does not need to stay (CRuby has no such frame), the change is taken as described, and there is no need to keep `sp_proc_call` in the unit for `--debug` builds.

## Compile time

cc1 instructions at -O2, header included as text (millions, cachegrind): empty unit 1018.1 -> 1003.9, `puts 1` 959.3 -> 945.1. A fixed saving of about 14M instructions per program.

## Run time

cachegrind instruction counts, outputs identical: a loop of 3M `Proc#call` + 3M lambda `#call` 507,465,291 -> 507,465,318; bm_send_rubyfunc_block 245,486,217 -> 245,486,140. At gcc -O2 the main body still makes the indirect call inline, with no call to `sp_proc_call`.

## Testing

- GATE_PLACEHOLDER
- `make backtrace-test` passes; no test expects the `proc_call` frame.
- Archive variants built: rt, mt, nogc, mt_nogc, cext, cext_mt, pic, mt_pic, noexc, noexc_report, mt_tsan. Fluxpinel builds.
- Not built here: wasm, newlib, PORTABLE and win32 targets.
