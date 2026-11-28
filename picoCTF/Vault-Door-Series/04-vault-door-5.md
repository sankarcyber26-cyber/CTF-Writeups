# Vault Door 5 — Base64 & URL Encoding

## Challenge Information

- **Challenge:** Vault Door 5
- **Category:** Reverse Engineering
- **Difficulty:** Medium
- **Platform:** CyLab Academy
- **Challenge Number:** 04

## Objective

Recover the vault password by reversing two encoding layers: Base64 encoding and URL encoding.

## Source Code Analysis

The program uses two encoding methods:

### Base64 Encoding

```java
public String base64Encode(byte[] input) {
    return Base64.getEncoder().encodeToString(input);
}
```

This converts input bytes into a Base64 string.

### URL Encoding

```java
public String urlEncode(byte[] input) {
    StringBuffer buf = new StringBuffer();
    for (int i = 0; i < input.length; i++) {
        buf.append(String.format("%%%2x", input[i]));
    }
    return buf.toString();
}
```

This converts each byte into a percent-encoded representation.

## Encoding Process

The password is encoded in two layers:

```text
Original Password
       |
       v
URL Encoding
       |
       v
Base64 Encoding
       |
       v
Expected Encoded String
```

To recover the password, reverse these operations in the opposite order.

## Step 1 — Identify the Expected Base64 String

The source code contains:

```java
String expected = "JTYzJTMwJTZlJTc2JTMzJTcyJTc0JTMxJTZlJTY3JTVm"
               + "JTY2JTcyJTMwJTZkJTVmJTYyJTYxJTM1JTY1JTVmJTM2"
               + "JTM0JTVmJTY1JTMzJTM0JTMwJTYzJTMzJTY1JTY0";
```

Combining the strings gives the complete Base64-encoded value.

## Step 2 — Base64 Decode

Decoding the expected string gives:

```text
%63%30%6e%76%33%72%74%31%6e%67%5f%66%72%30%6d%5f%62%61%35%65%5f%36%34%5f%65%33%34%30%63%33%65%64
```

This is the URL-encoded password.

## Step 3 — URL Decode

Percent-encoded values represent characters using hexadecimal numbers.

Examples:

| Encoded | Character |
|---|---|
| `%63` | c |
| `%30` | 0 |
| `%6e` | n |
| `%76` | v |
| `%33` | 3 |
| `%5f` | _ |

After decoding the entire string:

```text
c0nv3rt1ng_fr0m_ba5e_64_e340c3ed
```

## Recovered Password

```text
c0nv3rt1ng_fr0m_ba5e_64_e340c3ed
```

## Flag

```text
academy{c0nv3rt1ng_fr0m_ba5e_64_e340c3ed}
```

## Verification

Compile the Java program:

```bash
javac VaultDoor5.java
```

Run the program:

```bash
java VaultDoor5
```

Enter the recovered flag:

```text
academy{c0nv3rt1ng_fr0m_ba5e_64_e340c3ed}
```

Expected result:

```text
Access granted.
```

## Tools Used

- Kali Linux
- Terminal
- Java
- Base64 decoding
- URL/percent decoding

## What I Learned

- Base64 is an encoding scheme, not encryption.
- URL encoding represents characters using percent notation.
- Multiple encoding layers can be reversed in reverse order.
- Source code analysis can reveal the password verification logic.
- Understanding encoding methods helps solve reverse-engineering challenges.

## Methodology

1. Downloaded the Java source code from the authorized CTF platform.
2. Identified the Base64 and URL encoding functions.
3. Extracted the expected encoded string.
4. Decoded Base64 to recover the URL-encoded data.
5. URL-decoded the result to recover the password.
6. Reconstructed the flag and verified it using the Java program.

**Disclaimer:** Solved in an authorized educational CTF environment.
