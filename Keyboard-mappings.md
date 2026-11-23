# Introduction
This document is about keyboard mappings in all its forms. The keyboard is an input device on the host, but also an important input device on the emulated (MSX) computer. There are several use cases where you want host input (keyboard or other) to have a certain effect on the MSX keyboard. This document gives an overview of these and proposes a design.

See also issue #1398. The branch `WIP-keyboard-stuff` contains the first ingredients (the key names, see below).

# Definitions
### Scancode
The scancode is based on the hardware position of a key and independent of the keyboard layout selected in the OS. So it indicates a host key position, not the key that is meant: the key next to the TAB key (Q on a QWERTY keyboard) gives the same scancode as the A key on an AZERTY keyboard, because it's on the same physical position. The identifiers are named after a US keyboard.

The SDL header file that defines the scancodes says they are based on the USB standard: https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf

### Keycode
A code from the SDL library that indicates which key is pressed, not by position, but by its meaning in the host keyboard layout (what is on the key cap). openMSX uses the SDL definitions (`SDL_Keycode`, `SDL_Scancode`) directly.

### MSX key (name)
The key as you find it on the actual MSX machine. When we use the MSX key (name), we intend that the user can identify a key on the MSX keyboard with this name. This is usually indicated by the key cap and the character it produces without any modifiers.

These keys are independent of their position on the keyboard.

