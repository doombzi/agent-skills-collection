# Agent Skills Collection

420 agent skills in one place, collected from upstream open-source
projects. Each skill is a folder with a `SKILL.md` (plus references and scripts
where the original had them).

> **Attribution:** this is an aggregation, not original work. Every skill
> retains its original license and attribution. See [SOURCES.md](SOURCES.md)
> for links to the original repositories. Upstream authors: open an issue
> for corrections or removal.

## Categories

- Security, auditing and bug bounty: 275
- Development, writing and general: 64
- Cloud, infra and databases: 34
- AI / ML (Hugging Face): 18
- Cloudflare and edge: 17
- Agent tooling (scraping, evals): 12

Full list with a one-line description per skill: [SKILLS.md](SKILLS.md)

## Install one skill

Copy the folder into your agent's skills directory, for example:

```bash
cp -r skills/<skill-name> ~/.claude/skills/   # or your agent's skills path
```

Review a skill (especially its scripts) before running it. Skills are
instructions and code from third parties; treat them like any other dependency.

## Notes

- Security skills describe testing techniques. Use them only on systems you
  own or are authorized to test.
- A few locally-authored personal workflow skills were left out of this
  collection.
