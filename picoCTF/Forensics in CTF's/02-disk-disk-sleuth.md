# 02 - Disk, disk, sleuth!

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2021  
**Author:** syreal

## Challenge Description

The challenge provides a compressed Alpine Linux disk image.

The objective is to use `srch_strings` from The Sleuth Kit to search the raw disk image and recover the hidden flag.

## Objective

Extract the disk image and search for the hidden flag using forensic string analysis.

## Tools Used

- Kali Linux
- Wget
- Gzip
- Sleuth Kit (`srch_strings`)
- Grep

## Solution Methodology

### Step 1: Download the Disk Image

Download the compressed disk image:

```bash
wget -O dds1-alpine.flag.img.gz "https://challenge-files.cylabacademy.net/library/cb4d1ac86836c86e1ea16a4be1d8cf72c0465c6edcc0ab886728040a28dd7966/dds1-alpine.flag.img.gz"
```

### Step 2: Extract the Disk Image

The downloaded file is compressed using Gzip.

Extract it while keeping the original archive:

```bash
gunzip -k dds1-alpine.flag.img.gz
```

This creates the raw disk image:

`dds1-alpine.flag.img`

### Step 3: Search for the Flag

Use the Sleuth Kit `srch_strings` utility to extract printable strings from the raw disk image.

```bash
srch_strings dds1-alpine.flag.img | grep -F 'academy{'
```

Alternatively, use the standard Linux `strings` command:

```bash
strings dds1-alpine.flag.img | grep -F 'academy{'
```

### Step 4: Understand the Result

The `srch_strings` utility scans the raw disk image for sequences of printable characters.

The command searches the extracted strings for the flag prefix:

`academy{`

The flag appears directly in the extracted output.

No filesystem mounting or partition extraction is necessary for this challenge.

## Flag

```text
academy{f0r3ns1c4t0r_n30phyt3_85ec725c}
```

## Key Learning

- Understanding disk images in digital forensics.
- Extracting compressed forensic evidence.
- Using `srch_strings` to inspect raw disk images.
- Searching binary files for printable strings.
- Using `grep` to filter specific patterns.
- Understanding why raw string extraction can reveal information without mounting a filesystem.

## Conclusion

This challenge demonstrates how useful string extraction can be during initial disk-forensics investigation.

Using `srch_strings` and `grep`, the hidden flag was recovered directly from the raw disk image without needing to mount or manually browse the filesystem.

**Status:** Solved
