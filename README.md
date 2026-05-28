# marketing-skills

> Marketing-focused [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills — bilingual procedures (English / Deutsch) for thought leadership, content marketing, and social media. Maintained by [Ai11 Consulting](https://ai11.io).

Most "AI marketing content" output reads like AI. These skills are built the other way around: they encode a **procedure** — language gate, audience interview, format selection, draft, self-critique against an anti-pattern list, then present — so the result sounds like a human who knows the topic, not like a model with a prompt.

Where a skill supports both English and German, the language is locked at the start and the *entire* draft (hooks, register, idiom, hashtag conventions) adapts natively — no literal translations.

---

## Skills in this repo

| Skill | What it does | Languages |
|---|---|---|
| [`writing-linkedin-posts`](./writing-linkedin-posts) | Drafts authentic LinkedIn posts in the voice of a Top Voice — Story / List / Contrarian / Observation formats, with a 9-item anti-slop checklist before output. | English, Deutsch |

More skills will land here over time (content strategy, newsletter drafting, thought-leadership essays, case-study writeups). Open an issue if you want to request one.

---

## Install

These are [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills). Each top-level directory is one skill with a `SKILL.md` entrypoint plus an optional `references/` folder.

### Option 1 — Install a single skill (recommended)

```bash
# Install just writing-linkedin-posts into your local Claude Code skills directory
mkdir -p ~/.claude/skills
git clone --depth 1 https://github.com/Ai11-Consulting-GmbH/marketing-skills.git /tmp/marketing-skills
cp -r /tmp/marketing-skills/writing-linkedin-posts ~/.claude/skills/
rm -rf /tmp/marketing-skills
```

Then in Claude Code, the skill is auto-discoverable. Trigger it by mentioning LinkedIn (e.g. *"schreib mir einen LinkedIn-Post zu …"* or *"draft a LinkedIn post about …"*) or by calling it explicitly.

### Option 2 — Install all marketing skills

```bash
mkdir -p ~/.claude/skills
git clone --depth 1 https://github.com/Ai11-Consulting-GmbH/marketing-skills.git /tmp/marketing-skills
for d in /tmp/marketing-skills/*/; do
  [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/
done
rm -rf /tmp/marketing-skills
```

### Option 3 — Symlink for live updates

If you want `git pull` in the repo to push updates straight into Claude Code:

```bash
git clone https://github.com/Ai11-Consulting-GmbH/marketing-skills.git ~/code/marketing-skills
mkdir -p ~/.claude/skills
for d in ~/code/marketing-skills/*/; do
  [ -f "$d/SKILL.md" ] && ln -s "$d" ~/.claude/skills/$(basename "$d")
done
```

### Verify

```bash
ls ~/.claude/skills/writing-linkedin-posts/SKILL.md
```

Open Claude Code and the skill should appear in your available-skills list.

---

## Quick start — `writing-linkedin-posts`

In any Claude Code session:

```
draft me a LinkedIn post about <topic>
```

or in German:

```
schreib mir einen LinkedIn-Post zu <Thema>
```

The skill will:

1. **Lock the language** (one question, English or Deutsch — binding for the whole draft).
2. **Interview you for context** — topic, concrete anchor (a real story / number / moment), audience, goal.
3. **Pick a format** — Story / List / Contrarian / Observation.
4. **Draft** the post (target 150–300 words EN, 130–260 Wörter DE) with whitespace, scannable structure, 0–3 hashtags.
5. **Self-critique** against 9 anti-patterns (AI-tell cadences, engagement bait, em-dash spam, performed vulnerability, German LinkedIn clichés) — silent revise loop until it passes.
6. **Present + offer alternates** — alternative hooks, length variants, tone shifts.

If you only give an abstract topic with no concrete anchor, the skill will **push back** in Step 1 and ask for one — that's the single biggest defense against AI-tell slop.

See [`writing-linkedin-posts/SKILL.md`](./writing-linkedin-posts/SKILL.md) for the full procedure, and [`writing-linkedin-posts/references/`](./writing-linkedin-posts/references) for the hook catalogue, annotated examples, and post-publication engagement strategy.

---

## Design philosophy

A few principles these skills share — useful if you're writing your own marketing skill or contributing here:

- **Procedure over reference.** Skills are step-by-step workflows, not knowledge bases. The model follows steps; it doesn't browse content.
- **Anti-slop gate before output.** Every skill has a self-critique checklist with explicit anti-patterns. Drafts that fail the checklist get revised silently before the user sees them.
- **Concrete anchor required.** Generic topic in → push back for a specific story / number / moment. No anchor = no draft.
- **Language is locked, not assumed.** When a skill is bilingual, the language is asked once and bound for the session. No mid-draft drift.
- **Native register per language.** German output isn't translated English. Idioms, hooks, register (Du/Sie), hashtags, and even sentence rhythm adapt to the actual language.

---

## Contributing

Issues and PRs welcome. If you're adding a new marketing skill:

1. Create a top-level directory: `<skill-name>/`
2. Add `SKILL.md` with YAML frontmatter (`name`, `description` with explicit triggers)
3. Add `references/` for any longer-form material the skill links into
4. Update the **Skills in this repo** table in this README
5. Follow the design philosophy above (procedure, anti-slop gate, concrete anchor, language locking)

For larger ideas (new skill category, content workflow), open a discussion or issue first.

---

## License

[MIT](./LICENSE) © Ai11 Consulting GmbH. Use, fork, adapt, ship. Attribution appreciated but not required.

---

## About Ai11

[Ai11 Consulting GmbH](https://ai11.io) is an AI consultancy based in Graz, Austria, focused on the DACH region. We do AI integration, enterprise platform work (Salesforce, MuleSoft), and agent-based product builds. We open-source the tooling we use day-to-day when it generalizes — this repo is one of those.

Other public projects from us:

- [`sf-merge-pr`](https://github.com/Ai11-Consulting-GmbH/sf-merge-pr) — 3-way merge of GitHub PR deltas onto a target Salesforce Org. Safe, conflict-aware, deployable.

Get in touch: [office@ai11.io](mailto:office@ai11.io)
