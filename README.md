# Totem

The keymap layout is generated from [`config/totem.keymap`](config/totem.keymap)
by the Draw ZMK keymaps workflow.

![Totem keymap layout](img/totem.svg)

## Bluetooth profiles

Hold **left Option + left Shift** to access the Control layer. On that layer:

- Press **BT_SEL 0–3** to switch to a Bluetooth profile.
- Press **BT_CLR** to clear the pairing for the currently selected profile.

To pair that profile again, also forget/remove the Totem from the host device's
Bluetooth settings, then reconnect from the host. **BT_CLR** only clears the
selected profile; it does not erase the other profiles.
