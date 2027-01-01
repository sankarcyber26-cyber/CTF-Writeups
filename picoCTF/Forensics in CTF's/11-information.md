# 11 - Information

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Easy  
**Original Challenge:** picoCTF 2021  
**Author:** Susie

## Challenge Description

The challenge provides a JPEG image named `cat.jpg`.

The objective is to inspect the file and discover information hidden in its metadata.

## Objective

Analyze the JPEG metadata, identify the suspicious encoded value, decode it, and recover the hidden flag.

## Tools Used

- Kali Linux
- Wget
- ExifTool
- Base64

## Solution Methodology

### Step 1: Download the Image

```bash
wget -O cat.jpg "https://challenge-files.cylabacademy.net/library/c585b4adbdaa06f409db7bf5012c2e58e9aab24669764a5f1cf0f9ce0d60dcfd/cat.jpg"
```

### Step 2: Identify the File Type

```bash
file cat.jpg
```

This confirms that the downloaded file is a JPEG image.

### Step 3: Inspect Image Metadata

Use ExifTool to examine the image metadata:

```bash
exiftool cat.jpg
```

The output contains several metadata fields.

One suspicious field is:

`License`

Its value looks like an encoded string rather than normal license information.

### Step 4: Extract the License Field

```bash
exiftool -s3 -License cat.jpg
```

This displays only the License metadata value.

### Step 5: Decode the Base64 String

Use Base64 decoding:

```bash
exiftool -s3 -License cat.jpg | base64 -d
```

The decoded content reveals the hidden flag.

## Flag

```text
academy{the_m3tadata_1s_modified}
```

## Key Learning

- Understanding digital image forensics.
- Understanding EXIF and XMP metadata.
- Using ExifTool to inspect image metadata.
- Identifying suspicious metadata values.
- Understanding Base64 encoding and decoding.
- Recovering hidden information without modifying the original image.

## Conclusion

This challenge demonstrates that files can contain hidden information inside their metadata.

By examining the JPEG metadata with ExifTool and decoding the suspicious License field using Base64, the hidden flag can be recovered.

**Status:** Flag candidate identified; CyLab submission acceptance pending confirmation.
