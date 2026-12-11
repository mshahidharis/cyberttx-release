# CyberTTX

CyberTTX is an enterprise platform for planning, running, evaluating and
reporting cyber security tabletop exercises.

- **Facilitators** run a scenario live, with timed and manual injects.
- **Participants** record their decisions as the exercise unfolds.
- **Observers and scribes** capture evidence.
- **The platform** turns all of this into assessments, findings, remediation
  plans and executive reports.

This repository holds what you need to install and use CyberTTX: container
images, a deployment kit and the guides. The source code is not public.

## Features

- **Scenario library**: built-in ransomware scenarios, branching decisions,
  import and cloning.
- **Live exercise control**: timed and manual injects, pause and resume, and
  live updates on every participant's screen.
- **Roles**: facilitator, exercise controller, participant, observer and
  scribe. Each person sees only what their role needs.
- **Preparation**: invitations, role briefings, documents, acknowledgements,
  a readiness tracker and printable exercise packs.
- **Assessment and reporting**:
  - decision evaluation and capability scoring;
  - findings mapped to security frameworks, and remediation actions;
  - executive, technical and compliance reports in PDF, Word and Excel.
- **AI assistance** (optional): AI only suggests; a facilitator approves
  everything before it is used.
- **Enterprise security**:
  - each organisation's data is kept separate by the database itself;
  - single sign-on (OIDC, SAML, Entra ID) and enforced MFA;
  - an audit log;
  - encrypted documents and malware-scanned uploads;
  - rate limiting.

## Get started

| | |
|---|---|
| [Installation guide](INSTALL.md) | Install on your own server with Docker Compose |
| User guide ([PDF](docs/CyberTTX-User-Guide.pdf), [PowerPoint](docs/CyberTTX-User-Guide.pptx)) | Administrators, planners and exercise staff |
| Facilitator guide ([PDF](docs/CyberTTX-Facilitator-Guide.pdf), [PowerPoint](docs/CyberTTX-Facilitator-Guide.pptx)) | Facilitators running an exercise |

## Container images

```text
ghcr.io/mshahidharis/cyberttx-release/api:1.0.1
ghcr.io/mshahidharis/cyberttx-release/web:1.0.1
```

The images are built for `linux/amd64` and `linux/arm64`. They run as a
non-root user and contain no secrets. Versions are listed on the
[releases page](https://github.com/mshahidharis/cyberttx-release/releases).

## Reporting a security issue

Please report vulnerabilities privately, using GitHub's **Report a
vulnerability** button on this repository's Security tab. Do not open a public
issue.

## Licence

Copyright (c) 2026 Auveriq. All rights reserved. CyberTTX is proprietary
software. You may not use, host or redistribute the images without an
agreement with Auveriq; see [LICENSE](LICENSE).
