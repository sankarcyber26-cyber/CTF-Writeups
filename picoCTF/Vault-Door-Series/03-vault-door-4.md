# Vault Door 4 — ASCII Encoding

## Challenge Information
- **Challenge:** Vault Door 4
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 03

## Objective
Recover the password by analyzing a Java program that stores password characters using different number representations.

## Source Code Analysis

The program stores password bytes inside an array called `myBytes`.

The array contains values represented in different formats:

- Decimal
- Hexadecimal
- Octal
- ASCII characters

```java
byte[] myBytes = {
    106, 85, 53, 116, 95, 52, 95, 98,
    0x55, 0x6e, 0x43, 0x68, 0x5f, 0x30, 0x66, 0x5f,
    0142, 0131, 0164, 063, 0163, 0137, 070, 070,
    'a', '3', '1', 'd', 'a', 'd', '6', 'c'
};
```

The program compares the input password bytes against this array.

```java
for (int i = 0; i < 32; i++) {
    if (passBytes[i] != myBytes[i]) {
        return false;
    }
}
```

If all 32 bytes match, the password is correct.

## Conversion Method

### 1. Decimal to ASCII

The first 8 values are decimal numbers.

| Decimal | ASCII |
|---:|:---|
| 106 | j |
| 85 | U |
| 53 | 5 |
| 116 | t |
| 95 | _ |
| 52 | 4 |
| 95 | _ |
| 98 | b |

Result:

```text
jU5t_4_b
```

### 2. Hexadecimal to ASCII

The next 8 values are hexadecimal.

| Hex | ASCII |
|:---|:---|
| 0x55 | U |
| 0x6e | n |
| 0x43 | C |
| 0x68 | h |
| 0x5f | _ |
| 0x30 | 0 |
| 0x66 | f |
| 0x5f | _ |

Result:

```text
UnCh_0f_
```

### 3. Octal to ASCII

The next 8 values are octal.

| Octal | Decimal | ASCII |
|:---|---:|:---|
| 0142 | 98 | b |
| 0131 | 89 | Y |
| 0164 | 116 | t |
| 063 | 51 | 3 |
| 0163 | 115 | s |
| 0137 | 95 | _ |
| 070 | 56 | 8 |
| 070 | 56 | 8 |

Result:

```text
bYt3s_88
```

### 4. Character Values

The final 8 values are already written as characters.

```java
'a', '3', '1', 'd', 'a', 'd', '6', 'c'
```

Result:

```text
a31dad6c
```

## Recovered Password

Combining all 32 characters:

```text
jU5t_4_bUnCh_0f_bYt3s_88a31dad6c
```

## Flag

```text
academy{jU5t_4_bUnCh_0f_bYt3s_88a31dad6c}
```

## What I Learned

- Decimal values can represent ASCII characters.
- Hexadecimal values can represent ASCII characters.
- Octal values can represent ASCII characters.
- Java character literals can directly represent characters.
- A byte array can hide a password through mixed number representations.
- Reverse engineering can recover the original password without modifying the source code.

## Tools Used

- Kali Linux
- Terminal
- Java source code analysis
- ASCII table

## Methodology

1. Downloaded the challenge Java source code.
2. Read the password-checking function.
3. Identified the byte array containing the expected password.
4. Converted decimal, hexadecimal, and octal values into ASCII characters.
5. Combined the decoded characters.
6. Reconstructed the password and flag.

**Disclaimer:** This challenge was solved in an authorized educational CTF environment.
