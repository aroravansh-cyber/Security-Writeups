# The Pickpocket — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Malware%20Awareness-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 14
- **OS:** Linux (Lab Machine)
- **Category:** Malware Analysis / Information Stealer
- **Tools:** Terminal, Bash, Python

## Enumeration & Investigation

- Started the TryHackMe lab machine.
- Explored the different types of malware and their characteristics.
- Learned how Trojans disguise themselves as legitimate software.
- Understood how spyware and information stealers collect sensitive information.
- Investigated how cracked software and fake downloads can distribute malware.
- Learned how browsers store saved passwords using encryption.
- Understood why storing the decryption key on the same computer creates security risks.
- Explored password managers and how master passwords protect stored credentials.
- Studied Multi-Factor Authentication (MFA) as an additional security measure.
- Navigated to the `recovered-tool` directory.
- Executed the provided safe information-stealer simulation.
- Examined the fictional browser credentials displayed in plaintext.
- Identified the hidden flag among the stolen logins.
- Tested the password manager vault using the provided tool.
- Confirmed that the tool could not retrieve anything from the locked vault.

## Useful Commands

**Navigate to the recovered tool directory:**

```bash
cd ~/recovered-tool
```

**List available files:**

```bash
ls
```

**Run the provided browser-password demonstration:**

```bash
./peek-passwords.sh
```

**Test the password manager vault:**

```bash
./peek-passwords.sh --target vault
```

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Confirm that you are ready to help McSkidy understand the malware. | `Correct Answer` |

### Task 2 – What Is Malware?

| Question | Answer |
|---|---|
| What two words is "malware" short for? | `Malicious Software` |
| Which type of malware pretends to be something safe so that you'll open it? | `Trojan` |
| Which type of malware quietly watches and steals your data? | `Spyware` |

### Task 3 – There's No Such Thing as Free Software

| Question | Answer |
|---|---|
| What should you use instead of your browser to store your passwords? | `Password Manager` |
| What security habit is also called two-step verification? | `Multi-Factor Authentication` |
| Where is the key that unlocks scrambled browser passwords stored? | `Computer` |
| Is a cracked copy of expensive software a safe way to save money? | `Nay` |

### Task 4 – Catch It in the Act

| Question | Answer |
|---|---|
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_sec3ts}` |
| What did the tool manage to steal from the password manager vault? | `Nothing` |
| Confirm that you understand information stealers and the habits that prevent them. | `No answer needed` |

## Flag

```text
THM{y0ur_br0ws3r_sp1lls_sec3ts}
```

## Key Learning

- Understanding malware and its different types
- Trojans, spyware and information stealers
- Browser password storage and encryption
- Password managers and master passwords
- Multi-Factor Authentication (MFA)
- Risks associated with cracked software
- Safe software downloads
- Information-stealer behaviour
- Linux terminal commands
- Protecting sensitive credentials

## Security Recommendations

- Use a dedicated password manager instead of browser password storage.
- Enable MFA on important accounts.
- Download software only from trusted sources.
- Avoid cracked software and suspicious installers.
- Use unique and strong passwords for different accounts.

## Achievement

**Room:** The Pickpocket  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 14

**Room Completion:** 100%

**Status:** Completed

**SEE CODE IT UP!**
