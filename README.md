# SEO Master

**Created by [SK MD SOHAIB](https://github.com/).**

An open-source project built for developers and AI agents. Please retain this creator attribution in redistributed copies and derivative documentation.

**An open, framework-agnostic SEO engineering skill for AI coding agents.**

SEO Master helps compatible agents audit websites, plan improvements, implement safe fixes, and validate technical SEO, on-page SEO, content, structured data, performance, local SEO, ecommerce SEO, and international SEO.

> SEO Master improves SEO implementation quality; it does not guarantee rankings, indexing, traffic, or rich results.

## Features

- Technical SEO: crawling, indexability, canonicals, robots directives, sitemaps, redirects.
- On-page and content SEO: metadata, headings, search intent, topical coverage, internal links.
- Structured data: accurate JSON-LD aligned with visible content.
- Performance: Core Web Vitals diagnostics and practical optimization guidance.
- Local, ecommerce, and international SEO checklists.
- Repository-aware implementation and validation workflow.
- Safety rules: high-impact changes require approval; no spam or fabricated claims.

## Repository layout

```text
seo-master/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
└── skills/
    └── seo-master/
        ├── SKILL.md
        └── references/
```

## Install

The canonical skill folder is `skills/seo-master/`. Copy that folder into the skill discovery directory used by your agent. Discovery paths and invocation syntax vary by client and version; consult that agent's current documentation.

Common project-level locations include:

| Agent/client | Example project-level location |
|---|---|
| Claude Code | `.claude/skills/seo-master/` |
| Codex | `.agents/skills/seo-master/` |
| Other Agent Skills-compatible clients | Use the client's documented skill directory |

Then ask the agent to use `seo-master`, or use its native skill invocation syntax if available.

## Example prompt

```text
Use SEO Master to audit this repository. Identify the framework,
important routes, and current SEO implementation. Implement safe,
evidence-backed fixes. Ask before changing URL structure, redirects,
canonical strategy, indexability directives, production settings, or
publishing content. Run relevant validation and report findings,
changed files, test results, and remaining risks.
```

## Requirements and limitations

- An agent that supports the open Agent Skills format (or can load the folder as instructions).
- Some tasks need additional tools or authorized data: web browsing, a crawler, Search Console, analytics, PageSpeed Insights, or keyword research.
- The skill's instructions do not grant external account access or permissions.
- Always verify recommendations against current search-engine documentation and the actual site.
- A local build cannot prove Google indexing, rankings, field Core Web Vitals, or rich-result display.

## Contributing

Issues, corrections, framework-specific examples, and tested improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

This project is released under the MIT License. See [LICENSE](LICENSE). Replace the copyright placeholder in `LICENSE` with the actual copyright holder before publishing.

## Acknowledgements

This project uses the Agent Skills folder convention: a `SKILL.md` file with optional references and supporting resources. See the [Agent Skills specification](https://agentskills.io/specification).
