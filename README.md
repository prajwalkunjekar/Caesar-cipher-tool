<div align="center">

# 🔐 CAESAR CIPHER TOOL

```text
$ python Task1.py
[+] mode      : encrypt / decrypt
[+] shift     : user-defined key
[+] analysis  : letters / digits / special chars
[+] status    : ready
```

**Classical cryptography, implemented from scratch in Python.**
Encrypt it. Decrypt it. Analyze what is inside the message.

</div>

---

## `> what_it_does`

- **Encrypt / decrypt** any message with a Caesar shift key
- **Message analysis** — first/last character, total length, alphabetic count, digit count, special-character count
- Interactive CLI loop: `E` encrypt · `D` decrypt · `Q` quit

## `> how_it_works`

```text
plain text  ->  shift each letter by N positions  ->  cipher text
cipher text ->  shift back by N positions         ->  plain text
```

The Caesar cipher is one of the oldest known encryption techniques —
simple, breakable, and the perfect first step into cryptography.

## `> run_it`

```bash
python Task1.py
```

No dependencies. Pure Python.

## `> stack`

```text
language : Python 3
concept  : substitution cipher, character analysis
origin   : Prodigy InfoTech cybersecurity internship task
```

## `> scope`

```text
mode : EDUCATIONAL
```

Built to learn how ciphers work. For real security, use modern
algorithms like AES — Caesar is history, not protection.

---

<div align="center">

```text
CAESAR CIPHER :: shift the alphabet, hide the message
```

</div>
