## Checklist: adding / changing a symbol

**Help display limit: at most seven lines per Kconfig `help` block, including
blank lines.** Menuconfig can display only seven lines. Keep lines short enough
to avoid wrapping beyond that limit; put longer explanations in documentation.
Count lines *after* preprocessor expansion: a `$(nl)` adds one, and the
`$(pin_help)` every prompted `PIN_` symbol ends with (beside its
`validator "$(pin_validator)"`) adds two (syntax + example), so a pin's own
text gets five. `test_kconfig_validator.py` enforces the validator and the
limit for every prompted pin.

1. **Name it per the contract** above. A symbol that should be a *modifiable
   default* (user-tweakable, `r`-resettable) needs a special prefix **and a
   prompt**. Promptless symbols are invisible in the UI, can't get
   `(NOT DEFAULT)`/`r`, and — critically (pitfall 2) — kconfiglib only honours
   `user_value` for *visible* symbols.
2. **Pick the tree**: shared (entry point, guarded so it's absent from units)
   or per-unit. New topic file → name it `Kconfig.*` so the Makefile
   `kconfig_sources` wildcard sees it (that's what triggers
   `olddefconfig` refresh on existing installs).
3. **Wire it into the menu**: `source` it from `installer/Kconfig` (or a
   parent Kconfig file) at the right position. Use `menu "..."` with `help`
   for grouping, `comment "_"` / `comment "_Heading"` for separators,
   `if !UNSELECT_X` for disable-able features, `@repeat ... max=$(max_gate)@`
   for per-gate expansions (count = nodes per parse — pitfall 10; never a
   literal gate count), `prompt "..." if PARAM_NUM_GATES > $(i)`
   to hide surplus
   gates.
4. **Land it in a .cfg** (if it should): update the Jinja template(s) under
   `config/` — the `.cfg` *option name* is chosen by the template author
   (`num_gates : [[PARAM_NUM_GATES]]`), the Kconfig symbol only supplies the
   value. `VAR_*` → `variable_<name>` in a `gcode_macro` section. A
   parameter that must survive upgrade but isn't in any template → add it to
   `supplemental_params` (documented-but-commented) or `hidden_params`
   (legal-but-unexposed) in `build.py`.
5. **Defaults**: new symbols get their default filled into existing
   (stale) `.mmu_config` files automatically by `olddefconfig` on the next
   `install.sh`/`make` run. *Changing an existing symbol's default or
   semantics* changes what gets rendered for every installed machine —
   additive options over reinterpretation (CONTRIBUTING).
6. **Test it** (all of these run on a laptop, no printer):
   - Add/extend a profile in `test/hh/profiles.py` (a profile *is* a dict of
     Kconfig symbols) and run
     `make test UT=test_mmu_profiles.py` (config breadth) and/or
     `UT=test_mmu_config.py` (rendering + a few direct-kconfiglib tests).
     The harness (`test/hh/cfg.py`) renders the **real** templates, so a
     renamed param or broken `[% if %]` guard shows up as a boot failure.
   - `make console ARGS='--profile boxturtle'` — boots the rendered config in
     the fake-Klipper harness.
   - **Pinning a *default* takes a profile that does NOT set the symbol.**
     Profile `syms` are explicit user values; an unset symbol is what
     exercises the computed default. Register render-only profiles in the
     tuple appended to `CONSOLE_PROFILES` in the `PROFILES` dict (not in
   `CONSOLE_PROFILES` itself) and assert on the
     rendered text from `cfg.render(profile)` (parse the section; see
     `TestBoxTurtleRender.test_led_effect_defaults_are_preserved`).
   - **The fake Klipper never validates an i2c bus name against a chipdef**
     (`bus.py` just records it). A made-up bus like `i2c3_PC0_PC1` (stock
     STM32F446 i2c3 is PB3/PB4 or PC8/PC9 — the historical MMB 2.0
     default; the name no longer appears in the tree) passes the whole
     harness and dies at real-machine boot — check bus names against the
     target Klipper's chipdef by eye (a real one: `i2c2_PB10_PB11` in
     `boards/Kconfig.tzb_1_0`).
   - `make verify_pickle` — regression check that every explicit
     `CONFIG_*` assignment survives `as_dict()` (see pitfall 2).
   - `make menuconfig` interactively (needs the real env context; normally
     reached via `./install.sh -i`). To automate it, drive it through a pty;
     see the notes at the end of extension catalog item 22.
7. **If you touched the fork itself** (`as_dict`, load/write, menuconfig):
   the tests for it are `make verify_pickle` (pickle consistency),
   `make test UT=test_menuconfig.py` (`test/installer/test_menuconfig.py`,
   menuconfig cursor behavior), and
   profile tests. The vendored base is kconfiglib **v14.1**; the HH changes
   are not marked inline, so to get the change list diff against an upstream
   v14.1 copy (Klipper vendors one in `lib/kconfiglib/`, plus its own small
   `kconfiglib.patch`).
