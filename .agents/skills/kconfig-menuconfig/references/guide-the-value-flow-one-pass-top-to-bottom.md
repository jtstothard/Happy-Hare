## The value flow (one pass, top to bottom)

```
env vars ──(expanded at PARSE time)──▶ installer/Kconfig tree
                                          │ make menuconfig  /  make olddefconfig (stale only)
                                          ▼
                     .mmu_config  (+ .mmu_config_<unit> per unit in multi-unit)
                                          │ python -m installer.build --pre-parse-kconfig
                                          ▼   (KConfig.as_dict() → values + choices)
                     out/.mmu_config.pickle   (rebuilt when .mmu_config or a kconfig_sources file is newer)
                                          │ build_config_file(): render_template (Jinja, [[ ]] / [% %])
                                          ▼                              + HHConfig merge of the
                     out/mmu/*.cfg                              user's existing .cfg values
                                          │ install
                                          ▼
                     $(KLIPPER_CONFIG_HOME)/mmu/*.cfg
```

Load-bearing facts about the flow:

- **Env is consumed at parse time, not load time.** kconfiglib expands
  `$(VAR)` and `$(shell, ...)` while `Kconfig()` is being constructed. The
  vars (`UNIT_NAME`, `MCU_NAME`, `UNIT_INDEX`, `F_MULTI_UNIT`,
  `F_MULTI_UNIT_ENTRY_POINT`, `HH_VERSION`, `KLIPPER_HOME`, ...) must be in
  the environment *before* the parse — and in multi-unit they differ **per
  parse**, changing the tree's *shape* (whole symbol sets appear/disappear
  behind `if MULTI_UNIT_ENTRY_POINT`).
  `test/hh/cfg.py::_env()` is the reference implementation: assign (never
  `setdefault`) and restore around each parse.
- **Multi-unit = one entry-point parse plus one per unit, driven by
  `install.sh`**: one entry-point
  parse (`F_MULTI_UNIT_ENTRY_POINT=y F_MULTI_UNIT=y`, `UNIT_NAME="u0,u1,..."`
  becomes the `MMU_UNITS` list) plus one per unit
  (`F_MULTI_UNIT=y UNIT_NAME=uN MCU_NAME=uN UNIT_INDEX=N KCONFIG_PARENT=<top>`;
  the unit parse reads printer-level values from the top-level file itself). See `install.sh` `run_kconfig_top` /
  `run_kconfig_units` / `run_kconfig_one`. The per-unit config file and the
  installed `.cfg` files both gain a `_<unit>` suffix. A unit parse also
  reads the OTHER units' saved files (`KCONFIG_PARENT`) for components one
  unit shares with another — the owners' encoder/buffer names and an owner's
  capabilities; see [extensions item 13](../references/kconfiglib-extensions.md).
