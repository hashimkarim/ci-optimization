# ci-optimization

<p>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/license-MIT-3b82f6.svg?variant=outline&mode=dark"><img alt="license: MIT" src="https://shieldcn.dev/badge/license-MIT-3b82f6.svg?variant=outline&mode=light"></picture></a>
  <a href="https://agentskills.io"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/format-Agent%20Skill-8b5cf6.svg?variant=outline&mode=dark"><img alt="format: Agent Skill" src="https://shieldcn.dev/badge/format-Agent%20Skill-8b5cf6.svg?variant=outline&mode=light"></picture></a>
  <a href="https://docs.github.com/actions"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/for-GitHub%20Actions-2088ff.svg?logo=githubactions&variant=outline&mode=dark"><img alt="for: GitHub Actions" src="https://shieldcn.dev/badge/for-GitHub%20Actions-2088ff.svg?logo=githubactions&variant=outline&mode=light"></picture></a>
</p>

An agent skill that audits GitHub Actions workflows and runners, then
makes CI faster, cheaper and safer: slow or queued jobs, billed minutes,
artifact and cache limits, Docker builds, test sharding, matrix and path
filtering, concurrency, runner choice (GitHub-hosted, self-hosted, ARC,
ARM, managed runners) and self-hosted runner security.

It measures before it changes anything, cites a dated source for every
price or limit, and only reads your workflows unless you ask it to make
changes.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for every
agent on your machine (Claude Code, Codex, Gemini CLI, Cursor and others):

```sh
npx skills add hashimkarim/ci-optimization -g
```

Or copy `skills/ci-optimization` into your agent's skills folder, such as
`~/.claude/skills/`.

It is also offered by [hashstack](https://github.com/hashimkarim/hashstack)
in its Release & deploy category.

## What's inside

- [`skills/ci-optimization/SKILL.md`](skills/ci-optimization/SKILL.md): the
  workflow the agent follows.
- [`skills/ci-optimization/references/`](skills/ci-optimization/references):
  one file per area (caching, artifacts, runners, sharding, hardening and
  more), opened when that area comes up.

Prices and limits change. Each reference dates its sources; check them
before acting on a number.

## License

[MIT](LICENSE)
