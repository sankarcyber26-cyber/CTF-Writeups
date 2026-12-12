# PowerAnalysis: Warmup

**Platform:** CyLab Academy  
**Category:** Cryptography  
**Difficulty:** Hard  
**Original Challenge:** picoCTF 2023  
**Author:** Anish Singhani

## Challenge Description

The encryption algorithm leaks one bit of information during each computation. By analyzing the leakage produced by carefully selected plaintexts, the secret AES encryption key can be recovered.

The challenge provides an encryption program (`encrypt.py`) and a remote server that accepts 16-byte plaintext inputs and returns a leakage count.

## Objective

Recover the 16-byte secret key and obtain the flag in this format:

`academy{32-character-hex-key}`

## Vulnerability Analysis

The encryption program uses an AES S-box lookup for each plaintext byte and corresponding key byte.

The important operation is:

`Sbox[plaintext_byte XOR key_byte]`

After the S-box lookup, the program records the least significant bit (LSB) of the output:

`Sbox[plaintext_byte XOR key_byte] & 1`

The server returns the total number of recorded bits that are equal to `1`.

This creates a side-channel leakage vulnerability because the returned value depends on the secret key.

## Attack Methodology

### 1. Understand the leakage

The leakage result is the sum of the individual S-box output LSBs across the 16 byte positions.

For a plaintext byte at position `i`:

`leakage_bit = Sbox[plaintext[i] XOR key[i]] & 1`

### 2. Establish a baseline

Send an all-zero 16-byte plaintext and record the leakage result.

This provides a baseline for comparing later measurements.

### 3. Recover individual key bytes

The challenge's computation at each position depends only on the corresponding key byte.

Therefore, the complete 16-byte key does not need to be attacked as one object.

Instead:

- Change one plaintext position at a time.
- Keep the other 15 positions at zero.
- Record the resulting leakage.
- Compare the observed leakage differences with predictions for all 256 possible key-byte values.
- Identify the matching key-byte candidate.

Repeat this process for all 16 positions.

### 4. Verify the recovered key

Use additional plaintext inputs to compare the server's actual leakage with the leakage predicted by the recovered key.

Only accept the recovered key when the predictions match the observed results.

## Result

The recovered encryption key was:

`8768566ff71b9abeb69a6542d67ac6e5`

## Flag

`academy{8768566ff71b9abeb69a6542d67ac6e5}`

## Key Learning

- Understanding AES S-box operations.
- Understanding XOR-based key mixing.
- Identifying side-channel information leakage.
- Using chosen plaintexts to analyze encryption behavior.
- Recovering secret key bytes through differential leakage analysis.
- Understanding why weak implementations can expose cryptographic secrets.

## Conclusion

This challenge demonstrates how seemingly small implementation details can expose secret cryptographic information. Even when the encryption algorithm itself is strong, observable leakage from its implementation can make key recovery possible.

**Status:** Completed