- **A unit's name is its identity** — per-unit Kconfig file, every section
  (except its encoder and buffer, named by their own PARAM, which defaults to the
  unit's name: item 13) and pin prefix, and the `mmu_<unit>_*` keys in `mmu_vars.cfg`. `MMU_UNITS`
  is a `sequence_editor` symbol (extension catalog item 21) so the list
  editor can record renames, removals and moves (a comma list alone can't) in
  `.mmu_config.MMU_UNITS.changes`, relative to `F_UNITS_BASELINE` (the
  *installed* `units:`). `installer/unit_migration.py` acts on it: `check`
  (only appending is allowed outside Replace mode, except before anything is
  installed), `kconfig` (renames/rewrites
  `.mmu_config_<unit>` before the per-unit menuconfig), `prepare` and `apply`
  (`prepare` captures installed history and appends an operation; `apply` verifies
  the installed history and retires old unit files). `PARAM_STATE_MIGRATION` is a
  hidden, `keep_when_hidden`, installer-owned symbol rendered as `state_migration`
  in `[mmu_machine]` in `mmu.cfg`. Refresh copy-back and cfg import must not overwrite
  it, and Kconfig name rewriting must never rewrite historical identities inside it.
  The installer optionally reads only the variables path in `PARAM_MMU_VARS_CFG`
  (expanding `~`), never writes it, and never searches printer configuration files.
  A valid matching checkpoint trims older history, retaining the checkpoint entry
  and all pending changes. Missing/invalid files or unmatched checkpoints leave
  history intact. Multiple installs before Klipper starts remain supported.
  At config load, `extras/mmu/mmu_state_migration.py` applies only history after the
  `mmu_state_migration_applied` checkpoint in Klipper's actual save_variables object.
  It renames/removes unit and encoder keys, remaps sensor disables and gate lists,
  invalidates obsolete selections, and stages the current layout before calibration
  or selector recovery. The checkpoint and migrated state use the same saved snapshot;
  failed saves retry, completed migrations never replay. A checkpoint absent from
  configured history is an error. Migration intent lives only in configuration;
  saved variables contain the applied checkpoint and current gate layout.
  Unrecorded changes with both disappearing and unfamiliar unit names are rejected
  before mutations; empty-name removal markers are excluded. Recorded renames remain
  automatic. Failed baseline/check/preparation/history verification stops installation
  before restart. Stable operation IDs and `.mmu_config.unit_migration` retain retry
  information until the installed template is verified. History is not pruned: the
  installer cannot know which operations have been applied without reading saved state.
  A **single unit** names itself instead: `UNIT_NAME` has a "Klipper object
  name" prompt (in `Kconfig.name`) only when `!MULTI_UNIT` and
  `F_UNITS_RESTRUCTURE=y` (Replace mode or a first install, the same rule as
  the MMU units list; otherwise a read-only comment shows it), and the Makefile
  takes `UNIT_NAME`/`MCU_NAME` from the saved `CONFIG_UNIT_NAME` for a
  single-unit config. Its `reparse_env` (extension catalog item 22) makes
  menuconfig re-parse on a rename so every derived default follows at once.
  install.sh still spots a rename (`F_UNIT_NAME_BEFORE` or `CONFIG_MCU_NAME`
  differ from `CONFIG_UNIT_NAME`), rewrites explicit values and forces a
  top-level `olddefconfig`. In multi-unit the prompt is hidden, so the name
  always comes from `MMU_UNITS`.
- **`make` itself reads the value file**: the Makefile does
  `-include $(KCONFIG_CONFIG)`, so any `CONFIG_*` symbol
  (`CONFIG_MULTI_UNIT`, `CONFIG_MMU_UNITS`, `CONFIG_UNIT_NAME`, `CONFIG_KLIPPER_HOME`, ...)
  steers the build (e.g. `unit_names`). Renaming such a symbol is a Makefile
  change too.
- **Staleness**: `kconfig_sources` in the `Makefile` = every `Kconfig*` file in
  `installer/` and up to two directory levels below it, plus `kconfigfunctions.py`
  and `kconfiglib.py`. The `kconfig_needs_update` target compares them by mtime
  against the value file (a unit file is also compared against its top-level
  file, `KCONFIG_PARENT`); when stale, `olddefconfig` (never menuconfig)
  refreshes the file with new defaults. New `Kconfig*` files are picked up
  automatically by the wildcard; files with any other name, or nested deeper,
  are invisible to this mechanism. The pickle rules list the same
  `$(kconfig_sources)` as prerequisites, so a Kconfig change re-pickles even
  when the value file is untouched.
- **User values survive by design; recorded defaults do not**: explicit user
  assignments in an existing `.mmu_config` are preserved, but a value saved
  with `#~DEFAULT~#` (choices included) is recomputed by every `olddefconfig`
  and menuconfig load. So changing the *default or meaning of an existing*
  symbol or choice reaches installed machines that accepted it (see
  CONTRIBUTING: such changes "will probably be rejected"). `olddefconfig.py`
  prints every such change to stderr (`change_report`), which is what
  `install.sh` shows under "Updating Kconfig defaults".
- **Renaming a symbol discards the user's value unless it is in the rename
  table.** kconfiglib drops an assignment whose symbol no longer exists, and
  its `warn_assign_undef` is off unless `KCONFIG_WARN_UNDEF_ASSIGN=y` (nothing
  here sets it), so an unhandled rename loses the old line with *zero*
  diagnostics and the new name takes its default.
  `installer/upgrades.py` does not help: it renames options and sections in
  the generated Klipper `.cfg` files, not Kconfig symbols.
  **The hook is `HH_RENAMED_SYMBOLS`** in the kconfiglib fork (old name → new
  name), applied by `Kconfig._migrate_renamed_symbols` at the end
  of `load_config(replace=True)`.
  Add an entry in the same commit as the rename; entries can be dropped a
  major version later. Because it runs inside the loader, every caller gets
  it (menuconfig, olddefconfig, `build.KConfig`, the test harness), per-unit
  `.mmu_config_<unit>` files are covered for free, and there is no file
  rewriting — so none of the mtime/glob/ordering hazards of a text pass apply.
  Two things it must keep doing, both covered by
  `test/installer/test_kconfig_rename_migration.py`:
  - **Honour `filter_defaults`.** menuconfig/olddefconfig pass `True` and
    clear a `#~DEFAULT~#` line; `build.py` passes `False` and applies it.
    Treating them alike freezes an old default as a user value.
  - **Handle `# CONFIG_X is not set`**, a different regex from `KEY=VALUE`,
    and how a saved config records what was turned *off*.
  **Its one limit:** it runs after `make` has done `-include $(KCONFIG_CONFIG)`
  and after `install.sh` has sourced the same file as shell, so a symbol that
  *those* read by name (`MULTI_UNIT`, `MMU_UNITS`, `KLIPPER_HOME`, …) still
  cannot be renamed this way — that needs a pass that rewrites the file.
- **A shared definition can be a component.** `installer/components/Kconfig.*`
  is sourced once per consumer with `prefix := X` preprocessor variables, so
  one definition generates `PARAM_X_…` for each. `installer/Kconfig.purging`
  and `installer/components/Kconfig.tmc_driver_*` are the worked example;
  `components/Kconfig.environment_sensor` (type, i2c bus, address) is
  sourced from inside an `@repeat` (once per gate) as well as once for the
  shared sensor, and itself sources `components/Kconfig.i2c_bus`, the bus type,
  bus name and `PIN_*_I2C_SCL/SDA` pins every i2c device shares with the NFC
  reader. Its bus choice declares only "Custom bus name" (blank = the MCU's
  default bus); board files add the buses they route through
  `components/Kconfig.i2c_board_bus` (one source per bus: board condition, a
  tag unique across boards, Klipper bus name, label, and per device whether
  to offer and preselect it). Klipper's bus names depend on the chip family
  (`i2c3` on F4, `i2c3_PB3_PB4` on G0, `i2c0a` on RP2040): take them from
  the target's `src/stm32/i2c.c`, `stm32f0_i2c.c` or `src/rp2040/i2c.c`
  ([references/environment-sensors.md](../references/environment-sensors.md)
  has the Klipper sensor facts and design behind it). Three rules: re-assign every variable immediately before each `source`
  (they are global for the whole parse); keep an enclosing `if` away from
  the defaults, because `_propagate_deps` ANDs it into defaults as well as
  prompts; and pad prompts with `$(pad,width,text)` rather than literal
  spaces. TMC does the second by splitting declarations from prompts.
  `components/Kconfig.servo` (every `[mmu_servo]`: selector, vent incl.
  per gate, Blobifier, gantry, cutter) does it in one file: the caller
  sources it outside its feature `if` and passes the prompt condition as
  `servo_visible` (extension 23), straight after the toggle the prompts
  should nest under.
- **The one-file servo shape needs a prompt on every node.** A promptless
  node's automatic-submenu test looks at its `dep` (`_auto_menu_dep`), and
  outside the `if` that dep can't mention the toggle, so the first one ends
  the submenu. TMC's derived symbols (`PARAM_*_TMC`, `BOOL_*_TMC_*`) can't
  have prompts, so merging its types into the menu fragment drops the
  Blobifier stepper prompts out from under "Have Blobifier?"; that is why it
  stays split. Where losing defaults while hidden is fine, as for the
  environment sensor, source the whole thing inside the `if` instead.
  Callers' differences go in variables, servo style: an optional prompt is
  `prompt "…" if $(flag) && …` (the servo's initial angle), extra help lines a
  `$(nl)`-prefixed hint, and extra choice members a re-opened named choice
  in a board file (the buses `components/Kconfig.i2c_bus` offers).
- **Pins always carry their MCU prefix, typed by the user.** A template never
  prepends one: the environment sensor's did, until v4.1 moved that into the
  value (`HH_MCU_PREFIXED_RENAMES`, extension catalog item 20).
