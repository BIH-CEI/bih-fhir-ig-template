# BIH FHIR IG Template

A reusable template for FHIR Implementation Guides with BIH (Berlin Institute of Health) corporate design and a ready-to-use CI/CD pipeline.

## Features

- **BIH Corporate Design** — Colors, logos, header/footer matching BIH/Charité branding
- **GitHub Actions CI/CD** — Automated SUSHI build + HL7 IG Publisher + GitHub Pages deployment
- **PR Previews** — Automatic preview URLs commented on open PRs
- **Terminology Proxy** — Optional CEIR-OS terminology server integration (falls back to tx.fhir.org)
- **Claude Code Skill** — Guided IG project setup via `.claude/skills/SKILL.md`

## Quick Start

### Use as GitHub Template

1. Click **"Use this template"** → **"Create a new repository"**
2. Set up your `sushi-config.yaml` and `ig.ini`
3. Copy the IG template assets into your project (see [Template Integration](#template-integration))
4. Push — GitHub Actions will build and deploy automatically

### Template Integration

Reference the IG template in your `ig.ini`:

```ini
[IG]
ig = input/ImplementationGuide-my-ig.json
template = #bih-fhir-ig
```

Or copy the template assets directly:

```bash
cp -r template/ input/template/
```

See [`bih-fhir-ig-template/references/REFERENCE.md`](bih-fhir-ig-template/references/REFERENCE.md) for detailed configuration.

## Repository Structure

```
bih-fhir-ig-template/
├── .github/workflows/
│   └── fhir-ig-build.yml       # CI/CD: SUSHI + IG Publisher + GitHub Pages
├── bih-fhir-ig-template/
│   ├── assets/ig-template/     # BIH-branded IG template assets
│   │   ├── content/assets/     # CSS, JS, fonts, images
│   │   ├── includes/           # HTML fragments (header, footer, nav)
│   │   └── config.json         # Template configuration
│   └── references/
│       └── REFERENCE.md        # Detailed template documentation
├── .claude/skills/SKILL.md     # Claude Code skill for IG setup
├── sushi-config.yaml.example   # Example SUSHI configuration
└── ig.ini.example              # Example IG Publisher configuration
```

## CI/CD Pipeline

The GitHub Actions workflow (`.github/workflows/fhir-ig-build.yml`):

- Runs on push to `main` and on pull requests
- Builds FSH → FHIR JSON with SUSHI
- Generates the full IG with HL7 IG Publisher
- Deploys to GitHub Pages (`main` → root, branches → subdirectories)
- Comments PR previews with the deployment URL

Based on the proven workflow from [MII kerndatensatz-basis](https://github.com/medizininformatik-initiative/kerndatensatz-basis).

## Requirements for Using Repos

- `sushi-config.yaml`
- `ig.ini`
- `input/fsh/*.fsh` (FSH source files)
- GitHub Pages enabled in repository settings

## Related Projects

- [CEIR-OS](https://github.com/BIH-CEI/ceir-os) — MCP/AI tooling for clinical interoperability (uses this template for its own IG)
- [MII Kerndatensatz](https://github.com/medizininformatik-initiative/kerndatensatz-basis) — Reference IG workflow this pipeline is based on

## License

Copyright © 2026 Berlin Institute of Health at Charité (BIH). All rights reserved.

This template is intended for use within BIH and affiliated projects. Redistribution or use outside of BIH without explicit written permission is not permitted.
