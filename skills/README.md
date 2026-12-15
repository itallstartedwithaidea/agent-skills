# Ahmeego Agent Skills

87 skills for AI coding agents, in 10 categories. Each skill is a folder with a `SKILL.md` that says what it does and when to use it.

| Category | Skills | Covers |
|---|---|---|
| [google-ads](google-ads/) | 26 | Audits, search terms and negatives, bidding, Performance Max, Shopping, Demand Gen, conversion tracking, experiments, safe changes, PPC math |
| [ai-agent-engineering](ai-agent-engineering/) | 10 | Memory, multi-model routing, MCP servers, parallel subagents, long-running workflows |
| [prompt-context-engineering](prompt-context-engineering/) | 10 | Prompt structure, context engineering, tool use, verification loops |
| [software-dev](software-dev/) | 8 | Planning, test-driven development, debugging, code review, git worktrees |
| [scientific-research](scientific-research/) | 8 | Data analysis, machine learning, bioinformatics, cheminformatics, scientific writing |
| [infrastructure](infrastructure/) | 6 | Cloudflare Workers, CI/CD, observability, edge rendering |
| [web-frontend](web-frontend/) | 6 | React, React Native, view transitions, design guidelines, deployment |
| [productivity](productivity/) | 6 | RAG, batch processing, workflows, assistant presets |
| [security](security/) | 4 | Code scanning, static analysis, sandboxing, secret protection |
| [media-creative](media-creative/) | 3 | Programmatic video, web assets, ML models |

The Google Ads skills work on their own from data you paste in. With a Google Ads connector such as [Buddy by Ahmeego](https://ahmeego.com/docs/mcp/) they can read live account data. No skill changes an ad account without asking first.

## Install in Claude Code

```
/plugin install ahmeego-agent-skills --marketplace itallstartedwithaidea/agent-skills
```

Smaller bundles by category are listed in the [repository README](https://github.com/itallstartedwithaidea/agent-skills#readme).

## License

MIT. See [LICENSE](LICENSE).

Built by [John Williams](https://itallstartedwithaidea.com), It All Started With An Idea.
