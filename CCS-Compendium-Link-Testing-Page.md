## Preamble

This document contains information about every command available in EarthBound's text script system. As well as the text itself, the script system contains "commands", also known as "control codes", which handle control flow, events, and dynamic data such as player character names. The script system is incredibly robust and contains enough commands to do things as complex as handle the entire shop system by itself.

### Terminology

Because this document is written mostly for ROM hacking, and most ROM hacking uses the  CCScript format, the term "command" will be used to refer to non-text data to match the keyword used to define them in that format. "Control code" will be reserved specifically to refer to their form as compiled bytes of the script. Other terms:

### Formats

There are four ways that EarthBound's text usually appears in:

* **CCScript**: Used in most ROM hacking. Abbreviated to CCS, CCScript is able to define commands (macros) for reuse throughout scripting. This forms the basis of the standard library and PhoenixBound's extended standard library.

* **Message**: Used in the development of the game. Abbreviated to MSG, this format was made public when a prototype of the localisation was found and dumped by Marcus Lindblom, the lead localiser of EarthBound. MSG commands are apparently built-in. Most commands are delimited with `@`, but some common ones, like line breaks and ends of blocks are simply a singular symbol. Its inclusion here is purely for historical interest.

* **EBText**: The format extracted by ebbinex and used by ebsrc. Abbreviated to EBTXT, this is actually just assembly code with heavy use of macros. It's not used very often, so it won't be included in definition tables.

* **Hexadecimal**: The raw bytes that the three "languages" above compile to.

### Registers

EarthBound's script system comes with three registers to store data in. These registers are local to each window, can be backed up and restored locally, and backed up and restored globally. They are:

* **Result**: This register is often filled by the return values of commands, and is also used for control flow. Formerly known as "working memory". It is 4 bytes in size.

* **Argument**: This register is read from instead when passing a value of zero to some commands. As such, it forms the basis for passing arguments from the registers to commands. Formerly known as "argumentary memory". It is 4 bytes in size.

* **Counter**: This register is somewhat more limited, but has the unique ability to be incremented. By incrementing and checking it, simple loops can be formed. Formerly known as "secondary memory". It is 2 bytes in size.

There are various commands that allow these registers to be swapped, compared, and copied to one another. Carefully juggling their contents is the key to writing complex scripts.

### How to read command documentation

Command documentation comes with a name, a short description, one to three tables, and an extended description.

The first table will always be the command format definition in CCS, MSG, and the raw control code.

If the command takes arguments, there will be a table including information about their data lengths, uses, and if any unique behaviour happens when their value is zero, such as reading from a register instead.

Finally, if the command returns any values (as opposed to simply executing some function), there will be a table detailing what is returned and what register the value goes into.

## Command list

### `linebreak` - Line break

| CCS         | MSG | Control code |
| ----------- | --- | ------------ |
| `linebreak` | `↓` | `00`         |

