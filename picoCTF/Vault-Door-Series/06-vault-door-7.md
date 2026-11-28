# Vault Door 7 — Integer Packing & Bitwise Operations

## Challenge Information
- **Challenge:** Vault Door 7
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 06

## Objective

Recover the 32-character password by reversing the integer packing process used in the Java password verification code.

## Source Code Analysis

The program converts the password into an array of 8 integers.

Each integer stores 4 characters (4 bytes).

```java
x[i] = hexBytes[i*4]   << 24
     | hexBytes[i*4+1] << 16
     | hexBytes[i*4+2] << 8
     | hexBytes[i*4+3];
```

The password contains 32 characters:

- 32 characters total
- 4 characters per integer
- 8 integers

## Understanding Integer Packing

Each character is represented by an ASCII byte containing 8 bits.

Four bytes are combined into a single 32-bit integer.

Example:

```text
Characters:  0    1    a    b
ASCII hex:  30   31   61   62
```

Binary representation:

```text
00110000 00110001 01100001 01100010
```

Combined into 32 bits:

```text
00110000001100010110000101100010
```

This integer is:

```text
808542562
```

## Bitwise Operators Used

### Left Shift (`<<`)

Moves bits to the left.

```java
byteValue << 24
```

Moves the first byte into the highest 8-bit position of the 32-bit integer.

### Bitwise OR (`|`)

Combines the shifted byte values into one integer.

Each byte occupies a different position.

## Password Recovery

The source code compares the packed password against these integers:

```java
x[0] == 1096770097
x[1] == 1952395366
x[2] == 1600270708
x[3] == 1601398833
x[4] == 1716808014
x[5] == 1734291814
x[6] == 1698116193
x[7] == 926442085
```

Each integer was converted back into four ASCII characters.

| Integer | Characters |
|---:|:---|
| 1096770097 | `A_b1` |
| 1952395366 | `t_0f` |
| 1600270708 | `_b1t` |
| 1601398833 | `_sh1` |
| 1716808014 | `fTiN` |
| 1734291814 | `g_1f` |
| 1698116193 | `e72a` |
| 926442085 | `78be` |

## Recovered Password

Combining all 8 groups:

```text
A_b1t_0f_b1t_sh1fTiNg_1fe72a78be
```

## Flag

```text
academy{A_b1t_0f_b1t_sh1fTiNg_1fe72a78be}
```

## Verification

Compile the Java program:

```bash
javac VaultDoor7.java
```

Run the program:

```bash
java VaultDoor7
```

Enter the recovered flag:

```text
academy{A_b1t_0f_b1t_sh1fTiNg_1fe72a78be}
```

Expected output:

```text
Access granted.
```

## Tools Used

- Kali Linux
- Terminal
- Java
- ASCII table
- Integer conversion
- Bitwise operations

## Methodology

1. Downloaded the Java source code from CyLab Academy.
2. Identified the `passwordToIntArray()` method.
3. Analyzed how four ASCII bytes are packed into one integer.
4. Identified the eight expected integer values.
5. Converted each integer back into four ASCII characters.
6. Combined all eight groups to reconstruct the password.
7. Verified the recovered flag using the Java program.

## What I Learned

- How ASCII characters are represented as bytes.
- How four bytes can be packed into a 32-bit integer.
- How left shift (`<<`) moves bits into specific positions.
- How bitwise OR (`|`) combines bit patterns.
- How to reverse integer packing to recover strings.
- How source-code analysis helps solve reverse-engineering challenges.

**Disclaimer:** This challenge was solved in an authorized educational CTF environment.
