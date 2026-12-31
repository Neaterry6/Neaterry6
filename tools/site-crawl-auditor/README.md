# Site Crawl Auditor

[![CI](https://github.com/Neaterry6/Neaterry6/actions/workflows/tools-ci.yml/badge.svg)](https://github.com/Neaterry6/Neaterry6/actions/workflows/tools-ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![License](https://img.shields.io/badge/license-MIT-green)

A polite, dependency-free crawler for **sites you own or are authorized to test**. It discovers your sitemap, audits every listed page, and reports broken pages, SEO/meta problems, and response-time behaviour — including a first-window vs last-window comparison so you can spot cache warm-up or degradation under crawl load.

## Features
- Sitemap discovery via `robots.txt`, `/sitemap.xml`, `/sitemap_index.xml`; follows sitemap indexes and `.xml.gz`
- Same-host only — it never wanders onto third-party sites
- Link/page status check (4xx/5xx/timeouts), response time, page weight, avg + p95
- SEO/meta audit: title, meta description, canonical, H1 count, image `alt` text
- First-window vs last-window latency comparison
- JSON + CSV reports for CI or spreadsheets
- Deliberately bounded: default concurrency **5** (hard cap 20), default max **200** pages, ownership confirmation prompt

## Install
```bash
git clone https://github.com/Neaterry6/Neaterry6
cd Neaterry6/tools/site-crawl-auditor && pip install -e .
pip install -e .
```

## Usage
```bash
site-crawl-auditor https://your-site.example
site-crawl-auditor https://your-site.example --max-pages 500 --concurrency 10 --json report.json --csv report.csv
site-crawl-auditor http://localhost:3000 --no-sitemap
```
Exit code is non-zero when error pages are found, so it drops straight into CI.

## Responsible use
Only audit sites you own or have explicit permission to test. This is an auditor, not a load/stress or denial-of-service tool: concurrency is capped, requests identify themselves in the User-Agent, and there is no evasion, spoofing, or rate-limit bypass.

## Development
```bash
python -m unittest discover -s tests -v
```
MIT © Akewushola Abdulbakri Temitope (Neaterry6)
