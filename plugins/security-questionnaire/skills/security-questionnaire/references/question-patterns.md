# Common question patterns and what answers them

Questionnaires phrase the same underlying question many different ways. This
file is a starting point for recognizing the *intent* behind a question so
you search the right supplied documents for evidence — it is not a source of
answers itself. Every answer still needs a citation to a real document the
user supplied; nothing here licenses an answer on its own.

| Question intent, as commonly phrased | Look for evidence in |
|---|---|
| Encryption at rest / in transit ("Is data encrypted?", "TLS version?") | Architecture docs, SOC 2 report (CC6.1), cloud provider configuration exports |
| Access control / least privilege ("How is access restricted?", "RBAC?") | Access control policy, SOC 2 (CC6.1–CC6.3), IAM configuration |
| Incident response ("Do you have an IR plan?", "Breach notification time?") | Incident response plan, SOC 2 (CC7.3–CC7.5), past incident reports (redacted) |
| Business continuity / disaster recovery ("RTO/RPO?", "Backup frequency?") | BCDR plan, backup policy, SOC 2 (A1.2) |
| Third-party / subprocessor risk ("List your subprocessors", "Vendor review process?") | Subprocessor list, vendor risk management policy, DPA |
| Data retention / deletion ("How long is data kept?", "Deletion on request?") | Data retention policy, DPA, privacy policy |
| Penetration testing / vulnerability management ("Last pentest date?", "Patch cadence?") | Pentest summary report, vulnerability management policy, patch SLA document |
| Employee security training / background checks | Security awareness training policy, HR background-check policy |
| Compliance certifications ("SOC 2? ISO 27001? ISO 27701?") | The certificate or report itself — never answer "yes" from memory of what a certification usually covers; the actual document must be supplied |
| Physical security ("Data center controls?") | Cloud provider's own compliance documentation (e.g. AWS/Azure/GCP SOC reports), since most SaaS vendors don't run their own data centers |
| Data residency / location ("Where is data stored?") | Cloud region configuration, DPA Annex, architecture docs |
| Multi-tenancy / data isolation ("How is my data separated from other customers?") | Architecture docs describing tenant isolation design |

## A note on confidence tiers

When drafting, tag each answer internally (for `review-notes.md`, never shown
in the client-facing file) with one of:

- **Sourced** — a specific document and section supports this exact claim.
- **Inferred** — a document supports something close but not word-for-word
  (e.g. the policy says "encrypted using industry-standard algorithms"
  but the question asks for a specific cipher). Flag these for the user
  to confirm the specific claim before it goes out.
- **Needs your review** — no supplied document addresses this question at
  all. Leave the answer cell blank; never write a soft "yes" or "partial"
  to avoid an empty-looking row.

A present-tense claim about a control that a document describes as planned
or in-progress is always "Needs your review," never "Sourced" — see
`SKILL.md`'s rule on this.
