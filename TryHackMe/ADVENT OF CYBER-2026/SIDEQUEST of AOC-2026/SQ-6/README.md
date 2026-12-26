# Matryoshka | CTF Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Advent%20of%20Cyber-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Unknown-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))
**Completed:** 18 December 2026
**Challenge:** The Matryoshka
**Type:** Side Quest 6

---

## Overview

The Matryoshka is the sixth side quest in the Advent of Cyber challenge series on TryHackMe. The challenge was a layered pivot chain — six nested footholds, each one unlocking the next, like a matryoshka doll.

The objective was to enumerate the exposed services, chain together six separate vulnerabilities, and retrieve a flag at each layer.

## Tools Used

- Linux
- TryHackMe AttackBox
- `nmap`, `curl`, `redis-cli`, `vi`, `docker`

## Walkthrough

### 1. Enumeration

Ran a full TCP scan. Most open ports were decoys, but the useful services were the Operator Portal on `5723`, anonymous FTP on `7319`, Redis on `2341`, and SSH on `4117`.

### 2. Layer 1 — SSTI on the Operator Portal

The Operator Portal accepted a `node` parameter and evaluated it as a Jinja2 template. Confirmed SSTI with `{{7*7}}`, then used the template context to execute commands:

```bash
curl -G --data-urlencode \
  "node={{ cycler.__init__.__globals__.os.popen('cat /app/flag.txt').read() }}" \
  http://10.48.151.186:5723/status
```

### 3. Layer 2 — Unsafe YAML Deserialization

Reading `/etc/relay/pipeline.conf` showed anonymous FTP feeds a collector, which writes normalized records for a builder that watches `/ingest/normalized/manifests`. The FTP service held `sample-telemetry.log`, with records in `timestamp|source|message` format. The collector trusted the `source` field when constructing the output path, allowing path traversal with `../manifests/` to drop a YAML file into the builder's watched directory. The builder used unsafe `yaml.load`, so a `!!python/object/apply:os.system` tag executed on ingestion.

### 4. Layer 3 — Restricted Shell Escape

The leaked builder credentials connected over SSH on port `4117` into an `rbash` restricted shell. `vi` was permitted, which allowed escape to a full shell and execution of the root-owned SUID helper.

### 5. Layer 4 — Unauthenticated Deploy Runner

From the shell, an internal deploy runner at `172.20.0.2:8000` accepted unauthenticated shell commands and had the host filesystem mounted at `/host`.

### 6. Layer 5 — Docker Socket Abuse

The deploy sandbox couldn't directly read the protected vault, but it exposed the host Docker socket. Using the host Docker client through its glibc loader, a fresh Alpine container was mounted with the host filesystem to reach the protected vault.

### 7. Layer 6 — Unauthenticated Redis

The standalone Redis service required no authentication, allowing a direct key dump and read of the final flag.

## Flags

```text
THM{the_portal_was_only_the_first_wall}
THM{the_stream_compiles_what_you_feed_it}
THM{a_shell_that_isnt_a_shell}
THM{the_socket_was_the_skeleton_key}
THM{root_in_a_box_is_not_root_on_the_mountain}
THM{nothing_in_this_town_is_where_it_should_be}
```

## Key Takeaways

- Server-side template injection can be chained into full RCE via Python's object model.
- Never deserialize untrusted YAML with `yaml.load` — use `safe_load`.
- Restricted shells (`rbash`) are easily escaped through editors and other trusted binaries.
- Internal services should never trust network segmentation alone — unauthenticated "internal" endpoints are still attack surface.
- Exposing the Docker socket to a container is equivalent to granting root on the host.
- Redis without authentication is a common, high-impact misconfiguration.

## Conclusion

Successfully completed The Matryoshka Side Quest 6 — a six-layer pivot chain spanning SSTI, insecure deserialization, shell escape, internal service abuse, container breakout, and unauthenticated data store access — recovering all six flags.
