# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repository is

`awesome-agent-skills` is a **curated "awesome list"** — a directory of
Agent Skills for AI coding assistants (Claude Code, Codex, Cursor, Gemini
CLI, Copilot, OpenCode, Windsurf, Antigravity, and more). It hosts **links
only**: every listed skill lives in its own external repository. This repo
contains no skill source code, no build system, no tests, and no runtime.

The entire catalog lives in a single file: **`README.md`**.

### Repository layout

```
README.md          # The catalog — this is the product. ~1,500 lines.
CONTRIBUTING.md    # Submission rules for new skills
LICENSE            # MIT
.gitignore         # Ignores local-only tooling (see below)
```

`.gitignore` references `scripts/download-skills.py` and a `skills/`
directory. These are **local-only helper tooling and are intentionally not
committed** — do not create or commit them, and do not assume they exist.

## The one workflow: editing the catalog

Almost every change here is **adding or editing a single line in
`README.md`**. There is nothing to build or run; correctness is about
formatting and placement, not compilation.

### Entry format

Each skill is a Markdown list item, exactly:

```markdown
- **[author/skill-name](https://link-to-skill)** - Short description of what it does
```

Rules:
- **Always include the `author/org` prefix** in the bolded name.
- The link points to the skill's own repo/path (commonly a GitHub URL, a
  `tree/.../skills/...` path, or an `officialskills.sh/...` URL — match the
  surrounding entries in the target section).
- Description is **10 words or fewer**, written so an agent can match on it.
  No multi-sentence paragraphs (a few legacy entries are longer; do not use
  them as the template).
- Use ` - ` (space-hyphen-space) as the separator between the link and
  description.

### Where to place a new entry

Add to the **end** of the most appropriate existing section:

- **Team / vendor skills** → if the author has a dedicated section (e.g.
  "Skills by Vercel Engineering Team", "Skills by Cloudflare Team"), append
  there.
- **Community skills** → append to the matching `<details>` subcategory
  under **Community Skills**: Vector Databases, Marketing, Productivity and
  Collaboration, Development and Testing, Context Engineering, Specialized
  Domains, or n8n Automation.
- If nothing fits, use the closest **Specialized Domains** / general
  community subcategory rather than inventing a new heading.

### Structure of `README.md` (high level)

1. Header, badges, sponsor blurb.
2. **Table of Contents** — a grid of links to every section. **If you add a
   brand-new top-level section, add it to this table too** so anchors stay
   in sync. Adding an item to an existing section needs no ToC change.
3. **Official Skills** — many per-team sections (Anthropic/Claude,
   VoltAgent, Vercel, Cloudflare, Microsoft, Google, Stripe, etc.). Larger
   collections (e.g. Microsoft) use language sub-headings like `### .NET
   Skills`, `### Python Skills`.
4. **Community Skills** — grouped into collapsible `<details>` blocks by
   subcategory.
5. Footer: Security Notice, Skills Paths table for other assistants, Skill
   Quality Standards, Contributing, License.

Note the use of `<details>` / `<summary>` collapsible blocks and inline
`<h3 style="display:inline">` headings — preserve this exact pattern when
editing within those regions.

## Conventions & guardrails

- **One source of truth:** make catalog changes in `README.md` only.
- **Verify links work** before adding them.
- **Don't reorder or restyle** existing sections, badges, or HTML when
  making a small addition — keep diffs minimal and scoped.
- **Match the neighbors:** copy the exact link style (officialskills.sh vs.
  github.com vs. tree path) used by other entries in the same section.
- **Quality bar (from `CONTRIBUTING.md`):** skills must be public, have docs
  (README or SKILL.md), carry the author prefix, and have real community
  usage. Brand-new skills are not accepted. Don't relax this bar.
- The **Skill Quality Standards** table at the bottom describes what makes a
  good skill (third-person descriptions, progressive disclosure, no absolute
  paths, scoped tools) — it documents external skills, not this repo's code.

## Git & PR conventions

- PR title for a new skill: `Add skill: author/skill-name`.
- Keep commits focused (one logical addition/change per commit where
  practical) with descriptive messages.
- Develop on the designated feature branch and open PRs as drafts.
