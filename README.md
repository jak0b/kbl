# Totem

The keymap layout is generated from [`config/totem.keymap`](config/totem.keymap)
by the Draw ZMK keymaps workflow.

![Totem keymap layout](img/totem.svg)

## Build and flash firmware

1. Push your changes to GitHub or manually run the **Build ZMK firmware**
   workflow from the repository's Actions tab.
2. When the workflow succeeds, download and extract its firmware artifact. Use
   the matching `totem_left` and `totem_right` UF2 files for the two halves.
3. Connect one half over USB and put it into bootloader mode (typically by
   double-tapping its reset button). On macOS, pass both firmware files to the
   flashing helper in left-to-right order:

   ```sh
   ./scripts/flash-half /path/to/totem_left.uf2 /path/to/totem_right.uf2
   ```

   Flash each UF2 to its matching half. The helper waits for the bootloader
   volume for each file, so put the other half into bootloader mode when it
   waits. The volume defaults to `/Volumes/XIAO-SENSE`; set `KEYBOARD_MOUNT` if
   yours is mounted elsewhere.
4. On systems where the helper is unsupported, enter bootloader mode and copy
   each matching UF2 file to that half's mounted bootloader drive.

## Bluetooth profiles

Hold **left Option + left Shift** together to access the Control layer. On that
layer:

- Press **BT_SEL 0–3** to select a profile (the profile numbers are zero-based).
- Press **BT_CLR** to clear the pairing for the selected profile.

To pair that profile again, also forget/remove the Totem from the host device's
Bluetooth settings, then pair again from the host. **BT_CLR** only clears the
selected profile; it does not erase the other profiles. See the [ZMK v0.3
Bluetooth behavior docs](https://v0-3-branch.zmk.dev/docs/keymaps/behaviors/bluetooth)
for details.

## Full Bluetooth/settings reset

The build also produces a `settings_reset` UF2. Flash it to **both halves** to
erase saved Bluetooth pairings and other persistent settings, then reflash the
normal firmware:

1. Put a half into bootloader mode and run
   `./scripts/flash-half /path/to/settings_reset.uf2`. Repeat with the other
   half, using the same reset UF2.
2. Reflash the regular firmware: run
   `./scripts/flash-half /path/to/totem_left.uf2` for the left half and
   `./scripts/flash-half /path/to/totem_right.uf2` for the right, putting each
   half into bootloader mode before flashing.
3. Reset both halves at the same time so they pair with each other.
4. Forget/remove the Totem from your host's Bluetooth settings, then pair it
   again.

This wipes more than host pairings, so you will need to re-pair the halves too.
See the [ZMK v0.3 split-keyboard reset procedure](https://v0-3-branch.zmk.dev/docs/troubleshooting/connection-issues).
