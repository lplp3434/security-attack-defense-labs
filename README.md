# Security Attack and Defense Labs

**Course:** CS-5713 Practical Attack and Defense Techniques, UTSA (Fall 2026)
**Status:** In progress

## Overview

Summaries of hands-on labs and research papers from CS-5713, a course on penetration-testing methodology and defensive countermeasures. The goal of this repository is to show how I approach security testing: scoping, reconnaissance, vulnerability assessment, analysis, and **defensive recommendations**.

> **Publication policy:** Lab write-ups in this repository must **not** contain exploit code, payloads, or step-by-step attack procedures that could be used against third-party systems. All lab activity was performed only within the course's authorized lab environment. Write-ups describe objectives, tools at a high level, observations, and mitigations. Do not upload instructor lab solutions, course slides, or CTF flags.

## Planned contents

| Folder | What goes here |
|---|---|
| `writeups/` | Sanitized lab summaries (objective, environment, high-level method, findings, defensive takeaways) |
| `research-papers/` | Research-week papers, if you choose to share them |

Course topics and labs (from the course schedule):

| Topic | Lab |
|---|---|
| Introduction to penetration testing and Kali Linux | Lab 1: Getting acquainted with Kali Linux |
| OSINT and passive reconnaissance | Lab 2: Passive reconnaissance (web scraping and network discovery) |
| Active reconnaissance and vulnerability assessment | Lab 3: Service discovery and vulnerability assessment |
| Social engineering | Lab 4: Social engineering |
| Wireless security | Lab 5: Wireless network attacks |
| Web application and client-side attacks | Lab 6: Cross-site scripting (XSS) |
| Exploitation frameworks | Lab 7: Metasploit framework |
| Security of machine learning models | Lab 8: Jailbreaking large language models |
| Final assignment | Capture-the-flag (CTF) exercise |

Research weeks: user authentication (biometrics and passwords), user privacy on the web, and jailbreak attacks and defenses against large language models.

<!-- TODO(Pedro): choose which labs and research papers to publish. Suggested: research papers and defensive-focused summaries only. Remove any passwords, hashes, IP addresses outside the lab range, flags, or screenshots showing personal data. -->

## Write-up template

Each write-up should follow this outline:

1. **Objective:** what the lab asked for.
2. **Authorized environment:** the lab scope (for example, the isolated course lab network).
3. **Approach (high level):** tools and techniques used, without exploit code or payloads.
4. **Observations:** what was found.
5. **Defensive takeaways:** how an organization would detect or prevent the issue.
6. **What I learned.**

## How to run

This repository holds written summaries, not runnable attack tooling. Open the Markdown or PDF files in `writeups/` and `research-papers/`.

## Results

> **TODO(Pedro):** Add a short summary of outcomes and lessons learned for each published lab. Do not include grades unless you want to.

## License

Written material and any code are released under the [MIT License](LICENSE). Course-provided materials are not included and remain the property of their authors.
