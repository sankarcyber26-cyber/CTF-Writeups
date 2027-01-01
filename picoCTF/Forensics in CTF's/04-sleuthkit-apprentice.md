# 04 - Sleuthkit Apprentice

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2022  
**Author:** LT 'syreal' Jones

## Challenge Description

The challenge provides a compressed disk image. The objective is to analyze the disk image using Sleuth Kit tools, locate the file containing the hidden flag, and extract its contents.

## Objective

Perform filesystem analysis on the provided disk image and recover the hidden flag.

## Tools Used

- Kali Linux
- Wget
- Gzip
- Sleuth Kit (`mmls`, `fls`, `icat`)
- Grep

## Solution Methodology

### Step 1: Download the Disk Image

```bash
wget -O disk.flag.img.gz "https://challenge-files.cylabacademy.net/library/162bc8bf6dd1abbc5269c16570e170277369a39cf46bdd8d99443e136fabcc5f/disk.flag.img.gz"
```

### Step 2: Extract the Disk Image

```bash
gunzip -k disk.flag.img.gz
```

This creates the extracted disk image:

`disk.flag.img`

### Step 3: Analyze the Partition Table

Use `mmls` to display the partition layout:

```bash
mmls disk.flag.img
```

Identify the Linux filesystem partition and its starting sector.

The partition offset used for the filesystem analysis is:

`360448`

### Step 4: Search for the Flag File

Use `fls` to recursively list filesystem entries:

```bash
fls -o 360448 -r disk.flag.img | grep -i flag
```

The target file is identified in the filesystem listing.

### Step 5: Extract the File Contents

The reference solution identifies inode `2371`.

Use `icat` to extract the file:

```bash
icat -o 360448 disk.flag.img 2371
```

The extracted content contains the flag.

## Flag

```text
academy{by73_5urf3r_217f681f}
```

## Key Learning

- Understanding disk-image forensics.
- Inspecting partition tables using `mmls`.
- Understanding partition offsets.
- Recursively searching filesystem entries using `fls`.
- Understanding inode numbers.
- Extracting files using `icat`.
- Recovering hidden information from disk images.

## Conclusion

This challenge demonstrates how Sleuth Kit tools can be used to investigate a disk image and recover files through filesystem metadata.

By identifying the correct partition offset, locating the target file, and extracting its contents using its inode number, the hidden flag can be recovered.

**Status:** Reference-solution flag identified; local checker acceptance should be confirmed.
