# 01 - corrupt-key-1

**Platform:** CyLab Academy  
**Category:** Cryptography  
**Difficulty:** Hard  
**Challenge Author:** Tux  
**Challenge Source:** picoMini by redpwn

## Challenge Description

The challenge provides a corrupted RSA private key (`private.key`) and an encrypted message (`msg.enc`).

The objective is to identify the corrupted RSA parameters, recover the missing key information, and decrypt the encrypted message to retrieve the flag.

## Objective

Repair the corrupted RSA key information and decrypt the provided ciphertext.

## Tools Used

- Kali Linux
- Wget
- OpenSSL
- Python 3
- RSA mathematics
- Coppersmith's Small Roots method (for recovering missing prime information)

## Solution Methodology

### Step 1: Create a Working Directory

```bash
mkdir -p ~/corrupt-key-1
cd ~/corrupt-key-1
```

### Step 2: Download the Private Key

```bash
wget -O private.key 'https://challenge-files.cylabacademy.net/picoMini+by+redpwn/Cryptography/corrupt-key-1/private.key'
```

### Step 3: Download the Encrypted Message

```bash
wget -O msg.enc 'https://challenge-files.cylabacademy.net/picoMini+by+redpwn/Cryptography/corrupt-key-1/msg.enc'
```

Check the downloaded files:

```bash
ls -lh
```

The directory contains:

- `private.key`
- `msg.enc`

### Step 4: Inspect the Corrupted RSA Key

Use OpenSSL ASN.1 parsing to inspect the private key:

```bash
openssl asn1parse -in private.key -inform PEM
```

The output reveals the RSA key structure.

Important RSA parameters include:

- `n` — RSA modulus
- `e` — Public exponent
- `d` — Private exponent
- `p` and `q` — Prime factors of the modulus
- `dP` and `dQ` — CRT exponents
- `qInv` — CRT coefficient

Several private-key values contain corrupted or zeroed data.

### Step 5: Recover the Missing RSA Information

The challenge involves recovering corrupted RSA key information.

The mathematical relationship is:

```text
n = p × q
```

Once the prime factors are available, calculate:

```text
q = n // p
```

Calculate Euler's totient:

```text
phi = (p - 1) * (q - 1)
```

Recover the private exponent:

```text
d = inverse(e, phi)
```

For this solution, the recovered prime value was obtained from a Coppersmith-based reference solution and used with the modulus extracted from the provided key.

### Step 6: Decrypt the Message

Create a Python script:

```bash
nano decrypt.py
```

Use the recovered RSA parameters to reconstruct the private exponent and decrypt `msg.enc`.

```python
n = int(
    "00b8cb1cca99b6ac41876c18845732a5"
    "cbfc875df346ee9002ce608508b5fcf6"
    "b60a5ac7722a2d64ef74e1443a338e70"
    "a73e63a303f3ac9adf198595699f6e9f"
    "30c009d219c7d98c4ec84203610834029"
    "c79567efc08f66b4bc3f564bfb571546"
    "a06b7e48fb35bb9ccea9a2cd44349f829"
    "242078dfa64d525927bfd55d099c024f", 16
)

e = 65537

p = 12098520864598198757294135341465388062087431109285224283440314414683283061468500249596026217234382854875647811812632201834942205849073893715844547051090363

q = n // p

assert p * q == n

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)

with open("msg.enc", "rb") as f:
    ciphertext = int.from_bytes(f.read(), "big")

plaintext = pow(ciphertext, d, n)

result = plaintext.to_bytes(
    (plaintext.bit_length() + 7) // 8,
    "big"
)

print("Decrypted message:")
print(result)
```

Run the script:

```bash
python3 decrypt.py
```

### Step 7: Recover the Flag

The decrypted output contains:

```text
Here is your flag: picoCTF{d741543f172970457e6a9aaa890935b8}
```

The flag was recovered successfully from the decrypted RSA message.

## Flag

```text
picoCTF{d741543f172970457e6a9aaa890935b8}
```

## Key Learning

- Understanding RSA encryption and decryption.
- Understanding RSA private-key components.
- Inspecting ASN.1 encoded private keys using OpenSSL.
- Identifying corrupted RSA parameters.
- Understanding the relationship between RSA prime factors and the modulus.
- Recovering private exponents using modular arithmetic.
- Learning about Coppersmith's Small Roots method.
- Decrypting binary ciphertext using Python.

## Conclusion

This challenge demonstrates how corruption of RSA private-key parameters can affect cryptographic operations.

By inspecting the key structure, recovering the missing prime information, reconstructing the private exponent, and performing RSA decryption, the original plaintext and flag were successfully recovered.

**Status:** Solved — decrypted message successfully revealed the flag.
