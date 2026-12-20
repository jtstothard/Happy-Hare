---
name: kconfig-menuconfig
description: How to modify Happy Hare's Kconfig/menuconfig installer — the Kconfig tree under installer/, the HH-extended kconfiglib fork, the .mmu_config value flow (menuconfig → pickle → Jinja templates → merged .cfg), and the symbol-naming contract (PARAM_/PIN_/BOOL_/MMU_HAS_/CHOICE_/UNSELECT_ and the #~DEFAULT~# modifiable-defaults mechanism). Use this whenever adding, renaming or removing Kconfig symbols, restructuring menuconfig screens, changing defaults, touching installer/lib/kconfiglib or installer/build.py, wiring a config option through to config/ templates, debugging "my option doesn't show in menuconfig / doesn't persist / gets reset / renders wrong in the built .cfg", or dealing with the multi-unit entry-point vs per-unit config shape — even if the request is phrased as a plain config-option change, because in this repo a config option IS a Kconfig symbol.
---

# Kconfig / menuconfig

Happy Hare's machine configuration is a **Kconfig tree** (Linux-kernel style)
that `make menuconfig` turns into a plain `CONFIG_*` value file
(`.mmu_config`, gitignored), which the build then turns into the rendered
Klipper `.cfg` files. Kconfiglib is **vendored and forked** at
`installer/lib/kconfiglib/` — the fork adds HH-specific language features
([references/kconfiglib-extensions.md](references/kconfiglib-extensions.md) is
the full catalog). The block comment at the top of `installer/Kconfig` is the
authoritative in-repo documentation of those extensions — keep it updated when
you change the fork.

For The value flow (one pass, top to bottom), read [the relevant procedure](references/guide-the-value-flow-one-pass-top-to-bottom.md) before that step. Resolve commands from the skill root.

For The symbol-naming contract, read [the relevant procedure](references/guide-the-symbol-naming-contract.md) before that step. Resolve commands from the skill root.

For Tree layout, read [the relevant procedure](references/guide-tree-layout.md) before that step. Resolve commands from the skill root.

For Checklist: adding / changing a symbol, read [the relevant procedure](references/guide-checklist-adding-changing-a-symbol.md) before that step. Resolve commands from the skill root.

For Machine- and board-specific defaults (cross-file), read [the relevant procedure](references/guide-machine-and-board-specific-defaults-cross-file.md) before that step. Resolve commands from the skill root.

## Pitfalls (each one has bitten a past session — they're in code comments)

1. **Env at parse time.** Get env wrong and pins silently render as `:PD5`
   (no chip) instead of `unit0:PD5` — wrong output, no error. `cfg.py`'s
   `assert_sane()` catches the chip-less form; only the per-parse
   assign/restore discipline catches the wrong-chip form. The same fact means
   editing a symbol in menuconfig can't change defaults derived from env —
   unless the symbol has `reparse_env` (extension catalog item 22), which
   re-parses with the new value.
2. **The visibility trap.** kconfiglib discards `Symbol.user_value` (and
   `Choice.user_selection`) when the symbol is *not currently visible*,
   falling back to the computed default. `build.py`'s `KConfig.get/getint/
   is_enabled/is_selected/as_dict` all deliberately read the raw user value
   first — many HH symbols are promptless-by-design and rely on that. If you
   add a new way of reading values, replicate the fallback and run
   `make verify_pickle`; `test_kconfig_pickle_consistency.py` exists because
   this exact class of silent value-dropping has happened several times.
   Related: BOOL `user_value` is an int tristate (0/1/2), not `"n"/"y"` —
   normalize with `TRI_TO_STR`. The write side has the same trap: saving
   writes a hidden symbol's default, losing a customization when its parent
   is off. `keep_when_hidden` (extension catalog item 25) saves the user value
   instead, including promptless symbols, for options whose hidden value isn't imposed.
   Without an assigned user value, calculated defaults remain unchanged.
3. **`#~DEFAULT~#` is live syntax** inside `.mmu_config`. `saved-config-value`
   (a kconfiglib preprocessor function, `kconfigfunctions.py`, cached by
   mtime+size) and the load path both parse it. Tooling that rewrites value
   files must preserve the token.
