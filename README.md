# Mac keyboard shortcuts on Windows using hardware key mapping solution

Unfortunately mac and pc use different keyboard shortcuts for basics like copy and paste, and shortcuts in apps like Excel are even worse. As a long time mac user recently given a locked down windows laptop for work I wanted something better.

I considered a keyboard with built in remapping like a QMK, but settled on a dedicated hardware remapper running [HID Remapper](https://github.com/jfedor2/hid-remapper), a really cool project that does all the heavy lifting. I picked up a Raspberry Pi Pico 2 W and paired it to an Apple A1314 Bluetooth keyboard I already had on hand, and worked with Claude to create the mapping (see remap.json). The windows laptop sees a standard HID keyboard and doesn't need software or configuration.

## Shortcuts

Caps Lock switches between two modes. The A1314's Caps Lock light is on in **Excel mode**. Caps Lock itself never reaches the laptop, so typing is never in capitals unless Shift is held or the laptop Caps Lock is pressed.

### Both modes

| Press | The laptop receives |
|---|---|
| Cmd+C, V, X, Z, A, S, F | Ctrl+the same key |
| Cmd+Tab | Alt+Tab |
| Cmd+Q | Alt+F4 |
| Option+Left, Right | Ctrl+Left, Right (word movement) |
| Option+Delete | Ctrl+Backspace (delete the previous word) |
| Option+other keys | Alt+the key; tapping Option alone does not open the Windows menu bar |
| Fn+Left, Right, Up, Down | Home, End, Page Up, Page Down |
| Fn+Delete | forward Delete |
| Shift with any of these | selects while moving |
| Cmd+5 | Ctrl+5 (for example browser tab 5) |
| Eject | Ctrl+Alt+Delete (a macros on its own key; the Option and Fn+Delete route cannot send it) |

### Text mode (Caps Lock light off, the default)

| Press | The laptop receives |
|---|---|
| Cmd+Left, Right | Home, End |
| Cmd+Up, Down | Ctrl+Home, Ctrl+End |
| Cmd+Delete | deletes to the start of the line |
| Cmd+Shift+5 | Print Screen (plain, Shift cancelled) |
| Cmd+T | Ctrl+T (new browser tab) |

### Excel mode (Caps Lock light on)

| Press | The laptop receives |
|---|---|
| Cmd+Left, Right, Up, Down | Ctrl+arrow (jump to the edge of the data region) |
| Cmd+Fn+Left | Ctrl+Home (A1) |
| Cmd+Fn+Right | Ctrl+End (last used cell) |
| Cmd+Shift+arrow | extends the selection to the edge |
| Ctrl+Space, Shift+Space | select the column, select the row (the A1314's own Ctrl is unchanged) |
| F2 | edit the cell |
| Cmd+T | F4 (toggle `$` references) |

## Restore a Pico

1. Hold BOOTSEL while plugging the Pico in, and copy `remapper_bt_pico2_w.uf2` (release `r2026-11-26`) to the drive that appears. Holding BOOTSEL at plug-in only exposes the drive and wipes nothing.
2. Open the HID Remapper web configurator (linked from its docs) in desktop Chrome with the Pico connected, choose Import JSON, load `remap.json`, and Save to device.
3. Pair the keyboard: put the A1314 in pairing mode, use the configurator's Pair new device (or the Pico's user button, GPIO 2), and type `0000` and Enter on the keyboard when asked.
4. Plug the Pico into the laptop and check the shortcuts above. The keyboard reconnects after a replug without re-pairing.

## Design notes

Read these before changing `remap.json`.

- **The expression slots are full.** The Pico has 8 expressions, and all 8 are used (Alt, Ctrl, F4 for Cmd+Q and Excel Cmd+T, key suppression for Q, 5 and T, the Print Screen trigger, and the text-mode layer). A new key-suppressing chord needs a slot that has to be freed first.
- **Numbers in expressions are stored multiplied by 1000.** The configurator multiplies only what you type, so the JSON holds `1000 recall`, not `1 recall`. Generated or hand-edited JSON with small numbers silently reads nothing.
- **Excel mode** is a sticky mapping of Caps Lock to register 2. Register 2 drives the Caps Lock light through the Caps Lock LED usage `0x00080002`.
- **Layer 3** is the Cmd text layer, active when Cmd is held in text mode. Layer 2 is Fn.
- **Latches (registers 3 and 4)** keep Ctrl off after Cmd+Left, Right or Delete, and Alt off after Option+arrow or Delete, until Cmd or Option is released. Without them the modifier returns while the target key is still releasing.
- **F24 masks the Alt menu.** The physical Option keys also send the unused F24, so a lone Option tap does not open the Windows menu bar. F24 is not sent with the Cmd+Tab Alt, because it swallows the first Tab.
- **Shift is passed through by explicit mappings** because expressions read it, and a key an expression reads loses its automatic pass-through. The Cmd+Shift+5 chord cancels Shift with two scaling -1000 mappings.
- **Eject is a macro.** A single press runs macro 2, which holds Ctrl, Alt and Delete together for four entries. It uses no expression slot. Option+Fn+Delete cannot send Ctrl+Alt+Delete, because the Alt expression turns Alt off for Option+Delete.
- **Dropped:** AutoSum (Option+= already sends Alt+=).
