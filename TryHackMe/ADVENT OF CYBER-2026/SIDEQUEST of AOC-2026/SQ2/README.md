
# Yeti Tape | CTF Write-up

![Platform](https://img.shields.io/badge/Platform-CTF-red)
![Category](https://img.shields.io/badge/Category-Forensics%20%7C%20Reverse%20Engineering-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))
**Completed:** 05 December 2026
**Challenge:** Yeti Tape
**Flag format:** `ABC-DEFGH`

---

## Overview

The challenge provides a 46-second MP4 showing a looping Yeti head with speech audio. The video is a decoy: a plaintext riddle and a 64-byte ELF header are hidden inside the file. Restoring the header turns the whole file into a runnable x86-64 Linux ELF, a Sokoban-style terminal game. Solving the puzzle reveals the flag.

## Tools Used

- Linux
- Python 3 (BFS solver, pty-based game harness)
- FFmpeg / FFprobe
- `strings`, `file`
- `readelf`

## Walkthrough

### 1. Initial Analysis

Identified the file type and inspected its metadata and embedded strings.

```bash
file challenge.mp4
ffprobe challenge.mp4
strings -n 6 challenge.mp4
```

The video frames and metadata contained nothing unusual. The audio is speech. `strings` revealed a riddle and a long hex string.

### 2. Hidden Data Identification

```text
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
```

- "Sixty-four runes overwrite" means the first **64 bytes** of the file are to be replaced.
- "The elf" means an **ELF** header.
- The hex string begins with the ELF magic bytes `7f 45 4c 46`, and its 128 hex characters equal exactly 64 bytes.

### 3. ELF Header Recovery

```python
h = bytes.fromhex(open('hex.txt').read().strip())
d = open('challenge.mp4', 'rb').read()

open('elf.bin', 'wb').write(h + d[len(h):])
```

Verification:

```bash
file elf.bin
readelf -h elf.bin
```

The result is a statically linked x86-64 Linux ELF whose single `LOAD` segment maps the entire file.

> ⚠️ Run recovered binaries only in an isolated sandbox with networking disabled.

### 4. Puzzle Analysis

Running the binary shows a Sokoban-style game:

```text
############
##BCD#FGHIJ#    <- letter tiles
#..#......##
#.B.C#D##A.#    <- crates A, B, C, D
#.#........#
#...#@.#####    <- player
############
```

Objective: push crates **A, B, C, D** onto letter tiles so their final positions ascend from left to right. The flag is the tile row with crate letters covering their tiles.

Key observations:

- Row 13 is bounded by a wall above, so a crate that reaches it can only slide sideways.
- Tiles `B` and `C` are unreachable, because pushing a crate up there requires the player to stand inside a wall.
- Only tile `D` is reachable on the left side of the wall.

A Python BFS solver (state = crate positions plus the player's reachable region) found a **unique 275-move solution**.

> **Debugging note:** my first solver parsed the tile letters `B`, `C`, `D` in row 13 as crates, which wrongly reported the puzzle as unsolvable. Fixing the parser produced the solution.

| Crate | Tile |
|-------|------|
| A | D |
| B | F |
| C | I |
| D | J |

### 5. Flag Verification

Replayed all 275 moves in the original binary. The final tile row read `BCA BGHCD`.

## Flag

```text
BCA-BGHCD
```

## Key Takeaways

- File headers can be manipulated to disguise executable payloads.
- `strings` is a quick way to find hidden clues and embedded data.
- ELF header analysis reveals how a binary is structured and loaded.
- BFS is effective for small grid puzzles, but check your parser first when a solvable puzzle looks impossible.
- Always analyze unknown binaries in an isolated environment.

## Conclusion

Recovered a hidden ELF executable from an MP4 file, analyzed its structure, solved the embedded Sokoban puzzle, and retrieved the flag.
