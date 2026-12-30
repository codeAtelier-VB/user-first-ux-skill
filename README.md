# User-first UX

A skill for designing and reviewing how a product works. Start with the situation someone is in, compare what different people expect, and try working alternatives before choosing one.

Suppose someone asks for a **Done** button in a shared inbox. A contributor has sent the documents and wants the request off their list. An approver still needs it in the queue. Does “done” mean hiding a personal reminder, handing work to the approver, or closing the request for everyone?

Try the same request from both sides. A useful prototype lets you finish your part, switch to the approver and see what they can still find.

## Install

From a terminal with Git, for a fresh Codex installation on macOS or Linux:

```sh
git clone https://github.com/codeAtelier-VB/user-first-ux-skill.git
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
ln -s "$PWD/user-first-ux-skill/skills/user-first-ux" "${CODEX_HOME:-$HOME/.codex}/skills/user-first-ux"
```

Keep the checkout in place. Start a new session and invoke `$user-first-ux`. For another host that loads agent skills, copy the [skill folder](skills/user-first-ux) into its skills directory.

For automatic use, add this line to your project instructions:

> Use user-first-ux when exploring, building or reviewing user-facing behavior, including individual controls and defaults.

## Try it

- **Interview** · “I work in this inbox. Interview me about the last request I handed off.”
- **Role-play** · “Let me play the approver. Give me a realistic task without telling me what to click.”
- **Explore** · “Show me two working ways to finish my part. Let me switch roles and reset the example.”
- **Refine** · “Keep the first version. Try the second version’s handoff confirmation in a copy of the first.”
- **Review** · “Walk through our current inbox for both people. Where can work disappear?”

Interactive previews depend on the host. A standalone local prototype is the fallback.

## What persists

The skill reuses the product’s research notes or starts `docs/ux/personas.md` in the product when edits are allowed. The notes keep expectations, evidence, uncertainty and design decisions together. Role-play generates hypotheses. Testing with real users is still needed to establish how they behave.

Keep private research in an appropriate project location. This repository distributes only the [skill instructions](skills/user-first-ux/SKILL.md) and this guide.
