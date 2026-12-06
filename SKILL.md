---
name: pyramid-of-pain
description: "Analyze text or threat reports to extract indicators and build a Pyramid of Pain ranking by adversary cost. Use when classifying IoCs from paste, reports, or observations into hash, IP, domain, artifact, tool, and TTP levels."
type: workflow
lifecycle: active
---

# Pyramid of Pain — Extract and Rank Indicators from Text

Analyze source text (threat reports, paste, observations) to extract indicators of compromise and behavioral indicators, then organize them into David Bianco’s Pyramid of Pain. Prioritize higher-level items that impose greater cost on the adversary.

## Core Workflow

1. **Extract candidates** — Scan the input text for:
   - File hashes (MD5, SHA1, SHA256)
   - IP addresses
   - Domain names and URLs
   - Network or host artifacts (file paths, registry keys, process names, user-agents, mutexes, etc.)
   - Named tools or malware families
   - Tactics, techniques, or procedures (behavioral sequences, ATT&CK-style descriptions)

2. **Classify each item** into one Pyramid level using the definitions below. Prefer the highest applicable level when an item spans categories.

3. **Output the Pyramid** — Present as a table or structured list ordered from bottom (trivial) to top (tough). Include a short note on defensive priority for each level present.

4. **Flag gaps** — Note when the text is rich in low-level indicators but thin on tools or TTPs.

## Pyramid Levels (bottom → top)

| Level | Pain | Definition | Examples |
|-------|------|------------|----------|
| Hash values | Trivial | Cryptographic hash of a specific file | MD5, SHA1, SHA256 of a binary |
| IP addresses | Easy | Network addresses used by the adversary | C2 IPs, scanning hosts |
| Domain names | Simple | Domains or hostnames under adversary control | C2 domains, phishing domains |
| Network/Host artifacts | Annoying | Observable patterns left by activity or tools | File paths, registry keys, specific user-agents, mutexes, scheduled tasks |
| Tools | Challenging | Software or malware families the adversary relies on | Named loaders, Cobalt Strike, Mimikatz, custom implants |
| TTPs | Tough | Tactics, techniques, and procedures — how the adversary operates | Phishing + living-off-the-land sequences, specific lateral-movement patterns, ATT&CK techniques |

Source definitions: David J. Bianco, “The Pyramid of Pain,” *Enterprise Detection & Response*, 1 March 2013 (updated 17 January 2014).

## Output Format

```
//PYRAMID OF PAIN//
Source: <short description or filename>
Cutoff: <timestamp if known>

### Hash values (Trivial)
- <hash> — <context from text>

### IP addresses (Easy)
- <ip> — <context>

### Domain names (Simple)
- <domain> — <context>

### Network/Host artifacts (Annoying)
- <artifact> — <context>

### Tools (Challenging)
- <tool/malware> — <context>

### TTPs (Tough)
- <behavior or technique> — <context>

### Priority note
Higher-level items (Tools, TTPs) should drive durable detection. Low-level items are useful for short-term blocking only.
```

Omit empty levels. Cite the original text location or quote briefly for each item when possible.

## Common Issues

- Do not invent indicators absent from the text.
- Do not assign numeric scores; Bianco’s model uses qualitative pain labels only.
- When an item could fit two levels, place it at the higher level and note the dual nature.
- Treat ATT&CK technique IDs or clear behavioral descriptions as TTPs.
