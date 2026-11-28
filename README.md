# Security Advisories

Vulnerabilities I found and responsibly disclosed in open-source AI and cloud-native projects.

| # | Product | Severity | GHSA | CVE |
|---|---------|----------|------|-----|
| 1 | AgenticMail | Critical 9.6 | [GHSA-vj36-c6cj-8qmh](https://github.com/agenticmail/agenticmail/security/advisories/GHSA-vj36-c6cj-8qmh) | Requested |
| 2 | NeuVector | Critical 9.4 | [GHSA-3x2m-c67v-vw77](https://github.com/neuvector/neuvector/security/advisories/GHSA-3x2m-c67v-vw77) | CVE-2026-127182 |
| 3 | Fedify | High 7.5 | [GHSA-97w4-f4rq-mgqm](https://github.com/fedify-dev/fedify/security/advisories/GHSA-97w4-f4rq-mgqm) | Requested |
| 4 | LibreChat (SAML) | High 7.1 | [GHSA-p656-pq8q-f9x2](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-p656-pq8q-f9x2) | Not requested |
| 5 | Docling | Moderate 4.0 | [GHSA-pc36-qwjq-x68c](https://github.com/docling-project/docling/security/advisories/GHSA-pc36-qwjq-x68c) | CVE-2026-105743 |
| 6 | LibreChat (agent sharing) | Low | [GHSA-jg88-8hcx-56c7](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-jg88-8hcx-56c7) | Not requested |

---

## 1. AgenticMail — Critical 9.6

- **Product:** A platform that gives AI agents their own mailboxes and API keys.
- **Disclosed flaw:** A SQL comment such as `FROM/**/agents` slips past the ownership check on the raw-SQL storage route, and the index route runs stacked SQL statements. Together, any holder of one agent API key can read and overwrite other agents' API keys and core tables.
- **GHSA ID:** GHSA-vj36-c6cj-8qmh
- **Link:** https://github.com/agenticmail/agenticmail/security/advisories/GHSA-vj36-c6cj-8qmh
- **CVE status:** Requested

## 2. NeuVector — Critical 9.4

- **Product:** A Kubernetes container security platform whose privileged Enforcer dataplane performs DLP/WAF inspection and network enforcement.
- **Disclosed flaw:** A DLP/WAF rule that passes every documented validation limit still overflows a 2048-byte stack buffer through unbounded `sprintf()`. The rule is stored in cluster configuration, so the dataplane crash persists across restarts on every node, and code execution in the privileged container may be possible.
- **GHSA ID:** GHSA-3x2m-c67v-vw77
- **Link:** https://github.com/neuvector/neuvector/security/advisories/GHSA-3x2m-c67v-vw77
- **CVE status:** CVE-2026-127182

## 3. Fedify — High 7.5

- **Product:** A federation framework for ActivityPub/fediverse applications.
- **Disclosed flaw:** An incomplete fix for CVE-2026-34148. Following a JSON-LD alternate-document link resets the redirect cap and the visited-URL set, and drops the caller's AbortSignal. A two-host cycle then loops forever, and an unauthenticated POST to an inbox can trigger it (denial of service).
- **GHSA ID:** GHSA-97w4-f4rq-mgqm
- **Link:** https://github.com/fedify-dev/fedify/security/advisories/GHSA-97w4-f4rq-mgqm
- **CVE status:** Requested

## 4. LibreChat (SAML) — High 7.1

- **Product:** A self-hosted, multi-model AI chat platform.
- **Disclosed flaw:** SAML login falls back to matching accounts by email and overwrites the stored identifier with the NameID of whoever just logged in, so another directory user with the same email can take over the account.
- **GHSA ID:** GHSA-p656-pq8q-f9x2
- **Link:** https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-p656-pq8q-f9x2
- **CVE status:** Not requested

## 5. Docling — Moderate 4.0

- **Product:** IBM's open-source AI document-conversion library for LLM/RAG pipelines.
- **Disclosed flaw:** The SSRF guard on remote resource fetching can be bypassed three ways: DNS rebinding (TOCTOU), a backslash URL-parsing mismatch, and an HTML render mode with no IP check. This lets attacker-supplied documents reach internal services such as cloud metadata endpoints.
- **GHSA ID:** GHSA-pc36-qwjq-x68c
- **Link:** https://github.com/docling-project/docling/security/advisories/GHSA-pc36-qwjq-x68c
- **CVE status:** CVE-2026-105743

## 6. LibreChat (agent sharing) — Low

- **Product:** A self-hosted, multi-model AI chat platform.
- **Disclosed flaw:** When an agent is shared with an `entra`-sourced principal, the server trusts the name, email and subject ID the caller supplies. An ordinary user with agent sharing enabled can create local accounts tied to email addresses they don't control and pre-attach access grants that a later genuine OIDC login can take over.
- **GHSA ID:** GHSA-jg88-8hcx-56c7
- **Link:** https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-jg88-8hcx-56c7
- **CVE status:** Not requested
