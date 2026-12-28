<!-- claude-projects-attribution: {"github_login":"saeki-mototsune"} -->
Next in the compile-time series (#19683, #19695, #19897). Every class of a program compiled its own free-list pool: seven variables, a recycler (121 RTL lines), and the pop, relink and memset of `SP_POOL_NEW`, written out again wherever `sp_X_new` was inlined. With the slab allocator on, which is the default on a hosted build, none of that runs: the pool only serves the malloc fallback (`SPINEL_GC_SLAB=0`, a target with no slab). It came to about 260 RTL lines per class for code the default configuration never executes.

## What this changes

- The pool is one struct per class (`sp_pool`, `lib/sp_alloc.h`) instead of seven statics.
- `SP_POOL_NEW` is `sp_slab_on > 0 ? sp_gc_alloc_sized(...) : sp_pool_new(&pool, size, scan)`. The slab path gains no call and no load.
- `sp_X_pool_recycle` is a call of `sp_pool_push`. `sp_pool_new`, `sp_pool_push` and the Marshal loader's `sp_pool_new_at` live in `lib/sp_alloc.c`; the threaded archives compile the CAS pop and push.
- An `SP_NO_SLAB` build, where the pool is the only allocation path, keeps the pop and push written out in place (`sp_pool_new_inline`, `sp_pool_push_inline`, the same bodies).
- The struct is named `sp_pool_of_X`. As a side effect a class with a method called `pool_head` or `pool_count` compiles now (it collided with the pool's variables); `test/method_named_like_runtime.rb` covers it.
- `SPINEL_ALLOC_SITES=1` names the allocating function for a popped object too (it named that function's caller); sites in the default mode are unchanged.

## The cost, stated up front

On a hosted build run with `SPINEL_GC_SLAB=0` (or where the slab reservation fails), an allocation from the pool and its recycling take about 33 instructions more: the calls, and a memset whose size is no longer a compile-time constant. A loop of 5 million small objects goes from 472.3M to 639.8M instructions (+35%), bm_ao_render from 958.3M to 1109.6M (+16%), bm_binary_trees +10%, bm_rbtree +1.1%. The default mode and `SP_NO_SLAB` builds do not pay this (below). If that fallback's speed on hosted builds matters more than I assumed, the pop can stay inline there as well at the price of most of the compile-time gain; I am glad to change it.

## Compile time

cc1 instructions at -O2 with the PCH (millions, cachegrind):

| program | before | after | |
|---|---:|---:|---:|
| test/obj_array_ivar_shared_row.rb | 11922.0 | 7853.0 | -34.1% |
| 22 small classes | 2515.2 | 1685.0 | -33.0% |
| 12 small classes | 1697.5 | 1280.3 | -24.6% |
| test/feature_hook_many_classes.rb | 851.8 | 757.9 | -11.0% |
| benchmark/bm_tree_walker.rb | 1380.3 | 1248.5 | -9.5% |
| benchmark/bm_ao_render.rb | 5296.5 | 5011.7 | -5.4% |
| benchmark/bm_micro_lisp.rb | 3863.3 | 3688.4 | -4.5% |
| benchmark/bm_binary_trees.rb | 2440.0 | 2412.5 | -1.1% |
| `puts 1` | 176.2 | 176.2 | 0 |

## Run time

cachegrind instruction counts, outputs identical (millions):

| program | default | `SP_NO_SLAB` build |
|---|---|---|
| 5M small objects | 420.3 -> 415.3 | 434.4 -> 441.9 (+1.7%) |
| bm_ao_render | 933.8 -> 912.5 | 915.5 -> 891.6 |
| bm_binary_trees | 30.08 -> 29.67 | 38.42 -> 38.38 |
| bm_rbtree | 225.4 -> 224.9 | 252.3 -> 252.9 |
| bm_tree_walker | 1954.3 -> 1954.2 | 1972.8 -> 1973.2 |

## Testing

- 3,385 tests from test/ on the rebased branch (every test whose name touches pool, gc, alloc, marshal, struct, finalizers, weak references or ObjectSpace, plus every 8th of the rest): all pass. Before the rebase a wider sample of 7,147 passed except `socket_ipv6_and_class_methods`, which fails the same way on master in the sandbox this ran in.
- The 3,273 tests named gc, pool, alloc, marshal or class also run with `SPINEL_GC_SLAB=0`: same result as master run the same way.
- Threads (mt archive): `pool_recycle_parallel_sweep` and `marshal_load_threads` correct 15 times in each mode; a C harness with 8 threads pushing past the cap matched on count, high-water mark, freed, zeroing and header bits. TSan is clean with the slab on; with it off it reports `sp_gc_pool_relink` against `sp_pool_try_pop`, the same pair master reports.
- Targets run separately: gc-stress-test, gc-none-test, gc-nogc-poll-test, gc-phases-test, gc-minor-test, gc-locality-test, mcu-defines-check, cext-gc-test, cext-build-test, cext-exceptions-test, link-names-test, poly-cold-test, incremental-test, unit-stability-test, infer-test, exceptions-abort-test, thread-puts-test, threaded-render-test.
- Archive variants built: rt, mt, nogc, mt_nogc, cext, cext_mt, pic, mt_pic, noexc, noexc_report, mt_tsan. Generated units also compile with clang, `SP_PORTABLE`, -O0 and `SP_NO_SLAB` with `SP_THREADS`. Fluxpinel builds without changes.
- Not built here: wasm, emscripten, newlib, win32, -m32.
- The full `make gate` result will follow in a comment once it finishes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
