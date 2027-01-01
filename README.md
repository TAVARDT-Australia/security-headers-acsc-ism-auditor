<p align="center">
  <a href="https://ag.tavardt.com/au/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# HTTP Security Headers & ACSC ISM & APP 11 Auditor

[![CI](https://github.com/TAVARDT-Australia/security-headers-acsc-ism-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Australia/security-headers-acsc-ism-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/au/security-headers-check/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

ACSC Information Security Manual (ISM) / Essential Eight web hardening and Australian Privacy Principle 11 (APP 11) technical safeguards

***

## 1. Technical & Regulatory Scope

* **Strict-Transport-Security (HSTS)** (`max-age >= 31536000s`)
* **Content-Security-Policy (CSP)**
* **Clickjacking Defence (X-Frame-Options / frame-ancestors)**
* **X-Content-Type-Options (nosniff)**
* **Referrer-Policy**
* **Permissions-Policy**
* **Server Banner Minimisation (Server / X-Powered-By)**

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.com.au
python scanner.py https://your-site.com.au --markdown --strict
```

```text
==============================================================
  TAVARDT: HTTP Security & ACSC ISM & APP 11 Auditor
==============================================================
  Target: https://your-site.com.au
  Score:  [####################] 100/100 (Grade A+)
  Status: COMPLIANT (>= 80)
==============================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: HTTP Security Audit
on: [push, pull_request]

jobs:
  http-security:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Australia/security-headers-acsc-ism-auditor@v1
        with:
          target: https://your-site.com.au
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this scanner align with ACSC ISM and APP 11?

APP 11 requires reasonable steps to protect personal information from misuse and unauthorised access. ACSC ISM controls recommend HSTS, CSP, `X-Content-Type-Options`, and server banner minimisation.

### 2. Why does HSTS require `max-age >= 31536000`?

A minimum 12-month HSTS `max-age` prevents TLS downgrade attacks and aligns with Australian Government HTTPS standards.

### 3. Why does exposing `Server` or `X-Powered-By` versions trigger a warning?

ACSC hardening guidance recommends minimising software version disclosures so attackers cannot trivially match banners to known exploits.

### 4. Does `CSP frame-ancestors` pass the clickjacking check?

Yes. Either `X-Frame-Options` or `frame-ancestors` inside `Content-Security-Policy` satisfies the requirement.

### 5. How can Australian teams automate this audit before release?

Run the GitHub Action with `strict: "true"` or execute `python scanner.py https://your-site.com.au --strict` in CI.

***

## Useful Links

* **Free Web Analyser:** https://tools.tavardt.com/au/security-headers-check/
* **Corporate Portal:** https://your-site.com.au
* **Technical Contact:** https://ag.tavardt.com/au/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
