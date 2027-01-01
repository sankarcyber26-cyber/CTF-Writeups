# 08 - Packets Primer

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2022  
**Author:** LT 'syreal' Jones

## Challenge Description

The challenge provides a packet capture file (`.pcap`) containing network traffic.

The objective is to analyze the captured packets using network analysis tools and recover the hidden flag.

## Objective

Download and inspect the packet capture file to identify the flag within the network traffic.

## Tools Used

- Kali Linux
- Wget
- Wireshark
- `strings`
- `grep`
- `tr`

## Solution Methodology

### Step 1: Download the Packet Capture

Download the provided PCAP file:

```bash
wget -O network-dump.flag.pcap "https://challenge-files.cylabacademy.net/library/1a523d61082f1fda5bf3319505bc6bea6ae193ddbe4324c85f235c1b6327373b/network-dump.flag.pcap"
```

### Step 2: Identify the File Type

```bash
file network-dump.flag.pcap
```

This confirms that the downloaded file is a packet capture.

### Step 3: Extract Readable Strings

Use the `strings` command to extract printable text from the packet capture:

```bash
strings network-dump.flag.pcap
```

This helps identify readable data transmitted through the captured network traffic.

### Step 4: Search for the Flag Pattern

Search the extracted strings for the flag prefix:

```bash
strings network-dump.flag.pcap | grep -E 'a c a d e m y|p i c o'
```

The challenge data contains characters separated by spaces.

### Step 5: Remove the Spaces

Use `tr` to remove spaces from the extracted result:

```bash
strings network-dump.flag.pcap | grep -E 'a c a d e m y|p i c o' | tr -d ' '
```

This reconstructs the readable flag.

## Flag

```text
academy{p4ck37_5h4rk_1c872e64}
```

## Key Learning

- Understanding packet capture files (PCAP).
- Learning basic network forensics.
- Understanding how packet captures store network traffic.
- Extracting readable information using `strings`.
- Searching packet data using `grep`.
- Reconstructing text by removing unnecessary spaces using `tr`.
- Understanding how sensitive information can appear in captured network traffic.

## Conclusion

This challenge demonstrates how packet captures can contain readable information that can be recovered through network forensic analysis.

By inspecting the captured traffic and extracting printable strings, the hidden flag was recovered.

**Status:** Solved
