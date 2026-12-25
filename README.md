# Awesome-Enterprise-Risk-Management

## Top Enterprise Risk Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Governance, Risk & Compliance (GRC), Risk Registers & Heatmaps, Continuous Control Monitoring, Regulatory Compliance (ISO 27001, SOC 2, NIST, GDPR/DPDP), Third-Party Risk (TPRM) & Internal Audit Management*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Risk Management (ERM)**. These Governance, Risk, and Compliance (GRC) platforms, compliance-as-code scanners, and audit workbenches enable organizations to maintain dynamic risk registers, map controls across regulatory frameworks (ISO 27001, SOC 2, NIST CSF, PCI-DSS, HIPAA, GDPR, India DPDP), automate evidence collection, assess third-party vendor risks (TPRM), and manage internal audit lifecycles.



**Examples** include Oracle Risk Management & Compliance, Archer IRM, ServiceNow Governance, Risk, and Compliance (GRC), MetricStream, LogicGate Risk Cloud, Diligent One Platform, AuditBoard, OneTrust, Riskonnect, and Resolver (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack open-source GRC & risk register suites (Eramba, CISO Assistant, SimpleRisk, MONARC, verinice), continuous cloud/infrastructure compliance-as-code scanners (Prowler, OpenSCAP, Cloud Custodian, Steampipe), and vulnerability/audit orchestration tools (DefectDojo, Wazuh, OpenGRC) — ideal for CISOs, GRC leads, risk officers, internal auditors, and compliance engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Risk Management and Compliance](https://oracle.com)** | Enterprise risk and financial governance cloud utilizing AI-driven access controls, Segregation of Duties (SoD) monitoring, and automated audit workflows across Oracle ERP/HCM. | ~$200–$275/user/month (add-on to Oracle Cloud ERP; custom quote) | No self-serve free tier or trial; evaluation via scheduled live demo or guided PoC with sales | ~$649.4B market cap (FY26 revenue: $67.36B) |
| **[ServiceNow Governance, Risk, and Compliance (GRC / IRM)](https://servicenow.com)** | Connected enterprise risk platform embedding continuous control monitoring, policy lifecycle management, vendor risk, and audit workflows directly into IT and business operations. | ~$50,000–$100,000+/year (~$125–$375+/operator/month) | No public free tier or self-serve trial; custom live demo/PoC via sales (temp dev instance for existing customers) | ~$81B–$83B market cap (FY25 revenue: $13.28B) |
| **[OneTrust](https://onetrust.com)** | Enterprise trust intelligence platform uniting privacy & consent management (GDPR/CCPA/DPDP), third-party vendor risk (TPRM), AI governance, and ethics/compliance workflows. | ~$10,000/year minimum contract | No free tier or self-serve trial; evaluation via sales-coordinated demo | ~$4.5B valuation (~$500M–$550M ARR) |
| **[Resolver (by Kroll)](https://resolver.com)** | Risk intelligence and incident management platform connecting enterprise risk assessments, internal audit, compliance, and corporate security investigations. | ~$10,000/year for basic entry module (~$35,000–$60,000+/year typical) | No free tier or self-serve trial; evaluation via custom product demo and guided walkthrough | ~$4.2B parent valuation (Kroll; ~$1.3B–$1.8B parent rev.) |
| **[Diligent One Platform](https://diligent.com)** | Unified GRC, audit, and board governance platform connecting enterprise risk registers, internal audit analytics (ACL), ESG compliance, and executive board reporting. | ~$5,000/year entry-level single-module (scales to $100,000+/year) | No free tier or self-serve trial; evaluation via personalized product demo with sales | ~$3.1B–$4.4B valuation (~$500M–$600M+ ARR) |
| **[AuditBoard](https://auditboard.com)** | Cloud-native audit, risk, ESG, and InfoSec compliance platform streamlining SOX testing, internal audits, automated evidence collection, and cross-framework control mapping. | ~$21,000–$46,000+/year baseline mid-market contract | No free tier or self-serve trial; evaluation via formal product demo and sales consultation | >$3.0B valuation (>$200M ARR) |
| **[Archer Integrated Risk Management (IRM)](https://archerirm.com)** | Industry-benchmark enterprise GRC platform uniting IT/cyber risk, operational risk, third-party governance, business resiliency, and regulatory compliance management. | ~$55,000–$80,000+/year entry-level SaaS deployment | No free tier or self-serve trial; evaluation via customized demo and consultation | >$2.0B valuation (~$220M–$255M est. rev.) |
| **[MetricStream](https://metricstream.com)** | Enterprise GRC and Integrated Risk Management suite delivering AI-powered cyber risk quantification, operational resilience, compliance management, and internal audit orchestration. | ~$60,000–$75,000/year baseline single-module deployment | No free tier or self-serve trial; evaluation via personalized demo with sales | ~$478M valuation (~$100M–$250M est. rev.) |
| **[Riskonnect](https://riskonnect.com)** | Integrated Risk Management (IRM) software uniting enterprise risk registers, business continuity planning, third-party risk, health/safety, and claims management. | ~$30,000/year for baseline ~10-user module (~$283,000+/year full IRM) | No free tier or self-serve trial; evaluation via scheduled live demo and sales consultation | ~$100M–$160M+ est. rev. (PE-backed; valuation undisclosed) |
| **[LogicGate Risk Cloud](https://logicgate.com)** | Agile, no-code GRC platform empowering risk and compliance teams to build connected risk registers, automated control testing, SOC 2/ISO mapping, and board reporting. | ~$10,000–$25,000+/year for smaller setups | No free tier or self-serve trial; evaluation via custom demo and sales consultation | ~$49M est. ARR ($156M–$166M funding; valuation undisclosed) |



## Open-Source GitHub Projects



- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  

  Flagship modern, open-source GRC and cyber risk management platform supporting 60+ built-in frameworks (ISO 27001, SOC 2, NIST CSF, GDPR, DORA, NIS2), risk matrices, continuous audits, and EBIOS RM assessments.



- **[Eramba (`eramba/eramba`)](https://github.com)**  

  Comprehensive, enterprise-grade open-source Governance, Risk, and Compliance (GRC) suite covering security policies, risk registers, compliance mapping, third-party audits, and automated review workflows.



- **[SimpleRisk (`simplerisk/bundles`)](https://github.com)**  

  Popular, accessible open-source Enterprise Risk Management system allowing risk managers to submit risks, plan mitigations, facilitate management reviews, and prioritize treatment plans.



- **[MONARC (`monarc-project/MonarcAppFO`)](https://github.com)**  

  Open-source information security risk analysis and assessment platform developed by CASES Luxembourg enabling structured ISO 27005 risk modeling, asset catalogs, and automated recommendations.



- **[verinice (`SerNet/verinice`)](https://github.com)**  

  Mature open-source Information Security Management System (ISMS) and risk management tool supporting ISO 27001, BSI IT-Grundschutz, and GDPR data-protection impact assessments.



- **[Prowler (`prowler-cloud/prowler`)](https://github.com)**  

  Leading open-source Cloud Security Posture Management (CSPM) and continuous compliance scanner auditing AWS, Azure, GCP, and Kubernetes against CIS, SOC 2, ISO 27001, HIPAA, PCI-DSS, and GDPR.



- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com)**  

  CNCF open-source rules engine for cloud governance, continuous compliance enforcement, real-time remediation, and cost/security policy-as-code across AWS, Azure, and GCP.



- **[Steampipe + Powerpipe (`turbot/powerpipe` & `turbot/steampipe`)](https://github.com)**  

  Developer-friendly open-source compliance-as-code dashboards and SQL engines running thousands of automated CIS, NIST, SOC 2, and PCI-DSS benchmark checks across cloud and SaaS APIs.



- **[OpenSCAP (`OpenSCAP/openscap`)](https://github.com)**  

  NIST-certified open-source security compliance and vulnerability auditing toolkit evaluating Linux/enterprise endpoints against SCAP, CIS Benchmarks, and DISA STIG baselines.



- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com)**  

  Industry-standard open-source Application Security Posture Management (ASPM) and risk tracking platform deduplicating findings across 150+ security scanners with SLA risk scoring.



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Comprehensive open-source XDR and SIEM platform featuring built-in regulatory compliance modules (PCI-DSS, GDPR, HIPAA, NIST 800-53, TSC/SOC 2) and continuous file integrity monitoring.



- **[OSCAL & Compliance Trestle (`oscal-compass/compliance-trestle`)](https://github.com)**  

  IBM-initiated open-source Python SDK and CLI implementing NIST's Open Security Controls Assessment Language (OSCAL) for Git-versioned, machine-readable Compliance-as-Code.



- **[Open Policy Agent (`open-policy-agent/opa`) & Kyverno (`kyverno/kyverno`)](https://github.com)**  

  CNCF graduated declarative policy-as-code engines enforcing preventive compliance guardrails across CI/CD pipelines, Kubernetes clusters, Terraform plans, and microservices.



- **[Fides (`ethyca/fides`)](https://github.com)**  

  Leading open-source data privacy engineering platform (OneTrust alternative) automating data mapping, GDPR/CCPA/DPDP data-subject requests (DSRs), and consent governance.



- **[Klaro (`kiprotect/klaro`) & Orejime](https://github.com)**  

  Lightweight, privacy-respecting open-source Consent Management Platforms (CMP) helping enterprises comply with GDPR, ePrivacy, and regional data protection regulations.



- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrids widely used by GRC and internal audit teams to build customizable risk matrices, SOC 2 control trackers, and vendor questionnaires.



- **[Formbricks (`formbricks/formbricks`) & LimeSurvey (`LimeSurvey/LimeSurvey`)](https://github.com)**  

  Open-source survey and assessment engines used by Third-Party Risk Management (TPRM) teams to distribute and score vendor security and compliance questionnaires.



- **[Outline (`outline/outline`) & BookStack (`BookStackApp/BookStack`)](https://github.com)**  

  Modern open-source knowledge bases hosting version-controlled corporate security policies, business continuity plans (BCP/DR), and incident response playbooks with SSO.



- **[Shuffle (`Shuffle/Shuffle`) & TheHive (`TheHive-Project/TheHive`)](https://github.com)**  

  Open-source SOAR and incident case-management platforms automating risk-event triage, evidence collection, and regulatory breach-notification workflows.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**
