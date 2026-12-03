# Base16C

<p align="center">
  <img src="docs/screenshot.png" alt="Base16C running on the HP Prime" width="400">
</p>

An **HP-16C-style programmer's calculator** for the HP Prime, running as a full-screen app. It works in RPN, supports word sizes from 1 to 64 bits, and offers unsigned, 1's complement and 2's complement modes. It handles shifts/rotates, bitwise logic, multiply/divide/remainder, IEEE-754 conversion, Gray code and ASCII conversion.


---

## Contents

1. [Installation](#1-installation)
2. [The Screen](#2-the-screen)
3. [Entering Numbers](#3-entering-numbers)
4. [Stack Operations](#4-stack-operations)
5. [Base and Word Size](#5-base-and-word-size)
6. [Arithmetic](#6-arithmetic)
7. [Flags C and G](#7-flags-c-and-g)
8. [Menu Overview](#8-menu-overview)
9. [Shift and Rotate (Shift)](#9-shift-and-rotate-shift)
10. [Logic (Logic)](#10-logic-logic)
11. [Bit Operations (Bits)](#11-bit-operations-bits)
12. [IEEE-754 Conversion (Conv page 1)](#12-ieee-754-conversion-conv-page-1)
13. [Gray Code and ASCII (Conv page 2)](#13-gray-code-and-ascii-conv-page-2)
14. [Settings (Conf.)](#14-settings-conf)
15. [UNDO](#15-undo)
16. [Key Reference](#16-key-reference)
17. [Messages](#17-messages)
18. [Differences from the HP-16C](#18-differences-from-the-hp-16c)

---

## 1. Installation

1. Open the **HP Connectivity Kit** and connect the calculator.
2. Drag the `Base16C.hpappdir` folder onto the calculator's **Application Library**.
3. On the calculator, press **Apps** and select **Base16C**.

> The app must be used from **Home view**. It does not work correctly in CAS view.

**Leaving the app:** tap **Quit** (top-level menu page 2, F6) to return to the Application Library. This is the only way out: **Home**, **Apps**, **View** and **CAS** do nothing while the app runs. The stack, word size, base and other state are preserved when you come back.

---

## 2. The Screen

```
┌──────────────────────────────────────────────┐
│ Base 8 1/2                |Size: 64|2's|Grp| │  ← status bar
├──────────────────────────────────────────────┤
│ BCD                          0100 0101 0010  │
│ HEX                                    1 C4  │  ← panel: X in every base
│ DEC                                     452  │
│ OCT •                                   704  │  ← blue + dot = current base
│ BIN                             1 1100 0100  │
├──────────────────────────────────────────────┤
│ Y:                                        0  │  ← stack
│ X:                                      704  │
│ 704_                                         │  ← input line (blue)
├──────────────────────────────────────────────┤
│ Conf. │ W.SZE │Shift▶│Logic▶│Bits▶│ Conv▶    │  ← menu (touch)
└──────────────────────────────────────────────┘
```

### Status bar

The **left side** shows the current base and menu page, e.g. `Base 16 · Shift 2/3`. When Shift or ALPHA is active, it shows `SHIFT`, `ALPHA` or `alpha` (in yellow) instead.

The **right side** shows the word size, mode and display flags:

| Indicator | Meaning |
|---|---|
| `Size: 64` | Word size (bits) |
| `UNS` / `1's` / `2's` | Unsigned / 1's complement / 2's complement |
| `T` | Tag: show `0x` / `0o` / `0b` prefixes |
| `Z` | Zero-Pad: pad with leading zeros to the word size |
| `Grp` | Grouping: show digits in groups |

The C and G flags are not in the status bar; they are shown after the `X:` label of the stack (see [section 7](#7-flags-c-and-g)).

Errors and notices appear temporarily on the right side in red text, and clear on the next key press.

### Panel

The panel always shows **the value of X in every base**. While you are typing, it shows the number on the input line and updates with every key press.

- **BCD**: the decimal digits of X, each encoded as 4 bits (e.g. 452 → `0100 0101 0010`)
- **HEX / DEC / OCT / BIN**: base 16 / 10 / 8 / 2
- The current base's label is shown in blue, followed by a dot (`OCT •`)
- Long values (e.g. 64-bit BIN) wrap onto multiple lines automatically
- **Tap the HEX / DEC / OCT / BIN row (including its wrapped lines) to switch to that base**, or press **Shift B / O / D / H**

### Stack

The levels are labelled **X:** (bottom), **Y:**, **Z:**, **T:**, then 5:, 6: and so on. X–T keep their labels when empty, as far as there is room. The stack depth is unlimited. Long values are shown in a smaller font or wrapped.

---

## 3. Entering Numbers

### Integers (in the current base)

Digits you type are **interpreted in the current base**, just like on the HP-16C: in Hex mode, `10` means 16; in Bin mode, `10` means 2.

- Only digits valid in the current base are accepted; other digit keys show `Not a base-N digit`
- The letter keys **A–F** enter hexadecimal digits
- The input line holds at most 80 characters
- Press **+/-** to add or remove a leading `-` on the input line to enter a negative number

The number on the input line is pushed onto the stack automatically when you press **Enter** or run any operation. So `5 Enter 3 +` does not need an Enter after the 3.

### Reals (IEEE-754 only)

Pressing **`.`** or **EEX** starts real-number entry, in which only 0–9 are accepted. A real can only be consumed by **f→32 / f→64**; any other operation shows `Real: press f→32 or f→64`.

### Text (α→X only)

- **ALPHA**: enter uppercase letters
- **Shift ALPHA**: enter lowercase letters
- Press again to turn it off
- Letters are on the keys marked with orange letters; space is on the usual space key
- At most 8 characters; text can only be consumed by **α→X**

---

## 4. Stack Operations

| Operation | Key | Description |
|---|---|---|
| **ENTER** | Enter (with a number on the input line) | Push the entered number onto the stack |
| **DUP** | Enter (with an empty input line) | Duplicate X |
| **DROP** | Del (with an empty input line) | Drop X. While typing, Del deletes one character |
| **SWAP** | `,` key | Swap X and Y. A number on the input line is pushed first |
| **Clear stack** | Shift + Esc | Clear the whole stack and the input line |
| **UNDO** | Shift + Del, or menu `UNDO` | Undo the last step; see [section 15](#15-undo) |
| **Clear input** | Esc | Clear the input line. If it is already empty, Esc returns to the top-level menu |

**Example: squaring**
```
1 2 Enter Enter ×      → 144 (decimal)
```

**Example: keep the original and operate on a copy**
```
5 A Enter Enter SL     → Y: 5A   X: B4
```

---

## 5. Base and Word Size

### Switching base

Press **Shift** followed by the letter key of the base (the orange letter: B, O, D, H), or **tap the HEX / DEC / OCT / BIN row on the panel**. The current base's label is blue and followed by a dot.

| Base | Keys | Or tap |
|---|---|---|
| Bin (2) | **Shift B** | BIN row |
| Oct (8) | **Shift O** (the `,` key) | OCT row |
| Dec (10) | **Shift D** | DEC row |
| Hex (16) | **Shift H** | HEX row |

There are no base keys on the menu.

- Switching base only changes how values are displayed and entered; **stack values are unchanged**
- If there is a number on the input line, it is first pushed using the old base, then the base is switched
- Tapping the BCD row does nothing

### Word size: W.SZE

Put the word size (1–64) in X and press **W.SZE** on the top-level menu, or **Shift** + the key to the left of **+** (the space key). X is consumed and the word size changes, just like WSIZE on the HP-16C.

```
(Dec mode) 1 6  W.SZE      → 16-bit word size
(Hex mode) 1 0  W.SZE      → 16-bit word size (hex 10 = 16)
(Hex mode) 4 0  W.SZE      → 64-bit word size
```

When the word size is reduced, the high bits of every stack value beyond the new size are **truncated** (as on the HP-16C). Use UNDO to recover from a mistake.

### Sign mode

Press **Shift 0** (Unsigned), **Shift 1** (1's complement) or **Shift 2** (2's complement), or select it in **Conf.**:

| Mode | 8-bit range | Value of `FF` |
|---|---|---|
| Unsigned | 0 … 255 | 255 |
| 1's complement | −127 … 127 | −0 |
| 2's complement | −128 … 127 | −1 |

Changing the mode does not change the bit pattern, only how it is interpreted.

---

## 6. Arithmetic

| Operation | Key | Result |
|---|---|---|
| Y + X | **+** | Sum |
| Y − X | **−** | Difference |
| Y × X | **×** | Low word of the product |
| Y ÷ X | **÷** | Quotient, truncated toward 0 |
| Y RMD X | **Shift ÷** | Remainder, with the sign of Y |
| −X | **+/-** (with an empty input line) | Negate (according to the current mode) |

- Operations take Y and X, leave the result in X, and drop the stack by one level
- Division by 0 shows `Divide by 0` and leaves the stack unchanged
- In 1's complement mode, addition and subtraction use end-around carry

**Examples (2's, 8-bit, Dec)**
```
1 0 0 Enter 3 0 +      → 130 exceeds 127 → result -126, G set
7 Enter 2 ÷            → 3, C set (nonzero remainder)
7 Enter 2 RMD          → 1
```

---

## 7. Flags C and G

The rules match the HP-16C.

| Operation | C (red) | G (green) |
|---|---|---|
| + | Unsigned carry | UNS: same as C; 1's/2's: signed overflow |
| − | Borrow | UNS: same as C; 1's/2's: signed overflow |
| × | Unchanged | Product out of range |
| ÷ | Remainder ≠ 0 | 2's mode: most negative number ÷ −1 |
| +/- | Unchanged | 2's mode: negating the most negative number |
| Shift / rotate | The bit shifted out | Unchanged |
| RMD, logic, MASK, #B, SB, CB | Unchanged | Unchanged |

**C vs. G**

- **C**: the result does not fit when the values are treated as **unsigned** (a carry out of the top bit, or a borrow in subtraction)
- **G**: the result is out of range when the values are treated as **signed** (e.g. adding two positives yields a negative)

8-bit examples:

| Operation | Result | C | G |
|---|---|---|---|
| `7F + 01` | `80` | 0 | 1 |
| `FF + 01` | `00` | 1 | 0 |
| `80 + 80` | `00` | 1 | 1 |

While a flag is set, it is shown **right after the `X:` label** (stack level 1): <span style="color:red">`C`</span> in bright red, directly followed by <span style="color:green">`G`</span> in bright green. The number stays right-aligned and gets the rest of the row:

```
X:CG                           0x FF
X:C                               FF
X:G                                    ← X empty: the flags still show
```

The flags belong to level 1, not to the value: they disappear as soon as the flag is cleared, and after SWAP they stay on level 1 with whatever value is there. They are shown even when the stack is empty. The status bar no longer shows C / G.

Both flags can be set or cleared manually with the checkboxes in **Conf.** (Carry / Overflow).

---

## 8. Menu Overview

The menu at the bottom of the screen is **touch only**. **← / →** page within a menu group, **↑ / ↓** move to the previous or next group, and **Esc** or **Menu** returns to the top-level menu. There are no Back keys.

> **Note:** pressing the physical **Menu** key always returns to the **top level of the soft menu** (page 1), from any submenu or page. The input line is kept. **Esc** does the same only when the input line is empty; otherwise it clears the input line first.

A label ending in **▶** opens a submenu. Conversions use **→** instead (`f→32`, `X→G`, `α→X`), so the two never look alike.

| Top-level menu | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Page 1 | Conf. | W.SZE | Shift▶ | Logic▶ | Bits▶ | Conv▶ |
| Page 2 | UNDO | | | | | Quit |

**Conv▶** holds all conversions: IEEE-754 on page 1, Gray code and ASCII on page 2.

Base switching and RMD are on keys only (Shift B / O / D / H, Shift ÷).

---

## 9. Shift and Rotate (Shift)

| Shift | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 1: one bit | SL | SR | RL | RR | ASR |
| Page 2: n bits | SLn | SRn | RLn | RRn | ASRn |
| Page 3: through carry | RLC | RRC | RLCn | RRCn | LJ |

**SL** and **SR** are also on **Shift ←** and **Shift →** (the round direction pad), from any menu page.

Keys in the same position on pages 1 and 2 perform the same operation: SL and SLn are both on key 1, ASR and ASRn both on key 5, and so on.

| Operation | Effect | C |
|---|---|---|
| **SL** | Shift left one bit, fill with 0 on the right | The top bit shifted out |
| **SR** | Logical shift right one bit, fill with 0 on the left | The low bit shifted out |
| **ASR** | Arithmetic shift right, preserving the sign bit | The low bit shifted out |
| **RL** | Rotate left; the top bit moves to the bottom | The bit rotated out |
| **RR** | Rotate right; the bottom bit moves to the top | The bit rotated out |
| **RLC** | Rotate left through C (C → low bit, top bit → C) | The new C |
| **RRC** | Rotate right through C (C → top bit, low bit → C) | The new C |
| **SLn / SRn / RLn / RRn / ASRn / RLCn / RRCn** | Value in Y, count n in X (0–64) | The last bit shifted out |
| **LJ** | Left-justify: shift X left until its top bit is 1. X is replaced with the shifted value, then the shift count is pushed | Unchanged |

**Examples (8-bit, Bin)**
```
1001 0110  RL          → 0010 1101, C = 1
1001 0110 Enter 11 RLn → rotate left 3 bits (the 11 entered is binary, i.e. 3)
0001 0110  LJ          → Y: 1011 0000   X: 11 (shifted 3 bits)
```

---

## 10. Logic (Logic)

| Logic | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 1 | AND | OR | XOR | NOT | |
| Page 2 | NAND | NOR | XNOR | | |

| Operation | Input | Result |
|---|---|---|
| **AND / OR / XOR / NAND / NOR / XNOR** | Y, X | Y op X |
| **NOT** | X | Invert every bit of X (within the word size) |

---

## 11. Bit Operations (Bits)

| Bits | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Page 1 | SB | CB | B? | #B | MASKL | MASKR |

| Operation | Input | Result |
|---|---|---|
| **B?** | Y = value, X = bit number n | Push the value of bit n (0 or 1); Y is kept |
| **#B** | X | Number of 1 bits in X |
| **MASKL** | X = n | n ones on the left (8-bit, n = 3 → `1110 0000`) |
| **MASKR** | X = n | n ones on the right (8-bit, n = 3 → `0000 0111`) |
| **SB** | Y = value, X = bit number n | Set bit n of Y to 1 |
| **CB** | Y = value, X = bit number n | Clear bit n of Y to 0 |

### Bits are numbered from 0, right to left

```
Bit:    7 6 5 4   3 2 1 0
Value:  1 0 1 0   0 0 0 0
```

Bit n has the value 2ⁿ. The least significant bit (LSB) is bit 0; the top bit of a 64-bit word is bit 63.

### Bit numbers are also entered in the current base

| Bit | Bin | Oct | Dec | Hex |
|---|---|---|---|---|
| 2 | `10` | `2` | `2` | `2` |
| 5 | `101` | `5` | `5` | `5` |
| 10 | `1010` | `12` | `10` | `A` |
| 31 | `11111` | `37` | `31` | `1F` |

To avoid converting in your head, switch to Dec temporarily (**Shift D** or tap **DEC**) to enter the bit number in decimal, then switch back. Stack values are not affected.

**Example (Bin)**
```
1010 0000 Enter 10 SB     → 1010 0100 (bit 2 set)
101 CB                    → 1000 0100 (bit 5 cleared)
```

**Example: extract bits 4–7 (Hex, 8-bit)**
```
B 6 Enter 4 MASKL AND     → B0 (4 ones on the left = F0)
```

---

## 12. IEEE-754 Conversion (Conv page 1)

The base never changes in Conv. **f→32 / f→64** show their result on the stack as hex (`0x3FC00000`) whatever the current base, and **32→f / 64→f** show it as a real (`1.5 f32`). Both are display tags: the next operation that changes X shows it normally again.

| Conv | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 1 | f→32 | f→64 | 32→f | 64→f | |

| Operation | Effect |
|---|---|
| **f→32** | Encode a real as 32-bit single precision (word size is raised to 32 if smaller) |
| **f→64** | Encode a real as 64-bit double precision (word size is raised to 64) |
| **32→f** | Decode X as single precision and display it as a real (bit pattern unchanged) |
| **64→f** | Decode X as double precision and display it as a real (bit pattern unchanged) |

Input source for f→32 / f→64:
- A real on the input line (containing `.` or EEX): encode that real and push the result
- An integer on the input line: encode its numeric value
- Empty input line: encode the numeric value of X and replace X with the result

After decoding, X is displayed as a real. This is only a display tag; any later operation that changes X removes it and X goes back to a normal value.

**Examples (any base)**
```
1 . 5  f→32      → 0x3FC00000
0 . 1 +/- f→64   → 0xBFB999999999999A (+/- adds a leading minus on the input line)
4 0 4 9 0 F D B  32→f   → ≈ 3.14159274
```

---

## 13. Gray Code and ASCII (Conv page 2)

| Conv | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 2 | X→G | G→X | α→X | X→α | |

### Gray code

**G** stands for Gray code: **X→G** converts binary to Gray, **G→X** converts back.

| Operation | Effect |
|---|---|
| **X→G** | Binary to Gray code: `X XOR (X >> 1)` |
| **G→X** | Gray code back to binary |

```
(Bin) 1011 X→G     → 1110
      1110 G→X     → 1011
```

### ASCII

**α** stands for ASCII text: **α→X** turns typed text into a number, **X→α** shows X as text.

| Operation | Effect |
|---|---|
| **α→X** | Convert text entered with ALPHA (up to 8 characters) to a number, 8 bits per character. The word size is enlarged if needed. With an empty input line, it restores X from its ASCII display to a normal number |
| **X→α** | Display each byte of X as a character (e.g. `"HI"`). Non-printable bytes are shown as `·` |

```
ALPHA H I  α→X      → 4849 (Hex)
4 1 4 2 4 3 X→α     → "ABC"
```

---

## 14. Settings (Conf.)

Tap **Conf.** to open the "Base16C" settings dialog:

| Option | Effect |
|---|---|
| **Tag** | Show base prefixes: `0x`, `0o`, `0b` |
| **Zero-Pad** | Pad with leading zeros to the word size |
| **Grouping** | Group digits: Hex by 2, Bin by 4, Oct/Dec by 3 |
| **Carry** | Set or clear C manually |
| **Unsigned / 1's compl / 2's compl** | Sign mode |
| **Overflow** | Set or clear G manually |
| **Negative** | How negative numbers are shown:<br>• **Base 10 only**: minus sign in DEC only; other bases show the bit pattern (default)<br>• **All bases**: minus sign in every base<br>• **Bit pattern**: bit pattern everywhere, no minus sign |

---

## 15. UNDO

Press **Shift + Del**, or tap **UNDO** on top-level menu page 2.

- Reverts the last change: stack, C, G, word size, sign mode and base are all restored to their previous state
- One level only; **pressing it again redoes** (HP-48 style)
- Actions that change nothing do not count as a step, e.g. paging menus, typing digits, or an operation that errors
- The input line is not affected

Useful for recovering from a wrong logic operation, high bits truncated by W.SZE, a shift in the wrong direction, and so on.

---

## 16. Key Reference

| Key | Action |
|---|---|
| 0–9, A–F | Enter digits (current base) |
| `.` / EEX | Enter a real (for f→32 / f→64) |
| ALPHA / Shift ALPHA | Enter uppercase / lowercase text (for α→X) |
| Enter | Push / DUP |
| Del | Backspace / DROP |
| Shift Del | UNDO |
| Shift Esc | Clear stack |
| `,` | SWAP (exchange X and Y) |
| + − × ÷ | Arithmetic |
| Shift ÷ | RMD |
| Shift B / O / D / H | Switch to Bin / Oct / Dec / Hex |
| Shift 0 / 1 / 2 | Unsigned / 1's / 2's complement |
| Shift + key left of + | W.SZE (word size from X) |
| +/- | Negate; toggle minus sign while typing |
| ← / → | Page within a menu group |
| Shift ← / Shift → | SL / SR (shift left / right one bit) |
| ↑ / ↓ | Switch menu group |
| Esc | Clear input / return to top-level menu |
| Menu | Return to the top level of the soft menu (input line kept) |
| Help | Open the built-in manual (see [Help](#help-and-info)) |
| Quit (menu page 2, F6) | Leave the app |
| Home / Apps / View / CAS | Nothing (use Quit) |
| Tap a panel row | Switch base |

### Help and Info

- **Help** opens a built-in manual with 14 topics, from Quick start to Messages. The index lists them: **↑ / ↓** select, **Enter** or a tap opens one. Inside a topic, **↑ / ↓** (or PgUp / PgDn) change the page, **← / →** go to the previous / next topic, **Menu** returns to the index, and **Esc** goes back to the index and then closes the manual. **Help** or **Done** closes it from anywhere. A tap on the lower half of the text shows the next page.
- The app note (a one-page overview with the main keys) is shown by **Info** in the Application Library, after Quit.

---

## 17. Messages

| Message | Cause |
|---|---|
| `Too few arguments` | Not enough values on the stack (binary operations need 2) |
| `Divide by 0` | The divisor is 0; stack unchanged |
| `Not a base-N digit` | The digit is not valid in the current base |
| `Not a decimal digit` | Only 0–9 are allowed in real or text entry |
| `n in X must be 0-64` | Shift count out of range |
| `n in X must be 0-<word size>` | n for MASKL / MASKR exceeds the word size |
| `Bit number must be 0-<word size − 1>` | Bit number for B? / SB / CB out of range |
| `Word size in X must be 1-64` | Invalid value for W.SZE |
| `Real: press f→32 or f→64` | A real was entered, but a non-IEEE key was pressed |
| `Text: press α→X` | Text was entered, but a key other than α→X was pressed |
| `Type text with ALPHA first` | α→X was pressed with no text entered |
| `8 characters at most` | Text is longer than 8 characters |
| `Nothing to undo` | There is no step to undo yet |
| `Error on key N` | Internal error; the app does not exit and can still be used |

---

## 18. Differences from the HP-16C

**Additions**
- Unlimited stack depth (the 16C has 4 levels); no R↓ / R↑
- The screen shows X in five bases at once, and one tap switches the base
- NAND / NOR / XNOR, SLn / SRn
- IEEE-754, Gray code, ASCII, BCD display
- UNDO

**Not included**
- Floating-point mode (FLOAT)
- STO / RCL registers, the I register, indirect addressing
- Keystroke programming (LBL, GTO, GSB, DSZ / ISZ, conditional tests)
- General flags SF / CF / F? (flags 0–2)
- ABS, √x, DBL× / DBL÷ / DBLR
- LSTx (use UNDO instead)

---

## Source

The HP PPL source code is in [`src/Base16C.txt`](src/Base16C.txt).

## License

Base16C is released under the [GNU General Public License v3.0](LICENSE). You may use, modify and redistribute it; modified versions you distribute must also be released under GPL v3 with their source code.