4. **`$(shell, ...)` is expensive.** kconfiglib forks a shell each time a
   `$(shell, ...)` is expanded, and a recursively-expanded (`=`)
   *parameterized* macro re-expands on **every reference**. The root
   Kconfig keeps its three discovery calls (serial devices, CAN interfaces,
   CAN UUIDs) in simply-expanded `:=` variables, evaluated once per parse;
   the per-gate lookups built on them (`serial_device`, `canbus_connection`,
   ...) call Python preprocessor functions registered in the `functions`
   dict of `kconfigfunctions.py` (tested by
   `test/installer/test_kconfigfunctions.py`). Put a new deterministic
   helper there, not in a `$(shell)` inside an `=` macro. The harness's
   `_render_kconfig_cache` in `test/hh/cfg.py` reuses a parsed tree only
   for an identical environment, because env changes between parses.
5. **Makefile traps**: inline `#` comments pad values with leading spaces
   (see the comment at the top of the `Makefile` — keep comments on their
   own line); any *new interactive* make goal must be added to the
   `$(filter ...,$(MAKECMDGOALS))` exclusion list in the output-sync probe
   or `--output-sync` buffers its prompt away; the value files are
   `.PRECIOUS`. `make variables` prints which interpreter
   each half (test vs installer) settled on.
6. **`Kconfig` resolves via `srctree`**: the Makefile exports
   `srctree := $(SRC)/installer`, which is why `make menuconfig Kconfig`
   works from the repo root and why `rsource` (relative-to-file) vs `source`
   (relative to srctree) matters in this tree.
7. **Version coupling**: the `happy_hare_version` symbol renders
   `$(HH_VERSION)`, which `install.sh` sed-extracts from
   `extras/mmu/mmu_constants.py`; `mmu_machine.py` refuses to boot on a
   config whose major.minor is older than the code. Keep them in lockstep
   with the git tag.
8. **Config parse errors are reported, not fatal**: `build.py`'s
   `report_parse_errors` — unparseable lines in printer.cfg/moonraker.conf
   survive verbatim (marked `# !! HAPPY HARE PARSE ERROR`) but lines in the
   HH-generated files are *lost* because those files are regenerated from
   templates. Loud warnings on both.
9. **Array grouping changes the shape of `as_dict()`.** `FOO_0..N` are
   collected in a post-pass into `result["FOO_"]`, and the individual
   `FOO_<n>` keys are not emitted — except a singleton, which is restored
   under its own name. So a second symbol with the same prefix turns a
   template's `[[FOO_0]]` into an undefined name, and a list key could
   overwrite a scalar literally named `FOO_`. `as_dict()` iterates every
   defined symbol, whether or not its `if` conditions hold, so conditions
   don't prevent this: if a board file re-declares per-gate indexed
   symbols, re-declare only the names the feature file already declares
   (a re-declaration merges; a new index is a new list element).
10. **`@repeat`'s cost is the count, not the macro.** Each expanded line
   becomes real symbol nodes on *every* `Kconfig()` construction (multi-
   unit pays it per unit), so a `min=0 max=$(max_gate)` block costs 12× the
   body's node count per parse — but writing the 12 copies out by hand costs
   exactly the same, so don't unroll for speed. Keep counts to what is
   needed and prefer `@repeat` over hand copies. A count used in more than
   one place belongs in a preprocessor variable (`max=$(var)`), which
   Python can read from `kconf.variables` instead of keeping a copy.
   The per-gate count is `max_gates` in the root `installer/Kconfig`
   (`max_gate` is its last index): 12 unless `./install.sh -g N` raises it,
   which exports `F_MAX_GATES` and is saved as `MAX_GATES` so later runs keep
   it (install.sh reads it back; Kconfig falls back to the saved value for a
   bare `make menuconfig`). A raised limit costs every parse.

## Quick reference

```bash
make menuconfig                # interactive (usually via ./install.sh -i)
make olddefconfig              # fill new defaults into .mmu_config (stale-only in install.sh)
make verify_pickle             # every explicit CONFIG_* assignment survives as_dict()
                               # (needs an existing .mmu_config)
make variables                 # interpreters + file sets, printed
make test  UT=test_mmu_config.py | test_mmu_profiles.py | test_menuconfig.py
                               # or: make test ALL=1  — whole suite, non-interactive
make console ARGS='--profile boxturtle'
make diff                      # installed vs freshly built configs
```
