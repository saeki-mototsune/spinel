A second pass after #17269. A program that defines even one small class still had about 5,000 RTL lines of class machinery generated into it (`sp_class_le_mod`, `sp_poly_is_a`, `sp_class_is_ancestor`, `sp_class_anc_step`, `sp_class_kind_of_name`, `sp_class_cmp_rv`, `sp_class_to_s`, `sp_class_superclass`, `sp_class_eq_by_name`), most of it the same for every program.

## What this changes

Two commits:

1. **Name the program's classes from a table.** `sp_class_to_s` reads a static `sp_class_names[]` and asks the runtime's `sp_class_name_of` for anything else; `sp_class_eq_by_name` becomes a call to `sp_class_names_eq`.
2. **Answer class questions in the runtime from a table of the classes.** The unit emits a const `sp_ClassTab` with one `sp_ClassRow` per class (superclass, prepended and included modules, the builtin it reopens, whether it is a module). Superclass, is_ancestor, the ancestors walk, `<=`, `<`, `<=>`, kind_of_name, the class of a boxed value, `is_a?` and the slow half of the checked unbox are `sp_class_tab_*` functions in `lib/sp_poly_cold.c`. The table is passed as an argument, so units that share one archive (ext hosts, `--incremental`) each keep their own classes.

Left generated on purpose: the ancestors walk for programs with a mixin only known at run time (`include M if c`); the boxed-exception arm of `sp_poly_is_a` (moving it cost 0.5-1% on raise + `is_a?` loops); `sp_class_op_rv`, `sp_class_included_modules` and the user exception tables (small, or only compiled when used).

The `Makefile` change is one `infer-test` check that grepped for the old text of `sp_class_le_mod`; it looks for `sp_class_tab_le(` now.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind):

| program | before | after | |
|---|---:|---:|---:|
| feature_hook_many_classes (81 classes/modules) | 3215.9 | 1483.9 | -53.9% |
| bm_tree_walker | 2352.2 | 2024.0 | -14.0% |
| ancestors_builtin_reopen_include_once | 2022.5 | 1747.2 | -13.6% |
| alias_visibility | 2627.3 | 2295.7 | -12.6% |
| bm_binary_trees | 3338.7 | 3029.7 | -9.3% |
| bm_micro_lisp | 5027.2 | 4720.3 | -6.1% |
| bm_ao_render | 6247.3 | 5930.8 | -5.1% |
| class_ancestor_tests_dynamic | 5744.9 | 5512.9 | -4.0% |
| `puts 1` | 432.2 | 432.2 | 0 |

## Run time

cachegrind instruction counts, outputs identical. Loops written for this: `k === x` with a class value -47.0%; `<=>`, `<`, `>=` on classes -36.2%; `is_a?` / `===` / case-when over 13 kinds of value -35.4%; conditional include -20.2%; `is_a?(Class)` -11.3%; raise + `is_a?` -0.2%; typed case-when and checked unbox 0.00%. Repository benchmarks bm_tree_walker, bm_tree_walker_frames, bm_rbtree, bm_ao_render, bm_binary_trees: within 0.01%. bm_micro_lisp: +0.21% on a 0.57M-instruction run (about 1,200 instructions).

## Testing

- GATE_PLACEHOLDER
- Targets run separately: poly-cold, link-names, backtrace, gc-stress, gc-none, gc-minor, ext, incremental, infer-test, gen-respond-to-tables, cext-header, cext-gc, cext-exceptions, cext-build.
- Archive variants built: rt, mt, nogc, mt_nogc, pic, mt_pic, mt_tsan, noexc, noexc_report, cext, cext_mt. Fluxpinel builds.
- Not built here: wasm, emscripten, newlib and win32 targets.

Note for review: the id-only fast path (`class_tab_builtin_has_id`) repeats the list of builtins that include Comparable or Enumerable from `builtin_anc_walk`; a comment marks the pair.
