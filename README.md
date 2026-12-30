# Security Pipeline

A ready-made GitHub Actions pipeline that scans your app on every push to `main` or `master` and on every pull request. It fails the build on high-severity findings. There is nothing to configure.

| Scan | Tool | Fails on |
|---|---|---|
| Leaked secrets | Gitleaks | Any secret in the branch's history |
| Risky code | Semgrep | `ERROR` severity |
| Libraries and Docker image | Trivy | `HIGH` or `CRITICAL` with a fix available |
| Running app | OWASP ZAP | High-risk alerts |

## Use it

Add one file to your repo, `.github/workflows/security.yml`, and paste this in without changing anything:

```yaml
name: Security Pipeline

on:
  push:
    branches: [main, master]
  pull_request:

permissions:
  contents: read

jobs:
  security:
    uses: TANGHUIZHI-rgp/security-pipeline/.github/workflows/security.yml@v1
```

## What it works out for you

- **Dockerfile:** uses the one closest to the main folder.
- **Port:** starts your app and checks which port answers like a website.
- **Language:** Semgrep applies only the rules that match your code.

## What your repo needs

- **For the secrets, code and library scans:** nothing extra.
- **For the image and live app scans:** a `Dockerfile` for a web app that starts on its own. Without a `Dockerfile`, these two scans are skipped with a warning. If the app needs a separate database or secret keys to start, the live app scan fails and shows the app's log.

Reports are saved under **Artifacts** on each run's summary page.

## Limits

- ZAP does not log in, so it tests public pages only.
- ZAP attacks a temporary copy of your app on GitHub's machine, never your live site.
- In a repo with several apps, only the one with the closest `Dockerfile` gets the image and live app scans.
- A green run means these tools found nothing high. It does not prove an app is secure.
