# 🔐 Security Audit — claw-code AI Agent Harness

> Static code analysis of the **claw-code** repository — a Python and Rust rewrite of Claude Code's agent harness published by [instructkr](https://github.com/instructkr/claw-code) following a source exposure event on March 31, 2026.

---

## 📋 Audit Overview

| Field | Details |
|---|---|
| **Target Repository** | [instructkr/claw-code](https://github.com/instructkr/claw-code) |
| **Audit Type** | Static Code Analysis |
| **Files Reviewed** | `permissions.py`, `tools.py`, `runtime.py`, `session_store.py`, `transcript.py` |
| **Total Findings** | 7 |
| **Date** | April 2026 |
| **Auditor** | Kosal Marathe |
| **Organization** | Sentrolis Infosec |

---

## 🎯 Methodology

This audit was performed using **static code analysis** — reading and reasoning about the source code without executing it. The process followed these steps:

1. Cloned the target repository locally
2. Identified security-critical modules (permissions, tools, runtime, storage, transcripts)
3. Analyzed each file for security weaknesses
4. Mapped findings to industry frameworks (ISO 27001, OWASP, DPDPA 2023)
5. Documented findings with risk ratings and actionable recommendations

No dynamic testing, fuzzing, or network-layer analysis was performed in this audit.

---

## 🚨 Findings Summary

| ID | Finding | File | Risk Level | Category |
|---|---|---|---|---|
| F-01 | Bash tool blocked by name match only — bypassable | `runtime.py` | 🔴 HIGH | Privilege Escalation |
| F-02 | Session bootstrapped with `trusted=True` hardcoded | `runtime.py` | 🔴 HIGH | Access Control |
| F-03 | No input validation on tool payload | `tools.py` | 🟡 MEDIUM | Injection Risk |
| F-04 | Session data written as plaintext JSON | `session_store.py` | 🟡 MEDIUM | Data Exposure |
| F-05 | Allow-list absent — deny-only permission model | `permissions.py` | 🟡 MEDIUM | Access Control |
| F-06 | Transcript grows unbounded in memory | `transcript.py` | 🟢 LOW | Memory Safety |
| F-07 | LRU cache exposes full tool inventory globally | `tools.py` | 🔵 INFO | Info Disclosure |

---

## 🗺️ GRC Framework Mapping

| Finding | ISO 27001 Control | OWASP / Regulation | Category |
|---|---|---|---|
| F-01: Bash bypass | A.9.4 — System Access Control | OWASP A01: Broken Access Control | Access Control |
| F-02: Hardcoded trust | A.9.1 — Access Control Policy | OWASP A01: Broken Access Control | Access Control |
| F-03: No input validation | A.14.2 — Secure Development | OWASP A03: Injection | Injection |
| F-04: Plaintext sessions | A.10.1 — Cryptographic Controls | **DPDPA 2023 S.8(4)** | Data Protection |
| F-05: Deny-only model | A.9.2 — User Access Management | Zero Trust Principles | Least Privilege |
| F-06: Unbounded transcript | A.12.1 — Operational Procedures | Resource Management | Memory Safety |
| F-07: Global tool cache | A.13.2 — Information Transfer | Information Disclosure | Info Disclosure |

> **Note on DPDPA 2023:** Finding F-04 has direct implications under India's Digital Personal Data Protection Act 2023. Section 8(4) requires data fiduciaries to implement reasonable security safeguards. Storing session data containing user messages as plaintext JSON without access controls would likely fail a DPDPA compliance assessment.

---

## 🔍 Key Findings Explained

### 🔴 F-01 — Bypassable Bash Block (`runtime.py`)
The `_infer_permission_denials()` method only blocks tools with `'bash'` in the name:
```python
if 'bash' in match.name.lower():
    denials.append(PermissionDenial(...))
```
Any tool executing shell commands under a different name (e.g. `ShellTool`, `ExecTool`) bypasses this check entirely. A capability-based permission system is needed instead of name matching.

---

### 🔴 F-02 — Hardcoded Trusted Boot (`runtime.py`)
```python
setup_report = run_setup(trusted=True)
build_system_init_message(trusted=True)
```
The runtime always boots in trusted mode with no way to configure untrusted mode. This violates the principle of least privilege. Untrusted mode should be the default.

---

### 🟡 F-04 — Plaintext Session Storage (`session_store.py`)
```python
path.write_text(json.dumps(asdict(session), indent=2))
```
Full session data including user messages and token counts is written to `.port_sessions/` as unencrypted JSON. No access controls, encryption, or integrity checks are applied.

---

## ✅ Recommendations

**Immediate (before any deployment):**
- Replace name-based bash blocking with capability-based permissions
- Remove hardcoded `trusted=True` and implement configurable trust levels
- Encrypt session files at rest and restrict file permissions

**Short term:**
- Add input validation and payload schema enforcement to `execute_tool()`
- Implement an allow-list alongside the existing deny-list

**Long term:**
- Implement automatic transcript compaction
- Scope tool registry visibility per session rather than globally
- Conduct full dynamic security testing once runtime execution is implemented

---

## 📄 Full Report

The complete audit report with all findings, detailed analysis, and GRC mapping is available as a Word document:

📥 **[Download Full Report (DOCX)](./claw-code-security-audit.docx)**

---

## ⚠️ Disclaimer

This audit was conducted for **educational and portfolio purposes only** as a static code review. It does not constitute a professional penetration test, a legal compliance certification, or an endorsement of the claw-code project. This repository is not affiliated with Anthropic or instructkr.

---

## 👤 About the Auditor

**Kosal Marathe**
- Computer Engineering Diploma — GTU, Surat (2026)
- Security Intern — Sentrolis Infosec (CERT-In Empaneled, Mile2 Partner)
- Focus: GRC, Cloud Security, Indian Regulatory Compliance (DPDPA, CERT-In, NCIIPC)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/YOUR_LINKEDIN_HERE)

---

*Prepared April 2026 | Sentrolis Infosec | Surat, Gujarat, India*