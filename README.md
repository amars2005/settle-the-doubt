# Settle the doubt

A skill for AI agents that helps you market a site or product. Point your agent at a page and it:

1. works out what a buyer is likely to be unsure about
2. checks which parts of the page answer that, and which get in the way
3. rewrites the page around things a buyer can see or check

Where you don't have the evidence yet, it's told to leave a marked gap for you to fill and not make something up.

The skill is one text file: [skills/settle-the-doubt/SKILL.md](skills/settle-the-doubt/SKILL.md).

## Install

### Any agent

Paste this to your agent:

```text
Install the "Settle the doubt" skill from https://github.com/amars2005/settle-the-doubt

The whole skill is one file: https://raw.githubusercontent.com/amars2005/settle-the-doubt/main/skills/settle-the-doubt/SKILL.md

Read it first and tell me briefly what it does. Then download the raw file, without retyping it, to settle-the-doubt/SKILL.md in your personal skills folder, replacing any older copy. Tell me if I need to restart you to use it. If you don't support skills, just follow the file's instructions in this conversation. When you're ready, ask me which page to review.
```

### Claude Code plugin

```text
/plugin marketplace add amars2005/settle-the-doubt
/plugin install settle-the-doubt@settle-the-doubt
```

## Use

Ask something like "review my landing page" and give it a link or a file.

## How far to trust it

The skill draws on published research about how people buy, and lists the limits of that research at the end of the file. It can't promise more sales. Check its suggestions against what your own customers tell you.

## Licence

[MIT](LICENSE)
