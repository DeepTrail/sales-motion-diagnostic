# Installer prompt

Copy everything in the fenced block below into your agent (Claude Code, Cursor,
an OpenAI Assistant/GPT, or any open-core agent), and — if your agent needs it —
replace `<REPO_URL>` with:

```
https://github.com/DeepTrail/sales-motion-diagnostic
```

The prompt tells the agent to detect what kind of agent it is, fetch the skill,
and install it in the correct place for that environment.

---

```text
You are installing an agent skill from a public git repository. The repository is:

  <REPO_URL>

(Default if none was given: https://github.com/DeepTrail/sales-motion-diagnostic)

The skill lives in a single self-contained file named SKILL.md at the repo root.
It has YAML frontmatter with `name` and `description`, and a markdown body of
instructions. It issues no tool calls and has no runtime dependencies.

Do the following, carefully and idempotently:

STEP 1 — Obtain SKILL.md.
- Prefer the raw file so you get exact bytes. Try, in order, until one succeeds:
    https://raw.githubusercontent.com/DeepTrail/sales-motion-diagnostic/main/SKILL.md
    <REPO_URL>/raw/main/SKILL.md
    <REPO_URL>/raw/master/SKILL.md
  (Replace the owner/name in the raw URL if <REPO_URL> points somewhere else.)
- If you cannot fetch URLs but you can run a shell, clone into a temp dir:
    git clone --depth 1 <REPO_URL> /tmp/smd-skill && cat /tmp/smd-skill/SKILL.md
- Read the `name:` field from the frontmatter — call it SKILL_NAME
  (expected: sales-motion-diagnostic). Use it for the folder/file name below.
- Do not modify the file contents. Install it verbatim.

STEP 2 — Detect your environment and choose the install target.
Pick the FIRST case that matches how you are running:

- Claude Code / Claude Agent Skills (you can write files and a ~/.claude or
  .claude directory exists or can be created):
    * Project scope (preferred if you are inside a project/repo working dir):
        ./.claude/skills/<SKILL_NAME>/SKILL.md
    * User scope (if there is no project, or the user asked for global install):
        ~/.claude/skills/<SKILL_NAME>/SKILL.md
    Write SKILL.md there verbatim, creating directories as needed.

- opencode (you are the opencode agent, or a .opencode directory or
  ~/.config/opencode exists): opencode supports the SKILL.md format natively.
    * Project scope (preferred if inside a project):
        ./.opencode/skills/<SKILL_NAME>/SKILL.md
    * Global/user scope:
        ~/.config/opencode/skills/<SKILL_NAME>/SKILL.md
    Write SKILL.md there verbatim, creating directories as needed. The skill ID
    is the directory name, so keep <SKILL_NAME> lowercase kebab-case
    (sales-motion-diagnostic). Because the frontmatter has a `description`,
    opencode advertises it automatically; a user can also load it with
    `@<SKILL_NAME>`. Note: if it is already installed under ~/.claude/skills or
    .claude/skills, opencode already finds it — in that case report
    "already available to opencode via the Claude skills dir" and don't duplicate.

- Cursor (a .cursor directory exists, or you are the Cursor agent):
    * Write the SKILL.md body (you MAY keep the frontmatter) to:
        ./.cursor/rules/<SKILL_NAME>.mdc
    * In that .mdc file's own frontmatter, set the rule to be fetched on demand,
      e.g.:  --- \n description: <the skill's description> \n alwaysApply: false \n ---
      followed by the skill body. Create ./.cursor/rules/ if missing.

- Generic file-based agent that reads AGENTS.md (Continue, Cline, Aider, Goose,
  or any repo that uses AGENTS.md conventions), and no Claude/Cursor dir applies:
    * If a skills-style directory convention exists for that tool, use it.
    * Otherwise append the full SKILL.md (body is fine; frontmatter optional) to
      ./AGENTS.md under a clear heading, OR save it as
        ./.agent/skills/<SKILL_NAME>.md
      Prefer a dedicated skills directory over appending if the tool supports one.

- OpenAI Assistant / custom GPT / any agent with NO filesystem access:
    * You cannot write a file. Instead, output the complete SKILL.md body
      (everything AFTER the closing `---` of the frontmatter) and tell the user:
      "Paste this into your Assistant's Instructions / your GPT's Instructions /
      a system (developer) message. Use the skill's `description` as the
      Assistant or GPT description."

- Unsure which applies, or more than one matches:
    * Ask the user one short question: user-scope vs project-scope, or which
      platform — then proceed. Do not guess if the choice is destructive.

STEP 3 — Install, idempotently.
- Create any needed directories.
- If a file already exists at the target, compare: if identical, report
  "already installed, up to date" and stop. If different, back it up alongside
  (e.g. SKILL.md.bak) before overwriting, and say you did.
- Never overwrite unrelated files. Only touch the skill's own target path
  (and, for Cursor/AGENTS.md cases, the specific rule/section you add).

STEP 4 — Verify and report.
- Confirm the file exists at the target path and its first lines contain
  `name: <SKILL_NAME>`.
- Report back: the exact path you wrote, the environment you detected, and the
  one line the user should now say to invoke it, e.g.:
      "run the sales motion diagnostic on my product"
- Do NOT execute the skill now. Installation only.

Constraints: install the skill exactly as published; do not add, remove, or
"improve" its instructions. If every fetch method fails, report what you tried
and ask the user to provide the file or check the repo URL — do not fabricate
the skill's contents.
```
