# SEO Master

**Created by [SK MD SOHAIB](https://github.com/skmd-sohaib).**

An open-source, framework-agnostic SEO engineering skill for AI coding agents.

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

## Quick install

### Recommended: Skills CLI

Install SEO Master from this GitHub repository into a supported agent:

```bash
npx skills add https://github.com/skmd-sohaib/seo-master/tree/main/skills/seo-master
```

The command is interactive. Choose the agent(s) and installation scope when prompted. The Skills CLI supports Claude Code, Codex, Antigravity and many other agents; exact support depends on the installed CLI version and agent.

To target Claude Code explicitly:

```bash
npx skills add https://github.com/skmd-sohaib/seo-master/tree/main/skills/seo-master --agent claude-code
```

To target Codex explicitly:

```bash
npx skills add https://github.com/skmd-sohaib/seo-master/tree/main/skills/seo-master --agent codex
```

See the [Skills CLI documentation](https://github.com/vercel-labs/skills#readme) for supported agents and options.

## Antigravity

Antigravity discovers workspace skills from `.agents/skills/`. This repository includes the skill at:

```text
.agents/skills/seo-master/SKILL.md
```

**Workspace use:** clone or add this repository to your Antigravity workspace. The skill should be discovered from the repository's `.agents/skills/` directory.

**Manual/global use:** copy the entire `skills/seo-master/` folder into Antigravity's global skills directory:

- `~/.gemini/config/skills/seo-master/` (global Antigravity App/IDE location)
- `~/.agents/skills/seo-master/` (cross-tool Agent Skills location; availability varies by Antigravity surface)

Restart or refresh the agent if it does not appear, then invoke `/seo-master` or ask the agent to use SEO Master. See [Google's Antigravity skills documentation](https://antigravity.google/docs/skills/).

## Claude Code

Use the Skills CLI command above, or copy the entire `skills/seo-master/` folder to:

- Project: `.claude/skills/seo-master/`
- Personal: `~/.claude/skills/seo-master/`

Invoke it with `/seo-master`, or describe an SEO task and let Claude Code select it when relevant. See [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

## Codex

Use the Skills CLI command above, or copy the entire `skills/seo-master/` folder to `.agents/skills/seo-master/` in your project. See the [Codex skills documentation](https://developers.openai.com/codex/skills/).

## Repository layout

```text
seo-master/
├── .agents/skills/seo-master/   # Antigravity workspace discovery
├── skills/seo-master/           # Canonical package for Skills CLI installs
├── .github/                     # Issue and pull-request templates
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── CHANGELOG.md
```

The two skill directories contain the same skill and reference files for compatibility with different discovery conventions. Keep them synchronized when contributing changes.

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

Released under the MIT License. See [LICENSE](LICENSE). Copyright © SK MD SOHAIB.

## Acknowledgements

SEO Master follows the open [Agent Skills specification](https://agentskills.io/specification).
