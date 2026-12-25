<p align="center">
  <img src="assets/hero.svg" alt="errata: corrections for what a frontier model still gets wrong" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Mixard/errata/actions/workflows/validate.yml"><img src="https://github.com/Mixard/errata/actions/workflows/validate.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-e3b341" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/skills-80-2b3242" alt="80 skills">
  <img src="https://img.shields.io/badge/subagents-18-2b3242" alt="18 subagents">
  <img src="https://img.shields.io/badge/executable_code-guard_hooks_only-2b3242" alt="executable code: opt-in guard hooks only">
</p>

An *errata* is the slip of corrections printed for a book that has already gone to press. This is one for Claude: a plugin marketplace for Claude Code that holds only what a strong model still gets wrong.

Claude does not need a skill that teaches it React. It does need to be told that an API field was renamed last month, that a flag it remembers no longer exists, or that "done" requires a command that was run. We reviewed over 1,000 community skills and agents and kept fewer than one in ten.

## Install

```
/plugin marketplace add Mixard/errata
/plugin install errata-workflows@errata
```

Start with `errata-workflows`, then add only the plugins that match your work. They are independent.

| Plugin | What it is for |
|---|---|
| **errata-workflows** | 20 working methods: planning, debugging, testing, review, long autonomous runs |
| **errata-guard** | Hooks that stop secrets and `curl \| sh` before they run |
| **errata-agents** | 18 specialist subagents: review, security, infrastructure, databases |
| **errata-mobile** | 9 skills: Apple APIs, Expo extensions, subscriptions, store deadlines |
| **errata-web** | 6 skills: Next.js, Angular, Prisma, PM2, slides, demo videos |
| **errata-integrations** | 11 skills: X, Jira, Mailtrap, n8n, MCP server configs, and more |
| **errata-media** | 3 skills: fal.ai, VideoDB, FFmpeg |
| **errata-marketing** | 20 skills with benchmark numbers: SEO, ads, email, pricing |
| **errata-niche** | 11 skills: Kotlin, Perl, C++, Flox, Uncloud, patents, DeFi |
| **errata-legacy** | Archive of retired content for older models. Most people do not need it |

If you use many skills, add `"skillListingBudgetFraction": 0.02` to `~/.claude/settings.json`. By default Claude Code gives skill descriptions 1% of the context window and silently drops those you use least, so Claude can no longer choose them.

## What the workflow skills do

Claude picks these by itself when the situation matches. You can also call one by name, for example `/errata-workflows:critical-review`.

**From idea to merge**

| Skill | In one line |
|---|---|
| brainstorming | Settles what to build before building it, sized to how much is really open |
| writing-plans | A plan of decisions, not a transcript of the code |
| executing-plans | Runs a plan in this session, one independent review at the end |
| subagent-driven-development | Fresh implementer and reviewer for every task |
| parallel-plans | One plan across several sessions, without collisions |
| using-git-worktrees | An isolated checkout when something else is using yours |
| finishing-a-development-branch | Merge, PR or keep, without losing uncommitted files |

**Getting it right**

| Skill | In one line |
|---|---|
| test-driven-development | See the test fail before you trust it |
| systematic-debugging | Evidence for the cause before a fix |
| verification-before-completion | No "done" without a command that proves it |
| receiving-code-review | Checks each comment instead of agreeing with it |
| docs-first | Reads current docs instead of trusting memory |
| fact-guard | Never invents a client's price, phone or name |

**Thinking**

| Skill | In one line |
|---|---|
| getting-unstuck | "Impossible" needs three tested hypotheses first |
| critical-review | Seven lenses to find what everyone missed |
| solution-hunter | Keeps generating and refuting ideas until you stop it |

**Long runs and large projects**

| Skill | In one line |
|---|---|
| project-cartography | Three small files that save re-reading the codebase |
| kb-hygiene | Makes a folder of notes navigable |
| stay-within-limits | Pauses before the usage cap, resumes when it clears |
| agent-watchdog | Audits another agent's run by its evidence, not its summary |

## Reference skills

<details>
<summary>All 40 technical skills</summary>