Note that there are some variations, which we map to the same key name for convenience. Examples: RETURN, ENTER or <--|. Or TAB and -->. Or the CODE key, which is かな on Japanese and РУС on Russian keyboards. This holds within a computer family: all MSX machines share their names, while the Spectravideo SVI and Sega SC-3000 models keep the names of their own key caps (e.g. ENTER and LEFT GRPH on the SVI, ENG DIER'S on the export SC-3000 and 英数 カナ on the Japanese one), because there are only two models of each (for now).

There is also an exceptional case. For French (AZERTY) keyboards, the top row with the numbers are called the number keys, but to produce the actual numbers, SHIFT must be pressed together with these keys. Still, everyone calls them the number keys, so let's identify these keys with the numbers, instead of with the symbols they produce when hitting them.

The key caps of the numpad must be distinguished from the other keys, as they overlap with them. Let's use a prefix like NUMPAD_.

### MSX keyboard matrix
The MSX keyboard matrix consists of a number of rows of 8 columns (bits 0-7). It is defined by how the keys are wired to the PPI.
* rows 0-5 vary the most between keyboards. They contain the number and letter keys and several symbols, and zero or more dead keys.
* rows 6-8 are the same on all MSX keyboards (the modifiers, function keys, RETURN, SELECT, BACKSPACE, STOP, TAB, ESCAPE, cursor keys, DEL, INS, HOME and SPACE).
* rows 9-10 contain the keys of the numeric keypad, if there is one.
* row 9 contains the video keys instead on the Pioneer video computers.
* row 11 contains the CANCEL and EXECUTE keys (also known as YES/NO keys) of several Panasonic MSX2+ and the turboR machines.

Note that the positions of keys on the Philips VG-8000/8010 machines in rows 0-5 are completely different than on other international or European machines.

The Spectravideo SVI-318/328 and the Sega SC-3000 have their own key matrix, with other positions for all these keys.

### Key name, matrix position and physical position
These are three different things:
* the key name says *which* key (by its key cap),
* the matrix position says how the key is *wired*,
* the physical position says *where* the key is on the keyboard.

The matrix positions don't follow the physical positions, and the wiring differs between keyboards (see the VG 8000/8010 above). And the same physical position can have another key name (Q on QWERTY, A on AZERTY).

### Character set mapping
These files (in `share/keyboard_info`, e.g. `MSXVID.TXT`) map the character codes of an MSX character set (the bytes in VRAM in a text mode) to unicode characters. A code can map to more than one unicode character (e.g. in `MSXVIDAR.TXT`, with the Arabic presentation forms), and some codes don't map to a character (e.g. the cursor shape).

They are used by the `msxcode2unicode` and `unicode2msxcode` commands (e.g. `get_screen` uses them to convert VRAM content to text), and for file names on disk images (from host to MSX characters and back).

### Unicode mapping (unicodemap)
This maps a unicode character to the keyboard matrix position and modifiers that type it on the MSX. So it combines the key matrix, what the BIOS makes of a key press with modifiers (the character code) and the character set (which unicode character that code is).

It is used for the CHARACTER keyboard mapping mode (see below) and the `type` command.

### The keyboard mapping modes: CHARACTER, KEY, POSITIONAL
The goal of these modes is to press the proper MSX keyboard matrix positions, depending on what the user wants:
* CHARACTER: "you get typed on the MSX what you typed on the host". The unicode character of a host key press is typed with the key combination from the unicodemap, independent of the host keyboard layout and the MSX keyboard layout. Keys without a character (e.g. F1, cursor keys) and the keys of the numeric keypad are handled as in KEY mode.
* KEY: the host keycode is mapped with a fixed table to a matrix position. The positions are those of the international MSX keyboard (one table per key matrix: MSX, SVI, Sega). This works badly for other MSX keyboard layouts, as the table doesn't take these into account.
* POSITIONAL: the host scancode is mapped with a fixed table to a matrix position: "type (blindly) on your host keyboard as if it's the emulated MSX keyboard". It assumes the wiring of the international MSX keyboard, so it doesn't work for the VG 8000/8010.

Exceptions in all modes:
* The host keys for MSX keys that not every MSX has (numeric keypad, CANCEL, EXECUTE) are ignored if the MSX doesn't have the key (unless `kbd_numkeypad_always_enabled` is on). On master the `<has_keypad>` and `<has_yesno_keys>` tags of the machine config say whether it has these keys; in the branch `WIP-keyboard-stuff` they are mapped by the name of the MSX key (see below).
* Some host keys are configurable already: `kbd_code_kana_host_key` (default right ALT) for the CODE/KANA key, `kbd_deadkey1_host_key` etc. for the dead keys (CHARACTER mode only), `kbd_numkeypad_enter_key` for the keypad Enter key.
* The lock keys (CAPS, CODE/KANA, GRAPH) are handled separately, because openMSX tracks their lock state (which the CHARACTER mode needs).
* Hard coded: e.g. F7 is SELECT, F8 is STOP, left ALT is GRAPH.

# Current state in openMSX
The key names exist only in the branch `WIP-keyboard-stuff`, not yet on master.

### Key names (branch `WIP-keyboard-stuff`)
The key names are in the keyboard_info files (`share/keyboard_info/keyboard_info.<keyboard_type>`): a table with a name for each position in the key matrix. The `keyboard_type` in the machine config selects the file. The file also names the unicodemap and the character set mapping of the keyboard. Besides the rules above:
* the names only contain letters, digits and `_`, because they are used in commands,
* the keys that type a character are named after the character they type without modifiers: letters and digits as they are, other characters by name (e.g. `MINUS`, `A_UMLAUT`),
* dead keys are `DEADKEY1` etc. (as in the unicodemaps), a key that only types something with SHIFT is `BLANK`.

The command `msx_key_position` lists the names of the current machine, and gives the matrix position of a name. The keyboard tools (`Contrib/reverse_engineering_tools/keyboard`) generate the names of the character keys from the unicodemap (`geninfo`), and check the files (`checkinfo`, which with keyboard scans also checks the names of the keys without a character against what the BIOS does).

### The virtual keyboard
The virtual keyboard in the GUI shows a keyboard of the current machine. It has its own tables with the physical layout of the keys, for three keyboards: the international MSX keyboard (used for all MSX machines), the Spectravideo SVI-318/328 and the Sega SC-3000. The labels of the character keys come from the unicodemap (what the key types without and with SHIFT), and the keypad keys are only shown when the machine has them (on master via `<has_keypad>`, in the branch by name, like the host keypad keys). Clicking a key presses its matrix position. For MSX keyboards with another arrangement (e.g. the VG 8000/8010, AZERTY keyboards) the keys are at the positions of the international keyboard, so they look shuffled (but each key types what its label says).

# Requirements

* all three keyboard mapping modes have their own strengths, from high to low level they should in principle be like this:
  * `CHARACTER`: when there is a unicode character to be associated with the host keyboard input, make sure the MSX keyboard matrix is triggered to produce the same character. So, this is a mostly automatic mapping from host input to MSX input. If there is no unicode character, fallback to the `KEY` mode mechanism, see next bullet.
  * `KEY`: a mapping between host _key codes_ to MSX key _names_. The key names are then translated to keyboard matrix positions. This requires to have a definition which key names exist on the emulated MSX keyboard and with which keyboard matrix position they are linked.
  * `POSITIONAL`: a mapping between host key _scan codes_ and MSX key names (and with these back to keyboard matrix positions like in the `KEY` mode). This means the input-side is positional. But it would also be nice to make the MSX-side positional. For that special MSX key names could be used that just point out a matrix position (like:  `MATRIXr,c`)
    * Note: a key name says which key, not where it is, so via key names the MSX side isn't positional (e.g. the A key is at another position on AZERTY keyboards). And a matrix position isn't a physical position either: the VG 8000/8010 are wired differently. See design 3.
* The configuration we will offer is about a host input event (of a property that has only 2 states like pressed and non-pressed) that can be mapped to an MSX key name. That is, a map of MSX key name with 0 or more host events that trigger the pressing/releasing of that key.
  * Host input events: a host key, a joystick button, a joystick hat direction, a joystick axis direction or a mouse button.
  * A host input can also press a combination of MSX keys, e.g. F6-F10, which are SHIFT+F1 to SHIFT+F5 on the MSX.
  * An MSX key that the current machine doesn't have is ignored.
  * Mappings to the lock keys (CAPS, CODE/KANA, GRAPH) must keep their lock state correct.
* By default, the mapping will remain as is (so, for example, the MSX key name STOP will be triggered if host key name F8 is triggered). 
  * The default mapping for `CHARACTER` mode is the same as for `KEY` mode.
  * The default mapping for `POSITIONAL` mode is the same as for `KEY` mode for the MSX keys that don't have a position on a host keyboard, like STOP and SELECT (e.g. host F8 &rightarrow; STOP).
  * A host keyboard input that maps to an MSX key (real or `MATRIXr,c`)  can be a host scancode or a host keycode. 
  * TODO: can we use that `MATRIXr,c` also as destination for mappings in KEY mode? That would make the host side `KEY` based but the MSX-side `POSITIONAL` based. It might be confusing, but why forbid it, if we already define the `MATRIXr,c` as 'fake MSX key names' anyway?
  * It must be possible to remove a default mapping.
* Current hardcoded mappings (e.g. `F7` &rightarrow; `SELECT`, `F8` &rightarrow; `STOP`) must be configurable as well, with the same mechanism.
* The user defined mapping for host keyboard input, is not applicable in CHARACTER mode where there is unicode information, because in that mode, the user expressed the wish for a mostly automatic mapping. Only for the other modes, or cases where no unicode information is present (including host input like host joypad buttons).
* The user must be able to save and load a mapping set. This is useful to load different mappings applicable for different games, for instance.

## Use cases fulfilled by these requirements
* The user desires to map host joypad input to MSX function keys (very useful for playing Konami games with host joypad).
* The user desires to map host joypad input to the keys used in Spectrum ports (typically letter keys like `Q`, `A`, `O` and `P`).
* The user desires to map host keyboard input (cursor keys) to the keys used in Spectrum ports.
* The user wants to type with his US English QWERTY host keyboard on a French (AZERTY) MSX keyboard, without having to worry about the different keyboard layout. (This is the main feature of the CHARACTER mode, and it works already.)
* The mapping must also be possible to be offered in a GUI, which requires:
   * A way to list the current mappings: all MSX keys of the current machine and which input maps to them.
   * A way to change a mapping.
   * A way to tell whether a host input is mappable (it must be an input with a discrete pressed/released state).
* The user wants to save mappings for one game and load them for another game.

# Special cases
* A Japanese keyboard does not have a backslash key, and the character set doesn't have it either: code 0x5C shows a yen sign. When typing a backslash on the host, it's comfortable to get the yen on a Japanese MSX. (The unicodemaps have both characters on that key.)
* The ColecoVision doesn't have a keyboard; its controllers have a keypad. These are emulated by the `colecojoystick1` and `colecojoystick2` pluggables, which have their own mapping configuration.
* The keypad of the CIEL Expert-Turbo is wired to the normal number keys.

# Design (proposal)

### 1. A user mapping setting
One setting, e.g. `kbd_key_mapping`, with a Tcl dict as value: an MSX key name, or a combination of names joined with `+`, and the list of host inputs that press it. The host inputs use the same syntax as the `msxjoystick<n>_config` settings (`BooleanInput`). That syntax only has host keycodes (`keyb ...`): for host scancodes it needs an extension (see the open questions). Example:
```
set kbd_key_mapping {
	F1         {"joy1 button2"}
	STOP       {"joy1 button3" "keyb F12"}
	SHIFT+F2   {"joy1 button4"}
	Q          {"keyb Up"}
	A          {"keyb Down"}
	SELECT     {}
}
```
* An entry replaces the default host inputs of that MSX key. An empty list removes them (here: F7 no longer presses SELECT).
* A host input in this setting is used for this mapping only (e.g. the host Up key presses Q, not the MSX cursor key). In CHARACTER mode this holds for host input without a character (as in the requirements): a host key that types a character still types that character.
* The setting is global (not per machine): names that the current machine doesn't have are ignored. So the check of a new value only checks the syntax.
* A combination presses the keys together, and releases them together.
* Besides the key names, `MATRIX_<row>_<bit>` (e.g. `MATRIX_7_2`) is a name for a matrix position, on every machine (it doesn't need a keyboard_info file). It fits the name syntax, so it can be used everywhere a key name can, also in a combination. It is what game controls need (see the use cases below): a game reads matrix positions, not key names. Note that it is only positional (the same physical key) for keyboards with the same wiring (not the VG 8000/8010).
* The order of processing a host input: first the user mapping (and a loaded mapping set, see 5.), then the special keys (lock keys, dead keys, the CODE key, keypad Enter), then the default tables. So a user mapping of e.g. `"keyb LALT"` isn't taken by the GRAPH key.
* Mappings to CAPSLOCK, CODE and GRAPH go via the same code as the host lock keys, so that the lock state stays correct.
* Replays are not affected: the result of a host input is recorded as a key matrix change (`KeyMatrixState`), like the other host key presses.
* This setting is the user's own, permanent mapping (e.g. F11 &rightarrow; SELECT). Mappings for a specific game are mapping sets (5.), which are loaded on top of it, temporarily.

### 2. KEY mode by name
The default table maps the host keycode to an MSX key *name* instead of a matrix position (host F7 &rightarrow; `SELECT`, host A &rightarrow; `A`, host `-` &rightarrow; `MINUS`, ...), and the keyboard_info file of the machine gives the position. Then KEY mode works on all MSX keyboard layouts, and the three tables (MSX, SVI, Sega) become one. A name that the machine doesn't have does nothing. CHARACTER mode uses the same table for keys without a character. This is also the default value that the user mapping (1.) changes.

The existing `kbd_code_kana_host_key` and `kbd_deadkey<n>_host_key` settings are such mappings too (to `CODE` and `DEADKEY<n>`), so they can become part of this.

### 3. POSITIONAL mode stays as it is
A positional mapping can't go via key names: a name says which key, not where it is. And matrix positions (`MATRIXr,c`) don't say where a key is either (VG 8000/8010), so they only make the MSX side positional for keyboards with the wiring of the international one. A proper positional mode needs the physical layout of each keyboard: the tables of the virtual keyboard are a start, but for MSX there is only the international one. Until there is a layout per keyboard type, the fixed scancode table stays, with its limitation (it already maps the MSX keys without a position on a host keyboard like KEY mode does, e.g. host F8 &rightarrow; STOP).

### 4. GUI
Like the editor of the joystick mappings: the MSX keys of the current machine with their host inputs, capturing a new host input by pressing it (`captureBooleanInput`), and removing one. To show the default host inputs of each key by name (e.g. SELECT &larr; F7), the GUI looks up the names of the positions in the default tables in the keyboard_info file (until KEY mode goes by name, 2.).

### 5. Mapping sets
A mapping set is a file with a mapping (the same Tcl dict as the setting), e.g. for one game. Like savestates, replays and machine setups, the sets of the user are stored in a subdirectory of the user's openMSX directory (e.g. `~/.openMSX/keyboard_mappings/<name>`), and openMSX can ship a few example sets in the system share directory.
* Loading a set activates it on top of the user's own mapping (1.): its entries replace those of the same MSX keys.
* Unloading it brings back the user's own mapping, so it's easy to get back to normal (e.g. the cursor keys after playing a game that uses them for Q A O P).
* Commands (names to be decided) to load, unload and save a set, and to list the sets; the same in the GUI, where sets can also be created and edited.

### Use cases worked out
* Joypad &rightarrow; function keys (e.g. for Konami games), in the user mapping or a set:
  ```
  F1 {"joy1 button4"}  F5 {"joy1 button5"}  SHIFT+F1 {"joy1 button6"}
  ```
  Joystick buttons have no character, so this works in all modes. (`SHIFT+F1` is F6.)
* Joypad &rightarrow; the keys of a Spectrum port, in a set for that game:
  ```
  MATRIX_4_6 {"joy1 -axis1" "joy1 hat0 up"}  MATRIX_2_6 {"joy1 +axis1" "joy1 hat0 down"}
  MATRIX_4_4 {"joy1 -axis0" "joy1 hat0 left"}  MATRIX_4_5 {"joy1 +axis0" "joy1 hat0 right"}
  ```
  The matrix positions of Q, A, O and P on the international keyboard, which the game reads. With the names (`Q {...} A {...}`) it is the same on international and Japanese keyboards, but on e.g. an AZERTY keyboard the key named `Q` is at another matrix position, so the game wouldn't see it.
* Cursor keys &rightarrow; the keys of a Spectrum port: the same set, with `"keyb Up"` etc. as host inputs. Cursor keys have no character, so this works in all modes. While the set is loaded, the host cursor keys don't press the MSX cursor keys; unloading the set brings them back.
* Typing on a US QWERTY host keyboard on an AZERTY MSX: CHARACTER mode, no mapping needed. The user mapping doesn't get in the way: in CHARACTER mode host keys with a character keep typing it.
* GUI: see 4. and 5.

### Order of implementation
1. Key names for all machines (done in `WIP-keyboard-stuff`), and the numeric keypad by name.
2. The user mapping setting (1.), with `MATRIX_<row>_<bit>`: the Keyboard also handles joystick and mouse events for this.
3. Mapping sets (5.): with steps 2 and 3 the use cases above work from the console.
4. The GUI (4.).
5. KEY mode by name (2.), and the existing host key settings in it.
   * What it loses: the position semantics of the current KEY mode (host `q` presses the matrix position of Q on an international keyboard, which a game written for an international MSX checks, also on an AZERTY MSX). `POSITIONAL` mode covers that use, by host scancode.
   * Keys whose keycap the host keyboard doesn't have need a fallback by position. Of the 136 key names in the keyboard_info files, 57 are special keys and 47 are on a US host keyboard; the other 32 are 2 to 6 keys per layout (e.g. Japanese: `AT`, `CARET`, `COLON`, `YEN`, `BLANK`; French: `COLON`, `DOLLAR`, `HASH`, `LESS`, `RIGHT_PAREN`, `U_GRAVE`), plus the keys of the video machines (`SUPER_IMPOSE`, `VIDEO`, `COMPUTER`). Which ones the host has depends on the host layout (a German host keyboard has `ß` and `ü`).
   * What it gains: matching layouts work (a French host keyboard on a French MSX); the default mapping can contain the letters, digits and symbols too, so that the mapping setting is the complete mapping in KEY mode (no built-in table); CTRL+letter in `CHARACTER` mode can use the same mapping by name.
   * History: KEY mode is the key-to-key mapping that openMSX had before `CHARACTER` mode was added (commit ec1470a67, 2008); `POSITIONAL` mode was added as "a much improved version of the KEY mode" (commit 3d708249e, 2020).

# Required changes in the current code
(State of the branch `WIP-keyboard-stuff`.)

* The default tables in `Keyboard.cc` (one per key matrix: MSX, SVI, Sega) map a host keycode or scancode to a keyboard matrix position, in a hardcoded way, when there is no unicode character. They must change:
  * the keycode table must not map to keyboard matrix positions, but to MSX key names (design 2). (The scancode table of POSITIONAL mode stays positional, design 3.)
  * the mapping must become configurable, with multiple possible host inputs mapping to a single MSX key (design 1 and 5).
* There are more hardcoded keyboard matrix positions in `Keyboard.cc`, which aren't needed anymore now that the keyboard_info files have the key names:
  * done in the branch: the keys of the numeric keypad and CANCEL/EXECUTE are found by name.
  * still hardcoded: the positions of the modifier keys per key matrix (`modifierPosForMatrix`: SHIFT, CTRL, GRAPH, CAPS, CODE). These could be found by name too, but the names differ per computer family (e.g. `LGRAPH` and `RGRAPH` on the SVI, `ENG_DIER_S` and `KANA` on the Sega), so that needs the function of a key per family.
* Some host keys are handled before the tables, in their own code (`Keyboard::processQueuedEvent()`): CAPS, the CODE key (`kbd_code_kana_host_key`), left ALT for GRAPH, the dead keys, keypad Enter. The user mapping must come first (design 1: order of processing), and these keys must become part of the default mapping too.
* The keyboard only handles host key events. For the user mapping it must also handle joystick and mouse events (`BooleanInput`).
* `BooleanInput` only knows host keycodes (`keyb ...`). A host key in the user mapping can also be a scancode (requirements), so it needs a syntax for that.
* Not needed for this: replays already record the result of host input as key matrix changes (`KeyMatrixState`), not the host events, so a mapping doesn't affect them. (The commands `type` and `keymatrixdown/up` are recorded as commands; storing only their effect is the separate issue #902.)

# Other open items/details/exceptions:
* MSX keys that the current machine doesn't have (e.g. a mapping set made for another keyboard) are ignored when triggered. When showing the current mappings (GUI), should they be hidden, or shown separately so they can still be edited or removed?
  * This is probably quite exceptional, most mappings will be done to common MSX keys like the function keys.

# Open questions
* The names of the setting and of the commands for mapping sets.
* The syntax for host scancodes in the user mapping (`BooleanInput` only knows keycodes).
* A host input (a joystick button, but also a host key: the `msxjoystick<n>_config` mappings handle keyboard input too) can be in both an `msxjoystick<n>_config` and the key mapping: then both act on it. Is that OK, or should a mapping to an MSX key take the input away from the joystick?
* Should the key names have aliases, for exceptions like the CIEL Expert-Turbo (its keypad is wired to the normal number keys: `NUMPAD_1` is the `1` key)?
* A physical keyboard layout per keyboard type, for a proper POSITIONAL mode and for the virtual keyboard (now only the international MSX keyboard, SVI and Sega).
