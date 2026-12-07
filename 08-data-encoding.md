# TryHackMe : Data Encoding

**Series:** TryHackMe Room Walkthroughs · Room 08
**Platform:** [TryHackMe](https://tryhackme.com/)
**Module:** Data Encoding
**Focus:** How computers convert binary numbers into text, the limitations of ASCII, and the universal standard of Unicode (UTF-8, UTF-16, UTF-32).
**Companion article:** [Hashnode, add link after publishing]

> **Series note:** This is Room 08 of an ongoing TryHackMe Room Walkthroughs series. Each entry documents method and understanding, not flags or quiz answers, so the rooms keep their learning value for other beginners.

---

## Objective

Understand how text and characters are represented in computer memory. Learn the history of character encoding, from ASCII to Unicode, and explore the different UTF formats used to store text globally.

---

## Scope & Ethics

This report documents method and understanding, not the room's flags or quiz answers. Answers are intentionally omitted so the room retains its learning value for others. This is a study artifact, not a solution key.

---

## Environment

- Platform: TryHackMe, web-based environment with interactive static sites
- Room type: Foundational theory and interactive decoding exercises
- Prerequisite knowledge assumed: Basic understanding of binary and hexadecimal (Room 07)

---

## Lesson 1 : The Concept of Encoding

**Core Idea:** Characters are just numbers with agreed-upon meanings.

In the previous room, we learned that computers only understand binary (0s and 1s). But how does the computer know that `01000001` means the letter "A"? 

The agreement between the number and the character is called **encoding**. If two systems use different encodings, the text turns into unreadable gibberish. 

**Why this matters for security:** Encoding mistakes are exploited by attackers. A security filter might read text in one encoding while the server decodes it in another, allowing a malicious payload to slip past. It is also used in phishing to create look-alike URLs using foreign alphabets.

---

## Lesson 2 : ASCII and European Languages

**Core Idea:** The early standard for English text.

**ASCII** (American Standard Code for Information Interchange) was created in 1963. It uses 7 bits to represent 128 characters, covering English letters (A-Z, a-z), digits (0-9), punctuation, and control characters (like the Enter key, which is code 10, LF).

**The Limitations:** 
ASCII was built for English. It couldn't support European characters like ñ, ü, or ł. To fix this, the ISO/IEC 8859 series was created, using 8 bits to add 128 more characters. 

However, this created chaos. If a document was saved using Western European encoding (ISO-8859-1) but opened using Central European encoding (ISO-8859-2), the characters would be replaced with the wrong symbols.

---

## Lesson 3 : Unicode and the UTF Standards

**Core Idea:** A global standard to unify every language and emoji.

Because ASCII couldn't handle Arabic (250+ characters), Japanese (6,000+ Kanji), or Chinese (87,000+ Hanzi), the world needed a universal standard. 

**Unicode** assigns a unique "code point" to every character from every language and historical script. It is the master dictionary of human communication.

### The UTF Formats
Unicode code points are stored in memory using different formats (UTF stands for Unicode Transformation Format):

- **UTF-8:** The standard for the modern web. It uses 1 to 4 bytes dynamically. English letters use 1 byte, Greek letters use 2 bytes, Chinese/Japanese use 3 bytes, and emojis use 4 bytes. It is backward-compatible with ASCII.
- **UTF-16:** Uses 2 or 4 bytes. Common characters use 2 bytes, while rare characters (like emojis) use a "surrogate pair" of 4 bytes.
- **UTF-32:** Uses exactly 4 bytes for every character. It is simple, but it wastes a lot of memory.

**Hands-on Exercise:** 
I used an interactive character lookup tool to decode and encode various characters. Most keyboards cannot type emojis or foreign symbols directly, so I used copy/paste and Unicode code points to identify characters like the Chinese "龍" (Dragon) and the Japanese "ツ" (Tsu). 

---

## Key Takeaways

| Concept | Meaning |
| --- | --- |
| Encoding | The agreed-upon mapping between numbers and characters. |
| ASCII | The 7-bit standard for English characters. |
| Unicode | A universal standard that assigns a unique number to every character in the world. |
| UTF-8 | The most common encoding on the web. Variable length (1-4 bytes). |
| Control Characters | Codes 0-31 in ASCII that tell the device to do something (e.g., start a new line) instead of printing a symbol. |

---

## Lessons Learned

- Character encoding is the bridge between raw binary and human-readable text.
- ASCII works great for English, but fails globally.
- Unicode is a standard, while UTF-8, UTF-16, and UTF-32 are the methods used to store Unicode in memory.
- Understanding encoding is a crucial defensive skill for spotting homoglyph attacks (look-alike characters) and deciphering garbled logs.

---

## Next Steps

- Continue the TryHackMe Room Walkthroughs series. Next room to be confirmed.
- Explore how encoding is used in web attacks (e.g., URL encoding and Base64).
- Practice identifying file encodings using the Linux `file` command.

---

*Part of the TryHackMe Room Walkthroughs series. Companion article on Hashnode, link to be added after publishing.*

*Until then, keep exploring, keep experimenting, and keep learning.*