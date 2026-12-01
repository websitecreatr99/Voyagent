# Skills

Agent skills that package Voyagent's planning approach so that it runs inside a coding or chat agent
(Claude Code, Codex, Cursor and others) without the web app or API.

| Skill | What it does |
|---|---|
| [voyagent-trip-planner](voyagent-trip-planner/SKILL.md) | The Voyagent pipeline as one skill: triage, flights, stay, weather, budget, itinerary draft, a required human-review pause, then the final plan. Based on the prompts in [services/api/agents/](../services/api/agents/). |

## Packaging

A skill is uploaded as a zip with `SKILL.md` at its root. Its frontmatter needs a `name` and a `description`.

```bash
cd skills/voyagent-trip-planner && zip -r ../voyagent-trip-planner.zip .
```

```powershell
Compress-Archive -Path skills\voyagent-trip-planner\* -DestinationPath skills\voyagent-trip-planner.zip -Force
```

Zips are build output and are not committed.

When you change an agent prompt in `services/api/agents/`, update the matching step in the skill.
