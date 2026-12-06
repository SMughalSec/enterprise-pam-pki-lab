# Enterprise PAM & Internal PKI Lab

**Author:** Sophian Mughal | **Date:** December 6, 2026 | **Focus:** IAM, Privileged Access Management (PAM) & Internal PKI

This lab walks through an enterprise Privileged Access Management (PAM) and internal Public Key Infrastructure (PKI) architecture designed to eliminate standing credentials and automate certificate lifecycle governance. Using HashiCorp Boundary and Vault alongside OpenSSL and certificate lifecycle management (CLM) workflows, it demonstrates Just-In-Time (JIT) session brokering, least-privilege role enforcement, short-lived X.509 certificate issuance, and threshold-driven renewal.

## Full Architecture Walkthrough

* **[Enterprise PAM & Internal PKI Lab - SMughal.pdf](./Enterprise%20PAM%20%26%20Internal%20PKI%20Lab%20-%20SMughal.pdf)** — Complete visual walkthrough with annotated screenshots, resource IDs, public X.509 PEM certificate output, and OpenSSL verification logs.

## Security Controls Summary

| Control Area | Mechanism Demonstrated | Evidence |
| :--- | :--- | :--- |
| **JIT Privileged Access** | Generic TCP SSH target (`prod-db-ssh` / `ttcp_jNkls5L0jo`) scoped inside `Nordstrom-IAM-Org / Prod-Linux-Safe` (`10.0.10.25:22`) with a 300-second maximum session duration | Figure 1a |
| **Credential Brokering** | Dynamic credential injection (`credup_KUwl3wfSQz`) during authorized sessions so engineers never view, copy, or hardcode raw privileged passwords | Figure 1b |
| **Least-Privilege RBAC** | `Junior-IAM-Engineer` role (`r_4M7fe1IqMv`) restricted to `ids=*;type=target;actions=read,authorize-session` | Figure 2 |
| **Dynamic Short-Lived PKI** | HashiCorp Vault PKI (`example-pki` / `my-first-vault-cert`) issuing short-lived TLS server certificates (`prod-api.example.com`, Serial `10:b4:10:11:54:59:0f:1a:89:a2:88:0a:59:31:cb:15:9c:42:66:6c`) | Figure 3a + PEM |
| **Chain & CLM Automation** | OpenSSL two-tier CA chain validation (`Nordstrom-Internal-Root-CA` -> `Nordstrom-Issuing-Intermediate-CA` -> `prod-api.internal.local`) and 100-day threshold renewal (`clm_lifecycle.sh`, Serial `64C6A735EE2738A68E27E3F0BA6229D537CC427A`) | Figure 3b |

## Repository Contents

* `Enterprise PAM & Internal PKI Lab - SMughal.pdf` — Annotated architecture and verification walkthrough
* `.gitignore` — Excludes local private keys (`*.key`), CSRs (`*.csr`), serial trackers (`*.srl`), and local leaf certificates (`pki/*.crt`) from version control
* `README.md` — Project overview and security controls summary

## Operational & Security Hygiene

* **Cloud Ephemerality:** Temporary HashiCorp Cloud Platform (Boundary and Vault) clusters were torn down immediately after capturing verification evidence.
* **Key Protection:** All private keys (`*.key`) generated during local OpenSSL testing remain strictly local and are excluded via `.gitignore`; only public X.509 certificates and non-sensitive verification outputs are published.
