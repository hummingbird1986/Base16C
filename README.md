# Base16C

<p align="center">
  <img src="docs/screenshot.png" alt="Base16C running on the HP Prime" width="400">
</p>

An **HP-16C-style programmer's calculator** for the HP Prime, running as a full-screen app. It works in RPN, supports word sizes from 1 to 64 bits, and offers unsigned, 1's complement and 2's complement modes. It handles shifts/rotates, bitwise logic, multiply/divide/remainder, sign/zero extension and byte swapping, IEEE-754 and custom floating-point formats (with denormals and a field breakdown), cache and virtual-memory address splitting, Gray code and ASCII conversion. It covers the number-crunching in a CS:APP-style computer systems course.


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
12. [Floating Point (Conv pages 1–2)](#12-floating-point-conv-pages-12)
13. [Gray Code and ASCII (Conv page 3)](#13-gray-code-and-ascii-conv-page-3)
14. [Cache and Virtual Memory (Addr)](#14-cache-and-virtual-memory-addr)
15. [Settings (Conf.)](#15-settings-conf)
16. [Undo](#16-undo)
17. [Key Reference](#17-key-reference)
18. [Messages](#18-messages)
19. [Differences from the HP-16C](#19-differences-from-the-hp-16c)

---

## 1. Installation

1. Open the **HP Connectivity Kit** and connect the calculator.
2. Drag the `Base16C.hpappdir` folder onto the calculator's **Application Library**.
3. On the calculator, press **Apps** and select **Base16C**.

> The app must be used from **Home view**. It does not work correctly in CAS view.

**Leaving the app:** tap **Quit** (top-level menu page 2, F6) to return to the Application Library. This is the only way out: **Home**, **Apps** and **CAS** do nothing while the app runs (**Plot** and **View** are SL / SR). The stack, word size, base and other state are preserved when you come back.

> **On key:** On is the HP Prime's system *break* key. It stops any running program at once, so it also leaves Base16C; the app cannot intercept it. Nothing is lost except the number being typed: the stack and all settings are kept. Press **Apps** and open Base16C to continue.

---

## 2. The Screen

```
┌──────────────────────────────────────────────┐
│ Base 8 1/2             |Size: 64|2's|T Z Grp │  ← status bar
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
│ Conf. │ Addr▶ │Shift▶│Logic▶│Bits▶│ Conv▶    │  ← menu (touch)
└──────────────────────────────────────────────┘
```

### Status bar

The **left side** shows the current base and menu page, e.g. `Base 16 · Shift 2/3`. When Shift or ALPHA is active, it shows `SHIFT`, `ALPHA` or `alpha` (in yellow) instead.

The **right side** shows the word size, mode and display options, flush right with no closing bar: `|Size: 64|2's|T Z Grp`. **T, Z and Grp are always listed**: white when the option is on, grey when it is off.

| Indicator | Meaning |
|---|---|
| `Size: 64` | Word size (bits) |
| `UNS` / `1's` / `2's` | Unsigned / 1's complement / 2's complement |
| `T` | Tag: show `0x` / `0o` / `0b` prefixes (white = on, grey = off) |
| `Z` | Zero-Pad: pad with leading zeros to the word size |
| `Grp` | Grouping: show digits in groups |

**Tap `Size: 64`** to change the word size (see [section 5](#5-base-and-word-size)), and **tap the mode** (`UNS` / `1's` / `2's`) to step to the next mode, and **tap `T Z Grp`** to open a *Display* dialog with the three check boxes Tag, Zero-Pad and Grouping (the same settings as in Conf.). Taps do nothing while a message or notice covers the right side.

The C and G flags are not in the status bar; they are shown after the `X:` label of the stack (see [section 7](#7-flags-c-and-g)).

Until the next key press, the right side shows instead:
- an **error** in red (e.g. `Divide by 0`), or
- a **flag notice**: `Carry` in red and/or `Overflow` in green when an operation has just turned C / G on (see [section 7](#7-flags-c-and-g))

### Panel

The panel always shows **the value of X in every base**. While you are typing, it shows the number on the input line and updates with every key press.

- **BCD**: the decimal digits of X, each encoded as 4 bits (e.g. 452 → `0100 0101 0010`)
- **HEX / DEC / OCT / BIN**: base 16 / 10 / 8 / 2
- The current base's label is shown in blue, followed by a dot (`OCT •`)
- Long values (e.g. 64-bit BIN) wrap onto multiple lines automatically
- **Tap the HEX / DEC / OCT / BIN row (including its wrapped lines) to switch to that base**, or press **Shift B / O / D / H**
- **Signed and unsigned at once:** when the top bit of X is 1, the DEC row also shows the *other* reading in grey on the left: `UNS: 255` (unsigned) in 1's / 2's complement mode, `2's: -1` (2's complement) in Unsigned mode. It is hidden when both readings agree, and when the row has no room (it then uses a smaller font first)

```
│ DEC •     UNS: 252                       -4  │  ← 2's mode, 8 bits, X = FC
```

### Stack

The levels are labelled **X:** (bottom), **Y:**, **Z:**, **T:**, then 5:, 6: and so on. X–T keep their labels when empty, as far as there is room. The stack depth is unlimited. Long values are shown in a smaller font or wrapped.

Values produced by **Addr▶** carry a field name in front of the number (`Z: CT: E3`, `Y: CI: 1`, `X: CO: 0`). The number follows the current base; the name disappears as soon as an operation changes that value.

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
| **Undo** | Shift + Del, or menu `Undo` | Undo the last step; see [section 16](#16-undo) |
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

### Word size

**Tap `Size: 64` in the status bar.** A list opens: **8 / 16 / 32 / 64 bits** set the size in one tap; **Other...** asks for any size from 1 to 64. The number in that dialog is always **decimal**, whatever the current base.

**W.SZE** (Shift + the key to the left of **+**, the space key) is the HP-16C way: put the word size in X, then press it. X is consumed. X is read in the **current base**:

```
(Dec mode) 1 6  W.SZE      → 16-bit word size
(Hex mode) 1 0  W.SZE      → 16-bit word size (hex 10 = 16)
(Hex mode) 4 0  W.SZE      → 64-bit word size
```

When the word size is reduced, the high bits of every stack value beyond the new size are **truncated** (as on the HP-16C). Use Undo to recover from a mistake.

### Sign mode

Press **Shift 0** (Unsigned), **Shift 1** (1's complement) or **Shift 2** (2's complement), tap the mode in the status bar (UNS → 1's → 2's → UNS), or select it in **Conf.**:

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

**Notice:** when an operation turns C or G on, the status bar shows `Carry` (red) and/or `Overflow` (green) in place of the word state, until the next key. It is not a dialog, so nothing has to be dismissed. It appears only when a flag goes from 0 to 1 (a flag that is already set and stays set gives no new notice), and not for Undo or the Conf. checkboxes.

The flags belong to level 1, not to the value: they disappear as soon as the flag is cleared, and after SWAP they stay on level 1 with whatever value is there. They are shown even when the stack is empty. The status bar no longer shows C / G.

**Shift C** (the Units key) clears C and **Shift G** (the SIN key) clears G. Both flags can also be set or cleared with the checkboxes in **Conf.** (Carry / Overflow).

---

## 8. Menu Overview

The menu at the bottom of the screen is **touch only**. **← / →** page within a menu group, **↑ / ↓** move to the previous or next group, and **Esc** or **Menu** returns to the top-level menu. There are no Back keys.

> **Note:** pressing the physical **Menu** key always returns to the **top level of the soft menu** (page 1), from any submenu or page. The input line is kept. **Esc** does the same only when the input line is empty; otherwise it clears the input line first.

A label ending in **▶** opens a submenu. Conversions use **→** instead (`f→32`, `X→G`, `α→X`), so the two never look alike.

| Top-level menu | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Page 1 | Conf. | Addr▶ | Shift▶ | Logic▶ | Bits▶ | Conv▶ |
| Page 2 | Addr▶ | | | | Undo | Quit |

**Conv▶** holds all conversions: IEEE-754 on page 1, custom float formats on page 2, Gray code and ASCII on page 3. **Addr▶** splits cache and virtual-memory addresses.

Base switching and RMD are on keys only (Shift B / O / D / H, Shift ÷).

---

## 9. Shift and Rotate (Shift)

| Shift | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 1: one bit | SL | SR | RL | RR | ASR |
| Page 2: n bits | SLn | SRn | RLn | RRn | ASRn |
| Page 3: through carry | RLC | RRC | RLCn | RRCn | LJ |

**SL** and **SR** are also on single keys, from any menu page: **Plot** (left of the round pad) is SL and **View** (right of it) is SR. **Shift ←** and **Shift →** do the same. **Shift Plot** and **Shift View** are **SLn** and **SRn** (value in Y, count in X): (Bin) `1 Enter 11` Shift Plot → `1000` (the 11 is binary, i.e. 3).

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
| Page 2 | S.Ext | Z.Ext | BSWAP | Field | Join | |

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

### Page 2: extension, byte order and fields

| Operation | Input | Result |
|---|---|---|
| **S.Ext** | Y = value, X = n (1 – word size) | The low n bits of Y, **sign-extended** to the word size (like `movsbl`, `movswq`, `cltq`) |
| **Z.Ext** | Y = value, X = n | The low n bits of Y, the rest cleared (**zero extension**, like `movzbl`) |
| **BSWAP** | X | The bytes of X in reverse order. The word size must be a multiple of 8 |
| **Field** | Z = value, Y = lowest bit, X = length | The bit field, moved down to bit 0: `(value >> lo) & mask` |
| **Join** | Z = high, Y = low, X = n | `(high << n) OR (low n bits of Y)`, e.g. PPN and PPO into a physical address |

None of them changes C or G. Counts and bit numbers are typed in the current base, as for SB / CB.

**Examples (Hex, 32-bit)**
```
F0 Enter 8 S.Ext                → FFFFFFF0
F0 Enter 8 Z.Ext                → F0
12345678 Enter 8 Enter 8 Field → 56   (bits 8–15)
12345678 BSWAP                 → 78563412
```

**Little-endian bytes:** in a 64-bit word, BSWAP shows a value's bytes in the order they sit in memory, ready for an exploit string or an `objdump` comparison: `400526 BSWAP` → `2605400000000000`, i.e. `26 05 40 00 00 00 00 00`.

**Truncation** is a smaller word size (tap Size; the high bits are cut). A larger word size zero-extends; use S.Ext for sign extension.

---

## 12. Floating Point (Conv pages 1–2)

The base never changes in Conv. The encoders show their result on the stack as hex (`0x3FC00000`) whatever the current base, and the decoders show it as a real (`1.5 f32`). Both are display tags: the next operation that changes X shows it normally again.

| Conv | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Page 1 | f→32 | f→64 | 32→f | 64→f | f→16 | 16→f |
| Page 2 | Format | f→fmt | fmt→f | Fields | | |

### Page 1: IEEE-754

| Operation | Effect |
|---|---|
| **f→32** | Encode a real as 32-bit single precision (word size is raised to 32 if smaller) |
| **f→64** | Encode a real as 64-bit double precision (word size is raised to 64) |
| **f→16** | Encode a real as 16-bit half precision (k = 5, n = 10) |
| **32→f / 64→f / 16→f** | Decode X in that format and display it as a real (bit pattern unchanged) |

Encoding rounds to nearest, ties to even. Values too large become ±infinity; values below the normal range become **denormalized** (exponent field 0), down to ±0. Decoded denormals are marked `sub` (e.g. `00000001 32→f` → `1.40129846432E-45 sub f32`).

Input source for every encoder:
- A real on the input line (containing `.` or EEX): encode that real and push the result
- An integer on the input line: encode its numeric value
- Empty input line: encode the numeric value of X and replace X with the result

**Examples (any base)**
```
1 . 5  f→32      → 0x3FC00000
0 . 1 +/- f→64   → 0xBFB999999999999A (+/- adds a leading minus on the input line)
4 0 4 9 0 F D B  32→f   → ≈ 3.14159274
```

### Page 2: any format (Format) and the field breakdown (Fields)

| Operation | Effect |
|---|---|
| **Format** | Set the custom format: Y = **k** exponent bits (2–11), X = **n** fraction bits (1–52), with 1 + k + n ≤ 64. Default: k = 4, n = 3 (8 bits) |
| **f→fmt** | Encode a real in the custom format (same input rules as f→32) |
| **fmt→f** | Decode X in the custom format |
| **Fields** | Open a page on X read as a float: the fields, E, M and the value, then the limits of the format |

On Conv page 2 the status bar shows the custom format, e.g. `Base 10 · Conv 2/3 · k4 n3`. Format is undone by Undo like any other change.

**Fields** reads X in the format of the **last float conversion or Format** (f→32 then Fields shows single-precision fields). Its page shows:

| Row | Meaning |
|---|---|
| Format | 1 + k + n bits and the bias 2^(k−1) − 1 |
| Fields | `s \| exp \| frac` in binary |
| Kind | normalized, denormalized, zero, infinity or NaN |
| E | `e − bias` (normalized) or `1 − bias` (denormalized) |
| M | `1.frac` or `0.frac` in binary, and as an exact fraction |
| V | `(−1)^s × M × 2^E`, exact (fraction) and decimal |
| This format | smallest / largest denormalized and normalized values |

Exact fractions are shown for n ≤ 36; for double precision only the decimal value is given. **Up / Down** page through it, **Esc** (or Enter, Done) closes it.

**Example (Dec): the 8-bit format k = 4, n = 3**
```
4 Enter 3 Format        → custom format 1 + 4 + 3
0 . 8 1 2 5 f→fmt    → 0x35
Fields                  → 0 | 0110 | 101, normalized,
                       E = 6 − 7 = −1, M = 1.101 = 13/8, V = 13/16 = 0.8125
                       Min denorm 1/512, Max denorm 7/512,
                       Min normal 1/64, Max normal 240
```

---

## 13. Gray Code and ASCII (Conv page 3)

| Conv | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Page 3 | X→G | G→X | α→X | X→α | |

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

## 14. Cache and Virtual Memory (Addr)

**Addr▶** (top-level menu page 2) splits an address into named fields. The fields replace the arguments on the stack, highest field first, so X holds the offset. Each field shows its name before its value (`CT: E3`); the value follows the current base.

| Addr | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Page 1 | Cache | TLB | VPN | PgTbl |

| Operation | Input | Result |
|---|---|---|
| **Cache** | Z = address, Y = s (set index bits), X = b (block offset bits) | `CT:` tag, `CI:` set index, `CO:` block offset |
| **TLB** | Z = virtual address, Y = TLB index bits, X = p (page offset bits) | `TLBT:`, `TLBI:`, `VPO:` |
| **VPN** | Y = virtual address, X = p | `VPN:`, `VPO:` |
| **PgTbl** (page table) | T = virtual address, Z = levels (1–8), Y = bits per level, X = p | `VPN1:` … `VPNk:`, `VPO:` |

The tag (CT, TLBT) and VPN take **all remaining bits of the word**, so first set the word size to the address width m (tap **Size**, **Other...**).

**TLB** is the *Translation Lookaside Buffer*, a small cache of page-table entries inside the CPU; its VPN is split into a tag and an index the same way a cache splits an address. **PgTbl** splits the VPN into one index per level of a multi-level page table (x86-64 has 4 levels of 9 bits). For the reverse direction, **Join** (Bits page 2) builds an address from its parts: `PPN Enter PPO Enter p Join`.

**Example: cache with m = 13, s = 2, b = 2 (Hex)**
```
Size → Other... → 13         → 13-bit words
E34 Enter 2 Enter 2 Cache    → Z: CT: E3   Y: CI: 1   X: CO: 0
```

**Example: 14-bit virtual addresses, 64-byte pages, 4-set TLB (Hex)**
```
Size → Other... → 14         → 14-bit words
3D4 Enter 6 VPN              → Y: VPN: F   X: VPO: 14
3D4 Enter 2 Enter 6 TLB      → Z: TLBT: 3  Y: TLBI: 3  X: VPO: 14
D Enter 14 Enter 6 Join      → 354   (PPN 0D + PPO 14 → physical address)
```

**Example: x86-64 / Core i7, 48-bit VA, 4 levels of 9 bits, 4 KB pages (Hex)**
```
Size → Other... → 48
7F12345678AB Enter 4 Enter 9 Enter C PgTbl
                             → VPN1: FE  VPN2: 48  VPN3: 1A2  VPN4: 167  VPO: 8AB
```

---

## 15. Settings (Conf.)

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

## 16. Undo

Press **Shift + Del**, or tap **Undo** on top-level menu page 2 (F5, left of Quit).

- Reverts the last change: stack, C, G, word size, sign mode, base and the custom float format (Format) are all restored to their previous state
- One level only; **pressing it again redoes** (HP-48 style)
- Actions that change nothing do not count as a step, e.g. paging menus, typing digits, or an operation that errors
- The input line is not affected

Useful for recovering from a wrong logic operation, high bits truncated by a smaller word size, a shift in the wrong direction, and so on.

---

## 17. Key Reference

| Key | Action |
|---|---|
| 0–9, A–F | Enter digits (current base) |
| `.` / EEX | Enter a real (for f→32 / f→64 / f→16 / f→fmt) |
| ALPHA / Shift ALPHA | Enter uppercase / lowercase text (for α→X) |
| Enter | Push / DUP |
| Del | Backspace / DROP |
| Shift Del | Undo (also F5 on menu page 2) |
| Shift Esc | Clear stack |
| `,` | SWAP (exchange X and Y) |
| + − × ÷ | Arithmetic |
| Shift ÷ | RMD |
| Shift B / O / D / H | Switch to Bin / Oct / Dec / Hex |
| Shift 0 / 1 / 2 | Unsigned / 1's / 2's complement |
| Shift + key left of + | W.SZE (word size from X, current base) |
| Tap `Size:` in the status bar | Word size dialog (8 / 16 / 32 / 64 / Other) |
| Tap the mode in the status bar | UNS → 1's → 2's |
| Tap `T Z Grp` in the status bar | Display dialog: Tag / Zero-Pad / Grouping |
| +/- | Negate; toggle minus sign while typing |
| ← / → | Page within a menu group |
| Plot / View | SL / SR (shift left / right one bit) |
| Shift ← / Shift → | SL / SR as well |
| Shift Plot / Shift View | SLn / SRn (value in Y, count in X) |
| Shift C (Units) / Shift G (SIN) | Clear C / clear G |
| ↑ / ↓ | Switch menu group |
| Esc | Clear input / return to top-level menu |
| Menu | Return to the top level of the soft menu (input line kept) |
| Help | Open the built-in manual (see [Help](#help-and-info)) |
| Quit (menu page 2, F6) | Leave the app |
| Home / Apps / CAS | Nothing (use Quit) |
| On | System break: leaves the app at once (stack and settings kept) |
| Tap a panel row | Switch base |

### Help and Info

- **Help** opens a built-in manual with 17 topics, from Quick start to Messages. The index lists them: **↑ / ↓** select, **Enter** or a tap opens one. Inside a topic, **↑ / ↓** (or PgUp / PgDn) change the page, **← / →** go to the previous / next topic, **Menu** returns to the index, and **Esc** goes back to the index and then closes the manual. **Help** or **Done** closes it from anywhere. A tap on the lower half of the text shows the next page.
- The app note (a one-page overview with the main keys) is shown by **Info** in the Application Library, after Quit.

---

## 18. Messages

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
| `Word size must be 1-64` | Invalid number under Other... in the Size dialog |
| `Real: press f→32 or f→64` | A real was entered, but a key that is not a float encoder was pressed |
| `Text: press α→X` | Text was entered, but a key other than α→X was pressed |
| `Type text with ALPHA first` | α→X was pressed with no text entered |
| `8 characters at most` | Text is longer than 8 characters |
| `Nothing to undo` | There is no step to undo yet |
| `n in X must be 1-<word size>` | n for S.Ext / Z.Ext out of range |
| `Fields exceed the word size` | Field / Cache / TLB / VPN / PgTbl fields are wider than the word |
| `Levels in Z must be 1-8` | PgTbl level count out of range |
| `Word size must be a multiple of 8` | BSWAP on a word that is not whole bytes |
| `k 2-11, n 1-52, 1+k+n ≤ 64` | Invalid custom float format (Format) |
| `Error in Fields` | Internal error while showing the Fields page |
| `Error on key N` | Internal error; the app does not exit and can still be used |

---

## 19. Differences from the HP-16C

**Additions**
- Unlimited stack depth (the 16C has 4 levels); no R↓ / R↑
- The screen shows X in five bases at once, and one tap switches the base
- NAND / NOR / XNOR, SLn / SRn
- IEEE-754 half / single / double, custom float formats (Format) with denormals, and the Fields page that takes a float apart
- S.Ext / Z.Ext / BSWAP / Field / Join
- Cache and virtual-memory address splitting (Cache, TLB, VPN, PgTbl)
- Signed and unsigned readings of X side by side
- Gray code, ASCII, BCD display
- Undo

**Not included**
- Floating-point mode (FLOAT)
- STO / RCL registers, the I register, indirect addressing
- Keystroke programming (LBL, GTO, GSB, DSZ / ISZ, conditional tests)
- General flags SF / CF / F? (flags 0–2)
- ABS, √x, DBL× / DBL÷ / DBLR
- LSTx (use Undo instead)

---

## Source

The HP PPL source code is in [`src/Base16C.txt`](src/Base16C.txt).

## License

Base16C is released under the [GNU General Public License v3.0](LICENSE). You may use, modify and redistribute it; modified versions you distribute must also be released under GPL v3 with their source code.