Moves text printing to the following line. This will not move if the current line is blank. To always start a new line, even if the current line is blank, use [`newline`](#newline---new-line).

### `newline` - New line

| CCS       | MSG | Control code |
| --------- | --- | ------------ |
| `newline` | `←` | `01`         |

Moves text printing to the following line. This will move even if the current line is blank. To only break if the current line is not blank, use [`linebreak`](#linebreak---line-break).

### `eob` - End of block

| CCS   | MSG         | Control code |
| ----- | ----------- | ------------ |
| `eob` | `』`<br>`@!` | `02`         |

Marks the end of a text block, returning to the caller if it was [`call`](#call---call-text-subroutine)ed or ending text parsing altogether if at the top of the call stack.

### `promptw` - Weak prompt (wait for input with blinking triangle)

| CCS       | MSG      | Control code |
| --------- | -------- | ------------ |
| `promptw` | `@KEY()` | `03`         |

When outside of battle, acts the same as [`prompt`](#prompt---wait-for-input-with-blinking-triangle). When in battle, the effect varies based on text speed:

* **Medium or Fast**: Halts for a brief moment before automatically continuing.

* **Slow**: Displays the blinking triangle and awaits a button press.
To always display the blinking triangle in battle, use [`prompt`](#prompt---wait-for-input-with-blinking-triangle) instead.

### `set` - Set event flag

| CCS         | MSG           | Control code |
| ----------- | ------------- | ------------ |
| `set(flag)` | `@SETF(flag)` | `04 XX XX`   |

| Argument | Data length | Description    | Behaviour if zero |
| -------- | ----------- | -------------- | ----------------- |
| `flag`   | `short`     | Flag ID to set | Argument register |

Sets the event flag of ID `flag`.

### `unset` - Clear event flag

| CCS           | MSG           | Control code |
| ------------- | ------------- | ------------ |
| `unset(flag)` | `@CLRF(flag)` | `05 XX XX`   |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `flag`   | `short`     | Flag ID to clear | Argument register |

Clears the event flag of ID `flag`.

### `goto_if_flag` - Go to location if event flag set

| CCS                          | MSG                       | Control code           |
| ---------------------------- | ------------------------- | ---------------------- |
| `goto_if_flag(flag, target)` | `@CHKFGOTO(flag, target)` | `06 XX XX YY YY YY YY` |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `flag`   | `short`     | Flag ID to check          | Argument register |
| `target` | `long`      | Label or address to go to |                   |

Moves text parsing to the location of `target` if the event flag of ID `flag` is set.

### `isset` - Check status of event flag

| CCS           | MSG           | Control code |
| ------------- | ------------- | ------------ |
| `isset(flag)` | `@CHKF(flag)` | `07 XX XX`   |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `flag`   | `short`     | Flag ID to check | Argument register |

| Return location | Description                 |
| --------------- | --------------------------- |
| Result register | Status of the flag (0 or 1) |

Returns the status of the event flag of ID `flag`.

### `call` - Call text subroutine

| CCS            | MSG              | Control code     |
| -------------- | ---------------- | ---------------- |
| `call(target)` | `@GOSUB(target)` | `08 XX XX XX XX` |

| Argument | Data length | Description              | Behaviour if zero |
| -------- | ----------- | ------------------------ | ----------------- |
| `target` | `long`      | Label or address to call |                   |

Moves text parsing to the location of `target`. Parses text there until an [`eob`](#eob---end-of-block) is reached, then returns and continues. This is commonly used to construct subroutines, which may or may not implicitly expect certain values in the registers.

### `switch_goto` - Go to location based on result register

| CCS                | MSG            | Control code |
| ------------------ | -------------- | ------------ |
| `switch_goto(num)` | `@ONGOTO(...)` | `09 XX`      |

| Argument | Data length | Description                               | Behaviour if zero |
| -------- | ----------- | ----------------------------------------- | ----------------- |
| `num`    | `byte`      | Maximum expected value of result register |                   |

Begin a switch statement. This should be followed by `num` instances of [`switch_entry`](#switch_entry---switch-statement-case). Based on the result register, one of the [`switch_entry`](#switch_entry---switch-statement-case) locations will be jumped to in the same manner as [`goto`](#goto---go-to-location) (ie. if the result register is 0, the first entry will be jumped to, if it is 1, the second entry will be jumped to, etc). This usually follows menu selections.

### `switch_entry` - Switch-statement case

| CCS                    | MSG | Control code  |
| ---------------------- | --- | ------------- |
| `switch_entry(target)` | N/A | `XX XX XX XX` |

| Argument | Data length | Description                     | Behaviour if zero |
| -------- | ----------- | ------------------------------- | ----------------- |
| `target` | `long`      | Label or address for this entry |                   |

An entry for [`switch_goto`](#switch_goto---go-to-location-based-on-result-register) and [`switch_call`](#switch_call---call-text-subroutine-based-on-result-register). This should be included the appropriate amount of times after those commands. A location will be chosen based on the result register.

This command is not an actual control code, rather a consequence of CCScript not supporting variadic arguments. In the MSG format, the entries are included directly in the switch statement, and the appropriate number of entries is interpreted by the compiler.

### `goto` - Go to location

| CCS            | MSG       | Control code     |
| -------------- | --------- | ---------------- |
| `goto(target)` | `@GOTO()` | `0A XX XX XX XX` |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `target` | `long`      | Label or address to go to |                   |

Moves text parsing to the location of `target`.

### `result_is` - Result register equal to

| CCS              | MSG        | Control code |
| ---------------- | ---------- | ------------ |
| `result_is(num)` | `@EQ(num)` | `0B XX`      |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `num`    | `byte`      | Value to compare | Argument register |

| Return location | Description                       |
| --------------- | --------------------------------- |
| Result register | Result of the comparison (0 or 1) |

Compares the value of the result register to the provided value `num`, and returns 1 if they match. If they do not match, it returns 0.

### `result_not` - Result register not equal to

| CCS               | MSG         | Control code |
| ----------------- | ----------- | ------------ |
| `result_not(num)` | `@NOT(num)` | `0C XX`      |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `num`    | `byte`      | Value to compare | Argument register |

| Return location | Description                       |
| --------------- | --------------------------------- |
| Result register | Result of the comparison (0 or 1) |

Compares the value of the result register to the provided value `num`, and returns 0 if they match. If they do not match, it returns 1.

### `rtoarg` - Copy result register to argument register

| CCS      | MSG           | Control code |
| -------- | ------------- | ------------ |
| `rtoarg` | `@SET_REG(0)` | `0D 00`      |

| Return location   | Description                  |
| ----------------- | ---------------------------- |
| Argument register | Value of the result register |

Copies the value of the result register to the argument register. Overwrites whatever is in the argument register, and does not modify the result register.

### `ctoarg` - Copy counter register to argument register

| CCS      | MSG           | Control code |
| -------- | ------------- | ------------ |
| `ctoarg` | `@SET_REG(1)` | `0D 01`      |

| Return location   | Description                   |
| ----------------- | ----------------------------- |
| Argument register | Value of the counter register |

Copies the value of the counter register to the argument register. Overwrites whatever is in the argument register, and does not modify the counter register.

### `counter` - Set value of counter register

| CCS            | MSG                 | Control code |
| -------------- | ------------------- | ------------ |
| `counter(num)` | `@SET_LOOPREG(num)` | `0E XX`      |

| Argument | Data length | Description   | Behaviour if zero |
| -------- | ----------- | ------------- | ----------------- |
| `num`    | `byte`      | Desired value | Argument register |

| Return location  | Description    |
| ---------------- | -------------- |
| Counter register | Provided value |

Sets the counter register to value `num`. Note that this cannot reliably be used on its own to set the value of the counter register to zero, as providing zero reads from the argument register. Instead, ensure that the argument register is zero first, and then use this command.

### `inc` - Increment value of counter register

| CCS   | MSG      | Control code |
| ----- | -------- | ------------ |
| `inc` | `@INC()` | `0F`         |

| Return location  | Description                                    |
| ---------------- | ---------------------------------------------- |
| Counter register | Value of the counter register increased by one |

Increments the value in the counter register (ie. adds one to it). This is commonly used to construct simple loops of a fixed length.

### `pause` - Pause text parsing temporarily

| CCS          | MSG        | Control code |
| ------------ | ---------- | ------------ |
| `pause(len)` | `@WI(len)` | `10 XX`      |

| Argument | Data length | Description                   | Behaviour if zero |
| -------- | ----------- | ----------------------------- | ----------------- |
| `len`    | `byte`      | Length to pause for in frames | Argument register |

Pauses text parsing for `len` frames. Often simply used to create dramatic effect or natural flow in text printing. EarthBound runs at 60 frames per second, so `pause(30)` would pause for half a second. CCScript offers two shorthand aliases for this command: `\` and `|`, which pause for 5 and 15 frames respectively.

### `do_menu` - Execute selection menu

| CCS       | MSG       | Control code |
| --------- | --------- | ------------ |
| `do_menu` | `@SELQ()` | `11`         |

| Return location | Description                      |
| --------------- | -------------------------------- |
| Result register | Menu item chosen. 0 if cancelled |

Creates a cancellable selection menu with the strings loaded by [`load_str`](#load_str---load-string-for-menu) and [`load_str_callonhover`](#load_str_callonhover---load-string-for-menu-with-hover-callback). Returns the index of the menu item the player chose (starting from 1) or 0 if the player pressed B to cancel. Generally a [`switch_goto`](#switch_goto---go-to-location-based-on-result-register) will be placed after this command to execute text associated with the selection.

### `clearline` - Clear line

| CCS         | MSG          | Control code |
| ----------- | ------------ | ------------ |
| `clearline` | `@CLRLINE()` | `12`         |

Clears the text on the current line and moves the printing cursor back to the beginning of the line.

### `wait` - Wait for input

| CCS    | MSG        | Control code |
| ------ | ---------- | ------------ |
| `wait` | `@KEYNP()` | `13`         |

Waits for the player to press a button before continuing to parse text, without displaying the blinking triangle. This is commonly used at the end of dialogue, directly before a [`window_closeall`](#window_closeall---close-all-text-windows) and an [`eob`](#eob---end-of-block).

### `prompt` - Wait for input with blinking triangle

| CCS      | MSG       | Control code |
| -------- | --------- | ------------ |
| `prompt` | `@FKEY()` | `14`         |

Waits for the player to press a button before continuing to parse text, and displays a blinking triangle in the bottom right of the window.

### `comp1` - Print text from compressed text block 1

| CCS            | MSG | Control code |
| -------------- | --- | ------------ |
| `comp1(entry)` | N/A | `15 XX`      |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `entry`  | `byte`      | Entry in block 1 to print |                   |

Prints text of entry number `entry` from the first compressed text block. This is not commonly used in decompiled CCScript as the compiler contains no compression capabilities and the decompiled script is automatically decompressed. The MSG compiler presumably added it automatically during compilation.

### `comp2` - Print text from compressed text block 2

| CCS            | MSG | Control code |
| -------------- | --- | ------------ |
| `comp2(entry)` | N/A | `16 XX`      |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `entry`  | `byte`      | Entry in block 2 to print |                   |

Similar to [`comp1`](#comp1---print-text-from-compressed-text-block-1), but for the second compressed text block.

### `comp3` - Print text from compressed text block 3

| CCS            | MSG | Control code |
| -------------- | --- | ------------ |
| `comp3(entry)` | N/A | `17 XX`      |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `entry`  | `byte`      | Entry in block 3 to print |                   |

Similar to [`comp1`](#comp1---print-text-from-compressed-text-block-1), but for the third compressed text block.

### `window_closetop` - Close the topmost text window

| CCS               | MSG        | Control code |
| ----------------- | ---------- | ------------ |
| `window_closetop` | `@CLOSE()` | `18 00`      |

Closes the topmost window. Windows are moved to the top of the stack when they are opened or when text is being parsed in them.

### `window_open` - Open text window

| CCS               | MSG         | Control code |
| ----------------- | ----------- | ------------ |
| `window_open(id)` | `@OPEN(id)` | `18 01 XX`   |

| Argument | Data length | Description       | Behaviour if zero |
| -------- | ----------- | ----------------- | ----------------- |
| `id`     | `byte`      | Window ID to open | Argument register |

Opens the window of ID `id`. Window IDs are defined in CoilSnake's `text_windows.yml` file or in the [expanded text windows script](https://gist.github.com/charasyn/26027b350fd9dd84c0420f7de469c616). Attempting to reopen an already opened window will raise and clear it.

### `back_up_text_rendering_state` - Back up the current window's text rendering state

| CCS                            | MSG           | Control code |
| ------------------------------ | ------------- | ------------ |
| `back_up_text_rendering_state` | `@SAVE_WIN()` | `18 02`      |

Backs up parameters about text rendering such as the printing cursor position, font, colour, and number padding from the current window. This information is automatically restored after reaching an [`eob`](#eob---end-of-block) in any circumstances, most usefully when returning from a [`call`](#call---call-text-subroutine)ed subroutine or executed menu item.

### `window_switch` - Switch to open text window

| CCS                 | MSG               | Control code |
| ------------------- | ----------------- | ------------ |
| `window_switch(id)` | `@SELECT_WIN(id)` | `18 03 XX`   |

| Argument | Data length | Description            | Behaviour if zero |
| -------- | ----------- | ---------------------- | ----------------- |
| `id`     | `byte`      | Window ID to switch to | Argument register |

Switches to the text window of ID `id`. Attempting to print text in a window that isn't open does bad things, so ensure that it is open first. Also brings that window to the top of the stack (TODO VERIFY).

### `window_closeall` - Close all text windows

| CCS               | MSG           | Control code |
| ----------------- | ------------- | ------------ |
| `window_closeall` | `@CLOSEALL()` | `18 04`      |

Closes all open text windows. Usually precedes the beginning of battles and cutscenes. It's not necessary to use at the end of dialogue, as the text engine automatically closes all the windows when a top-level [`eob`](#eob---end-of-block) is met.

### `text_pos` - Move the printing cursor

| CCS              | MSG          | Control code  |
| ---------------- | ------------ | ------------- |
| `text_pos(x, y)` | `@LOC(x, y)` | `18 05 XX YY` |

| Argument | Data length | Description                    | Behaviour if zero |
| -------- | ----------- | ------------------------------ | ----------------- |
| `x`      | `byte`      | Position to move to, in pixels |                   |
| `y`      | `byte`      | Position to move to, in rows   |                   |

Moves the printing cursor to location `(x, y)`. `x` is measured in pixels from the left edge of the window, and `y` is measured in text-height rows of 16 pixels from the top of the window. Further text will be printed from this location. For example, this is used heavily in the status menu text.

### `window_clear` - Clear text in current window

| CCS            | MSG      | Control code |
| -------------- | -------- | ------------ |
| `window_clear` | `@CLS()` | `18 06`      |

Clears all text from the current window and moves the printing cursor to the top-left.

### `compare_register` - Compare register to value

| CCS                                                                                                             | MSG                   | Control code           |
| --------------------------------------------------------------------------------------------------------------- | --------------------- | ---------------------- |
| `compare_register(num, register)`<br>`compare_result(num)`<br>`compare_argument(num)`<br>`compare_counter(num)` | `@CMP(num, register)` | `18 07 XX XX XX XX YY` |

| Argument   | Data length | Description               | Behaviour if zero |
| ---------- | ----------- | ------------------------- | ----------------- |
| `num`      | `long`      | Value to compare          |                   |
| `register` | `byte`      | ID of register to compare |                   |

Compares the value `num` to a register. The argument `register` defines which to compare to: 0 for result, 1 for argument, and 2 for counter. CCScript also offers aliases for these in the form of `compare_result(num)`, `compare_argument(num)`, and `compare_counter(num)`. As `num` is `long`, very large numbers can be compared with this command.

### `do_menu_in_window_nocancel` - Execute selection menu in window, not cancellable

| CCS                              | MSG     | Control code |
| -------------------------------- | ------- | ------------ |
| `do_menu_in_window_nocancel(id)` | Unknown | `18 08 XX`   |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `id`     | `byte`      | Window ID to show menu in |                   |

| Return location | Description      |
| --------------- | ---------------- |
| Result register | Menu item chosen |

Behaves similarly to [`do_menu`](#do_menu---execute-selection-menu), but first switches to the window of ID `id`, and the player cannot press B to cancel the menu. This window should be open before using this command.

This command is unused in the vanilla game, so the MSG format equivalent is unknown.

### `do_menu_in_window` - Execute selection menu in window

| CCS                              | MSG                  | Control code |
| -------------------------------- | -------------------- | ------------ |
| `do_menu_in_window_nocancel(id)` | `@WIN_SEL_ITEMQ(id)` | `18 09 XX`   |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `id`     | `byte`      | Window ID to show menu in |                   |

| Return location | Description      |
| --------------- | ---------------- |
| Result register | Menu item chosen |

Behaves similarly to [`do_menu`](#do_menu---execute-selection-menu), but first switches to the window of ID `id`. This window should be open before using this command.

### `open_wallet` - Open wallet window

| CCS                            | MSG             | Control code |
| ------------------------------ | --------------- | ------------ |
| `open_wallet`<br>`show_wallet` | `@WINR_MONEY()` | `18 0A`      |

Opens the wallet window and displays the cash on hand in it. This does not move text parsing into that window. The value displayed in the window will not be updated in real-time, but using this command when it is already open will refresh the value. CCScript offers `show_wallet` as an alias to this command.

### `show_status` - Show player character status

| CCS                 | MSG     | Control code  |
| ------------------- | ------- | ------------- |
| `show_status(char)` | Unknown | `18 0D XX 01` |

| Argument | Data length | Description                   | Behaviour if zero |
| -------- | ----------- | ----------------------------- | ----------------- |
| `char`   | `byte`      | Character ID to show stats of | Argument register |

Opens window 8 and displays the status of player character `char` in it, similar to using the Status option in the command window. The character does not need to be in the party. This will also move text parsing into window 8.

The final byte of the control code should always be `01`. This appears to be removed extra functionality - `02` is checked for, but does nothing if found, and all other values do nothing.

This command is unused in the vanilla game, so the MSG format equivalent is unknown.

### `load_str` - Load string for menu

| CCS             | MSG     | Control code   |
| --------------- | ------- | -------------- |
| `load_str(str)` | `<str>` | `19 02 ... 02` |

| Argument | Data length | Description    | Behaviour if zero |
| -------- | ----------- | -------------- | ----------------- |
| `str`    | Any         | String to load |                   |

Prepares a string for use in a menu. The string should not contain any other commands, only text. In the MSG format, text strings are placed between angle brackets to use this command.

### `load_str_callonhover` - Load string for menu with hover callback

| CCS                                   | MSG     | Control code         |
| ------------------------------------- | ------- | -------------------- |
| `load_str_callonhover(str, callback)` | Unknown | `19 02 ... 01 XX XX` |

| Argument   | Data length | Description                          | Behaviour if zero |
| ---------- | ----------- | ------------------------------------ | ----------------- |
| `str`      | Any         | String to load                       |                   |
| `callback` | `long`      | Label or address for hover callback. |                   |

This is similar to [`load_str`](#load_str---load-string-for-menu), but includes the location of a callback script which is executed when this option is hovered by the menu selection cursor. The callback script may contain commands as well as text.

This command is unused in the vanilla game, so the MSG format equivalent is unknown. Any other hover callbacks, such as when selecting a window flavour, are done through code.

### `unload_strings` - Unload all menu strings

| CCS              | MSG          | Control code |
| ---------------- | ------------ | ------------ |
| `unload_strings` | `@RESITEM()` | `19 04`      |

Clears all loaded menu strings. This happens automatically, except when using [`do_menu_nounload_nocancel`](#do_menu_nounload_nocancel---execute-selection-menu-without-clearing-loaded-strings-not-cancellable) and [`do_menu_nounload`](#do_menu_nounload---execute-selection-menu-without-clearing-loaded-strings).

### `inflict_status` - Inflict character with status effect

| CCS                                                                      | MSG                                 | Control code     |
| ------------------------------------------------------------------------ | ----------------------------------- | ---------------- |
| `inflict_status(char, group, status)`<br>`inflict(char, groupandstatus)` | `@SET_SPECIAL(char, group, status)` | `19 05 XX YY ZZ` |

| Argument | Data length | Description                 | Behaviour if zero |
| -------- | ----------- | --------------------------- | ----------------- |
| `char`   | `byte`      | Player character to inflict | Argument register |
| `group`  | `byte`      | Status effect group         |                   |
| `status` | `byte`      | Status effect in the group  |                   |

Inflicts a player character with a status effect. CCScript offers an alias for this command which combines the `group` and `status` into a single `short`.

### `get_char_at_pos` - Get player character at party position

| CCS                         | MSG                           | Control code |
| --------------------------- | ----------------------------- | ------------ |
| `get_char_at_pos(position)` | `@GET_ORDER_PLAYER(position)` | `19 10 XX`   |

| Argument   | Data length | Description                           | Behaviour if zero |
| ---------- | ----------- | ------------------------------------- | ----------------- |
| `position` | `byte`      | Position in the party, indexed from 1 | Argument register |

| Return location | Description                          |
| --------------- | ------------------------------------ |
| Result register | ID of the character in that position |

Gets the ID of a player character based on their current position in the party. For example, if Ness is dead and Paula is the party leader, `get_char_at_pos(1)` will return `2`.

### `get_name_letter` - Get a single letter from a character's name

| CCS                     | MSG                      | Control code |
| ----------------------- | ------------------------ | ------------ |
| `get_name_letter(char)` | `@GET_PLAYER_NAME(char)` | `19 11 XX`   |

| Argument           | Data length | Description      | Behaviour if zero |
| ------------------ | ----------- | ---------------- | ----------------- |
| `char`             | `byte`      | Player character | Argument register |
| (Counter register) | N/A         | Index of letter  |                   |

| Return location | Description         |
| --------------- | ------------------- |
| Result register | Letter at the index |

Gets a single letter from a player character's name, based on the counter register. This can be printed with [`letter`](#letter---print-single-character) after using [`rtoarg`](#rtoarg---copy-result-register-to-argument-register) or [`swap`](#swap---swap-result-and-argument-registers). Combine with a simple loop to do things like how Giygas brokenly says Ness's name.

### `get_next_storage_item` - Get Escargo Express carrier item and increment counter register

| CCS                     | MSG            | Control code |
| ----------------------- | -------------- | ------------ |
| `get_next_storage_item` | `@GET_TRACY()` | `19 14`      |

| Argument           | Data length | Description                           | Behaviour if zero |
| ------------------ | ----------- | ------------------------------------- | ----------------- |
| (Counter register) | N/A         | Index of item to get, starting from 1 |                   |

| Return location  | Description          |
| ---------------- | -------------------- |
| Result register  | Item ID              |
| Counter register | Counter register + 1 |

Gets the item in Escargo Express carrier storage based on the value of the counter register. If there is no item, it returns 0. Also, the counter register is automatically incremented when using this command.

### `get_status` - Get player character status in group

| CCS                       | MSG                         | Control code  |
| ------------------------- | --------------------------- | ------------- |
| `get_status(char, group)` | `@GET_SPECIAL(char, group)` | `19 16 XX YY` |

| Argument | Data length | Description           | Behaviour if zero |
| -------- | ----------- | --------------------- | ----------------- |
| `char`   | `byte`      | Player character      | Argument register |
| `group`  | `byte`      | Status group to check |                   |

| Return location | Description                           |
| --------------- | ------------------------------------- |
| Result register | Current inflicted status in the group |

Gets the status in status group `group` that a player character is currently inflicted with. If they are not suffering from any status in the group, it will return 0. Only returns the status, not the group.

### `get_levelup_exp` - Get player character experience to level up

| CCS                     | MSG                    | Control code |
| ----------------------- | ---------------------- | ------------ |
| `get_levelup_exp(char)` | `@GET_NEXTLEVEL(char)` | `19 18 XX`   |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `char`   | `byte`      | Player character | Argument register |

| Return location | Description                            |
| --------------- | -------------------------------------- |
| Result register | Experience points to the next level-up |

Gets the amount of experience needed to reach the next level for player character `char`. Use [`number`](#number---print-number) to print it. This is used when calling Dad over the phone.

### `get_inventory_item` - Get item from inventory slot

| CCS                              | MSG                             | Control code  |
| -------------------------------- | ------------------------------- | ------------- |
| `get_inventory_item(char, slot)` | `@GET_PLAYER_GOODS(char, slot)` | `19 19 XX YY` |

| Argument | Data length | Description          | Behaviour if zero |
| -------- | ----------- | -------------------- | ----------------- |
| `char`   | `byte`      | Player character     | Result register   |
| `slot`   | `byte`      | Inventory slot index | Argument register |

| Return location | Description                 |
| --------------- | --------------------------- |
| Result register | ID of the item in that slot |

Gets the ID of an item in index `slot` of player character `char`'s inventory. If there is no item in that slot, 0 will be returned.

### `get_storage_item` - Get Escargo Express inventory item

| CCS                      | MSG                      | Control code |
| ------------------------ | ------------------------ | ------------ |
| `get_storage_item(slot)` | `@GET_TRACY_GOODS(slot)` | `19 1A XX`   |

| Argument | Data length | Description                           | Behaviour if zero |
| -------- | ----------- | ------------------------------------- | ----------------- |
| `slot`   | `byte`      | Escargo Express storage slot to check | Argument register |

| Return location | Description |
| --------------- | ----------- |
| Result register | Item ID     |

Gets the item in Escargot Express inventory at index `slot`. If there is no item in that slot, it returns 0.

### `count_loaded_strings` - Get amount of loaded strings in a window

| CCS                         | MSG                  | Control code |
| --------------------------- | -------------------- | ------------ |
| `count_loaded_strings(win)` | `@WIN_CHK_ITEM(win)` | `19 1B XX`   |

| Argument | Data length | Description        | Behaviour if zero |
| -------- | ----------- | ------------------ | ----------------- |
| `win`    | `byte`      | Window ID to check | Argument register |

| Return location | Description              |
| --------------- | ------------------------ |
| Result register | Number of loaded strings |

Gets the amount of strings loaded by [`load_str`](#load_str---load-string-for-menu) or [`load_str_callonhover`](#load_str_callonhover---load-string-for-menu-with-hover-callback) in window ID `win`.

### `queue_item` - Queue item for Escargo Express pickup

| CCS                      | MSG                            | Control code  |
| ------------------------ | ------------------------------ | ------------- |
| `queue_item(char, slot)` | `@SET_TRANS_GOODS(char, slot)` | `19 1C XX YY` |

| Argument | Data length | Description                                                   | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------------------- | ----------------- |
| `char`   | `byte`      | Character to get item from. -1 for Escargot Express inventory | Result register   |
| `slot`   | `byte`      | Inventory index of item to queue                              | Argument register |

Removes an item from player character `char`'s inventory at slot `slot` and adds it to Escargot Express carrier storage. If `char` is -1, Escargot Express inventory will be used instead. Up to three items can be queued at a time - adding any more will result in the item being lost.

### `get_queued_item` - Get information about queued Escargo Express carrier item

| CCS                                                     | MSG                               | Control code  |
| ------------------------------------------------------- | --------------------------------- | ------------- |
| `get_queued_item(index)`<br>`remove_queued_item(index)` | `@GET_TRANS_GOODS(index, remove)` | `19 1D XX YY` |

| Argument | Data length | Description                                              | Behaviour if zero |
| -------- | ----------- | -------------------------------------------------------- | ----------------- |
| `index`  | `byte`      | Index from 1-3 of queued item                            | Argument register |
| `remove` | `byte`      | (Not in CCS) If nonzero, removes the item from the queue |                   |

| Return location   | Description                |
| ----------------- | -------------------------- |
| Result register   | Original owner of the item |
| Argument register | Item ID                    |

Gets information about an item queued in Escargo Express carrier storage at index `index`. The result register is set to the original owner of the item (1-4 for players and -1 for Escargot Express) and the argument register is set to the item ID.

The second byte of the control code, if nonzero, will free the spot in the queue. CCScript does not expose this byte - use `remove_queued_item` instead.

### `get_delta` - Get delta of last change

| CCS         | MSG           | Control code |
| ----------- | ------------- | ------------ |
| `get_delta` | `@GET_CNUM()` | `19 1E`      |

| Return location | Description |
| --------------- | ----------- |
| Result register | Amount      |

Returns the delta of the last stat-changing effect. This includes things like dealing damage, healing, and even stat increases at level-up. There is also a shorthand way to print this: the [`delta`](#delta---print-delta-of-last-change) command.

### `get_action_arg` - Get argument of last battle action

| CCS              | MSG            | Control code |
| ---------------- | -------------- | ------------ |
| `get_action_arg` | `@GET_CITEM()` | `19 1F`      |

| Return location | Description                        |
| --------------- | ---------------------------------- |
| Result register | Argument of the last battle action |

Returns the argument of the most recently-used battle action.

### `get_party_size` - Get size of party

| CCS              | MSG              | Control code |
| ---------------- | ---------------- | ------------ |
| `get_party_size` | `@GET_MEMBERS()` | `19 20`      |

| Return location | Description       |
| --------------- | ----------------- |
| Result register | Size of the party |

Returns the current size of the party, ie, the amount of characters in it.

### `get_food_type` - Get category of food item

| CCS                   | MSG                    | Control code |
| --------------------- | ---------------------- | ------------ |
| `get_food_type(item)` | `@GET_GOODS_EAT(item)` | `19 21 XX`   |

| Argument | Data length | Description                                       | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------- | ----------------- |
| `item`   | `byte`      | Item ID to check. Should only be a food-type item | Argument register |

| Return location | Description           |
| --------------- | --------------------- |
| Result register | Category of food item |

Gets the category of food-type item `item`. The result may not be useful if the item is not a food. The returned types are:

* 1: Food
* 2: Drink
* 3: Condiment

CCScript offers the constants `FOODTYPE_FOOD`, `FOODTYPE_DRINK`, and `FOODTYPE_CONDIMENT` to compare against.

### `get_dir_from_char` - Get direction from character to object

| CCS                                     | MSG                                   | Control code     |
| --------------------------------------- | ------------------------------------- | ---------------- |
| `get_dir_from_char(char, to_type, obj)` | `@GET_PLAYER_DIR(char, to_type, obj)` | `19 22 XX YY ZZ` |

| Argument  | Data length | Description                            | Behaviour if zero |
| --------- | ----------- | -------------------------------------- | ----------------- |
| `char`    | `byte`      | Player character to get direction from |                   |
| `to_type` | `byte`      | Type of object to find direction to    |                   |
| `obj`     | `byte`      | ID of object to find direction to      |                   |

| Return location | Description                                |
| --------------- | ------------------------------------------ |
| Result register | Direction from the character to the object |

Find the direction from player character `char` to an object. The `to_type` determines what kind of object will be searched for:

* `TO_CHAR` (1): To another player character
* `TO_NPC` (2): To an NPC
* `TO_SPRITE2` (3): To a generated sprite
And the `obj` is the ID of the object, with respect to what type it is. The return value is from 0 to 7, moving clockwise starting from the top.

### `get_dir_from_npc` - Get direction from NPC to object

| CCS                                   | MSG                                | Control code     |
| ------------------------------------- | ---------------------------------- | ---------------- |
| `get_dir_from_npc(npc, to_type, obj)` | `@GET_CHAR_DIR(npc, to_type, obj)` | `19 23 XX YY ZZ` |

| Argument  | Data length | Description                         | Behaviour if zero |
| --------- | ----------- | ----------------------------------- | ----------------- |
| `npc`     | `byte`      | NPC to get direction from           |                   |
| `to_type` | `byte`      | Type of object to find direction to |                   |
| `obj`     | `byte`      | ID of object to find direction to   |                   |

| Return location | Description                          |
| --------------- | ------------------------------------ |
| Result register | Direction from the NPC to the object |

Similar to [`get_dir_from_char`](#get_dir_from_char---get-direction-from-character-to-object), but searches from an NPC of ID `npc` instead. An instance of this NPC should be loaded before using this command.

### `get_dir_from_sprite` - Get direction from generated sprite to object

| CCS                                         | MSG                                       | Control code     |
| ------------------------------------------- | ----------------------------------------- | ---------------- |
| `get_dir_from_sprite(sprite, to_type, obj)` | `@GET_GOM_CHAR_DIR(sprite, to_type, obj)` | `19 24 XX YY ZZ` |

| Argument  | Data length | Description                         | Behaviour if zero |
| --------- | ----------- | ----------------------------------- | ----------------- |
| `sprite`  | `byte`      | Sprite ID to get direction from     |                   |
| `to_type` | `byte`      | Type of object to find direction to |                   |
| `obj`     | `byte`      | ID of object to find direction to   |                   |

| Return location | Description                             |
| --------------- | --------------------------------------- |
| Result register | Direction from the sprite to the object |

Similar to [`get_dir_from_char`](#get_dir_from_char---get-direction-from-character-to-object), but searches from a sprite of ID `sprite` instead. A generated sprite or NPC with the sprite ID `sprite` should be loaded before using this command.

### `find_condiment` - Get first condiment, if applicable

| CCS                    | MSG                | Control code |
| ---------------------- | ------------------ | ------------ |
| `find_condiment(item)` | `@GET_SPICE(item)` | `19 25 XX`   |

| Argument | Data length | Description                  | Behaviour if zero |
| -------- | ----------- | ---------------------------- | ----------------- |
| `item`   | `byte`      | Item ID to get condiment for | Argument register |

| Return location | Description               |
| --------------- | ------------------------- |
| Result register | Item ID of condiment or 0 |

This command is intended to be used during a player's battle action. Given an item of ID `item`, searches that player's inventory for the first condiment. If the item is not a food item or there are no condiments in the player's inventory, 0 will be returned. This is used to print the name of the condiment to be used, not to apply its effect.

TODO what happens if it's not during a battle action

### `set_respawn_point` - Set respawn point to current location

| CCS                           | MSG                           | Control code |
| ----------------------------- | ----------------------------- | ------------ |
| `set_respawn_point(teleport)` | `@SET_COMEBACK_POS(teleport)` | `19 26 XX`   |

| Argument   | Data length | Description                          | Behaviour if zero |
| ---------- | ----------- | ------------------------------------ | ----------------- |
| `teleport` | `byte`      | PSI Teleport destination ID (unused) | Argument register |

Sets the respawn point that the player will return to after a game over to the current location. `teleport` is the ID of a PSI Teleport destination, but goes unused, as the current location will be used instead. It is a remnant of the scrapped Teleport Box item.

### `get_stat` - Get statistic

| CCS              | MSG     | Control code |
| ---------------- | ------- | ------------ |
| `get_stat(stat)` | Unknown | `19 27 XX`   |

| Argument | Data length | Description      | Behaviour if zero |
| -------- | ----------- | ---------------- | ----------------- |
| `stat`   | `byte`      | Stat ID to check | Argument register |

| Return location | Description             |
| --------------- | ----------------------- |
| Result register | Stat or pointer to stat |

Gets the value of a statistic, or if the statistic is text, the three-byte pointer to that statistic. This goes unused in the vanilla game, so the MSG equivalent is unknown. Stats are:

1. Japanese player's name (MOTHER 2 remnant, Tony's question)
2. English player's name (MOTHER 2 remnant, Tenda Elder's question)
3. Dog's name
4. Favourite food
5. Favourite thing
6. Cash on hand
7. ATM balance
8. Ness's name
9. Ness's level
10. Ness's EXP
11. Ness's current HP
12. Ness's rolling HP target
13. Ness's maximum HP
14. Ness's current PP
15. Ness's rolling PP target
16. Ness's maximum PP
17. Ness's current offence
18. Ness's current defence
19. Ness's current speed
20. Ness's current guts
21. Ness's current luck
22. Ness's current vitality
23. Ness's current IQ
24. Ness's base IQ
25. Ness's base offence
26. Ness's base defence
27. Ness's base speed
28. Ness's base guts
29. Ness's base luck
30. Paula's name
31. Paula's level
32. Paula's EXP
33. Paula's current HP
34. Paula's rolling HP target
35. Paula's maximum HP
36. Paula's current PP
37. Paula's rolling PP target
38. Paula's maximum PP
39. Paula's current offence
40. Paula's current defence
41. Paula's current speed
42. Paula's current guts
43. Paula's current luck
44. Paula's current vitality
45. Paula's current IQ
46. Paula's base IQ
47. Paula's base offence
48. Paula's base defence
49. Paula's base speed
50. Paula's base guts
51. Paula's base luck
52. Jeff's name
53. Jeff's level
54. Jeff's EXP
55. Jeff's current HP
56. Jeff's rolling HP target
57. Jeff's maximum HP
58. Jeff's current PP
59. Jeff's rolling PP target
60. Jeff's maximum PP
61. Jeff's current offence
62. Jeff's current defence
63. Jeff's current speed
64. Jeff's current guts
65. Jeff's current luck
66. Jeff's current vitality
67. Jeff's current IQ
68. Jeff's base IQ
69. Jeff's base offence
70. Jeff's base defence
71. Jeff's base speed
72. Jeff's base guts
73. Jeff's base luck
74. Poo's name
75. Poo's level
76. Poo's EXP
77. Poo's current HP
78. Poo's rolling HP target
79. Poo's maximum HP
80. Poo's current PP
81. Poo's rolling PP target
82. Poo's maximum PP
83. Poo's current offence
84. Poo's current defence
85. Poo's current speed
86. Poo's current guts
87. Poo's current luck
88. Poo's current vitality
89. Poo's current IQ
90. Poo's base IQ
91. Poo's base offence
92. Poo's base defence
93. Poo's base speed
94. Poo's base guts
95. Poo's base luck

### `get_stat_letter` - Get one letter of text-based stat

| CCS                     | MSG                   | Control code |
| ----------------------- | --------------------- | ------------ |
| `get_stat_letter(stat)` | `@GET_STS_CHAR(stat)` | `19 28 XX`   |

| Argument           | Data length | Description                | Behaviour if zero |
| ------------------ | ----------- | -------------------------- | ----------------- |
| `stat`             | `byte`      | Stat ID to get letter from | Argument register |
| (Counter register) | N/A         | Index of letter to get     |                   |

| Return location | Description    |
| --------------- | -------------- |
| Result register | Letter in stat |

For text-based stats like player names, get a singular letter based on the counter register. Stat IDs can be found at [`get_stat`](#get_stat---get-statistic). Place it in a loop with the counter register to print the entire stat.

### `select_char_nocancel` - Execute player character selection menu, not cancellable

| CCS                                          | MSG     | Control code                                               |
| -------------------------------------------- | ------- | ---------------------------------------------------------- |
| `select_char_nocancel(t1, t2, t3, t4, show)` | Unknown | `1A 00 WW WW WW WW XX XX XX XX YY YY YY YY ZZ ZZ ZZ ZZ AA` |

| Argument | Data length | Description                                                                          | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------------------------------------------ | ----------------- |
| `t1`     | `long`      | Callback when first character is hovered                                             | No callback       |
| `t2`     | `long`      | Callback when second character is hovered                                            | No callback       |
| `t3`     | `long`      | Callback when third character is hovered                                             | No callback       |
| `t4`     | `long`      | Callback when fourth character is hovered                                            | No callback       |
| `show`   | `byte`      | If nonzero, open the inventory as the selection method. Otherwise, use a normal menu |                   |

| Return location | Description              |
| --------------- | ------------------------ |
| Result register | ID of selected character |

Opens a player character selection menu with the current party members. Text callbacks can be assigned to execute when each player is highlighted. The selection cannot be cancelled with B. `show` controls if the selection should use the inventories (such as when choosing who will take an item) or just a regular selection menu within the current window.

This is unused within the vanilla game, so the MSG equivalent is unknown.

### `select_char` - Execute player character selection menu

| CCS                                          | MSG                             | Control code                                               |
| -------------------------------------------- | ------------------------------- | ---------------------------------------------------------- |
| `select_char_nocancel(t1, t2, t3, t4, show)` | `@SEL_PQ(t1, t2, t3, t4, show)` | `1A 01 WW WW WW WW XX XX XX XX YY YY YY YY ZZ ZZ ZZ ZZ AA` |

| Argument | Data length | Description                                                                          | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------------------------------------------ | ----------------- |
| `t1`     | `long`      | Callback when first character is hovered                                             | No callback       |
| `t2`     | `long`      | Callback when second character is hovered                                            | No callback       |
| `t3`     | `long`      | Callback when third character is hovered                                             | No callback       |
| `t4`     | `long`      | Callback when fourth character is hovered                                            | No callback       |
| `show`   | `byte`      | If nonzero, open the inventory as the selection method. Otherwise, use a normal menu |                   |

| Return location | Description                                |
| --------------- | ------------------------------------------ |
| Result register | ID of selected character or 0 if cancelled |

Similar to [`select_char_nocancel`](#select_char_nocancel---execute-player-character-selection-menu-not-cancellable), but the menu can be cancelled with the B button, which will return 0.

### `do_menu_nocancel` - Execute selection menu, not cancellable

| CCS                | MSG     | Control code |
| ------------------ | ------- | ------------ |
| `do_menu_nocancel` | Unknown | `1A 04`      |

| Return location | Description      |
| --------------- | ---------------- |
| Result register | Menu item chosen |

Similar to [`do_menu`](#do_menu---execute-selection-menu), but the player cannot cancel by pressing the B button.
This is unused in the vanilla game, so the MSG format equivalent is unknown

### `show_inventory` - Show player character's inventory

| CCS                            | MSG                               | Control code  |
| ------------------------------ | --------------------------------- | ------------- |
| `show_inventory(window, char)` | `@DSP_PLAYER_GOODS(window, char)` | `1A 05 XX YY` |

| Argument | Data length | Description                         | Behaviour if zero |
| -------- | ----------- | ----------------------------------- | ----------------- |
| `window` | `byte`      | Window to  display the inventory in |                   |
| `char`   | `byte`      | Character's inventory to display    |                   |

Displays the player character `char`'s inventory in the window of ID `window`.
TODO does this choose an item?

### `show_shop` - Open shop menu and make selection

| CCS             | MSG                  | Control code |
| --------------- | -------------------- | ------------ |
| `show_shop(id)` | `@SEL_SHOP_TAKE(id)` | `1A 06 XX`   |

| Argument | Data length | Description     | Behaviour if zero |
| -------- | ----------- | --------------- | ----------------- |
| `id`     | `byte`      | Shop to display |                   |

| Return location | Description                               |
| --------------- | ----------------------------------------- |
| Result register | Item chosen to purchase or 0 if cancelled |

Displays a shop menu and allows the player to make a selection of an item to purchase. The shop ID is an entry in CoilSnake's `store_table.yml`. It returns the ID of the item chosen to purchase or 0 if the player pressed B.

### `show_storage_items` - Open Escargo Express storage menu

| CCS                  | MSG                | Control code |
| -------------------- | ------------------ | ------------ |
| `show_storage_items` | `@SEL_TRACY_OUT()` | `1A 07`      |

| Return location | Description                               |
| --------------- | ----------------------------------------- |
| Result register | Slot of the chosen item or 0 if cancelled |

Opens the Escargo Express storage inventory and allows the player to make a selection of an item to withdraw. It returns the slot of the item chosen to withdraw or 0 if the player pressed B.

TODO verify behaviour

### `do_menu_nounload_nocancel` - Execute selection menu without clearing loaded strings, not cancellable

| CCS                         | MSG     | Control code |
| --------------------------- | ------- | ------------ |
| `do_menu_nounload_nocancel` | Unknown | `1A 08`      |

| Return location | Description      |
| --------------- | ---------------- |
| Result register | Menu item chosen |

Similar to [`do_menu_nocancel`](#do_menu_nocancel---execute-selection-menu-not-cancellable), but it doesn't automatically clear the strings loaded with [`load_str`](#load_str---load-string-for-menu) and [`load_str_callonhover`](#load_str_callonhover---load-string-for-menu-with-hover-callback), so they can be reused in a later menu.
This goes unused in the vanilla game, so the MSG format equivalent is unknown.

### `do_menu_nounload` - Execute selection menu without clearing loaded strings

| CCS                | MSG     | Control code |
| ------------------ | ------- | ------------ |
| `do_menu_nounload` | Unknown | `1A 09`      |

| Return location | Description                        |
| --------------- | ---------------------------------- |
| Result register | Menu item chosen or 0 if cancelled |

Similar to [`do_menu_nounload_nocancel`](#do_menu_nounload_nocancel---execute-selection-menu-without-clearing-loaded-strings-not-cancellable), but the menu can be cancelled by pressing B.

### `phone_call` - Make phone call

| CCS          | MSG                | Control code |
| ------------ | ------------------ | ------------ |
| `phone_call` | `@SEL_TEL_GOSUB()` | `1A 0A`      |

| Return location | Description                                           |
| --------------- | ----------------------------------------------------- |
| Result register | ID of phone number that was called, or 0 if cancelled |

Opens the phone menu and allows the player to make a phone call. If the player selects a number to call, its script (as defined in CoilSnake's `telephone_contacts_table.yml` will be [`call`](#call---call-text-subroutine)ed. Additionally, the result register will be set to the ID (entry number in that table) of the number called, or 0 if the player pressed B to cancel.

### `do_teleport_locations_menu` - Select PSI Teleport destination

| CCS                          | MSG     | Control code |
| ---------------------------- | ------- | ------------ |
| `do_teleport_locations_menu` | Unknown | `1A 0B`      |

| Return location | Description                                                    |
| --------------- | -------------------------------------------------------------- |
| Result register | ID of the PSI Teleport destination selected, or 0 if cancelled |

Opens the PSI Teleport destination menu and allows the player to select a destination. The ID (in CoilSnake's `psi_teleport_dest_table.yml`) will be returned, or 0 if the player pressed B to cancel. This is unused in the vanilla game, so the MSG format equivalent is unknown.

### `store_registers` - Back up registers locally

| CCS               | MSG           | Control code |
| ----------------- | ------------- | ------------ |
| `store_registers` | `@SAVE_REG()` | `1B 00`      |

| Return location                | Description                    |
| ------------------------------ | ------------------------------ |
| Result register local backup   | Value of the result register   |
| Argument register local backup | Value of the argument register |
| Counter register local backup  | Value of the counter register  |

The value of the result, argument, and counter registers are copied to the current window's local backup. They can be restored with [`load_registers`](#load_registers---restore-registers-from-local-backup).

### `load_registers` - Restore registers from local backup

| CCS              | MSG           | Control code |
| ---------------- | ------------- | ------------ |
| `load_registers` | `@LOAD_REG()` | `1B 01`      |

| Return location   | Description                                 |
| ----------------- | ------------------------------------------- |
| Result register   | Value of the result register local backup   |
| Argument register | Value of the argument register local backup |
| Counter register  | Value of the counter register local backup  |

The value of the result, argument, and counter registers are restored from the local backup created by [`store_registers`](#store_registers---back-up-registers-locally).

### `goto_if_false` - Go to if result register is 0

| CCS                     | MSG                   | Control code        |
| ----------------------- | --------------------- | ------------------- |
| `goto_if_false(target)` | `@FALSE_GOTO(target)` | `1B 02 XX XX XX XX` |

| Argument          | Data length | Description               | Behaviour if zero |
| ----------------- | ----------- | ------------------------- | ----------------- |
| `target`          | `long`      | Label or address to go to |                   |
| (Result register) | N/A         | Only go to if zero        |                   |

Checks the value of the result register and moves text parsing to the location of `target` if it is 0.

### `goto_if_true` - Go to if result register is not 0

| CCS                    | MSG                  | Control code        |
| ---------------------- | -------------------- | ------------------- |
| `goto_if_true(target)` | `@TRUE_GOTO(target)` | `1B 03 XX XX XX XX` |

| Argument          | Data length | Description               | Behaviour if zero |
| ----------------- | ----------- | ------------------------- | ----------------- |
| `target`          | `long`      | Label or address to go to |                   |
| (Result register) | N/A         | Only go to if nonzero     |                   |

Checks the value of the result register and moves text parsing to the location of `target` if it not zero.

### `swap` - Swap values of result and argument registers

| CCS    | MSG       | Control code |
| ------ | --------- | ------------ |
| `swap` | `@XCHG()` | `1B 04`      |

| Return location   | Description                    |
| ----------------- | ------------------------------ |
| Result register   | Value of the argument register |
| Argument register | Value of the result register   |

Transfers the values of the result and argument register between each other, such that no data is overwritten.

### `store_registers_global` - Back up registers globally

| CCS                      | MSG                  | Control code |
| ------------------------ | -------------------- | ------------ |
| `store_registers_global` | `@SAVE_GLOABL_REG()` | `1B 05`      |

| Return location                 | Description                    |
| ------------------------------- | ------------------------------ |
| Result register global backup   | Value of the result register   |
| Argument register global backup | Value of the argument register |
| Counter register global backup  | Value of the counter register  |

The value of the result, argument, and counter registers are copied to the global backup. They can be restored with [`load_registers_global`](#load_registers_global---restore-registers-from-global-backup). The global backup can be accessed by any window.

### `load_registers_global` - Restore registers from global backup

| CCS                     | MSG                  | Control code |
| ----------------------- | -------------------- | ------------ |
| `load_registers_global` | `@LOAD_GLOBAL_REG()` | `1B 06`      |

| Return location   | Description                                  |
| ----------------- | -------------------------------------------- |
| Result register   | Value of the result register global backup   |
| Argument register | Value of the argument register global backup |
| Counter register  | Value of the counter register global backup  |

The value of the result, argument, and counter registers are restored from the global backup created by [`store_registers_global`](#store_registers_global---back-up-registers-globally). The global backup can be accessed by any window.

### `text_color` - Set text colour

| CCS               | MSG     | Control code |
| ----------------- | ------- | ------------ |
| `text_color(col)` | Unknown | `1C 00 XX`   |

| Argument | Data length | Description           | Behaviour if zero |
| -------- | ----------- | --------------------- | ----------------- |
| `col`    | `byte`      | Text colour to set to |                   |

Changes the colour of text. More technically, changes text to use a different palette in the window palettes. The following colours are available:

| #   | Description                                  | Image |
| --- | -------------------------------------------- | ----- |
| 0   | Normal                                       |       |
| 1   | Normal                                       |       |
| 2   | Pink highlight                               |       |
| 3   | Normal                                       |       |
| 4   | Border colour highlight                      |       |
| 5   | Dark grey, flashes when HP/PP cards are open |       |
| 6   | Purple highlight                             |       |
| 7   | Interior border colour highlight             |       |

This command goes unused in the vanilla game, so the MSG format equivalent is unknown.

### `stat` - Print statistic

| CCS          | MSG              | Control code |
| ------------ | ---------------- | ------------ |
| `stat(stat)` | `@DSP_STS(stat)` | `1C 01 XX`   |

| Argument | Data length | Description         | Behaviour if zero |
| -------- | ----------- | ------------------- | ----------------- |
| `stat`   | `byte`      | Stat index to print | Argument register |

Prints the statistic `stat`. Stat listings can be found under [`get_stat`](#get_stat---get-statistic).

### `name` - Print character name

| CCS          | MSG               | Control code |
| ------------ | ----------------- | ------------ |
| `name(char)` | `@DSP_NAME(char)` | `1C 02 XX`   |

| Argument | Data length | Description                    | Behaviour if zero |
| -------- | ----------- | ------------------------------ | ----------------- |
| `char`   | `byte`      | Player character name to print | Argument register |

Prints the name of the player character `char`.

### `letter` - Print single character

| CCS                 | MSG                    | Control code |
| ------------------- | ---------------------- | ------------ |
| `letter(character)` | `@DSP_CHAR(character)` | `1C 03 XX`   |

| Argument    | Data length | Description                        | Behaviour if zero |
| ----------- | ----------- | ---------------------------------- | ----------------- |
| `character` | `byte`      | Encoded byte of character to print | Argument register |

Prints a singular character. Not very useful with a static argument, but when setting `character` to 0, the argument register is read from instead, which is useful for commands such as [`get_name_letter`](#get_name_letter---get-a-single-letter-from-a-characters-name).

### `open_hp` - Display HP/PP cards

| CCS         | MSG         | Control code |
| ----------- | ----------- | ------------ |
| `open_hp()` | `@DSP_PL()` | `1C 04`      |

Displays the HP/PP cards of the current party. Unlike [`open_wallet`](#open_wallet---open-wallet-window), they update in real-time as the values are changed.

### `itemname` - Print item name

| CCS              | MSG                | Control code |
| ---------------- | ------------------ | ------------ |
| `itemname(item)` | `@DSP_GOODS(item)` | `1C 05 XX`   |

| Argument | Data length | Description              | Behaviour if zero |
| -------- | ----------- | ------------------------ | ----------------- |
| `item`   | `byte`      | Item ID to print name of | Argument register |

Prints the name of item of ID `item`.

### `teleportname` - Print PSI Teleport destination name

| CCS                  | MSG     | Control code |
| -------------------- | ------- | ------------ |
| `teleportname(dest)` | Unknown | `1C 06 XX`   |

| Argument | Data length | Description                 | Behaviour if zero |
| -------- | ----------- | --------------------------- | ----------------- |
| `dest`   | `byte`      | PSI Teleport destination ID | Argument register |

Prints the name of PSI Teleport destination of ID `dest`. This is unused in the vanilla game, so the MSG format equivalent is unknown.

### `print_strings_horizontal` - Display loaded strings horizontally

| CCS                               | MSG                | Control code |
| --------------------------------- | ------------------ | ------------ |
| `print_strings_horizontal(count)` | `@DSP_ITEM(count)` | `1C 07 XX`   |

| Argument | Data length | Description                  | Behaviour if zero |
| -------- | ----------- | ---------------------------- | ----------------- |
| `count`  | `byte`      | Amount of strings to display | Argument register |

Prints strings loaded with [`load_str`](#load_str---load-string-for-menu) and [`load_str_callonhover`](#load_str_callonhover---load-string-for-menu-with-hover-callback) horizontally in the current window, automatically spacing them out. `count` is the amount of strings to display. This usually precedes menu commands, but can also be used just to display text.

TODO actually verify the relation of this to menus, what happens if you omit it, and isn't `count` meant to be number of columns...?

### `gfx_text` - Print special text graphics

| CCS                                    | MSG           | Control code |
| -------------------------------------- | ------------- | ------------ |
| `gfx_text(num)`<br>`smash`<br>`youwon` | `@KMOJI(num)` | `1C 08 XX`   |

| Argument | Data length | Description         | Behaviour if zero |
| -------- | ----------- | ------------------- | ----------------- |
| `num`    | `byte`      | Graphic ID to print | Argument register |

Prints one of the special text graphics. Pass a value of 1 for "SMAAAASH!!" or pass a value of 2 for "YOU WON!" (or "YOU WIN!" in MOTHER 2). CCScript also offers two aliases for these: `smash` and `youwon`, both of which automatically add a space afterwards.

### `set_num_padding` - Set number padding

| CCS                     | MSG     | Control code |
| ----------------------- | ------- | ------------ |
| `set_num_padding(size)` | Unknown | `1C 09 XX`   |

| Argument | Data length | Description  | Behaviour if zero |
| -------- | ----------- | ------------ | ----------------- |
| `size`   | `byte`      | Padding size | Argument register |

Configures number padding for the current window. If the most significant bit of `size` is set, then numbers printed via [`number`](#number---print-number) will become right-aligned. The lower nybble dictates how many digits the printed numbers will be padded to (eg. if the intention is to print a right-aligned four-digit value, then `set_num_padding(0x74)` should be used to create the correct padding). If the most significant bit of `size` is not set, then numbers will be printed as usual.

This command goes unused in the vanilla game, so the MSG format equivalent is unknown.

### `number` - Print number

| CCS         | MSG           | Control code        |
| ----------- | ------------- | ------------------- |
| `number(n)` | `@DSP_NUM(n)` | `1C 0A XX XX XX XX` |

| Argument | Data length | Description     | Behaviour if zero |
| -------- | ----------- | --------------- | ----------------- |
| `n`      | `long`      | Number to print | Argument register |

Prints the number `n`  in decimal or the value in the argument register if `n` is zero.

### `money` - Print number as money

| CCS        | MSG     | Control code        |
| ---------- | ------- | ------------------- |
| `money(n)` | Unknown | `1C 0B XX XX XX XX` |

| Argument | Data length | Description    | Behaviour if zero |
| -------- | ----------- | -------------- | ----------------- |
| `n`      | `long`      | Value to print | Argument register |

Prints the number `n` in decimal or the value in the argument register if `n` is zero, but right-aligned and formatted with a dollar sign preceding and the "zero cents" symbol after.

This command is unused in the vanilla game, so the MSG format equivalent is unknown.

### `print_strings_vertical` - Display loaded strings vertically

| CCS                             | MSG                 | Control code |
| ------------------------------- | ------------------- | ------------ |
| `print_strings_vertical(count)` | `@DSP_ITEML(count)` | `1C 0C XX`   |

| Argument | Data length | Description                  | Behaviour if zero |
| -------- | ----------- | ---------------------------- | ----------------- |
| `count`  | `byte`      | Amount of strings to display | Argument register |

Similar to [`print_strings_horizontal`](#print_strings_horizontal---display-loaded-strings-horizontally), but vertically.

### `user` - Print user of action

| CCS    | MSG            | Control code |
| ------ | -------------- | ------------ |
| `user` | `@DSP_ACTOR()` | `1C 0D`      |

Prints the name of the last user of an item, attack, PSI ability, guard, etc. Commonly used in battle action and item usage text.

### `target` - Print target of action

| CCS      | MSG            | Control code |
| -------- | -------------- | ------------ |
| `target` | `@DSP_OBJET()` | `1C 0E`      |

Prints the name of the last target of an item, attack, PSI ability, etc. Commonly used in battle action and item usage text.

### `delta` - Print delta of last change

| CCS     | MSG           | Control code |
| ------- | ------------- | ------------ |
| `delta` | `@DSP_CNUM()` | `1C 0F`      |

Prints the delta of the last stat-changing effect. See [`get_delta`](#get_delta---get-delta-of-last-change) for more information.

### `zwsp` - Zero-width space (EarthBound only)

| CCS    | MSG     | Control code |
| ------ | ------- | ------------ |
| `zwsp` | Unknown | `1C 11 00`   |

This command only exists in EarthBound. The MOTHER 2 command that exists as the same control code is [`print_party_m2`](#print_party_m2---print-short-party-description-mother-2-only).

This allows the auto-formatter to break in the middle of a word. Normally the auto-formatter attempts to preemptively move words to a new line if it would reach the end of the window, but inserting this control code allows it to break at this point instead of only at the next space. Used by the vanilla game to print player names safely.

TODO investigate

While this command is used in the final game, it is not present in the localisation prototype, so the MSG format equivalent is unknown.

### `print_party_m2` - Print short party description (MOTHER 2 only)

| CCS              | MSG             | Control code |
| ---------------- | --------------- | ------------ |
| `print_party_m2` | `@DSP_LCNAME()` | `1C 11`      |

This command only exists in MOTHER 2. The EarthBound command that exists as the same control code is [`zwsp`](#zwsp---zero-width-space-earthbound-only).

Prints a short description of the party. If the party only has one character, it will print their name. If it has more characters, it will print the leader's name + たち (tachi), which is something like "-'s group". In EarthBound, this functionality is achieved entirely through script.

TODO verify. what about two-member party. Also double check MSG

### `psiname` - Print PSI ability name

| CCS           | MSG            | Control code |
| ------------- | -------------- | ------------ |
| `psiname(id)` | `@DSP_PSI(id)` | `07 XX XX`   |

| Argument | Data length | Description        | Behaviour if zero |
| -------- | ----------- | ------------------ | ----------------- |
| `id`     | `byte`      | ID of PSI to print | Argument register |

Prints the name of a PSI power. The ID of each PSI ability is from CoilSnake's `psi_ability_table.yml`.

### `battle_animation` - Play battle animation

| CCS                               | MSG                     | Control code  |
| --------------------------------- | ----------------------- | ------------- |
| `battle_animation(enemy, player)` | `@BTLFX(enemy, player)` | `1C 13 XX YY` |

| Argument | Data length | Description                                      | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------ | ----------------- |
| `enemy`  | `byte`      | ID of animation to play (from an enemy's attack) |                   |
| `player` | `byte`      | ID of animation to play (from a player's attack) |                   |

Plays a battle animation, such as a PSI ability animation or from an item like the Shield Killer. Only fill in one argument for this command, depending on the direction of the attack, and dummy out the other one with a zero. Animations are as follows:

1. Counter-PSI Unit
2. Brainshock α
3. Brainshock β
4. HP Sucker
5. Defense Down α
6. Defense Down Ω
7. Fire α
8. Fire β
9. Fire γ
10. Fire Ω
11. Flash α
12. Flash β
13. Flash γ
14. Flash Ω
15. Freeze α
16. Freeze β
17. Freeze γ
18. Freeze Ω
19. Special α
20. Special β
21. Special γ
22. Special Ω
23. Paralysis α
24. Paralysis Ω
25. Magnet α
26. Magnet Ω
27. Shield Killer
28. Hypnosis α
29. Hypnosis Ω
30. Hungry HP Sucker
31. Starstorm α
32. Starstorm Ω
33. Thunder α/β
34. Thunder γ/Ω
35. Glitch Out?
36. Enemy attack red - Fire
37. Enemy attack orange - Unused
38. Enemy attack brown - Unused
39. Enemy attack blue - Defense Down
40. Enemy attack white - Flash
41. Enemy attack cyan - Freeze
42. Enemy attack pink - Special
43. Enemy attack green - Paralysis
44. Enemy attack pale green - Magnet
45. Enemy attack pale blue - Starstorm
46. Enemy attack yellow - Thunder
47. Slow screen-shake - Hypnosis, Brainshock, tornado attack
48. Fast screen-shake (Teleport Box effect) - Unused
49. Nothing
50. White shield, enveloping party - Shield α/Σ
51. Gold shield, enveloping party - Shield β/Ω
52. Purple shield, enveloping party - PSI Shield α/Σ
53. Blue shield, enveloping party - PSI Shield β/Ω
54. Giygas's attack (expanding pink circle, directed at party)

### `get_user_info` - Get information about action user

| CCS                                                                       | MSG                | Control code |
| ------------------------------------------------------------------------- | ------------------ | ------------ |
| `get_user_info(info)`<br>`get_user_gender`<br>`get_user_and_cohort_count` | `@GET_ACTOR(info)` | `1C 14 XX`   |

| Argument | Data length | Description                | Behaviour if zero |
| -------- | ----------- | -------------------------- | ----------------- |
| `info`   | `byte`      | Type of information to get | Argument register |

| Return location | Description            |
| --------------- | ---------------------- |
| Result register | Information about user |

Gets info about the actor who did the last action and their group, such as attacking or using an item.  If `info` is 1, then the gender of the user will be returned. If `info` is 2, then the amount of people remaining in the user's group will be returned (dead enemies/party members are excluded).

CCScript offers aliases for calling this command with the argument pre-filled, as `get_user_gender` and `get_user_and_cohort_count` for 1 and 2 respectively.

### `get_target_info` - Get information about action target

| CCS                     | MSG                 | Control code |
| ----------------------- | ------------------- | ------------ |
| `get_target_info(info)` | `@GET_OBJECT(info)` | `1C 15 XX`   |

| Argument | Data length | Description                | Behaviour if zero |
| -------- | ----------- | -------------------------- | ----------------- |
| `info`   | `byte`      | Type of information to get | Argument register |

| Return location | Description              |
| --------------- | ------------------------ |
| Result register | Information about target |

Similar to [`get_user_info`](#get_user_info---get-information-about-action-user), except the information is about the target of the action and their group instead of the user of the action and their group.

### `give` - Add item to player inventory

| CCS                | MSG                    | Control code  |
| ------------------ | ---------------------- | ------------- |
| `give(char, item)` | `@GOODSIN(char, item)` | `1D 00 XX YY` |

| Argument | Data length | Description                                                                     | Behaviour if zero |
| -------- | ----------- | ------------------------------------------------------------------------------- | ----------------- |
| `char`   | `byte`      | Player character to receive the item or -1 for the first free slot in the party | Result register   |
| `item`   | `byte`      | ID of the item to give                                                          | Argument register |

| Return location | Description                            |
| --------------- | -------------------------------------- |
| Result register | Player character who received the item |

Adds an item to a player character's inventory and returns the ID of the character who received the item. By passing -1 for `char`, the item will be added to the first available inventory slot, working through the current party. In either case, if there is no available inventory space, nothing will happen and 0 will be returned. Item IDs can be found in CoilSnake's `item_configuration_table.yml`.

TODO verify zero-behaviour and no-space return value

### `take` - Remove item from player inventory

| CCS                | MSG                     | Control code  |
| ------------------ | ----------------------- | ------------- |
| `take(char, item)` | `@GOODSOUT(char, item)` | `1D 01 XX YY` |

| Argument | Data length | Description                                                                                     | Behaviour if zero |
| -------- | ----------- | ----------------------------------------------------------------------------------------------- | ----------------- |
| `char`   | `byte`      | Player character to take the item from or -1 for the first person in the party who has the item | Result register   |
| `item`   | `byte`      | ID of the item to take                                                                          | Argument register |

Removes an item from a player character's inventory based on an item ID. By passing -1 for `char`, the first occurrence of the item will be found in all current party members' inventories. In either case, if the item is not found, nothing will happen. Item IDs can be found in CoilSnake's `item_configuration_table.yml`.

### `arg_item_type_is_not` - Compare type of item in argument register

| CCS                                                      | MSG                   | Control code |
| -------------------------------------------------------- | --------------------- | ------------ |
| `arg_item_type_is_not(type)`<br>`arg_item_type_is(type)` | `@GOODS_TYPE_P(type)` | `1D 02 XX`   |

| Argument            | Data length | Description             | Behaviour if zero |
| ------------------- | ----------- | ----------------------- | ----------------- |
| `type`              | `byte`      | Item type to compare to |                   |
| (Argument register) | N/A         | ID of item to check     |                   |

| Return location | Description                    |
| --------------- | ------------------------------ |
| Result register | If the item types do not match |

Compares the type of the item ID stored in the argument register. Values for `type` are:

1. Special items (item type IDs 0, 4, 8)
2. Equippable items (item type IDs 16, 17, 20, 24, 28)
3. Food items (item type IDs 32, 36, 44)
4. Misc. items (item type IDs 48, 52, 53, 56, 58, 59)

CCScript offers `arg_item_type_is(type)`  as an alias for this command which inverts the result using the `not` keyword.

### `get_item_receiver` - Check for open inventory slot

| CCS                                                          | MSG                  | Control code |
| ------------------------------------------------------------ | -------------------- | ------------ |
| `get_item_receiver(char)`<br>`notfull(char)`<br>`full(char)` | `@Q_GOODSFULL(char)` | `1D 03 XX`   |

| Argument | Data length | Description                                         | Behaviour if zero |
| -------- | ----------- | --------------------------------------------------- | ----------------- |
| `char`   | `byte`      | Player character to check or -1 for the whole party | Argument register |

| Return location | Description                                      |
| --------------- | ------------------------------------------------ |
| Result register | ID of the character with free space or 0 if none |

Checks the player character `char`'s inventory for any open slot. If -1 is passed for `char`, the inventories of all the current party members will be searched instead. In either case, the return value is the ID of the character if there is free space available, or 0 if there is no free space.

CCScript also offers `notfull(char)` as a functionally identical alias and `full(char)` which inverts the result using the `not` keyword.

### `hasequipped` - Check if player has item equipped

| CCS                       | MSG                    | Control code  |
| ------------------------- | ---------------------- | ------------- |
| `hasequipped(char, item)` | `@Q_EQUIP(char, item)` | `1D 04 XX YY` |

| Argument | Data length | Description               | Behaviour if zero |
| -------- | ----------- | ------------------------- | ----------------- |
| `char`   | `byte`      | Player character to check | Result register   |
| `item`   | `byte`      | ID of item to check for   | Argument register |

| Return location | Description             |
| --------------- | ----------------------- |
| Result register | If the item is equipped |

Checks if the player character `char` has the item of ID `item` equipped in any of their four equipment slots.

### `hasitem` - Check if item in inventory

| CCS                   | MSG                   | Control code  |
| --------------------- | --------------------- | ------------- |
| `hasitem(char, item)` | `@Q_HAVE(char, item)` | `1D 05 XX YY` |

| Argument | Data length | Description                                         | Behaviour if zero |
| -------- | ----------- | --------------------------------------------------- | ----------------- |
| `char`   | `byte`      | Player character to check or -1 for the whole party | Result register   |
| `item`   | `byte`      | ID of item to check for                             | Argument register |

| Return location | Description                                         |
| --------------- | --------------------------------------------------- |
| Result register | ID of the character with the item or 0 if not found |

Checks if the player character `char` has the item of ID `item` in their inventory. If `char` is -1, then the inventories of all current party members will be searched. If the item is found, then the result register will be set to the ID of the character who has the item. If the item is not found, then the result register will be set to 0.

### `deposit` - Add money to ATM balance

| CCS            | MSG                        | Control code        |
| -------------- | -------------------------- | ------------------- |
| `deposit(amt)` | `@DEPOSIT_MONEY_BANK(amt)` | `1D 06 XX XX XX XX` |

| Argument | Data length | Description       | Behaviour if zero |
| -------- | ----------- | ----------------- | ----------------- |
| `amt`    | `long`      | Amount to deposit | Argument register |

Adds $`amt` to the ATM balance. Please note that this does not remove the money from the wallet; [`takemoney`](#takemoney---remove-money-from-wallet) must be used to accomplish that. Also, the ATM balance will silently cap at $9,999,999.

### `withdraw` - Remove money from ATM balance

| CCS             | MSG                     | Control code        |
| --------------- | ----------------------- | ------------------- |
| `withdraw(amt)` | `@DRAW_MONEY_BANK(amt)` | `1D 07 XX XX XX XX` |

| Argument | Data length | Description        | Behaviour if zero |
| -------- | ----------- | ------------------ | ----------------- |
| `amt`    | `long`      | Amount to withdraw | Argument register |

Removes $`amt` from the ATM balance. Please note that this does not add the money to the wallet; [`givemoney`](#givemoney---add-money-to-wallet) must be used to accomplish that. Of course, the ATM balance cannot go below $0.

### `givemoney` - Add money to wallet

| CCS              | MSG             | Control code  |
| ---------------- | --------------- | ------------- |
| `givemoney(amt)` | `@MONEYIN(amt)` | `1D 08 XX XX` |

| Argument | Data length | Description   | Behaviour if zero |
| -------- | ----------- | ------------- | ----------------- |
| `amt`    | `short`     | Amount to add | Argument register |

| Return location | Description                   |
| --------------- | ----------------------------- |
| Result register | Amount of money now in wallet |

Adds $`amt` to the wallet. The amount of cash in the wallet will silently cap at $99,999.

### `takemoney` - Remove money from wallet

| CCS              | MSG              | Control code  |
| ---------------- | ---------------- | ------------- |
| `takemoney(amt)` | `@MONEYOUT(amt)` | `1D 09 XX XX` |

| Argument | Data length | Description    | Behaviour if zero |
| -------- | ----------- | -------------- | ----------------- |
| `amt`    | `short`     | Amount to take | Argument register |

| Return location | Description                   |
| --------------- | ----------------------------- |
| Result register | If the removal was successful |

Attempts to remove $`amt` from the wallet. If the amount of money to take is more than is in the wallet, then the result register will be set to 0. If successful, it will be set to 1.

TODO does it add the money back
