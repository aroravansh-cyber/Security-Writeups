# SpookyPass — HTB Challenge Writeup

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?logo=hackthebox&logoColor=black)
![Category](https://img.shields.io/badge/Category-Reversing-blue)
![OS](https://img.shields.io/badge/OS-Linux-blue?logo=linux&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

| Field | Details |
|---|---|
| Challenge | SpookyPass |
| Platform | Hack The Box |
| Type | Challenge |
| Category | Reversing |
| Difficulty | Very Easy |
| Target | Linux x86-64 ELF executable |
| Techniques | Static analysis, string extraction, wide-character decoding |
| Status | Pwned |

## Achievement

[View Hack The Box Achievement](ADD_YOUR_ACHIEVEMENT_LINK_HERE)

## 1. Introduction

SpookyPass is a small reverse engineering challenge with a Halloween theme. The program asks for a password before letting the user into a "party". Entering the correct password makes it print the flag.

The primary objectives were:

- Identify the type of file provided.
- Understand how the program checks the password.
- Recover the password.
- Understand how the flag is stored and rebuilt.

## 2. File Handling

The challenge file is an unknown executable, so it should be run only in an isolated virtual machine. In the commands below, `./pass` stands for the challenge binary.

```bash
file ./pass
chmod +x ./pass
```

## 3. Binary Overview

| Observation | Detail |
|---|---|
| Format | 64-bit ELF, dynamically linked |
| Compiler | GCC 14.2.1 |
| Symbols | Not stripped (`main` and `parts` are visible) |
| Protection noted | Stack canary (`__stack_chk_fail`) |
| Imported functions | `puts`, `printf`, `fgets`, `strchr`, `strcmp` |

The imports suggest a simple flow: print a prompt, read input, remove the newline, and compare strings.

## 4. String Analysis

```bash
strings ./pass
```

The output includes the welcome banner, the success and failure messages, and a password stored in plain text next to them.

## 5. Program Logic

Static analysis of `main` shows the following steps:

1. Print the welcome message and password prompt.
2. Read up to 128 bytes of input with `fgets`.
3. Use `strchr` to find the newline and replace it with a null byte.
4. Compare the input with the hard-coded password using `strcmp`.
5. On failure, print the rejection message.
6. On success, build the flag from the `parts` array and print it.

## 6. Flag Reconstruction

The flag is not stored as a normal string. Each character is held in a 4-byte integer inside the `parts` array, so three null bytes separate the characters. A default `strings` run therefore misses it.

The program loops over the array, keeps the low byte of each integer, and writes the result into a buffer.

The same data can be read without running the program by asking `strings` for 32-bit little-endian characters:

```bash
strings -e L ./pass
```

## 7. Solution

Running the binary and supplying the recovered password prints the welcome message followed by the flag.

```bash
./pass
```

*The password and flag are intentionally omitted from this writeup to avoid publishing the solution.*

## 8. Solve Path

| Step | Action | Result |
|---|---|---|
| 1 | Identify the file | Linux ELF executable |
| 2 | Extract strings | Password found in plain text |
| 3 | Review `main` | Direct `strcmp` check confirmed |
| 4 | Inspect `parts` | Flag stored as 4-byte characters |
| 5 | Submit the password | Flag printed |

## 9. Key Artifacts

| Type | Artifact |
|---|---|
| Function | `main` |
| Data symbol | `parts` |
| Comparison | `strcmp` against a hard-coded string |
| Encoding | One character per 32-bit integer |

## 10. Weakness Mapping

| CWE | Weakness |
|---|---|
| CWE-798 | Use of Hard-coded Credentials |
| CWE-656 | Reliance on Security Through Obscurity |

## 11. Security Recommendations

1. Never hard-code passwords or secrets in a binary.
2. Verify sensitive access on a server rather than in client-side code.
3. Do not rely on unusual data layouts to hide secrets.
4. If a local password check is unavoidable, store a salted, slow hash. This protects the password, but the check itself can still be patched out.
5. Stripping symbols slows analysis slightly, but it does not protect secrets.

## 12. Key Takeaways

1. `strings` is a quick and useful first step in reversing.
2. Changing the character width in `strings` can reveal hidden text.
3. Imported function names give early clues about program behaviour.
4. Anything shipped inside a binary can be recovered by the person who has it.

## 13. Conclusion

SpookyPass gave practical experience in basic static analysis of a Linux executable. By reviewing its strings, imports and `main` function, I recovered the password and worked out how the flag is stored and rebuilt.

**Challenge completed successfully — HTB: SpookyPass.**
