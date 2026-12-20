## Tree layout

```
installer/
  Kconfig                 # ROOT. Header = extension docs. Env plumbing,
                          # multi-unit branching (two different menu trees),
                          # source order
  Kconfig.<topic>         # one file per feature: name, num_gates,
                          # selector_type, endstops, options, pins, heater,
                          # fans, leds, encoder, espooler, nfc_reader, ...
                          # Convention: "# Sets/Defines parameter tokens:" header
  mmu_types/ (+ starters/)  # rsource "Kconfig.*" — one file per machine type
                            # (each inlines Kconfig.capabilities; see the
                            #  cross-file section below)
  components/           # shared fragments sourced once per consumer (TMC driver)
  boards/ (+ custom/, per_gate/)  # MCU/board selection; pin defaults
  connection/           # MCU serial/CAN auto-discovery ($(shell) heavy)
  servos/  sensors/  toolheads/  macro_vars/
  lib/kconfiglib/       # VENDORED FORK: kconfiglib.py, menuconfig.py,
                        # olddefconfig.py, kconfigfunctions.py,
                        # test_kconfig_pickle_consistency.py
  build.py              # KConfig(as_dict/get/getint/is_enabled/is_selected),
                        # ParsedKConfig pickle, render_template, HHConfig merge,
                        # supplemental_params/hidden_params, VAR_SECTION_MAP
  parser.py             # layout-preserving .cfg parser (ConfigBuilder)
  upgrades.py           # version-upgrade transforms (Upgrades)
```

The root Kconfig builds **two different menus**: `if MULTI_UNIT_ENTRY_POINT`
(shared/printer-level options: MMU_UNITS list, toolhead, options, purging,
speeds, macro vars, shared pins, paths) vs `if !MULTI_UNIT_ENTRY_POINT`
(per-unit: MMU type, board, connection, pins, endstops, ...). Per-unit files
are excluded from the entry-point tree via `if !MULTI_UNIT` guards (e.g.
toolheads/Kconfig appears in *both* — standalone machines keep it per-unit).
Printer-level capabilities (`MMU_HAS_SENSOR_TOOLHEAD/EXTRUDER/TOOLHEAD_CUTTER`)
reach unit parses from the top-level config through `KCONFIG_PARENT`
(`$(printer-flag,SYM)` in the root `Kconfig`, `shared_components.PRINTER_FLAGS`; n
with no parent), feeding promptless `MMU_HAS_*` defaults in its
`if MULTI_UNIT && !MULTI_UNIT_ENTRY_POINT` block.
