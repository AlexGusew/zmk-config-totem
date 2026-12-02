# ZMK config: TOTEM (Mechboards build)

ZMK firmware for a [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) 38-key split keyboard
(Seeed XIAO BLE) bought from Mechboards.

- **Keymap:** recreates the [Mechboards stock layout](https://guides-mechboards.gitbook.io/guides/getting-started/totem):
  QWERTY with home-row mods, and BASE / NAVI / SYM / ADJ layers.
- **ZMK Studio:** enabled on the left (central) half over Bluetooth and USB, with no unlock step.
- **Changes from Mechboards stock:** regular digits (no Num Lock needed), vim arrows on
  hold right SPACE + H J K L, extra symbols on SYM (` ~ _ | *), SUPER on the outer left thumb,
  SPACE on both center thumbs (hold: NAV left, SYM right), Enter on the outer right thumb,
  outer left key blank, ' on the outer right key, no arrows or BT clear on NAV,
  "timeless" home-row mods, both batteries reported, and deep sleep after 15 min idle.
- **ZMK version:** pinned to `v0.3`.

## Editing

- Live, for key assignments only: [ZMK Studio](https://zmk.studio).
- Everything else (combos, macros, hold-tap timing, layers): open this repo in
  [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/), or edit
  `config/totem.keymap` directly. Each push builds new firmware in GitHub Actions.

## Flashing

1. Download the `firmware` artifact from the latest Actions run.
2. For each half: plug it in, double-tap reset, and copy the matching `.uf2` onto the `XIAO-SENSE` drive.
   - Left: `totem_left-seeeduino_xiao_ble-zmk.uf2`
   - Right: `totem_right-seeeduino_xiao_ble-zmk.uf2`
3. When switching firmware, or if the halves won't connect to each other, flash
   `settings_reset-seeeduino_xiao_ble-zmk.uf2` to both halves first, then the real firmware.
   Also remove TOTEM from the computer's Bluetooth devices and pair it again.

## Layout

```
 ADJ layer (hold both SPACE keys)
   Q  sys_reset      W  BT clear       E  output toggle (USB/BLE)
   A  bootloader     S  BT next        X  BT previous
   outer-left        Studio unlock (not needed: locking is disabled)
```

## Credits

- Shield and original keymap: [GEIGEIGEIST/zmk-config-totem](https://github.com/GEIGEIGEIST/zmk-config-totem) (shield files are MIT, per their SPDX headers)
- Physical layout geometry: [BildermanKawasaki/zmk-keyboard-totem](https://github.com/BildermanKawasaki/zmk-keyboard-totem) (MIT)
