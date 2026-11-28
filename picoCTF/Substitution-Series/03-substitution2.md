# 03 - Substitution2

## Challenge Information

- **Platform:** CyLab Academy
- **Challenge:** substitution2
- **Category:** Cryptography
- **Difficulty:** Medium
- **Original Challenge:** picoCTF 2022
- **Technique:** Monoalphabetic Substitution Cipher / Frequency Analysis

---

## Challenge Description

Another encrypted message has been intercepted. The encryptor removed punctuation and spaces, making the ciphertext harder to analyze.

The objective is to decrypt the intercepted message and recover the flag.

---

## Learning Objectives

- Understand substitution ciphers.
- Perform frequency analysis.
- Identify repeated letter patterns.
- Analyze ciphertext without spaces or punctuation.
- Recover plaintext using substitution mapping.

---

## Methodology

### Step 1: Download the ciphertext

The challenge provides a `message.txt` file.

```bash
wget -O message.txt "https://challenge-files.cylabacademy.net/library/750a77d87fa924d5ec8a173d7354dd57792a1597cab3d89fa7443608ba0a35e7/message.txt"
```

### Step 2: Read the ciphertext

```bash
cat message.txt
```

The ciphertext contains encrypted text without spaces or punctuation, making normal word-based analysis difficult.

### Step 3: Frequency Analysis

In a substitution cipher, each plaintext character is replaced by another character.

The same plaintext character is consistently replaced by the same ciphertext character.

Frequency analysis can help identify possible mappings by examining:

- Frequently occurring characters
- Repeated character patterns
- Common English letter combinations
- Possible plaintext structures

### Step 4: Decryption

The ciphertext was analyzed using substitution cipher solving techniques to recover the original message.

Removing spaces and punctuation increases the difficulty of identifying words, but character-frequency patterns remain useful.

---

## Flag

```text
academy{N6R4M_4N41Y515_15_73D10U5_FD56C357}
```

---

## Key Takeaways

- Substitution ciphers preserve character-frequency patterns.
- Removing spaces and punctuation makes cryptanalysis more difficult.
- Frequency analysis can help recover substitution mappings.
- Repeated patterns provide useful clues.
- Cryptographic challenges can be solved through analysis rather than guessing.

---

## Tools Used

- Kali Linux
- Terminal
- `wget`
- `cat`
- Frequency analysis
- Substitution cipher solver

---

**Challenge Status:** Completed ✅
