# Skills

Agent skills for building Frappe apps and the interfaces on top of them. They come from day-to-day work on Frappe v16+ apps, such as Buzz.

Skills are in two groups. Each group is a Claude Code plugin:

| Plugin | What it covers |
| --- | --- |
| [`frappe`](frappe) | Frappe Framework work: benches, sites, tests, PR review and CI fixes. |
| `ui` | Interface design and polish. Coming soon. |

## Install

Any agent that supports skills:

```bash
npx skills@latest add harshtandiya/skills
```

Claude Code plugin:

```
/plugin marketplace add harshtandiya/skills
/plugin install frappe@harshtandiya
```

Plugin skills are namespaced, for example `/frappe:pilot-clone`. Claude also loads a skill automatically when a request matches its description.

## Reference

### frappe

- **[pilot-clone](frappe/skills/pilot-clone/SKILL.md)**: Creates an isolated copy of a multi-app Frappe bench in about 40 seconds with Pilot. The copy has its own database, Redis, ports and Git checkouts. You can review a PR, fix CI, or run Python tests, Playwright E2E or Vite HMR without touching your main bench. The skill also tears the copy down safely, and it stops if any work is not yet pushed. Its `scripts/` folder keeps the golden bench fresh and shallow (`pilot-golden-refresh`), drops clones whose PRs are merged (`pilot-clone-prune`), and binds git worktrees to their own bench (`pilot-worktree-*`). Requires macOS (APFS copy-on-write) and Node 24.

## Layout

```
.claude-plugin/marketplace.json   # lists the plugins in this repo
frappe/
  .claude-plugin/plugin.json
  skills/<skill-name>/SKILL.md
ui/                               # same layout, added later
```

To add a skill, create `<group>/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter. Then add a line under Reference.

## License

[MIT](LICENSE)
