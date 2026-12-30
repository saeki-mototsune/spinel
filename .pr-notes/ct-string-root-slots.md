<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Next in the compile-time series (#20091, #20743). The earlier ones moved code out of the unit; this one is about what a text-heavy program's own functions cost the C compiler.

## Why

`tools/spin.rb` (4,400 lines) becomes 26k lines of C that gcc -O2 takes 35 to 40 s to compile here. About 3,000 statements in it are the root of a `const char *` temporary, mostly inside statement expressions:

```c
const char *_t67 = sp_strbuf_read(...); SP_GC_ROOT(_t67);
```

Each is a cleanup variable, an inlined push (TLS count, bound check, store, slow path) and a pop on every exit of its scope. Defining the two macros away, only to measure, took spin's compile from 35.0 s to 24.8 s. The root frame already replaces this for pointer temporaries (`SP_GC_SLOT_PTR`), but a String was left out because its root is marked by its own tag.

## What this changes

- **`lib/sp_gc.h`**: `SP_GC_SLOT_STR(ptr)`, a frame slot with a tag no boxed value has; `sp_gc_mark_frame` sends it to `sp_mark_string`, which is how the root it replaces was marked. A zeroed or cleared slot marks nothing. No other reader of a frame needed a change (the fiber snapshot marks through the same function; the cext bridge and `fluxpinel/src/walk.c` only build boxed slots).
- **`src/codegen.c`** (`gc_frame_build_inner`): a `const char *` temporary's root, in either spelling (`SP_GC_ROOT`, `SP_GC_ROOT_STR`), can take a slot under the conditions a pointer's does: declared with its value, never stored to again, address never taken, not in a setjmp-guarded scope, no jump past the clear.
- **One extra condition for Strings** (`frame_str_value`). A statement expression's slot is cleared where the expression next opens, so it can outlive its temporary. That is fine for a Ruby String's bytes, which the slot's own mark keeps (through a growth that retires them too), and for a literal, but not for other C memory. So inside a statement expression a slot is taken only where the initialiser is certain to be one of those: a call of one of 23 listed runtime functions, `sp_str_or_empty` of such a value, a literal's bytes, NULL, or an unchanged temporary declared with such a value. Anything else keeps its root.
- **Policy.** The frame is zeroed on every call, so slots are not free. A String's root may grow the frame in a loop or in a scope that runs on every call; on other paths it may add one slot, and only in a function with 8 or more String temporaries. Taking a slot for every String temporary gained nothing more at compile time and cost 6.3% on a micro-benchmark written to be its worst case (hot methods whose Strings sit on cold branches); the rule here costs 0.8% there.

Where Strings grew a frame, pointer temporaries may use the room too, so a few pointer roots become slots and the reverse.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind), master 810e7777b:

| program | before | after | | roots before → after |
|---|---:|---:|---:|---|
| tools/spin.rb | 223,245.5 | 199,274.2 | -10.7% | 3,005 → 1,241 |
| benchmark/bm_csv_process.rb | 1,172.4 | 1,034.6 | -11.8% | 12 → 0 |
| benchmark/bm_jekyll_lite.rb | 3,653.8 | 3,439.8 | -5.9% | 45 → 25 |
| benchmark/bm_ao_render.rb | 4,771.3 | 4,738.0 | -0.7% | 50 → 47 |
| optcarrot | 59,013.1 | 59,029.7 | +0.03% | 280 → 276 |
| bm_csv_build, bm_micro_lisp, `puts 1` | | | 0 | unchanged |

A program that does not build text is unchanged. Spinel itself runs 1.5% more instructions on spin (the scan of initialisers).

## Run time

Instructions (millions, cachegrind); output equal to `.expected` in both trees:

| benchmark | before | after |
|---|---:|---:|
| bm_threaded_render | 8,455.7 | 8,191.1 |
| bm_template | 1,183.6 | 1,161.4 |
| bm_csv_process | 2,518.2 | 2,517.1 |
| bm_json_parse | 515.6 | 513.7 |
| bm_template_render | 3,829.0 | 3,829.1 |
| bm_io_wordcount | 302.8 | 303.0 |
| bm_ao_render | 918.07 | 918.14 |
| optcarrot (Lan_Master.nes) | 3,745.74 | 3,745.72 |

Identical counts: bm_csv_build, bm_json_lib_parse, bm_stark_field, bm_str_concat, bm_str_readonly_param, bm_structaref, bm_structaset, bm_jekyll_lite, bm_sinatra_mini, bm_micro_lisp. Wall time of bm_threaded_render was within noise on this machine (faster in a 25-run series, slower in two shorter ones).

## Testing

- New `test/frame_slot_string_temp.rb` (also in gc-stress-test; expected output from ruby 3.3.6), and a shape check in `tools/infer_test.sh`. With the String slots blanked out the test gives wrong output at stress 1 and aborts at stress 2.
- Every test whose name touches gc, str, string, fiber, thread, rescue, ensure, frame or root: 3,376 of 3,376 pass. Random samples of the rest: 2,699 of 2,701 pass (`socket_inspect` and `tcp_server_nil_host` fail on master in this sandbox too); 299 of 300 sampled package tests (`tmpdir_env_order`, same on master).
- `tools/gc_stress_one.sh` (stress 2, verifier off and on) on the 325 sampled tests whose C has a String slot: all pass.
- Targets: gc-stress, gc-phases, gc-locality, gc-nogc-poll, gc-minor, gc-none, threaded-render, decisions, link-names, backtrace. Fluxpinel builds.
- Generated C of 1,575 programs differs between the trees only in roots, slots and frame sizes.
- The full `make gate` result will follow in a comment once it finishes.

## For review

- The list of functions in `frame_str_value` is the part to check: each must only ever answer a Ruby String's bytes or NULL. `sp_sprintf`, `sp_sym_to_s`, `sp_class_to_s` and `sp_poly_to_s` were left out as not shown.
- Left as roots: setjmp-guarded bodies, ternaries and unlisted calls in statement expressions, initialisers over 4,096 characters, plain `char *` temporaries, functions with no frame. About 900 of the 1,241 roots left on spin are pointer temporaries on paths that may not run, and about 266 of the original String roots were static literals that need no root; neither is touched here.
- Happy to narrow the policy or the list if either looks like too much for one change.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
