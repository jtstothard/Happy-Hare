## Machine- and board-specific defaults (cross-file)

**Machine- and board-specific defaults MUST live in the matching machine type's `mmu_types/Kconfig.<mmu>` file (inside its `if MMU_TYPE_X` block, or as `BOARD_TYPE` choice default) or the matching board's `boards/Kconfig.<board>` file — never in a feature `Kconfig.<topic>`.** A feature file stays machine- and board-agnostic; a `default ... if MMU_TYPE_X` / `if BOARD_TYPE_X` line in a feature file is a rule violation even when it happens to work (earliest-default-wins, below).

Machines and boards get their own defaults by re-declaring the same `config` in
`mmu_types/Kconfig.<mmu>` (inside the `if MMU_TYPE_X` block — no `if` on the
default needed) or `boards/Kconfig.<board>` with just an added `default` —
no prompt, no repeated help. The nodes merge into one Symbol (upstream Kconfig: same-name
`config` definitions merge; prompts add, defaults add). Gotchas, all bitten
in this repo:

- **A default's condition is evaluated as an expression against the
  current values of the symbols it references.** The parser stores the
  explicit `default <val> if <cond>` condition (the `_T_DEFAULT` branch of
  `_parse_props`); `_propagate_deps` then ANDs in the node's own
  `depends on` and every enclosing `if`/`menu` dependency — so a plain
  `default <val>` inside an `if BOARD_TYPE_X` block is correctly scoped
  with no repeated condition (this is how all board/machine files are
  written). What surprises people is the *evaluation*: conditions are
  checked against the symbols' computed values, and for a promptless
  (invisible) symbol the user value is discarded (pitfall 2) — so a
  condition can silently fail to match for a reason that has nothing to
  do with scoping.
- **The earliest-parsed default wins** for strings (`Symbol._node_ordered_string_default()`,
  called from both `Symbol.str_value` and `Symbol._str_default`, so it decides
  both the computed value and the min-config write). The per-unit branch of
  the root `Kconfig` sources `mmu_types/Kconfig`, then `boards/Kconfig`, ahead
  of `Kconfig.mmu_additions` and the other feature files, so a satisfied
  machine-type or board default beats a feature file's later `default ""`
  (`test/installer/test_board_defaults.py` pins the board side of this).
  Exception: the files the type files inline (the `Kconfig.capabilities`
  bullet below) are parsed inside `mmu_types/`, *before* `boards/Kconfig`, so
  for their symbols a satisfied default in the selected type's copy beats a
  board's.
- **A named `choice` can gain members from another file; an unnamed one
  can't.** Re-opening `choice CHOICE_X ... endchoice` with just the new
  `config` lines adds them to the same choice; give each one a `depends on`
  its board or type so it shows only there: a member inside the board's `if`
  block is still offered on every board. `boards/per_gate/Kconfig.slb` and
  `Kconfig.ebb_gen1` add their i2c buses to `CHOICE_*_I2C_BUS_$(gate)` this
  way; regular boards use `components/Kconfig.i2c_board_bus`, which does it. A machine/board file
  can also steer an existing choice with `default <CHOICE_MEMBER> if <cond>`.
  Selection is first-satisfied over the merged `choice.defaults` list, in parse order
  (`Choice._selection_from_defaults`; the member must also be visible) —
  a default in an earlier-sourced type or board file precedes the feature
  file's own `default` lines (same exception as above); within one file, put the new board-specific
  line *above* the older, more general ones.
- **`Kconfig.capabilities` is inlined once per machine type.** Every
  `mmu_types/Kconfig.*` (incl. `starters/`) sources it (and through it
  `Kconfig.selector_type`, `Kconfig.bypass`, `Kconfig.filament_buffer`) inside its own
  `if MMU_TYPE_X` / family block; some also source `Kconfig.num_gates` and
  `servos/Kconfig` there. `Kconfig.mmu_additions` and the other feature files
  are sourced only from the root. Each inlined copy is a definition site of
  the same ONE object, and `_propagate_deps` ANDs the copy's type guard into
  its defaults, so only the selected type's copy is live. To steer a
  capabilities symbol from a type file, put the `default` line *above* that
  file's own `source "Kconfig.capabilities"`. To see what actually merged,
  introspect `sym.nodes` (parse order) or `kc.choices` (`choice.defaults`
  accumulate in parse order) and evaluate conditions with module-level
  `kconfiglib.expr_value`; fork expr nodes are tuples, the tree root is
  `kc.top_node`, locations are `node.filename`/`node.linenr`.
- **Board type and per-gate MCU are mutually exclusive in the tree.**
  `boards/Kconfig` sources `boards/per_gate/` (EBB Gen1 / SLB) *instead of*
  the normal board set when `MMU_HAS_PER_GATE_MCU` is set — so
  `BOARD_TYPE_MMB_2_0` (and the other normal boards) cannot be selected in a
  per-gate-MCU config. EMU implies it and selects `SHOW_PER_GATE_MCU`, which
  shows "Per-gate MCUs?" in Design attributes, so a unit driven by one board
  turns it off and gets the normal boards, one `[mcu]` and one CPU
  temperature sensor. A board file's defaults only ever apply to devices on
  *that board's* MCU: defaulting a per-gate device's bus from the main
  board's Kconfig is either dead code (per-gate-MCU configs) or a hardware
  collision (per-gate devices on one shared MCU can't share a fixed-address
  i2c bus — see the per-gate NFC help in `Kconfig.nfc_reader`).
