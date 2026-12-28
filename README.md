# Mirage — Cybersecurity Portfolio

**Mirage — Cybersecurity Analyst | SOC Operations | Digital Forensics | Detection Engineering | DevSecOps | Application Security**

Cyber Security student at the University of Mines and Technology (UMaT), Ghana. Completed cybersecurity practical labs; **awaiting NextPath Ghana certification** (not yet awarded — stated honestly wherever credentials are mentioned).

This repository is the front door to a ten-project, hands-on cybersecurity portfolio. Every project is a real, runnable application with automated tests that were actually executed, synthetic/authorised-lab data only, professional documentation, reproducible demonstrations, and a QA record (`qa/QA_REPORT.md` in each repository).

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

- **270 automated tests passed, 0 skipped, 0 failed** across the ten projects — re-verified on final `main` branches after the zero-skip completion cycle (2026-12-27), including a full CI run per repository. The former P03 symlink test now executes on every platform (real symlink; unprivileged-Windows junction fallback).
- **Review:** these projects were built with AI coding assistance. P02 had a separate AI-agent QA review. The other nine were re-checked in the main AI session, so they have not had an independent review. Details are in each `qa/QA_REPORT.md`.
- **Post-audit remediation merged (2026-12-27):** SEC-01/SEC-02 (no default credentials, expiring sessions, login throttling) merged into P05–P10 and SEC-03/SEC-05 (script lint, Compose localhost scoping) into P01–P03 via reviewed merge commits. Remaining documented limitations: per-process login throttling (single-node lab scope), demo-script Bandit LOWs (lab tooling only), P01 API container build and run verified in Docker; its optional Wazuh stack does not start (indexer certificate permission error).
- **P04** local pipeline verdict is `PASS_WITH_SKIPS`: container build/Trivy stages could not run in the authoring environment (Docker daemon down, Trivy absent) and are recorded as NOT_EXECUTED locally; they execute in GitHub Actions (green).
- All data is synthetic or authorised-local-lab only. No real credentials, customer data, or third-party systems were touched.

## Technology stack (portfolio-wide)

Python 3.11 · FastAPI · Uvicorn · Pydantic · SQLite · Jinja2 · pytest · Ruff · Bandit · pip-audit · GitHub Actions · Docker/Compose (static validation where the daemon was unavailable) · Kubernetes manifests · Sigma/YAML · MITRE ATT&CK

## Skills demonstrated

SOC monitoring & alert triage · log analysis · detection engineering · MITRE ATT&CK mapping · digital forensics & evidence integrity · chain of custody · incident response · threat intelligence handling · DevSecOps & CI/CD security · application security assessment · vulnerability management · cloud posture · fintech fraud monitoring · GRC & risk management · phishing analysis & awareness · secure software development · technical documentation

## How to explore

For each project: clone the repository, create a Python 3.11 environment, install `requirements.txt`, then run its documented demo and tests — every README has the exact commands, architecture diagram, design/security/limitations docs, and real evidence (test output, demo transcripts, generated reports). Suggested path:

1. **Start with P01** (SOC dashboard screenshot in its README) or **P02** (pure CLI, runs anywhere) for a five-minute evaluation.
2. **P04** if you want to inspect the live GitHub Actions security pipeline (Screenshots/evidence in-repo; CI badge on its README).
3. **P03** for the forensic case-report screenshot and chain-of-custody walkthrough.

Web projects (P05–P10) require the three `<PREFIX>_PASSWORD` environment variables from their `.env.example` before first start (no default credentials by design); their demos inject isolated lab credentials automatically.

## Visual evidence (genuine captures)

- SOC Operations Dashboard (P01): https://github.com/JeshurunMwinikunsagiWanye101/mirage-soc-monitoring-lab/blob/main/docs/screenshots/soc-dashboard.png
- Forensic Case Report (P03): https://github.com/JeshurunMwinikunsagiWanye101/mirage-digital-forensics-workbench/blob/main/docs/screenshots/case-report.png
- Incident Response Dashboard (P05): https://github.com/JeshurunMwinikunsagiWanye101/mirage-incident-response-platform/blob/main/docs/screenshots/dashboard.png
- OWASP Workbench Dashboard (P06): https://github.com/JeshurunMwinikunsagiWanye101/mirage-owasp-assessment-platform/blob/main/docs/screenshots/dashboard.png
- Cloud Posture Dashboard (P07): https://github.com/JeshurunMwinikunsagiWanye101/mirage-cloud-security-monitor/blob/main/docs/screenshots/dashboard.png
- Fintech Monitoring Dashboard (P08): https://github.com/JeshurunMwinikunsagiWanye101/mirage-ghana-fintech-security/blob/main/docs/screenshots/dashboard.png
- GRC Dashboard (P09): https://github.com/JeshurunMwinikunsagiWanye101/mirage-cybersecurity-grc-platform/blob/main/docs/screenshots/dashboard.png
- Phishing Analysis Dashboard (P10): https://github.com/JeshurunMwinikunsagiWanye101/mirage-phishing-analysis-platform/blob/main/docs/screenshots/dashboard.png

All captures are genuine screenshots of the running applications seeded with bundled synthetic data. P02 (CLI) and P04 (CI pipeline) demonstrate via transcripts/reports and live Actions runs instead.

## Security & ethical scope

All ten projects use synthetic or authorised-local-lab data only. No real credentials, customer data, malware, credential harvesting, or unauthorised scanning exists in any repository. Each project documents its security controls and limitations (`docs/SECURITY.md`, `docs/LIMITATIONS.md`).

## Contact

- GitHub: https://github.com/JeshurunMwinikunsagiWanye101
- No public email is listed here; please reach out via GitHub.

---
*Mirage — built as a verifiable demonstration of practical cybersecurity engineering. Certificate: awaiting NextPath Ghana issuance.*
