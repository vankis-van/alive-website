<div align="center">

# ✨ Alive Web Design

**A Claude skill that makes websites feel alive: purposeful motion, smooth scrolling, still 60 fps.**

![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?logo=greensock&logoColor=white)
![Lenis](https://img.shields.io/badge/Lenis-smooth%20scroll-111111)
![Motion](https://img.shields.io/badge/Motion-springs-FFF312?logo=framer&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-fallbacks-1572B6?logo=css3&logoColor=white)
![Accessible](https://img.shields.io/badge/reduced--motion-ready-2bb673)
![License](https://img.shields.io/badge/license-MIT-blue)

### 🔴 [Live demo: Ember & Oak](https://vankis-van.github.io/alive-website/examples/ember-and-oak/)

</div>

---

## 💡 What it does

This is a [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that gives
Claude a complete motion system for websites. Pages respond as visitors scroll and touch them, without making
anyone wait and without stutter. Every effect has a `prefers-reduced-motion` fallback.

## ☕ Example

[**Ember & Oak**](https://vankis-van.github.io/alive-website/examples/ember-and-oak/) is a one-page coffee
roastery site that Claude built with this skill from one short request (see
[`examples/ember-and-oak/index.html`](examples/ember-and-oak/index.html)). Scroll it slowly, hover the cards, and
try it with reduced motion turned on. Photos are from [Unsplash](https://unsplash.com) (Unsplash License).

## 🎬 Effects

| | Effect | What you get |
| --- | --- | --- |
| 🚀 | **Intro & hero** | The logo wipes in and flies into the nav, then the hero image settles and the headline rises |
| 🖼️ | **Hero carousel** | Crossfade with a slow Ken Burns zoom and progress bars that double as navigation |
| 🔤 | **Word-by-word headings** | Words rise with blur on scroll, with one accent word in colour |
| 🪟 | **Clip-path reveals** | Media frames open while the image inside de-zooms |
| 🗂️ | **Directional tabs** | A new image wipes in from the side of the tab you clicked |
| 🃏 | **Cards** | Staggered entrances and spring hovers |
| ⚙️ | **Animated SVG scenes** | A looping "how it works" story with step tabs and progress |
| 🍔 | **Mobile menu** | The burger morphs into a cross and the links cascade in |
| 🔁 | **Marquee & pulses** | Logo marquees, map pins with pulsing rings, colour-on-hover brands |
| 🧈 | **Smooth scroll** | Lenis kept in sync with ScrollTrigger, with header-aware anchor links |

## 🧭 Principles

- 🎯 **Motion explains, it doesn't decorate.** Each animation tells the visitor something.
- ☝️ **One effect per moment.** Fewer effects, done better.
- 👀 **Reveal once.** Content doesn't hide again when you scroll back.
- ♿ **Reduced motion is a real design**, not an afterthought.
- ⚡ **Only animate transform, opacity and clip-path.** Pause anything nobody can see.

## 📦 What's inside

```text
skills/alive-web-design/
├── SKILL.md               Principles, workflow, effect catalog, performance traps
├── references/patterns.md Full code for every effect
└── evals/                 Test cases for checking the skill
packs/alive-web-design.zip The same folder, zipped for upload
```

## 🛠️ Install

<details open>
<summary>💻 <b>Claude Code</b>: for you, in every project</summary>

Copy `skills/alive-web-design` into your user skills folder:

- 🪟 Windows: `C:\Users\<you>\.claude\skills\`
- 🍎 macOS / 🐧 Linux: `~/.claude/skills/`

</details>

<details>
<summary>👥 <b>Claude Code</b>: for one project and its team</summary>

Copy the folder into the project's `.claude/skills/` and commit it.

</details>

<details>
<summary>🌐 <b>claude.ai</b> or the <b>Claude desktop app</b></summary>

Go to **Settings → Capabilities → Skills** and upload `packs/alive-web-design.zip`.

</details>

## 🚦 Use

Just ask in your own words:

> 💬 *"Make this landing page feel alive"*
>
> 💬 *"Add scroll animations to the services section"*
>
> 💬 *"The site feels static and flat"*

Claude loads the skill by itself. In Claude Code you can also call it directly with `/alive-web-design`.

It works with any stack: 🧱 plain HTML, 🐘 PHP templates, ⚛️ React and more.

## 📄 License

Released under the [MIT License](LICENSE). © 2026 vankis-van.
