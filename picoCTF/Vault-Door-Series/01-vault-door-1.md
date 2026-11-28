# Vault Door 1

## Challenge Information
- **Platform:** CyLab Academy
- **Original Challenge:** picoCTF 2019
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Language:** Java

## Objective
Recover the hidden password by analyzing the Java source code. The program validates the password by checking individual characters at specific indexes using the `charAt()` method.

## Source Code
[VaultDoor1.java](https://challenge-files.cylabacademy.net/library/7ff7ce9573f5e92a7652cfc30195172dbf0305f2baa7b14dd3206365cbc83750/VaultDoor1.java)

## 1. Understanding charAt()

Java's `charAt()` method returns a character at a specified index in a string.

Example:

```java
String text = "hello";

text.charAt(0); // h
text.charAt(1); // e
text.charAt(2); // l
```

Java indexing starts at `0`, not `1`.

| Index | Character |
|---:|:---:|
| 0 | h |
| 1 | e |
| 2 | l |
| 3 | l |
| 4 | o |

## 2. Source Code Analysis

The source code contains password validation conditions:

```java
password.length() == 32 &&
password.charAt(0) == 'd' &&
password.charAt(29) == 'e' &&
password.charAt(4) == 'r' &&
password.charAt(2) == '5'
```

Each condition reveals a character and its position in the password.

- `password.length() == 32` — password must be 32 characters long.
- `password.charAt(0) == 'd'` — character at index 0 is `d`.
- `password.charAt(29) == 'e'` — character at index 29 is `e`.
- `password.charAt(4) == 'r'` — character at index 4 is `r`.
- `password.charAt(2) == '5'` — character at index 2 is `5`.

The conditions are not written in password order, so the indexes must be used to reconstruct the complete password.

## 3. Character Mapping

| Index | Character |
|---:|:---:|
| 0 | d |
| 1 | 3 |
| 2 | 5 |
| 3 | c |
| 4 | r |
| 5 | 4 |
| 6 | m |
| 7 | b |
| 8 | l |
| 9 | 3 |
| 10 | _ |
| 11 | t |
| 12 | H |
| 13 | 3 |
| 14 | _ |
| 15 | c |
| 16 | H |
| 17 | 4 |
| 18 | r |
| 19 | 4 |
| 20 | c |
| 21 | T |
| 22 | 3 |
| 23 | r |
| 24 | 5 |
| 25 | _ |
| 26 | d |
| 27 | 6 |
| 28 | 6 |
| 29 | e |
| 30 | 4 |
| 31 | 2 |

## 4. Recovered Password

By arranging all characters from index 0 to 31:

```text
d35cr4mbl3_tH3_cH4r4cT3r5_d66e42
```

## 5. Flag

```text
academy{d35cr4mbl3_tH3_cH4r4cT3r5_d66e42}
```

## 6. Methodology

1. Downloaded the challenge source code.
2. Read the `checkPassword()` method.
3. Identified all `charAt()` comparisons.
4. Extracted characters and indexes.
5. Arranged characters in ascending index order.
6. Reconstructed the password.
7. Added the academy flag format.

## 7. What I Learned

- Java strings use zero-based indexing.
- `charAt(index)` retrieves a character at a specific position.
- Source code analysis is an important reverse-engineering skill.
- Passwords hidden through character comparisons can be reconstructed.
- Hardcoding passwords in source code is insecure.
- Obfuscating password checks does not protect the password.

## 8. Tools Used

- Kali Linux
- Java source code
- Source code analysis

## 9. Security Lesson

A password must not be exposed in source code. Splitting a password into individual character comparisons does not provide security because anyone who analyzes the code can reconstruct the complete password.

Authentication and secret management must be implemented securely.

## Disclaimer

This challenge was completed in an authorized cybersecurity learning environment for educational purposes.
