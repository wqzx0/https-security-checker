# HTTPS Security Checker

![Python](https://img.shields.io/badge/Python-3.15%2B-555555) ![Type](https://img.shields.io/badge/Type-CLI-555555)

An interactive Python console utility for reviewing website HTTPS and network posture. Developed by [wqzx0](https://github.com/wqzx0).

## Features

- TLS protocol and certificate inspection
- HTTP security-header and redirect analysis
- DNS, WHOIS and connectivity checks
- Structured console summaries

## Quick start

Recommended interpreter: Python 3.15.3 (`.python-version`).

Requires Python 3.15+, internet access for remote checks and the listed dependencies.

```bash
git clone https://github.com/wqzx0/https-security-checker.git
cd https-security-checker
python -m venv .venv
# Activate .venv, then:
python -m pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

Enter an authorized target in the console. Set `HTTPS_CHECKER_SKIP_AUTO_INSTALL=1` to disable automatic dependency installation when modules are missing.

## Limitations and responsible use

For educational and authorized defensive use only. This is a focused utility, not a replacement for a comprehensive security review. Results depend on the network path, CDN behavior, DNS caching and endpoint state.

[MIT License](LICENSE)
