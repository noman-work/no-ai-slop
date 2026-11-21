# no-ai-slop

A [Claude Code](https://claude.com/claude-code) skill that audits a website or UI for the patterns that make it look AI-generated, then fixes them.

It covers:

- **21 visual patterns**, such as eyebrow labels above every heading, decorative 01/02/03 numbering, coloured edge stripes, glassmorphism, purple gradients, glows, placeholder avatars and proof nobody can check. Each one comes with its fix.
- **Default palettes** that AI output keeps landing on, and how to derive colour from the client's own world instead.
- **Copy tells**: words like "seamless" and "elevate", the "not just X, it's Y" construction, numbers spelled out as words, and vague buttons.
- **A workflow** (audit → decide → fix → verify → report), a grep sweep to find leftovers, and a pre-handover checklist.

It never fills gaps with invented reviews, stats or credentials. If real material is missing, the element is left out and the gap is noted.

## Install

Clone it into your personal skills folder so it's available in every project:

```bash
git clone https://github.com/noman-work/no-ai-slop.git ~/.claude/skills/no-ai-slop
```

To install it for a single project only, clone it into `.claude/skills/no-ai-slop` inside that project.

## Use

In Claude Code, type:

```
/no-ai-slop
```

You can also just ask, for example "remove the AI slop from this page" or "this looks like a template, fix it". The skill loads automatically.

## Credit

The 21 patterns are based on Paralect's article [Signs of AI slop in design](https://www.paralect.com/blog/signs-of-ai-slop-in-design), summarised in my own words. The extra checks come from applying it to real client projects.

## License

MIT
