# 09 - Wireshark doo dooo do doo...

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2021  
**Author:** Dylan

## Challenge Description

The challenge provides a packet capture file named `shark1.pcapng`.

The objective is to analyze the captured network traffic using Wireshark or TShark, identify the stream containing hidden information, and decode the message to recover the flag.

## Objective

Inspect the packet capture, identify the encoded message, and recover the flag using the appropriate decoding technique.

## Tools Used

- Kali Linux
- Wget
- Wireshark
- TShark
- Linux `tr` command

## Solution Methodology

### Step 1: Download the PCAPNG File

```bash
wget -O shark1.pcapng "https://challenge-files.cylabacademy.net/library/883849551666a765cd24608e055e165493c49b8e0e07289c311a5fe231a63f36/shark1.pcapng"
```

### Step 2: Inspect the Packet Capture

Use TShark to inspect the captured network traffic.

```bash
tshark -r shark1.pcapng
```

The packet capture contains multiple network streams that can be investigated to locate the hidden message.

### Step 3: Follow TCP Stream 5

Use the following command to inspect TCP stream number 5:

```bash
tshark -r shark1.pcapng -q -z follow,tcp,ascii,5
```

The stream contains an encoded message:

```text
Gur synt vf npnqrzl{c33xno00_1_f33_h_qrnqorrs}
```

### Step 4: Identify the Encoding

The text is encoded using ROT13.

ROT13 is a simple substitution cipher that rotates each alphabetic character by 13 positions.

For example:

- A becomes N
- B becomes O
- N becomes A
- O becomes B

### Step 5: Decode the Message

Use the Linux `tr` command to decode ROT13:

```bash
echo "Gur synt vf npnqrzl{c33xno00_1_f33_h_qrnqorrs}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

The decoded message reveals the hidden flag.

## Flag

```text
academy{p33xno00_1_f33_h_deadbeef}
```

## Key Learning

- Understanding PCAPNG files.
- Performing basic network traffic analysis.
- Following TCP streams using TShark.
- Identifying encoded messages in network traffic.
- Understanding ROT13 encoding.
- Decoding text using Linux command-line utilities.

## Conclusion

This challenge demonstrates how network packet captures can contain encoded messages hidden inside TCP streams.

By identifying the correct TCP stream and applying ROT13 decoding, the hidden flag can be recovered.

**Status:** Flag candidate recovered; CyLab checker acceptance pending confirmation.
