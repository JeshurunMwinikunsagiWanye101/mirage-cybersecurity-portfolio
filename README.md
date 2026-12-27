# Mirage — Cybersecurity Portfolio

**Mirage — Cybersecurity Analyst | SOC Operations | Digital Forensics | Detection Engineering | DevSecOps | Application Security**

Cyber Security student at the University of Mines and Technology (UMaT), Ghana. Completed cybersecurity practical labs; **awaiting NextPath Ghana certification** (not yet awarded — stated honestly wherever credentials are mentioned).

This repository is the front door to a ten-project, hands-on cybersecurity portfolio. Every project is a real, runnable application with automated tests that were actually executed, synthetic/authorised-lab data only, professional documentation, reproducible demonstrations, and an independent review trail (`qa/QA_REPORT.md` in each repository).

## Project directory

| # | Project | Repository | What it demonstrates |
|---|---|---|---|
| 01 | Enterprise SOC Monitoring and Detection Lab | [mirage-soc-monitoring-lab](https://github.com/JeshurunMwinikunsagiWanye101/mirage-soc-monitoring-lab) | Log ingestion (Sysmon/Windows/Linux), 12 detection rules, severity + MITRE ATT&CK mapping, triage workflow, live dashboard, analyst reports |
| 02 | Threat Detection Engineering Toolkit | [mirage-threat-detection-toolkit](https://github.com/JeshurunMwinikunsagiWanye101/mirage-threat-detection-toolkit) | Sigma rule library/validation, condition engine, ATT&CK coverage, TP/FP/FN evaluation on synthetic datasets, CLI + reports |
| 03 | Digital Forensics Investigation Workbench | [mirage-digital-forensics-workbench](https://github.com/JeshurunMwinikunsagiWanye101/mirage-digital-forensics-workbench) | Case/evidence management, SHA-256 integrity, chain of custody, RBAC, tamper detection, case reports |
| 04 | Advanced DevSecOps Security Pipeline | [mirage-devsecops-security-pipeline](https://github.com/JeshurunMwinikunsagiWanye101/mirage-devsecops-security-pipeline) | CI security gates (lint/SAST/dependency/secret/SBOM/container/manifests), GitHub Actions, honest PASS_WITH_SKIPS reporting, rollback demo |
| 05 | Incident Response and Threat Intelligence Platform | [mirage-incident-response-platform](https://github.com/JeshurunMwinikunsagiWanye101/mirage-incident-response-platform) | Incident lifecycle, severity scoring, IOC management + offline enrichment, MITRE mapping, escalation, audit trail |
| 06 | OWASP Web Application Security Assessment Workbench | [mirage-owasp-assessment-platform](https://github.com/JeshurunMwinikunsagiWanye101/mirage-owasp-assessment-platform) | Authorised assessments, OWASP Top 10 (2021) findings, risk bands, header checks (no network scanning), retesting lifecycle |
| 07 | Cloud Security Posture and Compliance Monitor | [mirage-cloud-security-monitor](https://github.com/JeshurunMwinikunsagiWanye101/mirage-cloud-security-monitor) | Policy-as-code over synthetic Terraform-JSON, posture scoring, remediation tracking (no provider-certification claim) |
| 08 | Ghana Fintech Fraud and Security Monitoring Simulator | [mirage-ghana-fintech-security](https://github.com/JeshurunMwinikunsagiWanye101/mirage-ghana-fintech-security) | GHS transaction ingestion, configurable risk scoring, investigation queue, analyst decisions |
| 09 | Cybersecurity GRC and Risk Assessment Platform | [mirage-cybersecurity-grc-platform](https://github.com/JeshurunMwinikunsagiWanye101/mirage-cybersecurity-grc-platform) | Asset/risk/control/policy registers, ISO 27001:2022 subset mapping, acceptance guardrails, compliance reporting |
| 10 | Phishing Analysis and Security Awareness Platform | [mirage-phishing-analysis-platform](https://github.com/JeshurunMwinikunsagiWanye101/mirage-phishing-analysis-platform) | Header/auth analysis, lookalike-domain detection, link/attachment metadata indicators, user reporting, awareness content |

## Verification status (honest summary)

- **269 automated tests passed** across the ten projects (1 platform-privilege skip in P03), re-verified after the post-audit remediation merges (2026-12-27) — see the programme's `POST_MERGE_TEST_RESULTS.md`.
- **P02** passed a fully independent QA review. For the other nine, QA was performed by the portfolio director in a separate verification pass after each build because the platform's subagent capacity was exhausted mid-programme; this limitation is disclosed in every `qa/QA_REPORT.md` rather than concealed.
- **Post-audit remediation merged (2026-12-27):** SEC-01/SEC-02 (no default credentials, expiring sessions, login throttling) merged into P05–P10 and SEC-03/SEC-05 (script lint, Compose localhost scoping) into P01–P03 via reviewed merge commits. Remaining documented limitations: per-process login throttling (single-node lab scope), demo-script Bandit LOWs (lab tooling only), P01 Docker runtime unverified (no daemon).
- **P04** local pipeline verdict is `PASS_WITH_SKIPS`: container build/Trivy stages could not run in the authoring environment (Docker daemon down, Trivy absent) and are recorded as NOT_EXECUTED locally; they execute in GitHub Actions (green).
- All data is synthetic or authorised-local-lab only. No real credentials, customer data, or third-party systems were touched.

## Technology stack (portfolio-wide)

Python 3.11 · FastAPI · Uvicorn · Pydantic · SQLite · Jinja2 · pytest · Ruff · Bandit · pip-audit · GitHub Actions · Docker/Compose (static validation where the daemon was unavailable) · Kubernetes manifests · Sigma/YAML · MITRE ATT&CK

## Skills demonstrated

SOC monitoring & alert triage · log analysis · detection engineering · MITRE ATT&CK mapping · digital forensics & evidence integrity · chain of custody · incident response · threat intelligence handling · DevSecOps & CI/CD security · application security assessment · vulnerability management · cloud posture · fintech fraud monitoring · GRC & risk management · phishing analysis & awareness · secure software development · technical documentation

## How to explore

Start with any project repository: its README has a quickstart, architecture diagram, reproducible demo command, test instructions, and links to design/security/limitations docs plus real evidence (test output, demo transcripts, generated reports).

---
*Mirage — built as a verifiable demonstration of practical cybersecurity engineering. Certificate: awaiting NextPath Ghana issuance.*
