# Sales Motion Diagnostic — a Socratic GTM skill

A portable agent skill that runs a **Socratic go-to-market diagnostic**: instead
of handing a founder a form and a score, the agent draws the answer out of them
one question at a time, challenges wishful thinking, and makes them *derive*
which sales motion fits their product — **Pure PLG, Product-Led Sales,
Sales-Led, or a Wedge play**.

The core thesis (from Peter Giordano's
[PLG Readiness Diagnostic](https://petergiordano.github.io/plg-readiness/)):
**the problem your product solves picks the sales motion — not the other way
around.** This skill turns that single-page quiz into a reasoning dialogue, in
the spirit of a Socratic tutor: ask, don't tell; one question at a time; no
answers until the user has done the thinking.

The entire skill is a single self-contained file: [`SKILL.md`](./SKILL.md).
No tools, no dependencies, no runtime. Any agent that can load a markdown file
as instructions can run it.

## What it does

1. **Guards** — answers one-off "what is PLG?" questions directly; only launches
   the full walk when the user wants *their* motion diagnosed.
2. **Phase 1 — Problem gravity** (3 hard overrides): buyer vs. user, virality,
   problem scope. These set the ceiling.
3. **Phase 2 — Accelerators** (9 self-serve enablers) and **Phase 3 — Friction**
   (9 self-serve blockers) position the product inside that ceiling.
4. **Scores** via a transparent, first-match-wins decision tree and names the one
   override that decided the motion.
5. **Surfaces the wedge** — the narrow self-serve entry point into accounts an
   otherwise sales-led motion would need a long cycle to reach.

## Install it in your agent

### Fastest: hand an agent the installer prompt

Give any agent the installer prompt in [`install-prompt.md`](./install-prompt.md)
together with this repo's URL. The agent will detect what kind of agent it is,
fetch `SKILL.md`, and drop it in the correct skills location for that
environment (idempotently). That's the whole install — no manual copying.

### Manual install

The skill is plain markdown with YAML frontmatter, so it degrades gracefully
across ecosystems. Pick your platform:

### Claude Code / Claude Agent Skills
Drop the folder into your skills directory so the file lands at
`sales-motion-diagnostic/SKILL.md`:
```bash
# user-level
cp -r sales-motion-diagnostic ~/.claude/skills/
# or project-level
cp -r sales-motion-diagnostic .claude/skills/
```
The `name` and `description` frontmatter are what Claude uses to decide when to
invoke it. Then: *"run the sales motion diagnostic on my product."*

### opencode
opencode supports the same `SKILL.md` format natively. Install it at either:
```bash
# project-level
mkdir -p .opencode/skills && cp -r sales-motion-diagnostic .opencode/skills/
# or global/user-level
mkdir -p ~/.config/opencode/skills && cp -r sales-motion-diagnostic ~/.config/opencode/skills/
```
The skill **ID** comes from the directory name, so keep it `sales-motion-diagnostic`
(lowercase kebab-case). opencode advertises any skill that has a `description` —
this one does — so the model invokes it automatically, or a user can load it
explicitly by typing `@sales-motion-diagnostic` in the prompt.

Note: opencode also searches `~/.claude/skills` and `.claude/skills` (and
`~/.agents/skills` / `.agents/skills`) for compatibility, so **if you already
installed it for Claude Code, opencode picks it up with no extra step.**

### OpenAI (Assistants / GPTs / Responses API)
The skill is a system prompt. Paste the body of `SKILL.md` (everything below the
frontmatter) into your Assistant's **Instructions**, a custom GPT's
**Instructions**, or a `system` / `developer` message. The frontmatter
`description` makes a good one-line summary for the GPT's "Description" field.

### Cursor
Save the body of `SKILL.md` as a project rule:
```bash
mkdir -p .cursor/rules
cp sales-motion-diagnostic/SKILL.md .cursor/rules/sales-motion-diagnostic.mdc
```
Set the rule to **Agent Requested** (or **Manual**) and use the frontmatter
`description` as the rule description so Cursor fetches it on demand. Or append
the body to your repo's `AGENTS.md`.

### Any other OSS / file-based agent (Continue, Cline, Aider, LangChain, Goose, custom)
There is nothing platform-specific to strip. Load `SKILL.md` as:
- a **system prompt** / preamble for the agent, or
- a **retrieved document** your agent pulls in when the user's request matches
  the `description`, or
- a **tool/skill definition** whose body is the instruction set.

Because the skill issues no tool calls and relies only on the model holding a
conversation, it runs on any chat-capable model.

## Design notes

- **Self-contained on purpose.** The scoring rubric lives inside `SKILL.md`
  rather than in a separate reference file, so platforms without
  progressive-disclosure (most non-Claude agents) still get the full logic.
- **Fidelity to the source tool.** The three Phase-1 overrides, the 9+9
  accelerator/friction checks, the `buyer`/`viral`/`scope`/`accelerators`/
  `friction` variables, and the override-driven decision tree all mirror the
  original diagnostic's logic. One documented inconsistency in the source (its
  docs say Phases 2–3 "only refine within a PLG-viable range," while its wedge
  path also reads those counts in the sales-led branch) is resolved here the
  coherent way: **problem gravity sets the motion; accelerators and friction
  position within it and surface a wedge.**
- **Socratic conduct** — one question per turn, challenge the slogan, devil's
  advocate on confident answers, no answer until the user predicts it — is
  modeled on the maieutic pattern of structured Socratic-tutor skills.

## License

[MIT](./LICENSE) © 2026 DeepTrail. The attributions below credit the prior work
this skill draws on; they are acknowledgements, not a transfer of anyone else's
rights.

## Credit

- Diagnostic framework and questions: Peter Giordano, *PLG Readiness Diagnostic*
  — https://petergiordano.github.io/plg-readiness/ · "The problem picks the
  motion."
- Socratic method pattern: in the spirit of the [`socratic-tutor`](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md)
  skill from [Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills)
  — one question at a time, challenge the slogan, devil's advocate, no answer
  until the user derives it — applied here to GTM diagnosis instead of tutoring.
