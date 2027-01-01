# 05 - Extensions

**Platform:** CyLab Academy  
**Category:** Forensics  
**Difficulty:** Medium  
**Original Challenge:** picoCTF 2019  
**Author:** Sanjay C / Danny

## Challenge Description

The challenge provides a file named `flag.txt`.

Although the file has a `.txt` extension, its actual content is not ordinary text. The objective is to identify the real file format and recover the hidden flag.

## Objective

Identify the actual file type, open it using the appropriate application, and retrieve the flag.

## Tools Used

- Kali Linux
- Wget
- Linux `file` command
- Linux `mv` command
- Image Viewer

## Solution Methodology

### Step 1: Download the File

```bash
wget -O flag.txt "https://challenge-files.cylabacademy.net/library/a5d365fedad883763fb28c78e25a1765220bef6501848c84f2a7a7adf74d83cd/flag.txt"
```

### Step 2: Identify the Actual File Type

Use the Linux `file` command:

```bash
file flag.txt
```

The output identifies the file as a PNG image, even though its extension is `.txt`.

This demonstrates that a file's actual format is determined by its content and file signature, not merely its extension.

### Step 3: Rename the File

Change the extension from `.txt` to `.png`:

```bash
mv flag.txt flag.png
```

### Step 4: Open the Image

Use the image viewer:

```bash
xdg-open flag.png
```

The image displays the hidden flag.

## Flag

```text
academy{now_you_know_about_extensions}
```

## Key Learning

- Understanding file extensions and actual file formats.
- Identifying file types using the Linux `file` command.
- Understanding file signatures (magic bytes).
- Recognizing PNG image files.
- Renaming files using the `mv` command.
- Understanding why file extensions cannot always be trusted during forensic investigations.

## Conclusion

This challenge demonstrates that changing a file extension does not change its actual content or format.

Using the `file` command, the real PNG format was identified, and the image was opened to recover the hidden flag.

**Status:** Solved