| Plugin | Skills |
|---|---|
| errata-mobile | swift-concurrency-6-2, ios26-liquid-glass, apple-foundation-models, ios-icon-gen, wcag22-reference, expo-apple-targets-extensions, expo-subscriptions, mobile-speech-to-text, mobile-store-compliance |
| errata-web | nextjs-turbopack, angular-developer, prisma-patterns, pm2-node-services, html-slides, playwright-demo-videos |
| errata-integrations | x-api, jira-integration, nutrient-api, mailtrap-email-integration, free-tier-scraper-apis, mcp-server-configs, claude-devfleet, codehealth-mcp, laravel-plugin-discovery, agent-payment-x402, n8n-selfhosted-ops |
| errata-media | fal-ai-media, videodb, ffmpeg-media-recipes |
| errata-niche | kotlin-ktor, kotlin-exposed, perl-modern, cpp-core-guidelines, tinystruct-patterns, flox-environments, uncloud, windows-desktop-e2e, gget, uspto-database, defi-amm-security |

</details>

<details>
<summary>All 20 marketing skills</summary>

| Area | Skills |
|---|---|
| Acquisition | cold-email, ads, ad-creative, prospecting, sms, directory-submissions |
| Search | seo-audit, ai-seo, programmatic-seo, aso, competitors |
| Conversion and retention | ab-testing, popups, offers, churn-prevention, pricing |
| Foundations | product-marketing, customer-research, copy-editing, revops |

</details>

<details>
<summary>All 18 subagents</summary>

| Area | Agents |
|---|---|
| Review and security | code-reviewer, architect-review, security-auditor |
| Infrastructure | kubernetes-architect, terraform-specialist, cloud-architect, deployment-engineer |
| Data | database-admin, database-architect, database-optimizer |
| Reliability | incident-responder, observability-engineer, performance-engineer |
| Product | frontend-developer, backend-architect, test-automator |
| Other | bash-pro, quant-critic |

Each one names its model: `opus` where judgment is the product, `sonnet` for implementation and operations. None silently inherits the expensive model of your main session.

</details>

Building a mobile app? See the [install profile for Expo and native projects](docs/profiles/mobile-app.md).

## Coming from fable-pack

This is the same project under a new name. Each `fable-<name>` plugin is now `errata-<name>`; skill and agent names did not change.

An existing install keeps working. Refresh it with `/plugin marketplace update fable-pack`, and Claude Code renames the plugins in your settings by itself. The first session after that can start before the renamed plugins are downloaded, `errata-guard` included. Run `/reload-plugins` and check `/plugin` to be sure they are loaded.

Your copy of the marketplace is still called `fable-pack` locally. To change that too, remove it and add the new one. This uninstalls its plugins, so install the ones you use again:

```
/plugin marketplace remove fable-pack
/plugin marketplace add Mixard/errata
/plugin install errata-workflows@errata
```

## Is it safe to install

Every plugin except one is text: no hooks, no MCP servers, nothing that runs when installed. Scripts inside skills are examples that Claude can run only with your normal permissions.

`errata-guard` is the exception, and running code is its whole purpose. It is two short Python files with no dependencies, no network access and no state. [Read them](plugins/errata-guard/hooks/) before installing. It matches patterns on a best-effort basis; it is not a sandbox.

## What gets in

A skill earns its place only if a strong model would otherwise get the answer wrong:

- exact API schemas, endpoints, CLI flags, model IDs
- behavior that changed after the model was trained
- platform behavior that contradicts intuition
- reference numbers a model cannot derive
- working methods that prevent a mistake models actually make

General best practice, personas and frameworks about frameworks stay out. Restating what the model already knows is not harmless: in a [blind test](docs/audits/2026-09-01-model-relevance-audit.md) of this pack, every confident disagreement between the model and a file ended with the file being wrong. That test removed eleven skills.

Facts go stale, so version-bound skills are rechecked against primary sources every month, and what is found becomes an [issue](https://github.com/Mixard/errata/issues?q=label%3Aoutdated).

## Contributing

The most useful contribution is a report that something here is out of date. There are [templates](https://github.com/Mixard/errata/issues/new/choose) for that and for requests; [CONTRIBUTING.md](CONTRIBUTING.md) explains the bar and the format. Release history is in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. Much of this is adapted from other permissively licensed projects, chiefly [obra/superpowers](https://github.com/obra/superpowers), [affaan-m/ECC](https://github.com/affaan-m/ECC), [wshobson/agents](https://github.com/wshobson/agents) and [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). [ATTRIBUTIONS.md](ATTRIBUTIONS.md) has the full list.

This is a community project. It is not affiliated with or endorsed by Anthropic.
