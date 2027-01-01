# 07 - What Lies Within

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2019  
**Author:** Julio / Danny

## Challenge Description

The challenge provides a PNG image named `buildings.png`.

The objective is to investigate the image and retrieve the hidden flag using image steganography techniques.

## Objective

Analyze the PNG image and extract the flag hidden inside its pixel data.

## Tools Used

- Kali Linux
- Wget
- `file`
- `zsteg`
- Grep

## Solution Methodology

### Step 1: Download the Image

```bash
wget -O buildings.png "https://challenge-files.cylabacademy.net/library/5235bfccd8f3cc2d059ee828f774846542f28f7ec66cb4f0c6ceb536c38026d4/buildings.png"
```

### Step 2: Identify the Image File

```bash
file buildings.png
```

This command identifies the actual image format and its properties.

### Step 3: Analyze the Image Using zsteg

```bash
zsteg -a buildings.png
```

The `zsteg` tool checks different bit planes and color-channel combinations for hidden information.

The analysis focuses on Least Significant Bit (LSB) steganography.

### Step 4: Search for the Hidden Flag

```bash
zsteg -a buildings.png | grep -E 'academy\{|picoCTF\{'
```

The extracted data can reveal text embedded inside the image's pixel values.

The relevant concept is:

**LSB (Least Significant Bit) Steganography**

Information is hidden by modifying the least significant bits of image pixel values. These changes are often difficult to notice visually.

## Flag

```text
academy{h1d1ng_1n_th3_b1t5}
```

## Key Learning

- Understanding image steganography.
- Learning about Least Significant Bit (LSB) techniques.
- Understanding PNG color channels.
- Using `zsteg` to inspect hidden image data.
- Extracting embedded information from PNG images.
- Understanding how digital images can carry hidden messages.

## Conclusion

This challenge demonstrates how information can be hidden inside image pixel data without making obvious visual changes.

Using `zsteg`, different image channels and bit planes can be analyzed to discover hidden information.

**Status:** Flag candidate identified; CyLab checker acceptance pending.
