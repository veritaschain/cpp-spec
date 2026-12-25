# CPP Regulatory Mapping

> **Status note (2026-09-28): under revision — read with the corrections below.**
> This mapping was written for CPP v1.0 (Bronze / Silver / Gold levels) and has not been updated for CPP v1.4 (CPP-BASIC … CPP-FULL). It is a relevance mapping, not a compliance determination: conformance to CPP or any VAP profile does not constitute compliance with any law or regulation, and does not warrant the correctness, fairness, or safety of the underlying decisions (VAP v1.2 §1.6). Each regime applies only within its own jurisdiction.
>
> Pending revision:
> - "Verification URL (50+ year SLA)" / "Permanent availability" restate the SLA in CPP v1.0/v1.1 §3.2 (99.95% availability, 50+ year retention). That commitment is under review and should not be relied on until this document and the specification are revised.
>
> The following statements are withdrawn:
> - "Full forensic evidence grade" and "Suitable for legal proceedings" (Gold) — no CPP Evidence Pack has been accepted in any proceeding; admissibility is for the court or authority to decide.
> - "Basic GDPR compliance" (Bronze) — privacy-by-design measures and crypto-shredding may support GDPR obligations; they do not determine compliance.
> - Article 50 of the EU AI Act concerns transparency obligations of providers and deployers of certain AI systems; its application to capture provenance records is not established here.
>
> Added 2026-12-25: a section on the California AI Transparency Act as amended by AB 853 (capture device manufacturers, from 1 January 2028). It lists the provision and what is not established; it is not a compliance mapping. The EU AI Act tables below predate Regulation (EU) 2026/1744 and were not revised on that date.
>
> Other entries describe CPP v1.0 mechanisms — including the Completeness Invariant and SEAL event, removed in v1.1 — and use proof or absolute language ("Proves deletion occurred", "Content unrecoverable", "No identifiable data", "no data sale in protocol"). Read them as design intent, not as verified properties. CPP is a profile, not a protocol.

## Overview

This document maps CPP v1.0 features to relevant regulatory requirements.

---

## EU AI Act

### Article 50: Transparency Requirements

| Requirement | CPP Feature | Conformance Level |
|-------------|-------------|-------------------|
| AI-generated content labeling | Not applicable (CPP is for capture, not AI generation - see CAP) | N/A |
| Content provenance disclosure | Verification Pack | All levels |
| Machine-readable metadata | JSON format with schemas | All levels |

### Article 12: Record-keeping

| Requirement | CPP Feature | Conformance Level |
|-------------|-------------|-------------------|
| Logging of events | Event chain with hash linking | All levels |
| Timestamps | Device + RFC 3161 TSA | Silver+ |
| Audit trail | Merkle tree + Completeness Invariant | All levels |

---

## GDPR

### Article 17: Right to Erasure

| Requirement | CPP Feature | Notes |
|-------------|-------------|-------|
| Data deletion | Crypto-shredding (DELETE event) | Content unrecoverable |
| Proof of deletion | DELETE event in chain | Merkle proof retained |
| Audit trail | Hash retained, content destroyed | Proves deletion occurred |

### Article 25: Data Protection by Design

| Requirement | CPP Feature | Notes |
|-------------|-------------|-------|
| Privacy by default | Location OFF by default | Explicit opt-in required |
| Data minimization | Minimal metadata collected | User controls disclosure |
| Pseudonymization | Anonymous/Pseudonymous identity modes | Device-only signing supported |

### Biometric Data (Article 9)

| Requirement | ACE Feature | Notes |
|-------------|-------------|-------|
| No processing of biometric data | NO_BIOMETRIC_DATA_STORED | Only auth metadata |
| Special category protection | Zero-knowledge attestation | No identifiable data |

---

## MiFID II / RTS 25 (If CPP used for financial documentation)

> **Note (2026-11-21).** RTS 25 (Delegated Regulation (EU) 2017/574) was repealed with effect from 2 March 2026. EU business-clock synchronisation is now set by [Delegated Regulation (EU) 2025/1155](https://eur-lex.europa.eu/eli/reg_del/2025/1155/oj), Articles 11–16. The heading and table below are kept as written for CPP v1.0 and have not been re-checked against the replacement text.

| Requirement | CPP Feature | Notes |
|-------------|-------------|-------|
| Timestamp accuracy | RFC 3161 TSA | External verification |
| Record retention | Verification URL (50+ year SLA) | Permanent availability |
| Audit trail integrity | Completeness Invariant | Deletion detection |

---

## California Consumer Privacy Act (CCPA)

| Requirement | CPP Feature | Notes |
|-------------|-------------|-------|
| Right to deletion | Crypto-shredding | DELETE event |
| Right to know | Verification Pack transparency | All metadata accessible |
| Opt-out of sale | N/A (no data sale in protocol) | - |

---

## California AI Transparency Act: capture device manufacturers

> **Added 2026-12-25.** This section lists a provision; it is not a mapping. It was
> written from the chaptered text of [AB 853](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB853)
> (Stats. 2025, ch. 674), which amended the California AI Transparency Act
> (Business and Professions Code §22757 et seq.). The statute text governs.

Section 22757.3.3, operative 1 January 2028, applies to a capture device manufacturer
for capture devices first produced for sale in California on or after that date. To
the extent technically feasible and compliant with widely adopted specifications
adopted by an established standards-setting body, the manufacturer is to:

- give the user the option to include in captured content a latent disclosure that
  conveys the manufacturer's name, the name and version number of the capture
  device, and the time and date of the content's creation or alteration; and
- embed latent disclosures in captured content by default.

"Capture device" is defined in §22757.1. A violation of the chapter carries a civil
penalty of $5,000 per violation (§22757.4).

| Element of §22757.3.3 | CPP v1.4 field or mechanism | What is not established |
|-----------------------|-----------------------------|-------------------------|
| Manufacturer name; device name and version | `DeviceInfo` (`Manufacturer`, `Model`, `FirmwareVersion`; CPP v1.4 §2.2) | Whether these fields satisfy the statute's wording |
| Time and date of creation or alteration | Capture event `Timestamp`; external time-stamp (RFC 3161) where used | CPP records capture; it does not record later alteration of the content |
| Disclosure carried in the content, on by default | CPP evidence is a signed record kept beside the content. Carriage inside a C2PA manifest is described in [C2PA-Interoperability.md](../docs/C2PA-Interoperability.md) | Whether a CPP record, alone or inside a manifest, is a "latent disclosure" as the Act defines it |
| "Widely adopted specifications adopted by an established standards-setting body" | — | No claim is made that CPP is such a specification |

Implementing CPP does not constitute compliance with this Act. Other duties under the
Act fall on covered providers of generative AI systems (from 2 August 2026) and on
large online platforms and generative-AI hosting platforms (from 1 January 2027);
CPP does not address them.

---

## Summary by Conformance Level

### Bronze Level
- Basic GDPR compliance (privacy by design)
- Event integrity and chain linking
- Completeness Invariant

### Silver Level
- Enhanced audit trail (daily TSA)
- Better timestamp evidence
- PHASH recovery registration

### Gold Level
- Full forensic evidence grade
- Per-capture external timestamp
- Biometric attestation (ACE)
- Suitable for legal proceedings

---

## Disclaimer

This mapping is informational only. Consult legal counsel for specific compliance requirements.

---

**Document ID:** VSO-CPP-REG-001  
**Version:** 1.0  
**Date:** 2026-01-18
