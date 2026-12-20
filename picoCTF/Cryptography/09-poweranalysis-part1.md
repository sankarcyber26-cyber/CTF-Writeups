# 09 - PowerAnalysis: Part 1

**Platform:** CyLab Academy  
**Category:** Cryptography  
**Difficulty:** Hard  
**Original Challenge:** picoCTF 2023  
**Author:** Anish Singhani

## Challenge Description

This challenge demonstrates how CPU power consumption during AES encryption can leak secret information.

The server accepts a 16-byte plaintext and returns a power consumption trace collected during AES encryption.

The objective is to analyze these traces using Dynamic Power Analysis and recover the 16-byte AES encryption key.

## Objective

Recover the secret AES key and obtain the flag in the format:

`academy{32-character-hex-key}`

## Server Information

- **Host:** `xebec.cylabacademy.net`
- **Port:** `22226`
- **Tool:** Netcat (`nc`)

Connect to the challenge server:

```bash
nc xebec.cylabacademy.net 22226
```

Provide a 16-byte plaintext encoded as hexadecimal. The server returns a power measurement trace.

## Technical Concepts

### 1. Dynamic Power Analysis

Dynamic Power Analysis examines changes in a device's power consumption while it performs cryptographic operations.

The power consumption can reveal information about the data being processed.

### 2. Hamming Weight

Hamming Weight is the number of bits set to `1` in a binary value.

For example:

`00001111` has a Hamming Weight of `4`.

The challenge's power traces are correlated with the Hamming Weight of intermediate AES values.

### 3. AES SubBytes Operation

During the first AES round, the plaintext byte is combined with the corresponding key byte using XOR.

The resulting value is passed through the AES S-box:

`Sbox[plaintext_byte XOR key_byte]`

The Hamming Weight of this intermediate value is used to construct predictions for candidate key bytes.

### 4. Correlation Power Analysis (CPA)

CPA compares predicted intermediate-value Hamming Weights against actual power measurement traces.

For every byte position:

1. Generate predictions for all 256 possible key-byte values.
2. Calculate the correlation between each prediction and the collected trace samples.
3. Identify the candidate with the strongest correlation.
4. Repeat for all 16 AES key positions.

## Attack Methodology

### Step 1: Check the Environment

NumPy was available in Kali Linux.

```bash
python3 -c "import numpy; print(numpy.__version__)"
```

### Step 2: Collect Power Traces

A Python script connected to the challenge server and generated random 16-byte plaintexts.

The server returned a power trace for each plaintext.

A total of 300 plaintext and power-trace pairs were collected.

The dataset was saved locally as:

`part1_dataset.npz`

Dataset dimensions:

- Plaintexts: 300 × 16 bytes
- Power traces: 300 × 2666 samples

### Step 3: Perform CPA

The AES S-box and Hamming Weight model were used to generate predictions for all 256 possible values of each key byte.

NumPy was used to calculate correlations between the predicted values and the measured power traces.

The strongest correlation identified the candidate key byte at each position.

### Step 4: Verify the Recovered Key

To reduce the chance of accepting an incorrect result, the dataset was divided into two independent groups:

- First group: 150 traces
- Second group: 150 traces

CPA was performed separately on both groups.

Both groups produced the same 16-byte key.

A final CPA run using all 300 traces produced the same result.

### Recovered Key

`ec1e6ecea34de3c3d1c81789bf49e482`

## Flag

`academy{ec1e6ecea34de3c3d1c81789bf49e482}`

## Key Learning

- Understanding Dynamic Power Analysis.
- Understanding Hamming Weight leakage.
- Learning AES SubBytes and XOR operations.
- Understanding Correlation Power Analysis (CPA).
- Collecting plaintext and power-trace measurements.
- Recovering AES key bytes using statistical correlation.
- Verifying key recovery using independent measurement groups.

## Conclusion

This challenge demonstrated that a cryptographic implementation can leak sensitive information through its physical power consumption.

Even when AES is used, side-channel leakage can expose the secret encryption key if an attacker can measure and analyze the device's power consumption.

**Status:** CPA recovery completed; the recovered key matched across both 150-trace groups and the full 300-trace dataset.
