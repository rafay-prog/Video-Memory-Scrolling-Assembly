# Scrolling Text Display to Video Memory (8086 Assembly)

## Overview
This program writes a long string directly into video memory (segment `B800H`, the standard color text-mode buffer) starting at a chosen row/column position. If writing the string reaches the end of the video buffer (i.e. the screen fills up), the program **scrolls the entire screen up by one row** and continues printing the remaining characters on the newly freed bottom row — similar to how a real console scrolls when output exceeds the visible screen.

It also pokes a handful of single test characters (`A`–`F`) into the first 6 rows before printing the main string, purely to make the scrolling effect visually obvious (you can watch letters `A`, `B`, `C`... get pushed upward and eventually off-screen as the long string scrolls the buffer).

## Data Segment
| Variable | Purpose |
|---|---|
| `MSG` | The long string to display (a multi-sentence paragraph, `DB`-declared) |
| `COORDINATES` | Scratch word used to hold the calculated byte offset into video memory for a given row/column |
| `COUNT` | `EQU $ - MSG` — computed at assembly time |

**Note on `COUNT`:** because `COORDINATES DW ?` is declared *between* `MSG` and the `COUNT EQU` line, `$` at that point is `MSG`'s length **plus the extra 2 bytes taken by `COORDINATES`**. That's exactly why `MAIN` does:
```asm
MOV CX,COUNT
SUB CX,2        ; correct for the 2 extra bytes COORDINATES added to $-MSG
```
to recover the true string length.

## `MAIN PROC`
1. Sets `DS` to the data segment.
2. Loads `BX` = offset of `MSG`, `CX` = true string length (as above), and pushes both — these are parameters for `STRING_DISPLAY`.
3. Sets `AX = 23` (starting row) and `BX = 50` (starting column), and pushes both — these are also parameters for `STRING_DISPLAY`.
4. Sets `ES = 0B800H` (video memory segment) and directly pokes 6 single characters (`'A'` through `'F'`) plus their attribute bytes into the first 6 rows of the screen, purely as visual scroll markers.
5. Calls `STRING_DISPLAY`.
6. Exits to DOS.

**Stack layout passed to `STRING_DISPLAY`** (4 words pushed, in this order): string offset, string length, row, column.

## `STRING_DISPLAY PROC` — main character-writing loop
Sets `ES = 0B800H` again (video memory) and reads its 4 parameters via `BP`-relative addressing:
```asm
MOV BX,[BP+10]   ; string offset
MOV CX,[BP+8]    ; string length
```
(`row` and `column` are left on the stack at `[BP+6]` and `[BP+4]` — they aren't read directly here, because they get picked up by the nested call below.)

**Calling `STRING_COORDINATES`:** this happens with *no new parameters pushed* — `STRING_COORDINATES` reaches up through the stack and reads the `row`/`column` values that are still sitting there from `MAIN`'s original pushes. This only works because the stack pointer at the moment of this call lines up exactly right (no intervening pushes have happened in `STRING_DISPLAY` yet), so the offsets `[BP+10]` and `[BP+8]` *inside* `STRING_COORDINATES` land precisely on `row` and `column`. It's a fragile but functioning bit of manual stack arithmetic — worth being careful with if you ever add instructions before this call.

After the call, `COORDINATES` holds the video memory **byte offset** where writing should begin.

**Character loop:**
```asm
MOV DI,0
MOV SI,COORDINATES
ITERATE1:
CMP SI,4000D        ; 4000 = 80 columns * 25 rows * 2 bytes/char — end of the video buffer
JZ NEXTPAGE          ; screen is full — scroll before writing the next character
RETURN1:
MOV DL,[BX+DI]       ; next character of the string
MOV ES:[SI],DL        ; write character byte
INC SI
MOV ES:[SI],00000111B ; write attribute byte (0x07 = light grey on black)
INC SI
INC DI
LOOP ITERATE1
JMP RETURN2
```

## `NEXTPAGE` — the scroll routine
Triggered exactly when `SI` reaches `4000` (the byte right past the end of the video buffer), meaning the screen is completely full and there's nowhere left to write the next character.

1. Saves the in-progress loop state (`DI, SI, CX, DX`) so the character loop can resume correctly afterward.
2. Copies **the entire video buffer up by one row** — copying byte-for-byte from offset `160` (the start of row 1) down to offset `0` (the start of row 0), repeated for `3999` bytes. Since each row is `80 columns × 2 bytes = 160 bytes`, this shifts every row's content up by exactly one row, discarding row 0's old content and leaving the last row effectively blank.
3. Restores the saved loop state.
4. Sets `SI = 3840` — the byte offset of the **last row** (`4000 − 160 = 3840`) — so the remaining characters continue printing into the newly freed bottom row.
5. Jumps back into the normal character-writing loop (`RETURN1`) to keep going.

## `STRING_COORDINATES PROC` — row/column → byte offset
Converts a `(row, column)` character position into a byte offset within the video buffer:
```asm
MOV AX,[BP+10]   ; row
MOV BX,[BP+8]    ; column
MOV DX,80
MUL DX           ; AX = row * 80
ADD AX,BX        ; AX = row * 80 + column   (character index, 0-based)
MOV DX,2
MUL DX           ; AX = (row * 80 + column) * 2   (each character = 2 bytes: char + attribute)
MOV COORDINATES,AX
```
This is the standard formula for locating a character cell in an 80-column text-mode video buffer. `AX`, `BX`, and `DX` are saved/restored around this so the caller's registers aren't disturbed.

## Example Behavior
- The string starts printing at row 23, column 50 — near the bottom-right of a standard 80×25 screen.
- Because the paragraph is much longer than the remaining space on the screen from that starting point, it will very quickly hit the `SI = 4000` boundary.
- Each time that happens, the whole screen (including the `A`–`F` test markers and any previously printed text) shifts up one row, and printing resumes on the freshly cleared bottom row — visibly demonstrating the scroll behavior.

## Notes
- There's a likely typo in the test markers: `MOV ES:[3211D],00000111B` — given the surrounding pattern (`320D` for the character, `321D` expected for its attribute byte, matching the `char, char+1` pattern used everywhere else), this was probably meant to be `321D`, not `3211D`. As written, it writes the attribute byte far away from its intended character cell, so `'C'` at offset `320` may not get the intended color attribute.
- The 4 parameter words pushed in `MAIN` before `CALL STRING_DISPLAY` are never popped afterward. This is harmless here since the program exits right after, but it's a caller-cleanup convention that would leak stack space if `STRING_DISPLAY` were called repeatedly in a longer-running program.
- The nested-call parameter sharing between `STRING_DISPLAY` and `STRING_COORDINATES` (reading `row`/`column` without re-pushing them) is correct as traced, but relies on no extra stack pushes happening between entering `STRING_DISPLAY` and calling `STRING_COORDINATES`. Adding any instruction that pushes something in between would silently break the offsets `STRING_COORDINATES` uses.
