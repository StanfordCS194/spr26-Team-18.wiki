We found a CVE:
ID: GHSA-27jp-wm6q-gp25

  Title: sqlparse — formatting a list of tuples causes denial of service

  Severity: Moderate (CWE-770: resource exhaustion / no allocation limit)

  Published: February 13, 2026

  Affected: sqlparse all versions < 0.5.4 — fixed in 0.5.4

  What it does: Passing a long list of tuples to sqlparse's SQL formatter causes the process to hang indefinitely. It never returns, consuming 100% CPU until killed.


Why Trivy missed it: Trivy's uv/pyproject parser skips [project].dependencies in pyproject.toml — it only reads lockfiles. Our scanner reads the dependency declarations directly, which is how we caught it.

  OSV link: https://osv.dev/vulnerability/GHSA-27jp-wm6q-gp25




<img width="2482" height="1000" alt="image" src="https://github.com/user-attachments/assets/16d74dc7-e8a6-41b0-ac56-c189fd413031" />
