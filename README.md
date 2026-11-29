# Totem

![Totem keymap layout](img/totem.svg)

## Build and flash

Push to GitHub or run **Build ZMK firmware** from Actions, then download and
extract the firmware artifact. Put each half in bootloader mode (usually
double-tap Reset). On macOS, flash the matching UF2s left-to-right:

```sh
./scripts/flash-half /path/to/totem_left.uf2 /path/to/totem_right.uf2
```

The helper uses `/Volumes/XIAO-SENSE` by default (`KEYBOARD_MOUNT` overrides
this). Elsewhere, copy each UF2 to its half's mounted bootloader drive.

## Bluetooth

Hold **left Option + left Shift** for the Control layer:

- **BT_SEL 0–3** selects a profile; **BT_CLR** clears its pairing.

To re-pair, also forget the Totem in the host's Bluetooth settings. [ZMK v0.3
Bluetooth docs](https://v0-3-branch.zmk.dev/docs/keymaps/behaviors/bluetooth).

## Full reset

The build artifact includes a `settings_reset` UF2. To erase all saved
settings, flash it to both halves, then reflash the regular firmware. Enter
bootloader mode for each half in order:

```sh
./scripts/flash-half /path/to/settings_reset.uf2 /path/to/settings_reset.uf2
./scripts/flash-half /path/to/totem_left.uf2 /path/to/totem_right.uf2
```

This also resets the split connection. Reset both halves together afterward,
then forget the Totem on your host and pair again. [ZMK split-keyboard reset
guide](https://v0-3-branch.zmk.dev/docs/troubleshooting/connection-issues).
