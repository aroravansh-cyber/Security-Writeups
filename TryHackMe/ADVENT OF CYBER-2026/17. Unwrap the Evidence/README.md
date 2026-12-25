# Unwrap the Evidence — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Digital%20Forensics-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 17
- **Room:** Unwrap the Evidence
- **OS:** Linux (Lab Machine)
- **Category:** Digital Forensics & File Recovery
- **Tools:** `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, `unzip`

## Enumeration & Investigation

- Started the AttackBox and lab machine.
- Navigated to the Desktop directory and located the evidence file named `grid_dump`.
- Used the `file` command to identify the file format.
- Examined the file's hexadecimal contents using `xxd`.
- Identified a corrupted JPEG file signature.
- Restored the original JPEG magic bytes.
- Examined EXIF metadata to recover the original timestamp.
- Extracted GPS coordinates from the image metadata.
- Identified the geographical location associated with the coordinates.
- Used `strings` to search for readable information hidden inside the image.
- Used `binwalk` to identify an embedded ZIP archive.
- Recovered the password-protected archive and extracted the hidden note.
- Analysed the recovered information to identify the operation name, C2 address, and power restoration instruction.

## Useful Commands

**Navigate to the evidence directory:**

```bash
cd ~/Desktop
```

**Identify the file type:**

```bash
file grid_dump
```

**Inspect hexadecimal data:**

```bash
xxd grid_dump | head
```

**Restore the magic bytes:**

```bash
hexedit grid_dump
```

**Extract image metadata:**

```bash
exiftool grid_dump
```

**Extract original timestamp and GPS information:**

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

**Format GPS coordinates as decimal values:**

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

**Search for readable strings:**

```bash
strings grid_dump
```

**Identify embedded files:**

```bash
binwalk grid_dump
```

**Extract the hidden ZIP archive:**

```bash
binwalk -e grid_dump
```

**Extract the password-protected archive:**

```bash
unzip orders.txt
```

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Deploy the lab machine and begin the investigation. | `No answer needed` |

### Task 2 – Bringing the Evidence Back to Life

| Question | Answer |
|---|---|
| What does the `file` command initially report? | `data` |
| What is the actual file type? | `JPEG` |
| What magic bytes were restored? | `FF D8 FF` |
| What was the operation name? | `OPERATION-BLACKOUT` |

### Task 3 – What the File Remembers

| Question | Answer |
|---|---|
| What was the original date and time of the photograph? | `2026:12:15 03:47:22` |
| Which city do the GPS coordinates point to? | `London` |

### Task 4 – The Bandits' Hidden Stash

| Question | Answer |
|---|---|
| What password was hidden in the file? | `bl4ck0ut` |
| What type of file was embedded inside the image? | `ZIP` |
| What is the GET Bandits' C2 server IP address mentioned in the note? | `10.10.13.37` |
| What must be disabled to restore the power? | `grid lockout` |

## Key Learning

- Digital Forensics and Incident Response (DFIR)
- File signature and magic-byte analysis
- JPEG file structure and recovery
- Hexadecimal analysis using `xxd`
- Binary file editing using `hexedit`
- EXIF metadata extraction using ExifTool
- Timestamp analysis
- GPS coordinate conversion and geolocation
- Hidden data analysis using `strings`
- Embedded file detection using Binwalk
- Password-protected archive extraction
- Evidence recovery and correlation

## Achievement

**Room:** Unwrap the Evidence  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 17

**Status:** Completed
