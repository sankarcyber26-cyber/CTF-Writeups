# Vault Door 3

## Challenge Information

- **Platform:** CyLab Academy
- **Original Challenge:** picoCTF 2019
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Language:** Java
- **Topics:** For-loops, Character Arrays, Index Mapping, Reverse Engineering

## Objective

Recover the hidden password by analyzing how Java `for` loops rearrange characters into a character buffer.

The program takes the input password, rearranges its characters using different loops, and compares the resulting string with a hardcoded value.

---

## 1. Source Code

[VaultDoor3.java](https://challenge-files.cylabacademy.net/library/2142576c74296209b8a72720ae1c3c1a408fb11d9c2dc07ee8613febf6252834/VaultDoor3.java)

The password validation function uses four loops:

```java
char[] buffer = new char[32];
int i;

for (i=0; i<8; i++) {
    buffer[i] = password.charAt(i);
}

for (; i<16; i++) {
    buffer[i] = password.charAt(23-i);
}

for (; i<32; i+=2) {
    buffer[i] = password.charAt(46-i);
}

for (i=31; i>=17; i-=2) {
    buffer[i] = password.charAt(i);
}

String s = new String(buffer);

return s.equals("jU5t_a_sna_3lpm16g84d_u_4_m7rc42");
```

---

## 2. Understanding Character Buffers

A character array stores characters at specific indexes.

Example:

```java
char[] buffer = new char[5];

buffer[0] = 'H';
buffer[1] = 'e';
buffer[2] = 'l';
buffer[3] = 'l';
buffer[4] = 'o';
```

The resulting string is:

```text
Hello
```

In this challenge, the buffer contains 32 characters. The loops rearrange the original password characters before comparing the final string.

---

## 3. Loop 1 — Direct Copy

```java
for (i=0; i<8; i++) {
    buffer[i] = password.charAt(i);
}
```

### Explanation

The first eight characters are copied directly.

| Buffer Index | Password Index |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |

No rearrangement occurs in this loop.

---

## 4. Loop 2 — Reverse Index Mapping

```java
for (; i<16; i++) {
    buffer[i] = password.charAt(23-i);
}
```

### Explanation

The loop continues from `i = 8` until `i = 15`.

The password index is calculated using:

```text
password index = 23 - buffer index
```

### Mapping Table

| Buffer Index | Password Index |
|---:|---:|
| 8 | 15 |
| 9 | 14 |
| 10 | 13 |
| 11 | 12 |
| 12 | 11 |
| 13 | 10 |
| 14 | 9 |
| 15 | 8 |

Characters from password indexes 8–15 are copied in reverse order.

---

## 5. Loop 3 — Even Index Mapping

```java
for (; i<32; i+=2) {
    buffer[i] = password.charAt(46-i);
}
```

### Explanation

The loop begins at `i = 16` and increases by 2.

Only even buffer indexes are filled.

The password index is calculated using:

```text
password index = 46 - buffer index
```

### Mapping Table

| Buffer Index | Password Index |
|---:|---:|
| 16 | 30 |
| 18 | 28 |
| 20 | 26 |
| 22 | 24 |
| 24 | 22 |
| 26 | 20 |
| 28 | 18 |
| 30 | 16 |

This loop rearranges characters from the second half of the password.

---

## 6. Loop 4 — Odd Index Direct Copy

```java
for (i=31; i>=17; i-=2) {
    buffer[i] = password.charAt(i);
}
```

### Explanation

This loop starts at index 31 and decreases by 2.

Only odd indexes are filled.

The password index and buffer index are the same.

### Mapping Table

| Buffer Index | Password Index |
|---:|---:|
| 31 | 31 |
| 29 | 29 |
| 27 | 27 |
| 25 | 25 |
| 23 | 23 |
| 21 | 21 |
| 19 | 19 |
| 17 | 17 |

These characters are copied directly without rearrangement.

---

## 7. Reverse Engineering Method

The final comparison string is:

```text
jU5t_a_sna_3lpm16g84d_u_4_m7rc42
```

The program compares the rearranged buffer with this string.

To recover the password:

1. Identify each loop.
2. Determine the buffer index written by the loop.
3. Calculate the original password index.
4. Use the final comparison string to identify the character at the buffer index.
5. Place that character at the corresponding original password index.
6. Repeat until all 32 password characters are recovered.

---

## 8. Recovered Password

```text
jU5t_a_s1mpl3_an4gr4m_4_u_d78c62
```

## 9. Flag

```text
academy{jU5t_a_s1mpl3_an4gr4m_4_u_d78c62}
```

---

## 10. Methodology

1. Downloaded the Java source code.
2. Analyzed the `checkPassword()` function.
3. Identified the character buffer.
4. Analyzed all four `for` loops.
5. Created index mapping tables.
6. Reversed the character rearrangement.
7. Reconstructed the original password.
8. Added the academy flag format.

---

## 11. What I Learned

- Java character arrays store characters using indexes.
- For-loops can rearrange strings.
- Incrementing by 2 processes only even or odd indexes.
- Mathematical index transformations can hide password characters.
- Reverse engineering requires understanding the program's data flow.
- A hardcoded comparison string can be reversed to recover the original password.

---

## 12. Tools Used

- Kali Linux
- wget
- Terminal
- Java source code analysis
- Manual index mapping

---

## 13. Security Lesson

Obfuscating a password by rearranging its characters does not provide real security.

If the validation logic and comparison string are exposed, the transformation can be reversed to recover the original password.

Sensitive authentication information must not be exposed in client-side source code.

---

## Disclaimer

This challenge was completed in an authorized cybersecurity learning environment for educational purposes.

