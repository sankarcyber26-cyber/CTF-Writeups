# 10 - PowerAnalysis: Part 2

**Platform:** CyLab Academy  
**Category:** Cryptography  
**Difficulty:** Hard  
**Original Challenge:** picoCTF 2023  
**Author:** Anish Singhani

## Challenge Description

This challenge demonstrates how power consumption during AES encryption can leak sensitive cryptographic information.

Unlike PowerAnalysis: Part 1, this challenge provides only a limited number of pre-collected power-consumption traces.

The objective is to analyze the provided traces using side-channel analysis and recover the 16-byte AES encryption key.

## Objective

Recover the secret AES encryption key and obtain the flag in the following format:

`academy{32-character-hex-key}`

## Challenge Files

The challenge provides:

- `traces.zip` — Contains pre-collected plaintext and CPU power-consumption traces.

The ZIP archive contains 100 trace files:

- `trace00.txt` through `trace99.txt`
- Each trace contains a 16-byte plaintext.
- Each power trace contains 2,666 samples.

## Technical Concepts

### 1. Side-Channel Analysis

Side-channel analysis examines information unintentionally leaked by a system during cryptographic computation.

In this challenge, the side channel is the CPU's power consumption during AES encryption.

### 2. Hamming Weight

Hamming Weight represents the number of bits set to `1` in a binary value.

Example:

`00001111`

Hamming Weight = `4`

Power consumption is correlated with the Hamming Weight of intermediate AES values.

### 3. AES SubBytes Operation

During the first AES round, each plaintext byte is combined with its corresponding key byte using XOR.

The result is passed through the AES S-box:

`Sbox[plaintext_byte XOR key_byte]`

The Hamming Weight of this intermediate value is used to construct the predicted power-consumption model.

### 4. Correlation Power Analysis (CPA)

CPA is a statistical technique used to compare predicted power consumption against actual power traces.

For each key-byte position:

1. Generate predictions for all 256 possible key-byte guesses.
2. Calculate the Hamming Weight of the predicted AES intermediate values.
3. Calculate the correlation between predictions and measured trace samples.
4. Identify the candidate with the strongest absolute correlation.
5. Repeat for all 16 key positions.

## Attack Methodology

### Step 1: Obtain the Dataset

Download `traces.zip` from the challenge page and extract the contents.

The dataset contains 100 plaintext and power-trace pairs.

### Step 2: Understand the Leakage Model

The target intermediate value is:

`Sbox[plaintext_byte XOR key_byte]`

Its Hamming Weight is used to predict the power consumption.

### Step 3: Perform Correlation Power Analysis

For each of the 16 byte positions:

- Test all 256 possible key-byte values.
- Calculate the predicted Hamming Weight.
- Compare each prediction against all power-trace samples.
- Calculate the absolute Pearson correlation.
- Select the key-byte candidate with the highest correlation score.

NumPy was used for the correlation calculations.

### Step 4: Reconstruct the AES Key

The best candidate for each byte position was combined to reconstruct the 128-bit AES key.

The full dataset was used for the final recovery because the limited trace count makes smaller subsets less stable.

## Recovered Key

`40c457de8d13570387b99056bd9a17d1`

## Flag

`academy{40c457de8d13570387b99056bd9a17d1}`

## Key Learning

- Understanding Dynamic Power Analysis.
- Understanding Hamming Weight leakage.
- Learning AES SubBytes and XOR operations.
- Understanding Correlation Power Analysis (CPA).
- Working with pre-collected power-consumption traces.
- Recovering AES key bytes through statistical correlation.
- Understanding the challenges of key recovery with limited measurements.

## Conclusion

This challenge demonstrates that even a strong cryptographic algorithm such as AES can expose secret information through implementation-level side channels.

By analyzing a limited set of power-consumption traces and applying Correlation Power Analysis, it is possible to recover the secret encryption key.

**Status:** Key recovered using CPA on the complete 100-trace dataset. Challenge submission acceptance is pending confirmation.
