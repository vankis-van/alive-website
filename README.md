# Alive Web Design: a Claude skill

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that makes websites feel
alive with purposeful animation, motion and smooth scrolling, without hurting speed or accessibility.

It teaches Claude a complete motion system:

- intro sequences and hero settles;
- word-by-word heading reveals and clip-path image wipes;
- staggered card entrances and spring hovers;
- autoplay carousels with progress bars;
- animated SVG "how it works" scenes;
- marquees and a mobile menu;
- Lenis smooth scrolling.

It is built with **GSAP + ScrollTrigger**, **Lenis**, **Motion** or plain CSS. Every effect has a
`prefers-reduced-motion` fallback, and it animates only properties that keep scrolling at 60 fps.

## What's inside

```text
skills/alive-web-design/
├── SKILL.md               Principles, workflow, effect catalog and performance traps
├── references/patterns.md Full code for every effect
└── evals/                 Test cases for checking the skill
packs/alive-web-design.zip The same folder, zipped for upload
```

## Install

**Claude Code: for you, in every project**

Copy the `skills/alive-web-design` folder into your user skills folder:

- Windows: `C:\Users\<you>\.claude\skills\`
- macOS / Linux: `~/.claude/skills/`

**Claude Code: for one project and its team**

Copy the folder into the project's `.claude/skills/` and commit it.

**claude.ai or the Claude desktop app**

Go to **Settings → Capabilities → Skills**, then upload `packs/alive-web-design.zip`.

## Use

Ask in your own words, for example "make this landing page feel alive", "add scroll animations to the
services section" or "the site feels static". Claude loads the skill by itself. In Claude Code you can
also call it directly: `/alive-web-design`.

It works with any stack: plain HTML, PHP templates, React and others.
