# Python Security Audit

> Complete guide to auditing Python projects for security vulnerabilities

## Tools

| Tool | What It Checks | Install |
|------|---------------|---------|
| pip-audit | Known vulns in deps | `pip install pip-audit` |
| Bandit | Code security issues | `pip install bandit` |
| Safety | Dependency vulns | `pip install safety` |
| OSV-Scanner | Multi-ecosystem vulns | `go install github.com/google/osv-scanner/cmd/osv-scanner@latest` |

## Quick Audit

```bash
# Dependency vulnerabilities
pip-audit -r requirements.txt

# Code security issues
bandit -r src/ -f json

# OSV database check
pip install pip-audit
pip-audit --desc
```

## CI/CD Integration

```yaml
# GitHub Actions
- name: Security Audit
  run: |
    pip install pip-audit bandit
    pip-audit -r requirements.txt
    bandit -r src/ -ll
```

## Related
- [OSV Vulnerability Scanner](https://github.com/spinov001-art/osv-vulnerability-scanner)
- [PyPI Supply Chain Checker](https://github.com/spinov001-art/pypi-supply-chain-checker)
- [Free Security APIs](https://github.com/spinov001-art/free-security-apis)
- [npm Security Scanner](https://github.com/spinov001-art/npm-security-scanner)

## License
MIT
