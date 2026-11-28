

# Challenge 07 – RSA Oracle

**Platform:** CyLab Academy / picoCTF 2024  
**Category:** Cryptography  
**Difficulty:** Medium  
**Challenge:** rsa_oracle

## Objective

An encrypted password and an encrypted secret were provided. The RSA oracle allowed decryption of ciphertexts except the original password ciphertext.

The objective was to exploit RSA's mathematical properties to recover the password and decrypt the secret.

## Files

- `password.enc` – RSA-encrypted password
- `secret.enc` – OpenSSL encrypted file

## 1. Inspecting the Files

```bash
file password.enc secret.enc
xxd password.enc
```

Observations:

- `password.enc` contained a decimal ciphertext.
- `secret.enc` was an OpenSSL salted encrypted file.

## 2. Oracle Interaction

Connect to the oracle:

```bash
nc chatelaine.cylabacademy.net 15073
```

Available options:

```text
E --> encrypt
D --> decrypt
```

Tested the decryption oracle with ciphertext `2`.

The oracle returned the decrypted ciphertext in hexadecimal and raw byte formats.

## 3. Collecting Known Plaintext and Ciphertext Pairs

Used the encryption option to encrypt the characters `a` and `b`.

### Plaintext `a`

Hexadecimal plaintext:

```text
61
```

Ciphertext:

```text
1894792376935242028465556366618011019548511575881945413668351305441716829547731248120542989065588556431978903597240454296152579184569578379625520200356186
```

### Plaintext `b`

Hexadecimal plaintext:

```text
62
```

Ciphertext:

```text
851992879179488480924931526330455538592762608496783380067377309746890611786399664808324043270356878711820024924791940001427666209616488708970666420225203
```

Using the known plaintext and ciphertext pairs, the RSA modulus was recovered.

## 4. RSA Multiplicative Property

RSA encryption:

\[
c = m^e \bmod n
\]

RSA decryption:

\[
m = c^d \bmod n
\]

RSA has a multiplicative property:

\[
(c \times s^e) \bmod n
\]

When decrypted, this becomes:

\[
m' = m \times s \bmod n
\]

This property allows us to recover the original plaintext without directly decrypting the prohibited ciphertext.

## 5. Creating the Modified Ciphertext

The original password ciphertext:

```text
3866059118128440816066897401856426000966295118699899417550986956938429514754327731737414991842543326348611940913710191848472878865665656456524988060185143
```

Using `s = 2`, calculated the modified ciphertext:

```python
n = 5507598452356422225755194020880876452588463543445995226287547479009566151786764261801368190219042978883834809435145954028371516656752643743433517325277971

e = 65537

c = 3866059118128440816066897401856426000966295118699899417550986956938429514754327731737414991842543326348611940913710191848472878865665656456524988060185143

s = 2

c_new = (c * pow(s, e, n)) % n

print(c_new)
```

Modified ciphertext:

```text
3189800901463625539159624465553247475974533164566046336600616307348115353157963752943030087992800063842286992819375096350577174622730253897100755736018896
```

## 6. Oracle Decryption

Submitted the modified ciphertext to the oracle.

Oracle response:

```text
decrypted ciphertext as hex:
6cca66cccc
```

This represented the transformed plaintext.

## 7. Recovering the Password

Since the multiplier used was `2`, reversed the multiplication to recover the original plaintext.

Recovered password:

```text
6e3ff
```

## 8. Decrypting the Secret

Used OpenSSL to decrypt `secret.enc`:

```bash
openssl enc -d -aes-256-cbc -in secret.enc -pass pass:6e3ff
```

The password successfully decrypted the secret and revealed the flag.

## Final Flag

```text
academy{su((3ss_(r@ck1ng_r3@_6e3fffd9}
```

## Vulnerability

The RSA decryption oracle allowed chosen-ciphertext decryption.

Although the oracle blocked the original password ciphertext, it did not prevent the attacker from submitting a mathematically related ciphertext.

RSA's multiplicative property allowed recovery of the original password.

## Mitigation

- Avoid exposing unrestricted RSA decryption oracles.
- Use RSA-OAEP instead of textbook RSA.
- Validate ciphertexts and implement appropriate protections.
- Use authenticated encryption for sensitive data.
- Prevent distinguishable error responses from leaking information.

## What I Learned

- RSA encryption and decryption basics.
- RSA multiplicative properties.
- Chosen-ciphertext attacks.
- How a decryption oracle can be abused.
- Recovering plaintext through modular arithmetic.
- Using OpenSSL to decrypt encrypted files.

**Status:** Completed ✅

