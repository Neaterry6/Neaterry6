# Web & Security Testing Tools

Original, dependency-free Python tools by **Akewushola Abdulbakri Temitope (Neaterry6)** for auditing **sites you own or are authorized to test**. No exploits, no brute force, no credential attacks, no bypasses, no denial-of-service.

| Tool | What it does |
|---|---|
| [site-crawl-auditor](site-crawl-auditor/) | Polite sitemap crawler + link checker + SEO/meta audit + response-time report (JSON/CSV) |
| [web-security-checker](web-security-checker/) | A–F security-header grade, TLS expiry, DNS SPF/DMARC/CAA, cookie flags |
| [authorized-pentest-toolkit](authorized-pentest-toolkit/) | Authorized recon, status-only exposed-path checks, dependency hygiene audit, pentest checklist |

Each tool is standalone-ready (own `pyproject.toml`, tests, README, MIT license) and runs on Python 3.10+ with zero dependencies:

```bash
cd tools/site-crawl-auditor && pip install -e . && site-crawl-auditor https://your-site.example
cd tools/web-security-checker && pip install -e . && web-security-checker https://your-site.example
cd tools/authorized-pentest-toolkit && pip install -e . && authorized-pentest-toolkit checklist
```

A ready-made GitHub Actions workflow testing every tool on Python 3.10–3.12 is in [`../docs/tools-ci.yml.example`](../docs/tools-ci.yml.example) — copy it to `.github/workflows/tools-ci.yml` to enable CI (the automation account cannot write workflow files). Use only on systems you own or have explicit written permission to test.
