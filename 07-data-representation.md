# TryHackMe : Data Representation

**Series:** TryHackMe Room Walkthroughs · Room 07
**Platform:** [TryHackMe](https://tryhackme.com/)
**Module:** Data Representation
**Focus:** How computers represent colors, numbers, and data using Binary, Hexadecimal, and Octal systems.
**Companion article:** [Hashnode, add link after publishing](https://darajat.hashnode.dev/data-representation)

> **Series note:** This is Room 07 of an ongoing TryHackMe Room Walkthroughs series. Each entry documents method and understanding, not flags or quiz answers, so the rooms keep their learning value for other beginners.

---

## Objective

Understand the foundational math behind computers. Learn how the binary (base-2) and hexadecimal (base-16) systems work, and how they are used to represent colors, files, and data in memory.

---

## Scope & Ethics

This report documents method and understanding, not the room's flags or quiz answers. Answers are intentionally omitted so the room retains its learning value for others. This is a study artifact, not a solution key.

---

## Lesson 1 : The Language of Machines

**Core Idea:** Humans use 10 digits; computers use 2.

We use the decimal system (0-9) because we have ten fingers. Computers only have two states: on and off (1 and 0). 
Everything you see on a screen, every file you download, and every color you view is ultimately a sequence of 1s and 0s. 

**Why this matters for security:**
When you look at raw network packets, memory dumps, or malware, you don't see English words. You see raw bytes in hexadecimal (like `89 50 4E 47`). If you know how to read these number systems, you can identify files and spot anomalies.

---

## Lesson 2 : Painting with 1s and 0s (Colors)

**Core Idea:** Mixing light to create colors.

Computers use RGB (Red, Green, Blue). Think of them as three light switches.
- 1 Bit (switch) can be 0 or 1 (Off or On).
- 3 Bits (three switches) can create 8 combinations (2 x 2 x 2).

**The 8 Colors:**
000 = Black (all off)
001 = Blue
010 = Green
100 = Red
111 = White (all on)

**From 8 to 16 Million Colors:**
Modern screens don't just use "on" and "off." Each color has 256 levels of brightness.
- 8 bits = 1 Byte = 256 levels.
- 3 colors x 8 bits = 24 bits (3 bytes) = 16.7 million colors.
- Because typing `10100011` is exhausting, we group 4 bits into one Hexadecimal digit (A3). 

---

## Lesson 3 : The Math of the Machine

**Core Idea:** Converting between Binary, Hexadecimal, and Decimal.

A digit’s position decides its value. In decimal, each position is 10 times the one to the right (e.g., 213 is 200 + 10 + 3).

**Binary (Base-2):**
Each position is 2 times the one to the right (powers of 2).
Example: `1010` = (1 x 8) + (0 x 4) + (1 x 2) + (0 x 1) = 10.

**Hexadecimal (Base-16):**
Uses digits 0-9 and letters A-F (where A=10, B=11, C=12, D=13, E=14, F=15).
Each position is 16 times the one to the right.
Example: `3C` = (3 x 16) + (12 x 1) = 48 + 12 = 60.

**Octal (Base-8):**
Uses digits 0-7. Groups binary into sets of 3 bits.

---

## Key Takeaways

| Concept | Meaning |
| --- | --- |
| Decimal | Base-10. Human language. Digits 0-9. |
| Binary | Base-2. Computer language. Digits 0-1. |
| Hexadecimal | Base-16. Human-readable computer language. Digits 0-9, A-F. |
| Bit | A single 1 or 0. |
| Byte | 8 bits. Can represent 256 states. |
| Hex Color | 6 characters representing RGB (e.g., FF0000 is Red). |

---

## Lessons Learned

- The physical layer of a computer is just electrical signals (on/off).
- Grouping bits into hexadecimal makes reading raw data (like malware or memory dumps) much easier for humans.
- Understanding data representation is the first step to understanding encoding, encryption, and file signatures.

---

## Next Steps

- Continue the TryHackMe Room Walkthroughs series. Next room: Data Encoding.
- Practice converting decimal to binary and hex on paper.
- Explore how file signatures (magic numbers) use hex to identify file types.

---

*Part of the TryHackMe Room Walkthroughs series. Companion article on Hashnode, link: https://darajat.hashnode.dev/data-representation *

*Until then, keep exploring, keep experimenting, and keep learning.*
