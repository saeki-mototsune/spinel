Fluxpinel's CI on master fails two steps (the workflow is continue-on-error on pushes, so the run still shows green). Both started with merges of Dec 20-21:

1. `make test` stops in park-audit:

       build/bop_gen_out.c:7274: fx_bop_792 calls sp_File_reopen_io with the walker lock

   Since c883886fe, `IO#reopen(io)` that changes the side of the stream goes through `sp_io_stream_reside`, which reaches `sp_safepoint`, so `sp_File_reopen_io` can park. The generated wrapper of the `reopen` row kept the walker lock. `bop_gen`'s `parks()` list now has `sp_File_reopen` (a prefix, so it covers `sp_File_reopen_io`), and the wrapper runs the call under `FX_UNLOCKED_ROOT`, as `src/global.c` already does for `sp_File_reopen`.

2. `make regress` stops on one test:

       regress: frozen_string_literal_per_file: fx_differs line 2: want "true\n", got "false\n"

   That spinel test pins spinel's rule that `# frozen_string_literal: false` is ignored. Since c275687bd (#16927) Fluxpinel honors the comment as CRuby does, so the test's answer is no longer Fluxpinel's. It leaves `tools/oracle_agree.txt`, as `make agree` would take it off; `fluxpinel/test/m3/frozen_string_false.rb` covers the CRuby behavior.

Checked: with the change, `ruby tools/park_audit.rb .. src/*.c build/bop_gen_out.c` reports `0 calls keep the walker lock` (it reported 1 before), and `fx_bop_792` is generated with `FX_UNLOCKED_ROOT`. The regress step needs CRuby 4.0; this PR's Fluxpinel run checks it.
