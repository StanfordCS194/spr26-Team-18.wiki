

## O1: Build a reliable multi-axis compliance scanner that surfaces actionable findings from real codebases


| Key Result | Notes | Score |
|---|---|---|
| KR1 | Successfully run end-to-end scans on at least 5 open-source repositories | 0.5 |
| KR2 | Surface at least 3 distinct compliance issues across 2 or more legal axes per scanned repo | 0.3 |
| KR3 | All findings include filename, line number, plain-language issue description, and mapped regulation | 0.3 |
| KR4 | At least 4 independent scanners (e.g. HIPAA, COPPA, licensing, logging) operational at demo | 0.5 |

---

## O2: Ground scanner findings in current legislation via a maintained bill database


| Key Result | Notes | Score |
|---|---|---|
| KR1 | Legislation database populated and queryable with bills relevant to each scanner domain | 0.5 |
| KR2 | Nightly update pipeline implemented and successfully refreshing bill data | 0.3 |
| KR3 | Each scanner demonstrably draws context from the bill database when generating findings | 0.3 |
| KR4 | At least one finding per scan links to a specific bill or regulation by name | 0.3 |

---


## O3: Deliver a compliance report that is understandable and actionable for non-legal users


| Key Result | Notes | Score |
|---|---|---|
| KR1 | Report organizes findings by compliance axis with severity ratings | 0.5 |
| KR2 | Each finding includes a plain-language explanation readable by a non-lawyer | 0.3 |
| KR3 | Achieve an average clarity/usefulness score of 4/5 or higher during demo feedback | 0 |
| KR4 | Viewer can identify highest-priority remediation action within 5 minutes of opening report | 0 |

---
## O4: Deliver accurate and actionable financial compliance findings from user-provided company information and documents

| Key Result | Notes | Score |
|---|---|---|
| KR1 | Company intake form operational, capturing size, seed round, operating state, and domain | 0 |
| KR2 | Financial compliance agent successfully ingests and scans at least 2 types of user-provided documents (e.g. tax filings, financial statements) | 0 |
| KR3 | Agent surfaces findings across at least 2 distinct financial compliance axes (e.g. IRS reporting requirements, state-level obligations) | 0 |
| KR4 | All findings are ranked by severity and include a plain-language explanation of the compliance risk | 0 |
| KR5 | Successfully run financial compliance scans on at least 3 simulated or real startup profiles at demo | 0 |

---

# Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes | Score |
|---|---|---|---|
| Scanner coverage | Number of distinct compliance axes with a working scanner at demo | Goal is at least 4 operational scanners | 0.5 |
| Finding specificity | Percentage of findings that include filename and line number | Measures actionability of scanner output | 0.3 |
| Legal grounding rate | Percentage of findings mapped to a specific bill or regulation | Measures effectiveness of legislation database integration | 0.3 |
| Repos successfully scanned | Number of open-source repos scanned end-to-end without errors | Goal is 5 repos by demo day | 0.5 |
| Issues surfaced per repo | Average number of distinct compliance findings per scanned repo | Measures scanner sensitivity and coverage depth | 0.3 |
| Report clarity score | User-rated score (1–5) on readability of plain-language findings | Collected during demo feedback | 0 |
| Nightly pipeline success rate | Percentage of successful bill database refresh cycles | Measures reliability of legislation ingestion infrastructure | 0.3 |
| Time to first finding | Time from repo connection to first compliance finding displayed | Goal is under 2 minutes for demo | 0 |
|Comparison to Trivy | Most popular DevSecOps open-source security vulnerability scanner that only uses static scanning| Goal is to at least match, and find more vulnerabilities|0|