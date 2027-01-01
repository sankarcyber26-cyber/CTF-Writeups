# 12 - Glory of the Garden

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Easy  
**Original Challenge:** picoCTF 2019  
**Author:** jedavis / Danny

## Challenge Description

The challenge provides a JPEG image named `garden.jpg`.

The objective is to investigate the image and discover hidden information that is not immediately visible when viewing the picture.

## Objective

Analyze the JPEG file and recover the hidden flag appended to the image.

## Tools Used

- Kali Linux
- Wget
- Linux `file` command
- `strings`
- `tail`
- `xxd`

## Solution Methodology

### Step 1: Download the Image

Download the provided JPEG image:

```bash
wget -O garden.jpg "https://challenge-files.cylabacademy.net/library/0b84012e7d505751ee79c0407057962df7324463d7f8495cb79f5fb2dd998d7d/garden.jpg"
```

### Step 2: Identify the File Type

Use the `file` command:

```bash
file garden.jpg
```

Output:

```text
JPEG image data, JFIF standard 1.01,
baseline, precision 8, 2999x2249,
components 3
```

This confirms that the downloaded file is a JPEG image.

### Step 3: Search for Hidden Text

Use the `strings` command to extract readable text:

```bash
strings -n 8 garden.jpg
```

Search specifically for the flag:

```bash
strings -a garden.jpg | grep -E 'academy\{|picoCTF\{'
```

The output reveals:

```text
Here is a flag: academy{more_than_m33ts_the_3y36affdad8}
```

### Step 4: Inspect the End of the File

Use `tail` to examine the last 150 bytes:

```bash
tail -c 150 garden.jpg
```

For hexadecimal inspection:

```bash
tail -c 160 garden.jpg | xxd -g 1
```

The hex output shows the JPEG End of Image marker:

`FF D9`

Additional readable text appears after this marker:

`Here is a flag:`

This confirms that hidden text was appended after the JPEG image data.

## Flag

```text
academy{more_than_m33ts_the_3y36affdad8}
```

## Key Learning

- Understanding JPEG file structure.
- Understanding hidden data appended to files.
- Using `strings` to extract readable text from binary files.
- Inspecting file contents with `tail`.
- Using `xxd` for hexadecimal analysis.
- Recognizing the JPEG End of Image marker (`FF D9`).
- Understanding file-format based digital forensics.

## Conclusion

This challenge demonstrates that a file may contain additional information beyond its visible content.

By using `strings` to search for readable data and `xxd` to inspect the end of the JPEG file, the hidden flag was successfully recovered.

**Status:** Solved — flag extracted from the actual downloaded JPEG file.
