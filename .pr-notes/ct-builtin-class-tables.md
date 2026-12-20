<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
_Requested by **Saeki** · [project thread](https://claude.ai/code/project/chan_01A66SUEz1StYzJZouQ4nE3S?thread=cmsg_01A66SUEz1StYzJZouQ4nE3SRgA9mLVcWEmHkH8FupCz9c)_

## What this changes

The class machinery `src/codegen.c` emits into every program with a class is mostly about builtin classes, the same text from program to program, and cc compiled it again in each: in `alias_visibility` the hierarchy helpers were 11,677 of 49,364 RTL lines. Five commits move the program-independent parts into the runtime; each generated function keeps the arms that depend on the program and asks the runtime for the rest.

1. **Builtin class names**: `sp_class_to_s` carried a case per builtin id (81) and `sp_builtin_id_of_name` scanned them. One table in `lib/sp_exc.c`, built from `lib/sp_builtin_classes.h` (the list the compiler reads too), answers both; a name lookup is a hash probe in place of the scan.
2. **`sp_builtin_superclass`** moves, verbatim, to `lib/sp_poly_cold.c`.
3. **Whether a builtin class is a module** is answered from the `BC_MODULE` rows of `lib/sp_builtin_classes.h`; the `BC_*` flag values move there (seen only by a unit that defines `SP_BUILTIN_CLASS_FLAGS`), so the compiler and the runtime read one definition.
4. **`sp_poly_get_class`'s builtin arms** become `sp_poly_builtin_class`; the generated function keeps its tag arms, the program's classes, the Array-subclass arm and the Method arm.
5. **The ancestors walk of a builtin class** (behind `is_a?`, `===`, `<=`, `#ancestors`) becomes `sp_builtin_anc_walk`, which hands each ancestor to the program's own `sp_class_anc_step`. It is used only in a program that adds no module of its own to a builtin; a program with such a reopening emits the block as before. `sp_class_le_mod` in `bm_binary_trees`: 3,758 RTL lines to 965.

That each piece is program-independent: the emitters have no condition in the parts moved, and the emitted text of each was diffed across the C of 50 programs (include / prepend / extend, reopened String / Integer / Array / Hash, user exception classes, Struct, Comparable, singleton classes, refinements, `Class.new`, threads; all four PCH variants). The new name and module functions were also compared against the old emitted code for every id in -400..400 and every name: no difference.

## Compile time

cc1's instructions (millions) for the generated C at `-O2` with spinel's flags and the precompiled header, counted with `valgrind --tool=cachegrind --cache-sim=no`; master's compiler and `lib/` against this branch's.

| program | master | this branch |
|---|---:|---:|
| `puts 1` | 571 | 572 (+0.0%) |
| `yield_receiver_builtin_shuffle` | 2221 | 2158 (-2.8%) |
| a 7-line program with a class | 2968 | 2479 (-16.5%) |
| `boolean_string_method_result` | 3538 | 3132 (-11.5%) |
| `alias_visibility` | 4418 | 3927 (-11.1%) |
| `bm_binary_trees` | 5109 | 4623 (-9.5%) |
| `bm_ao_render` | 7985 | 7500 (-6.1%) |
| optcarrot | 62783 | 62116 (-1.1%) |

## Run time

Instructions under cachegrind, master against this branch: a 1e6-iteration loop of `case` on Integer / String / a user class, `is_a?(Comparable)`, `kind_of?` and `<=` over mixed values 1,478.9M and 1,397.6M (-5.5%); `bm_binary_trees` 29.75M both; `bm_gcbench` 2,954.1M both; `bm_tree_walker_frames` 472.2M both. optcarrot: checksum 59662, 2,440.4M and 2,440.6M instructions (+0.006%).

## `make gate` (on this branch merged with current master)

```
GATE_PLACEHOLDER
```

- [x] No new tests: the tests of class behavior are the corpus's own; the generated class machinery changes and their answers do not
- [x] Values past 2^31: none
- [x] optcarrot's generated C: changed in the class preamble only; checksum 59662, instructions +0.006% (above)
- [ ] Depends on: none

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01ScPEgj5GRr6rwRLD7oscxj
