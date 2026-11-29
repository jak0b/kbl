# Totem

The keymap layout is generated from [`config/totem.keymap`](config/totem.keymap)
by the Draw ZMK keymaps workflow.

![Totem keymap layout](img/totem.svg)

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
