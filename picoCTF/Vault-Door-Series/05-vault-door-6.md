# Vault Door 6 — XOR Encryption

## Challenge Information
- **Challenge:** Vault Door 6
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 05

## Objective

Recover the password by reversing an XOR operation used to compare the input password against a stored byte array.

## Source Code Analysis

The program stores encoded password bytes in an array:

```java
byte[] myBytes = {
    0x3b, 0x65, 0x21, 0xa, 0x38, 0x0, 0x36, 0x1d,
    0xa, 0x3d, 0x61, 0x27, 0x11, 0x66, 0x27, 0xa,
    0x21, 0x1d, 0x61, 0x3b, 0xa, 0x2d, 0x65, 0x27,
    0xa, 0x65, 0x36, 0x37, 0x62, 0x65, 0x60, 0x30,
};
```

The password is checked using this condition:

```java
if (((passBytes[i] ^ 0x55) - myBytes[i]) != 0) {
    return false;
}
```

## XOR Operation

XOR is a bitwise operation represented by the `^` operator in Java.

XOR truth table:

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

XOR has an important property:

```text
A XOR B = C
C XOR B = A
```

Therefore, XOR with the same key twice recovers the original value.

## Identifying the XOR Key

The source code uses:

```java
0x55
```

This is hexadecimal representation of decimal 85.

The comparison condition can be simplified:

```text
password_byte XOR 0x55 = myBytes[i]
```

To recover the original password:

```text
password_byte = myBytes[i] XOR 0x55
```

## Password Recovery

Each byte in the encoded array was XORed with `0x55` to recover the original ASCII character.

Recovered password:

```text
n0t_mUcH_h4rD3r_tH4n_x0r_0cb705e
```

## Flag

```text
academy{n0t_mUcH_h4rD3r_tH4n_x0r_0cb705e}
```

## Verification

Compile the Java program:

```bash
javac VaultDoor6.java
```

Run:

```bash
java VaultDoor6
```

Enter the recovered flag:

```text
academy{n0t_mUcH_h4rD3r_tH4n_x0r_0cb705e}
```

Expected output:

```text
Access granted.
```

## Tools Used

- Kali Linux
- Terminal
- Java
- XOR analysis
- Hexadecimal conversion
- ASCII table

## Methodology

1. Downloaded the challenge source code.
2. Identified the encoded byte array.
3. Analyzed the password comparison condition.
4. Identified the XOR key `0x55`.
5. Reversed the XOR operation to recover each character.
6. Reconstructed the password and flag.
7. Verified the password using the Java program.

## What I Learned

- XOR is a reversible bitwise operation.
- XOR with the same key twice recovers the original value.
- Hexadecimal numbers can represent encoded bytes.
- Password verification logic can be reversed through source code analysis.
- XOR obfuscation is not secure encryption when the key and algorithm are exposed.

**Disclaimer:** This challenge was solved in an authorized educational CTF environment.
