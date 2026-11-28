# Substitution0 — Monoalphabetic Substitution Cipher

## Challenge Information

- **Challenge:** Substitution0
- **Category:** Cryptography
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 01
- **Source:** picoCTF 2022

## Objective

Decrypt a scrambled message using a substitution cipher. The challenge provides the substitution key at the beginning of the message.

## Challenge Description

A message has arrived, but its contents are scrambled. The substitution key is provided at the beginning of the message to help decrypt the ciphertext.

## File Download

Downloaded the challenge message:

```bash
wget -O message.txt "https://challenge-files.cylabacademy.net/library/ba4dc472a6e0784e2ec4ad7184bdbe107b432edfc1464d836433b8eb16279406/message.txt"
```

Read the file:

```bash
cat message.txt
```

## Cipher Analysis

The first line contains the substitution key:

```text
KCXZUNDAOYVRHWLGFSIMQPTEBJ
```

The normal alphabet:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

The substitution alphabet:

```text
KCXZUNDAOYVRHWLGFSIMQPTEBJ
```

Each normal alphabet character corresponds to a character in the substitution key.

## Substitution Mapping

| Plaintext | Ciphertext |
|---|---|
| A | K |
| B | C |
| C | X |
| D | Z |
| E | U |
| F | N |
| G | D |
| H | A |
| I | O |
| J | Y |
| K | V |
| L | R |
| M | H |
| N | W |
| O | L |
| P | G |
| Q | F |
| R | S |
| S | I |
| T | M |
| U | Q |
| V | P |
| W | T |
| X | E |
| Y | B |
| Z | J |

To decrypt the message, the mapping must be reversed.

## Decryption

Using the reverse substitution mapping, the ciphertext was converted into readable plaintext.

The decrypted message describes a beetle and contains a passage from Edgar Allan Poe's story.

The decoded passage begins:

> Hereupon Legrand arose, with a grave and stately air, and brought me the beetle from a glass case...

The message discusses a scarabaeus beetle, its appearance, weight, and characteristics.

## Flag Decoding

The flag contains leetspeak substitutions.

| Character | Replacement |
|---|---|
| 5 | S |
| 7 | T |
| 1 | I |
| 0 | O |
| 3 | E |

Decoded flag:

```text
academy{5UB5717U710N_3V0LU710N_1DDF0D6C}
```

## Flag

```text
academy{5UB5717U710N_3V0LU710N_1DDF0D6C}
```

## Tools Used

- Kali Linux
- Terminal
- `wget`
- `cat`
- Substitution cipher analysis

## Methodology

1. Downloaded the challenge message file.
2. Read the ciphertext and substitution key.
3. Identified the alphabet-to-key character mapping.
4. Reversed the substitution mapping.
5. Decrypted the message.
6. Decoded the leetspeak in the flag.
7. Recovered the flag.

## What I Learned

- How monoalphabetic substitution ciphers work.
- How substitution keys map letters.
- How to reverse a substitution mapping for decryption.
- How to analyze ciphertext using known keys.
- How leetspeak is used in CTF flags.
- How to use Linux commands to retrieve and inspect challenge files.

**Disclaimer:** This challenge was solved in an authorized educational CTF environment.
