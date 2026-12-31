# Web Security Checker

[![CI](https://github.com/Neaterry6/Neaterry6/actions/workflows/tools-ci.yml/badge.svg)](https://github.com/Neaterry6/Neaterry6/actions/workflows/tools-ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![License](https://img.shields.io/badge/license-MIT-green)

Grade your own site's security posture in one command — no dependencies, no account, no data sent anywhere except DNS-over-HTTPS lookups for your domain's public records.

## What it checks
- **Security headers** with an A–F grade: HSTS, CSP (incl. `unsafe-inline` warning), X-Content-Type-Options, clickjacking protection, Referrer-Policy, Permissions-Policy, COOP/CORP, version-disclosure headers — each failure comes with the exact fix
- **TLS**: protocol, cipher, issuer, certificate expiry countdown
- **DNS / email authentication**: A/AAAA/MX/CAA records, SPF, DMARC policy strength
- **Cookies**: Secure / HttpOnly / SameSite flags

## Install & use
```bash
git clone https://github.com/Neaterry6/Neaterry6
cd Neaterry6/tools/web-security-checker && pip install -e .
web-security-checker https://your-site.example
web-security-checker https://your-site.example --json --min-grade B   # CI gate
```

## Responsible use
Built for checking sites you own or administer. It only reads public response headers, the public TLS certificate, and public DNS records — it does not probe, fuzz, or attempt to bypass anything.

## Development
```bash
python -m unittest discover -s tests -v
```
MIT © Akewushola Abdulbakri Temitope (Neaterry6)
