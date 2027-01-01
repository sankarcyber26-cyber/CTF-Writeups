# 03 - Disk, disk, sleuth! II

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2021  
**Author:** syreal

## Challenge Description

The challenge provides a compressed Alpine Linux disk image.

The only known information is that the file containing the flag is named:

`down-at-the-bottom.txt`

The objective is to inspect the disk image, locate the target file using Sleuth Kit tools, extract its contents, and reconstruct the hidden flag.

## Objective

Find `down-at-the-bottom.txt` inside the disk image and recover the flag.

## Tools Used

- Kali Linux
- Wget
- Gzip
- Sleuth Kit (`mmls`, `fls`, `icat`)
- Terminal

## Solution Methodology

### Step 1: Download the Disk Image

```bash
wget -O dds2-alpine.flag.img.gz "https://challenge-files.cylabacademy.net/library/1ad46cf0cde486d380800280d3b5008df7b7e68cf728942585d570098f1aef5f/dds2-alpine.flag.img.gz"
```

### Step 2: Extract the Disk Image

```bash
gunzip -k dds2-alpine.flag.img.gz
```

The extracted disk image is:

`dds2-alpine.flag.img`

### Step 3: Analyze the Partition Table

```bash
mmls dds2-alpine.flag.img
```

The Linux partition starts at sector:

`2048`

This offset is required when accessing the filesystem using Sleuth Kit tools.

### Step 4: Locate the Target File

Use `fls` to recursively search the filesystem:

```bash
fls -o 2048 -r dds2-alpine.flag.img | grep -F "down-at-the-bottom.txt"
```

The target file was identified with inode:

`18291`

### Step 5: Extract the File Contents

Use `icat` to extract the contents using the inode number:

```bash
icat -o 2048 dds2-alpine.flag.img 18291
```

### Step 6: Decode the ASCII Art

The extracted file contained the flag in ASCII-art format.

Each character was enclosed in parentheses.

The characters were read from left to right and top to bottom.

**Extracted rows:**

First row:

`academy{f0r3n`

Second row:

`s1c4t0r_n0v1c`

Third row:

`3_b4f4c86e}`

Combining all three rows reconstructs the complete flag.

## Flag

```text
academy{f0r3ns1c4t0r_n0v1c3_b4f4c86e}
```

## Key Learning

- Understanding disk-image forensics.
- Inspecting partition tables using `mmls`.
- Locating files using `fls`.
- Understanding filesystem inode numbers.
- Extracting file contents using `icat`.
- Analyzing ASCII-art data.
- Reconstructing hidden information from extracted forensic evidence.

## Conclusion

This challenge demonstrates how a file can be hidden inside a disk image and recovered through filesystem analysis.

By identifying the Linux partition, locating the target file through its inode, and extracting its contents, the hidden flag was successfully reconstructed.

**Status:** Solved — flag extracted and reconstructed from the disk image.
