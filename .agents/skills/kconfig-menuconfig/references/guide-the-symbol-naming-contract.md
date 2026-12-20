## The symbol-naming contract

`installer/Kconfig`'s header comment is the spec; the machinery lives in the
kconfiglib fork. Three prefix lists are hard-coded in different places and
**must be kept in sync** when you introduce a new special prefix:

| Prefix | Meaning |
|---|---|
| `PARAM_*` | Parameters of various types that flow into template rendering (the main "real" options) |
| `VAR_*` | Gcode macro variables (land in `gcode_macro` sections via `VAR_SECTION_MAP`) |
| `PIN_*` | String symbols representing pins |
| `BOOL_*` | Booleans, often driving a promptless int PARAM (historical pair; BOOLINT now replaces it) |
| `MMU_HAS_*` | Hardware capability flags (encoder, leds, heaters, sensors, ...) |
| `CHOICE_X` / `CHOICE_X_*` | Named choice "X" and its members |
| `UNSELECT_*` | Force-off switch: a type/board does `select UNSELECT_X` to hide/disable feature X's prompt (`if !UNSELECT_X` in the Kconfig) |

**The special-default behavior**: symbols (and `CHOICE_`-named choices) whose
name matches the list are written into `.mmu_config` with a trailing
` #~DEFAULT~#` magic token whenever they were *not* user-set (i.e. the saved
value is just the computed default). On the next menuconfig/olddefconfig load
(`load_config(..., filter_defaults=True)`) that assignment is parsed then
*cleared and marked `_was_default`* — so the symbol stays a **modifiable
default**: the user can change it, menuconfig shows
`(NOT DEFAULT)` and the **`r` key resets it** back to the default. Any other
name is a normal Kconfig variable whose saved value is always an explicit
assignment that never falls back to the default.

The three lists (re-grep the tuples when you touch one):

1. **write side** — which values get the ` #~DEFAULT~#` token:
   `Kconfig.write_config` in `kconfiglib.py` →
   `('PARAM_', 'VAR_', 'PIN_', 'BOOL_', 'MMU_HAS_', 'CHOICE_', 'UNSELECT_')`
   plus unnamed-check: choices must be *named* `CHOICE_*`.
2. **display side** — which get the `(NOT DEFAULT)` marker (i.e. are
   `r`-resettable in the UI): `_node_str()` in `menuconfig.py` →
   `('PARAM_', 'VAR_', 'PIN_', 'BOOL_', 'MMU_HAS_')` for prompted symbols;
   choices by name `CHOICE_*`.
3. **reset side** — what `r` may actually clear:
   `menuconfig._reset_node` → the 7-prefix tuple plus choice-member/sibling
   clearing for `CHOICE_` choices.

Note the three lists are *deliberately not identical* (e.g. `UNSELECT_` gets
a default token but no `(NOT DEFAULT)` marker — it's a hidden switch the user
isn't meant to fiddle with). Don't "simplify" them into one without deciding
what the UI behavior should be.

**`VAR_*`** (macro variables) and **`PIN_*`** get the token but their *cfg*
landing spot differs: `VAR_*` values are copied into `gcode_macro` sections
per `VAR_SECTION_MAP` in `installer/build.py` (`variable_<name>` options),
not into hardware files.

**Naming trap — array grouping.** `KConfig.as_dict()` collapses any symbol
matching `^(.+_)(\d+)$` with index ≤ `max_gate` (the root `installer/Kconfig`'s
last gate index; item 10 below) into a **list** in the render dict
keyed by the prefix *including its trailing underscore*
(`PIN_EJECT_BUTTON_0..11` → `PIN_EJECT_BUTTON_: [..]`, used in templates as
`(PIN_EJECT_BUTTON_|d)[i]`); the individual `FOO_<n>` keys are then absent.
A *single* surviving match is ungrouped again (it's just a name that happens
to end in digits). Choice members are exempt (checked *before* grouping) —
which is exactly what keeps version-numbered names like
`MMU_TYPE_ERCF_1_1` from corrupting the dict. Consequences:

- Don't name two unrelated real symbols `FOO_1`, `FOO_2` unless you *want*
  them rendered as one indexed list.
- A non-choice symbol whose name ends in a small integer is only safe if no
  sibling with the same prefix exists.
- The `> max_gate` index guard is a warning, not an error — `FOO_12` passes
  through verbatim under the default limit.
