# 10 - Trivial Flag Transfer Protocol

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2021  
**Author:** Danny

## Challenge Description

The challenge provides a TFTP packet capture file (`tftp.pcapng`).

The objective is to analyze the captured network traffic, recover files transferred using TFTP, inspect the extracted files, and retrieve the hidden flag.

## Objective

Recover the files transferred through TFTP and use forensic analysis techniques to extract the hidden flag.

## Tools Used

- Kali Linux
- Wget
- Wireshark
- TShark
- Steghide
- Linux `tr` command
- `dpkg-deb`

## Solution Methodology

### Step 1: Download the PCAPNG File

```bash
wget -O tftp.pcapng "https://challenge-files.cylabacademy.net/library/c867f9c01ef11f33b38ca48b413b5b9b3067891682c49225c0cc97c32bcb4082/tftp.pcapng"
```

### Step 2: Export TFTP Objects

Create a directory for the recovered files:

```bash
mkdir -p tftp_files
```

Export transferred files from the packet capture:

```bash
tshark -r tftp.pcapng -q --export-objects tftp,tftp_files
```

List the recovered files:

```bash
ls -lh tftp_files/
```

### Step 3: Decode the Instructions

Navigate into the extracted directory:

```bash
cd tftp_files
```

Decode the instructions using ROT13:

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < instructions.txt
```

### Step 4: Decode the Plan

Decode the `plan` file:

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < plan
```

The decoded instructions reveal the passphrase:

`DUEDILIGENCE`

### Step 5: Inspect the Debian Package

Inspect the provided Debian package:

```bash
dpkg-deb --info program.deb
```

The package is associated with Steghide, a tool used for steganography.

### Step 6: Extract Hidden Data from the Image

Install Steghide if it is not already available:

```bash
sudo apt install steghide
```

Use the recovered passphrase to extract hidden data from the image:

```bash
steghide extract -sf picture3.bmp -p DUEDILIGENCE
```

### Step 7: Read the Extracted Flag

```bash
cat flag.txt
```

The extracted text reveals the challenge flag.

## Flag

```text
academy{h1dd3n_1n_pLa1n_51GHT_18375919}
```

## Key Learning

- Understanding TFTP (Trivial File Transfer Protocol).
- Analyzing PCAPNG network captures.
- Exporting transferred files using TShark.
- Understanding ROT13 encoding.
- Inspecting Debian packages.
- Learning image steganography.
- Using Steghide to extract hidden data.
- Understanding password-protected information hidden inside images.

## Conclusion

This challenge demonstrates how network traffic can reveal files transferred through TFTP.

By exporting the transferred objects, decoding the provided instructions, identifying the Steghide passphrase, and extracting the hidden image data, the flag was successfully recovered.

**Status:** Solved
