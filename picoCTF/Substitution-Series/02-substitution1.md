# Substitution1 — Frequency Analysis Attack

## Challenge Information

- **Challenge:** Substitution1
- **Category:** Cryptography
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 02
- **Source:** picoCTF 2022

## Objective

Decrypt a ciphertext encrypted using a substitution cipher without having the key directly provided.

## Challenge Description

A second message has arrived, appearing similar to the previous substitution challenge. The goal is to decrypt it using cryptanalysis techniques, especially frequency analysis and letter-pattern analysis.

## Download Challenge File

Downloaded the challenge message:

```bash
wget -O message.txt "https://challenge-files.cylabacademy.net/library/ceba1af4dd4ee542c226922acd536495ebe14c328fb6766ae3244de7d7deaa2e/message.txt"
```

Read the ciphertext:

```bash
cat message.txt
```

## Cipher Analysis

The message uses a monoalphabetic substitution cipher.

Unlike Substitution0, this challenge does not provide the substitution key directly.

Each plaintext character is replaced by another character, maintaining a consistent mapping throughout the message.

## Method Used — Frequency Analysis

Frequency analysis is a cryptanalysis technique that analyzes the frequency of letters and patterns in ciphertext to recover plaintext.

Common English letters include:

- E
- T
- A
- O
- I
- N

Common words, repeated patterns, and sentence structures can also help identify the correct substitutions.

## Decryption Process

1. Downloaded and examined the ciphertext.
2. Identified repeated words and character patterns.
3. Used common English letter frequencies.
4. Recognized patterns and common English words.
5. Recovered the substitution mapping.
6. Decrypted the message.
7. Extracted the flag.

## Decrypted Message

The message discusses CTF competitions and cybersecurity skills.

It explains how cybersecurity challenges help people learn computer security, cryptanalysis, and practical techniques.

The final sentence contains the flag.

## Flag

```text
academy{FR3QU3NCY_4774CK5_4R3_C001_26A742EB}
```

## Tools Used

- Kali Linux
- Terminal
- wget
- cat
- Frequency analysis
- Ciphertext pattern analysis

## What I Learned

- How monoalphabetic substitution ciphers work.
- How to decrypt a message without a directly provided key.
- How letter frequencies help identify substitutions.
- How repeated words and patterns help cryptanalysis.
- How to recognize common English words in ciphertext.
- How substitution ciphers can be broken using statistical analysis.

## Conclusion

This challenge demonstrated that monoalphabetic substitution ciphers are vulnerable to frequency analysis because each plaintext letter is consistently replaced by the same ciphertext character.

By analyzing letter frequencies and repeated patterns, the original message and flag can be recovered.

**Disclaimer:** Solved in an authorized educational CTF environment.
