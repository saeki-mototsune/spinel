A second pass after #17269. A program that defines even one small class still had about 5,000 RTL lines of class machinery generated into it (`sp_class_le_mod`, `sp_poly_is_a`, `sp_class_is_ancestor`, `sp_class_anc_step`, `sp_class_kind_of_name`, `sp_class_cmp_rv`, `sp_class_to_s`, `sp_class_superclass`, `sp_class_eq_by_name`), most of it the same for every program.

## What this changes

Two commits:

1. **Name the program's classes from a table.** `sp_class_to_s` reads a static `sp_class_names[]` and asks the runtime's `sp_class_name_of` for anything else; `sp_class_eq_by_name` becomes a call to `sp_class_names_eq`.
2. **Answer class questions in the runtime from a table of the classes.** The unit emits a const `sp_ClassTab` with one `sp_ClassRow` per class (superclass, prepended and included modules, the builtin it reopens, whether it is a module). Superclass, is_ancestor, the ancestors walk, `<=`, `<`, `<=>`, kind_of_name, the class of a boxed value, `is_a?` and the slow half of the checked unbox are `sp_class_tab_*` functions in `lib/sp_poly_cold.c`. The table is passed as an argument, so units that share one archive (ext hosts, `--incremental`) each keep their own classes.

Left generated on purpose: the ancestors walk for programs with a mixin only known at run time (`include M if c`); the boxed-exception arm of `sp_poly_is_a` (moving it cost 0.5-1% on raise + `is_a?` loops); `sp_class_op_rv`, `sp_class_included_modules` and the user exception tables (small, or only compiled when used).

The `Makefile` change is one `infer-test` check that grepped for the old text of `sp_class_le_mod`; it looks for `sp_class_tab_le(` now.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind), on master ea1a10471:

| program | before | after | |
|---|---:|---:|---:|
| feature_hook_many_classes (81 classes/modules) | 2598.0 | 852.1 | -67.2% |
| bm_tree_walker | 1718.0 | 1380.6 | -19.6% |
| ancestors_builtin_reopen_include_once | 1649.3 | 1365.0 | -17.2% |
| alias_visibility | 2156.1 | 1814.5 | -15.8% |
| bm_binary_trees | 2760.5 | 2440.4 | -11.6% |
| bm_micro_lisp | 4363.3 | 4045.9 | -7.3% |
| bm_ao_render | 5583.1 | 5258.1 | -5.8% |
| class_ancestor_tests_dynamic | 5245.7 | 5001.7 | -4.7% |
| `puts 1` | 177.8 | 177.8 | 0 |

## Run time

cachegrind instruction counts against master, outputs identical. Loops written for this: `===` / `is_a?` / case-when over 13 kinds of value -31.3%; `<`, `<=`, `<=>`, `ancestors` -18.7%; unboxing subclass instances -5.5%; `class.name` / `to_s` -3.8%; Queue subclass push/pop/`is_a?` -0.7%; raise + `is_a?` -0.25%. Repository benchmarks bm_tree_walker, bm_rbtree, bm_ao_render: 0.00%. bm_micro_lisp: +0.21% on a 0.57M-instruction run (about 1,200 instructions).

Carried from recent master changes: a Queue/SizedQueue subclass skips the wrapper class (table row), `kind_of?` by the names Queue / Thread::Queue (a table flag), and "a module has no superclass in comparisons" (runtime).

## Testing

- GATE_PLACEHOLDER
- Targets run separately: poly-cold, link-names, backtrace, gc-stress, gc-none, ext, incremental, infer-test, gen-respond-to-tables, run-scale, scale, cext-header, cext-gc, cext-exceptions, cext-build.
- Archive variants built: rt, mt, nogc, mt_nogc, pic, mt_pic, mt_tsan, noexc, noexc_report, cext, cext_mt. Fluxpinel builds.
- Not built here: wasm, emscripten, newlib and win32 targets.

Note for review: the id-only fast path (`class_tab_builtin_has_id`) repeats the list of builtins that include Comparable or Enumerable from `builtin_anc_walk`; a comment marks the pair.
