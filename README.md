# TravelKit.dev Community

[![License: CC BY 4.0](https://img.shields.io/badge/Catalog%20Data-CC%20BY%204.0-1e40af.svg)](./LICENSE)
[![Skills: MIT](https://img.shields.io/badge/Skills-MIT-0f766e.svg)](./LICENSE-MIT)

Welcome to the community hub for **[TravelKit.dev](https://travelkit.dev)** — the open-source, source-verified travel integration hub & contract-shaped mock sandbox platform for MCP servers, travel APIs, agent skills, schemas, and open travel datasets (**not a booking broker or OTA**).

This repository is the public entry point for **catalog submissions, listing corrections, skill proposals, and community discussions** (no website code lives here).

---

## How to Participate

| Action | Direct Link |
| --- | --- |
| **Suggest a new MCP server, API, third-party skill, or provider** | [Open New Resource Form](https://github.com/travelkitdev/community/issues/new?template=new-resource.yml) |
| **Report a correction or fill an "Unknown" field** | [Open Correction Form](https://github.com/travelkitdev/community/issues/new?template=correction.yml) |
| **Propose a new first-party travel agent skill** | [Open Skill Proposal Form](https://github.com/travelkitdev/community/issues/new?template=skill-proposal.yml) |
| **Security or takedown inquiry** | Email `security@travelkit.dev` or use GitHub Private Vulnerability Reporting (see [`SECURITY.md`](./SECURITY.md)) |
| **General inquiries** | Email `hello@travelkit.dev` · [travelkit.dev/contact](https://travelkit.dev/contact) |

---

## Core Verification Rules

1. **Primary sources only:** Every claim must cite the provider's official documentation, repository, or Official MCP Registry entry.
2. **Never guess:** Unknown facts stay `Unknown` (`null`) until a primary source confirms them.
3. **Official vs. Community:** `official` requires evidence on the provider's domain or verified GitHub organization.
4. **Free & independent:** Listings are free and verification status is never for sale; optional, clearly labelled sponsorships never influence verification or factual coverage.

Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and https://travelkit.dev/methodology for the full verification rules.

---

## Issue Triage & Pull Request Policy

- **Issue triage:** Catalog submissions, factual corrections, and skill proposals are triaged by maintainers on a best-effort basis against their cited primary sources (no fixed SLA). Maintainers may ask for additional official documentation links before marking an entry `source-verified` and publishing it to `travelkit.dev`.
- **Pull requests:** This repository contains issue forms, label configuration, and community guidelines only (no website or catalog source code). Use the Issue Forms above for submissions and corrections rather than opening a PR here; pull requests to `community/` are limited to fixing typos or improving issue templates and community documentation. Code, skill, schema, and mock-sandbox PRs belong in the respective repositories below.

---

## TravelKit Ecosystem

- **Website & Docs:** https://travelkit.dev/docs
- **Contract-Shaped Mock API Sandboxes (MIT / CC BY 4.0):** [`travelkitdev/mock`](https://github.com/travelkitdev/mock) (`https://travelkit.dev/mock`)
- **Agent Skills (MIT):** [`travelkitdev/skills`](https://github.com/travelkitdev/skills)
- **MCP Servers (MIT / CC BY 4.0):** [`travelkitdev/mcp`](https://github.com/travelkitdev/mcp)
- **Examples, Schemas & Datasets (MIT / CC BY 4.0):** [`travelkitdev/examples`](https://github.com/travelkitdev/examples)

## License

Catalog submissions, corrections, issue forms, and community documentation in this repository are licensed under **CC BY 4.0** ([`LICENSE`](./LICENSE)); first-party skill proposals (`skill-proposal.yml`) are contributed under the **MIT License** ([`LICENSE-MIT`](./LICENSE-MIT)). Recommended attribution: `"TravelKit (https://travelkit.dev), CC BY 4.0"`. See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for contribution licensing details.
