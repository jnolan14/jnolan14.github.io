# FreeSurfer Documentation Infrastructure — Proposal Synopsis

## Overview

This document summarizes a proposed workflow for modernizing the FreeSurfer documentation infrastructure, replacing the current MoinMoin wiki with a maintainable, extensible system that integrates AI tooling, community discussion, and collaborative editing.

---

## GitHub as the Foundation

GitHub serves as the central hub for the entire documentation workflow, providing version control, access management, and AI tool integration in one place.

**Source control and collaboration** — all documentation lives in a GitHub repository under the FreeSurfer organization. Every change is tracked, attributable, and reversible. The full edit history replaces MoinMoin's revision system with something more robust and widely understood.

**Access control** — editing permissions are managed via GitHub organization and repository settings. Tool authors and core contributors are granted direct push or branch access. Members of the public can contribute via Issues (bug reports, suggestions) or Pull Requests (proposed edits), which maintainers review and merge. This eliminates the need for wiki-native user accounts entirely.

**AI tool integration via Claude Code** — because the source lives in a Git repository, Claude Code can operate directly on the documentation. This enables AI-assisted workflows such as bulk content migration (e.g., from MoinMoin markup), Markdown normalization, front matter generation, link auditing, and drafting new documentation from existing code or papers. Claude Code can be run locally by contributors or invoked as part of a GitHub Actions pipeline, making AI assistance a first-class part of the authoring workflow rather than an external add-on.

---

## Build Pipeline: Jekyll + GitHub Actions

The documentation site is built as a **static site** using Jekyll (or a similar static site generator). This means the published site is pure HTML, CSS, and JavaScript — no application server, no database, no runtime dependencies.

**How it works:**
1. A contributor pushes a change to the repository (or a PR is merged)
2. A GitHub Actions workflow triggers automatically
3. Jekyll processes Markdown files, applies templates and layouts, and outputs a complete static site
4. The built site is deployed to the hosting target

GitHub Actions handles the full build and deploy cycle, meaning there is no manual build step and no separate CI infrastructure to maintain. The same pipeline can run locally for preview before pushing.

**Key advantages of this approach:**
- No server-side logic required for the documentation itself
- Extremely fast and reliable to serve — static files delivered via CDN
- Easy to version, diff, and roll back
- Claude Code and other tooling can be integrated as build steps

---

## GitHub Pages: Capabilities and Limitations

GitHub Pages is the simplest hosting option, serving the static site output directly from the repository. It is free, requires no infrastructure setup, and integrates natively with Actions.

**Hard limits to be aware of:**
| Constraint | Limit |
|---|---|
| Repository size | 1 GB (soft limit) |
| Published site size | 1 GB |
| Monthly bandwidth | 100 GB |
| Builds per hour | 10 |

For a documentation wiki with significant image assets or high traffic, the bandwidth and size limits could become constraints. The build rate limit is unlikely to be an issue for a documentation workflow.

**Workaround — decouple hosting from GitHub:**
The build pipeline (GitHub + Actions) is completely independent of where the output is deployed. The static site can be published to any web server, object storage (e.g., S3 + CloudFront), or hosting platform by adding a deploy step to the Actions workflow. This preserves all the benefits of GitHub as source-of-truth while removing the Pages constraints entirely. A web server hosted at MGH or on a cloud provider would be the likely target, served under a subdomain of `freesurfer.net`.

---

## Forum and Community Discussion: Discourse

Forum and mailing list functionality requires a backend and is best handled as a separate, purpose-built service rather than something bolted onto the static documentation site.

**Discourse** is the recommended platform — it is the standard for open source project communities, actively maintained, and natively supports email-based participation. Users who prefer to interact via email can do so transparently, making the transition from the current mailing list low-friction.

Discourse would be deployed as a separate service, accessible at a dedicated subdomain (e.g., `forum.freesurfer.net`). It is independent of the documentation site — if one goes down, the other is unaffected.

---

## Proposed Deployment Architecture

```
freesurfer.net          — existing main site, unchanged
wiki.freesurfer.net     — static documentation site
forum.freesurfer.net    — Discourse instance
```

| Component | Tooling | Hosting |
|---|---|---|
| Documentation source | GitHub repository | GitHub |
| Build pipeline | Jekyll + GitHub Actions | GitHub Actions |
| AI authoring assistance | Claude Code | Local / Actions |
| Public contributions | GitHub Issues + PRs | GitHub |
| Documentation hosting | Static site output | MGH server or cloud host |
| Forum / mailing list | Discourse | Dedicated server or managed hosting |

---

## Summary

This architecture replaces MoinMoin with a set of purpose-built, well-maintained tools: GitHub for source control and collaboration, Jekyll and Actions for building, a standard web server for hosting, and Discourse for community discussion. Each component does one thing well and is independently deployable. AI tooling via Claude Code is integrated at the authoring and build layer, enabling both individual contributors and automated pipelines to generate and maintain documentation. The result is a system that is more maintainable, more capable, and easier to contribute to than the current setup.
