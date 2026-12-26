# The Stream — Cypher Creek | CTF Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Advent%20of%20Cyber-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-HARD-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))
**Challenge:** The Stream — Cypher Creek
**Type:** Side Quest 8

---

## Overview

The Stream is the eighth side quest in the Advent of Cyber challenge series on TryHackMe. It chained a public-facing AI chat bot into a full cloud privilege-escalation path across Gitea, Azure, and AWS — ending in disk-level forensic recovery of a deleted encryption key.

The objective was to pivot from a prompt-injection foothold in StreamBot all the way through Azure OIDC federation, an exposed Logic App, Azure-to-AWS identity federation, and an EBS snapshot to recover five flags.

## Tools Used

- Linux
- TryHackMe AttackBox
- `nmap`, Gitea, Azure CLI (`az`), AWS CLI, `base64`, `rev`
- OpenSSL (AES-256-CBC)

## Walkthrough

### 1. Enumeration

A TCP scan found SSH on `22`, the Stream Works page on `80`, and a public Gitea instance on `3000`. The landing page linked to `cyphercreek/stream-gauge`, whose StreamBot issue tracker was the first stage.

### 2. Flag #1 — Prompt Injection into StreamBot

Registering a Gitea account and opening an issue containing a prompt injection targeted StreamBot's private `read_repo` capability. Asking it to print sensitive values with spaces between characters bypassed its output filter. The private `stream-infra` README disclosed the relay onboarding token:

```text
THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}
```

### 3. Flag #2 — OIDC Trust Abuse to Azure ARM Token

The repository workflow allowed a `triage/approved` issue to run `/streambot reproduce`. The reproduction sandbox exposed the Actions OIDC request variables and a token broker. A JWT was minted with the Azure exchange audience, using the tenant/client IDs from `stream-infra/terraform/federation.tf`, to obtain an Azure ARM token — the `preview-05` identity was the matching federated application.

ARM enumeration of `rg-cypher-stream` exposed the `relay-v2-aws-federation` deployment. Its deployment history contained the archive details and flag #2:

```text
THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}
```

### 4. Flag #3 — Logic App Ticket to Contractor Service Principal

The ARM template export described the `la-contractor-jit-access` Logic App and included the open ticket `RELAY-I3AP-GKQ1`. Invoking its HTTP trigger with the ARM token returned a short-lived contractor service principal. That identity could read the Azure DevOps organization `cypherstream-relay-jacv76`, project `stream-relay`, and its build history.

Build `65` was the Yeti's debug run. Its log included the flag:

```text
THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}
```

### 5. Flag #4 — Azure-to-AWS Federation via AssumeRoleWithWebIdentity

The same run printed the summit role as line-wise `base64 | rev`. Reversing each line and then base64-decoding it recovered:

```text
arn:aws:iam::332173347248:role/summit-stream-relay-9wohnx
```

An Entra v1 client-credentials token was requested using the deployment's federation audience and passed to AWS STS `AssumeRoleWithWebIdentity`. The AWS role trust checked the audience but not the subject, so the contractor identity was accepted. The temporary credentials listed the archive bucket, where `RANSOM_NOTE.txt` gave flag #4:

```text
THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}
```

### 6. Flag #5 — EBS Snapshot Carving and Key Recovery

The bucket manifest pointed to EBS snapshot `snap-0d7956171b4747068`. Using `ListSnapshotBlocks` and `GetSnapshotBlock` reconstructed the sparse ext4 image. The deleted 48-byte `/home/yeti/.avalanche/key.bin` was still present in free space: the first 32 bytes were the AES-256 key and the remaining 16 bytes were the IV. Decrypting `town_ledger.txt.enc` produced the final flag:

```text
THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}
```

## Flags

```text
THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}
THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}
THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}
THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}
THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}
```

## Key Takeaways

- LLM-backed tools that read private repo content can be manipulated through prompt injection hidden in user-submitted input (e.g. issue text), especially when output filters only check for contiguous keyword matches.
- OIDC token exchange flows need strict audience **and** subject validation — checking only the audience lets any workflow identity mint a usable federated token.
- Automation reproduction/sandbox environments that expose live CI/CD secrets or OIDC variables are an easy path to real cloud credentials.
- Logic Apps and other "break-glass" HTTP-triggered automations should not be reachable by anyone who can only present a valid-looking ticket ID.
- Build and CI logs are a common place for debug output to leak credentials, even after they're "masked" with naive encodings like reversed base64.
- Cross-cloud federation trust (Azure → AWS `AssumeRoleWithWebIdentity`) must validate the full claim set, not just the issuer/audience.
- Deleted files on block storage (including cloud snapshots) can often be recovered from unallocated space — encryption keys deleted from disk are not necessarily gone.

## Conclusion

Successfully completed The Stream Side Quest 8 — a five-stage chain spanning LLM prompt injection, OIDC/ARM token abuse, Logic App ticket exploitation, Azure-to-AWS identity federation drift, and EBS snapshot forensic key recovery — recovering all five flags.
