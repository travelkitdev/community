# Contributing to TravelKit

Thanks for helping keep **[TravelKit.dev](https://travelkit.dev)** accurate and useful. TravelKit is a travel-specific integration reference hub listing MCP servers, travel APIs, agent skills, normalized schemas and open datasets. Its value is that every fact traces back to a primary source.

## Ways to Contribute

1. **Catalog submissions & corrections (this repository):**
   - [Suggest a new resource](https://github.com/travelkitdev/community/issues/new?template=new-resource.yml)
   - [Report a correction](https://github.com/travelkitdev/community/issues/new?template=correction.yml)
   - [Propose a first-party skill](https://github.com/travelkitdev/community/issues/new?template=skill-proposal.yml)
   No Git workflow is required — a maintainer reviews the cited sources and publishes accepted updates to the catalog.
2. **Open-source code, skills & examples (pull requests):**
   - Skills & skill packs: [`github.com/travelkitdev/skills`](https://github.com/travelkitdev/skills) (MIT)
   - First-party MCP servers: [`github.com/travelkitdev/mcp`](https://github.com/travelkitdev/mcp) (MIT / CC BY 4.0)
   - Contract-shaped mock API sandboxes: [`github.com/travelkitdev/mock`](https://github.com/travelkitdev/mock) (MIT / CC BY 4.0)
   - Agent templates, normalized schemas, context packs & reference datasets: [`github.com/travelkitdev/examples`](https://github.com/travelkitdev/examples) (MIT / CC BY 4.0)

## Ground Rules

- **Primary sources only.** Facts must come from the provider's own documentation, the resource's repository, or its Official MCP Registry entry. Blog posts and third-party directories may provide context, never the sole source.
- **Unknown is `null`.** If no source states a fact, leave it blank. Never guess or write `false` when you mean "not documented". The site explicitly renders missing values as `Unknown`.
- **Nothing invented.** No fabricated endpoints, tools, prices, sandbox claims, affiliate programmes or uptime metrics. Tool schemas, endpoints and install snippets must match their cited sources.
- **Official vs. community.** Marking a resource `official` requires proof on the provider's official domain or official GitHub organisation. Otherwise it is listed as `community`.
- **Disclose affiliation.** If you work for or represent the provider, note it in the issue — provider contributions are welcome and simply noted transparently.

Full policy: https://travelkit.dev/methodology · Catalog & schema documentation: https://travelkit.dev/docs.

## Verification Levels

| Level | Meaning | Published |
| --- | --- | --- |
| `unverified` | Drafted, not yet reviewed against primary sources | No |
| `source-verified` | Maintainer checked every stated field against its cited primary sources | Yes |
| `tested` | Executed under TravelKit's published test/benchmark method | Yes |

## Prefilled Correction Links

Every listing on `travelkit.dev` links to the correction Issue Form with the `record` query parameter prefilled:

```text
https://github.com/travelkitdev/community/issues/new?template=correction.yml&record=mcp:duffel&title=Correction%3A%20mcp%3Aduffel
```

Do not rename the `record` field id in `.github/ISSUE_TEMPLATE/correction.yml` without updating the site link builder.

## License of Contributions

By contributing you agree that your contribution is licensed under the project's licences:

- **CC BY 4.0** for catalog submissions, reference datasets, context packs, editorial content and documentation ([`LICENSE`](./LICENSE)).
- **MIT** for first-party skill proposals submitted via `skill-proposal.yml` ([`LICENSE-MIT`](./LICENSE-MIT)), as well as code, first-party skills, MCP server code, mock sandboxes, JSON Schemas, integration starters, and agent templates in their respective repositories.

Third-party resources listed on TravelKit keep their own licences.
