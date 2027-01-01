# 01 - Sleuthkit Intro

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2022  
**Author:** LT 'syreal' Jones

## Challenge Description

The challenge provides a compressed disk image. The objective is to analyze its partition layout using the Sleuth Kit tool `mmls` and identify the size of the Linux partition.

The partition size must then be submitted to a remote checker service to obtain the flag.

## Objective

Find the size of the Linux partition in sectors and submit the correct value to the checker.

## Tools Used

- Kali Linux
- Wget
- Gzip
- The Sleuth Kit (`mmls`)
- Netcat (`nc`)

## Solution Methodology

### Step 1: Download the Disk Image

Download the compressed disk image:

```bash
wget -O disk.img.gz "https://challenge-files.cylabacademy.net/library/d8718cbbc14dcd9f9aad532a51d7a01b00e1715ca3b1d654dfef687d0b15cbf5/disk.img.gz"
```

### Step 2: Extract the Disk Image

The downloaded file is compressed using Gzip.

Extract it while keeping the original archive:

```bash
gunzip -k disk.img.gz
```

This creates the raw disk image:

`disk.img`

### Step 3: Analyze the Partition Layout

Use `mmls` to display the disk partition layout:

```bash
mmls disk.img
```

The relevant output is:

```text
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

Slot      Start        End          Length       Description
000: Meta 0000000000   0000000000   0000000001  Primary Table (#0)
001:      0000000000   0000002047   0000002048  Unallocated
002: 000:000 0000002048 0000204799 0000202752  Linux (0x83)
```

### Step 4: Identify the Linux Partition Size

The `mmls` output contains four important columns:

- **Start:** Beginning sector of the partition.
- **End:** Last sector of the partition.
- **Length:** Total partition size in sectors.
- **Description:** Identifies the partition type.

The Linux partition is identified by:

`Linux (0x83)`

Its Length value is:

`202752`

This is the required answer. The checker expects the number of sectors, not bytes.

### Step 5: Connect to the Checker

Connect to the remote checker:

```bash
nc xebec.cylabacademy.net 39739
```

When prompted for the Linux partition size, enter:

```text
202752
```

The checker confirms the answer and returns the flag.

## Flag

```text
academy{mm15_f7w!}
```

## Key Learning

- Understanding disk images and partitions.
- Working with compressed forensic evidence.
- Using the Sleuth Kit `mmls` command.
- Identifying Linux partitions using partition type `0x83`.
- Understanding partition start, end, and length values.
- Measuring partition sizes in sectors.
- Using Netcat to interact with remote CTF checkers.

## Conclusion

This challenge introduced the basics of disk forensics using the Sleuth Kit.

The `mmls` tool made it possible to inspect the partition table and identify the Linux partition size without mounting the filesystem.

**Status:** Solved
