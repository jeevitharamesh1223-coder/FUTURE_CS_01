# FUTURE_CS_01 – Vulnerability Assessment Report

## Future Interns | Cyber Security Task 1

**Project:** Web Application Vulnerability Assessment  
**Author:** Jeevitha Ramesh  
**Domain:** Cyber Security  
**Tools:** Nmap, OWASP ZAP, Chrome Developer Tools

---

## 1. Project Overview

This project focuses on identifying and documenting common web application security misconfigurations through a vulnerability assessment.

The assessment was conducted in a controlled local lab environment using OWASP Juice Shop. The objective was to observe security-related HTTP headers, application responses, and network services, classify potential security findings, and recommend suitable remediation steps.

## 2. Assessment Scope

- **Target application:** OWASP Juice Shop
- **Target URL:** http://localhost:3000
- **Target IP:** 127.0.0.1
- **Environment:** Local testing environment
- **Assessment type:** Passive scanning and manual observation

**Note:** This was a local lab assessment, not an assessment of an external public website.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port and service detection |
| OWASP ZAP | Passive vulnerability assessment |
| Chrome DevTools | Inspecting HTTP requests and response headers |
| Canva | Designing the vulnerability assessment report |

## 4. Methodology

1. Set up OWASP Juice Shop in a local Docker environment.
2. Used Nmap to identify open ports and attempt service detection.
3. Explored application responses using OWASP ZAP passive scanning.
4. Inspected HTTP request and response headers using Chrome Developer Tools.
5. Reviewed the reported alerts and their evidence.
6. Classified findings by severity and documented recommended remediation.

## 5. Findings Summary

The assessment identified the following alert categories:

| Finding | ZAP Severity |
|---|---|
| Content Security Policy Header Not Set | Medium |
| Cross-Domain Misconfiguration | Medium |
| Missing Anti-clickjacking Header | Medium |
| Session ID in URL Rewrite | Medium |
| Private IP Disclosure | Low |
| Timestamp Disclosure | Low |
| X-Content-Type-Options Header Missing | Low |
| Modern Web Application | Informational |

**Important:** Some findings were endpoint-specific or inconsistent across observed responses. Their practical security impact was not established through exploitation.

## 6. Key Observations

- TCP port 3000 was open on the local target.
- A wildcard CORS header was observed on certain responses.
- Security headers were present on some inspected responses, while ZAP reported endpoint-specific inconsistencies.
- A Socket.IO connection identifier was observed in a URL parameter.
- Private IP and timestamp information appeared in application responses.

These observations should be interpreted within the local lab environment and do not independently prove exploitable vulnerabilities.

## 7. Recommended Remediation

- Configure an appropriate Content Security Policy.
- Restrict CORS access to trusted origins where required.
- Apply anti-clickjacking protections consistently.
- Avoid exposing sensitive authentication session identifiers in URLs.
- Remove unnecessary internal IP information from client-visible responses.
- Review whether timestamps need to be exposed.
- Ensure `X-Content-Type-Options: nosniff` is consistently configured.

## 8. Limitations

- Testing was limited to a local OWASP Juice Shop environment.
- Assessment used passive scanning and manual browser inspection.
- No active vulnerability scan or exploitation was performed.
- Findings were not independently validated through penetration testing.
- Some alerts require further investigation to establish their actual impact.

## 9. Project Deliverables

- Vulnerability Assessment Report (PDF)
- Editable PowerPoint report
- Supporting screenshots and assessment evidence

## 10. Conclusion

This project provided practical experience in web application security assessment, HTTP response analysis, vulnerability classification, and security reporting.

It also helped develop an understanding of common security misconfigurations and the importance of documenting findings with clear, actionable remediation recommendations.

---

**Project completed as part of Future Interns – Cyber Security Task 1.**
