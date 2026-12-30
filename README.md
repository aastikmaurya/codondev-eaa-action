# CodonDev EAA & WCAG Accessibility Audit (GitHub Action + Badge)

[![EAA Accessibility Score](https://www.codondev.com/api/badge?url=www.codondev.com)](https://www.codondev.com/)

Check any live URL for **WCAG 2.2 AA / European Accessibility Act (EAA / EN 301 549)** failures and fake overlay widgets (`accessiBe`, `UserWay`, `AudioEye`, `EqualWeb`, `Recite Me`, `OneTap`) right inside GitHub Actions — **zero API key required**.

Every run prints a permanent shareable report URL (`https://www.codondev.com/r/<id>`) to the GitHub Job Summary.

## Quickstart

```yaml
name: EAA Accessibility Check
on:
  workflow_dispatch:
  schedule:
    - cron: '0 9 * * 1'
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: aastikmaurya/codondev-eaa-action@v1
        with:
          url: https://your-store.com
          min-score: 75
```

## Live README Badge

```markdown
[![EAA Accessibility Score](https://www.codondev.com/api/badge?url=your-store.com)](https://www.codondev.com/)
```

## Full Chromium Audits & Patches

This Action runs fast edge HTML audits. For full headless Playwright + `axe-core` desktop/mobile/keyboard audits, JS-injected overlay detection, and white-label PDF remediation packs, visit [www.codondev.com](https://www.codondev.com/).

## License

MIT
