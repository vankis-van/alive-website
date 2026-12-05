---
name: alive-web-design
description: Make websites feel alive with purposeful animation, motion and scroll experience (UX) - intro sequences, word-by-word heading reveals, staggered card entrances, spring hovers, smooth scrolling, clip-path image wipes, autoplay carousels with progress bars, animated SVG scenes and marquees - built with GSAP + ScrollTrigger, Lenis and Motion (or plain CSS), always with reduced-motion fallbacks and 60fps performance. Use this skill whenever the user wants a page, landing page, company profile, hero or section to feel "alive", "premium", "modern", "smooth", "Apple-like" or "interactive", asks for scroll animations, reveal effects, parallax, micro-interactions, page transitions, hover effects, motion design, or complains that a site feels static, flat or janky while scrolling - even if they never say "animation".
---

# Alive Web Design

A page feels alive when it **responds**: things arrive as you reach them, react when you touch them, and quietly move while you watch - without ever making the visitor wait or the scroll stutter. This skill captures the motion system of a production company-profile site (PLI, PHP + vanilla JS) and generalizes it.

The recipes with full code are in `references/patterns.md`. Read it before writing motion code; copy and adapt rather than reinventing.

## The motion stack

| Job | Tool | Why |
|---|---|---|
| Timelines, sequences, scroll-triggered reveals, SVG scenes | **GSAP + ScrollTrigger** | Precise sequencing, `gsap.context()` cleanup, `svgOrigin`, `attr` tweens |
| Smooth wheel scrolling + anchor scroll | **Lenis** (`lerp: 0.1`) | Weighty, premium scroll; must be driven by GSAP's ticker so ScrollTrigger stays in sync |
| Card entrances, spring hovers | **Motion** (`animate`, `inView`, `stagger`) | Springs feel physical; `inView` is cheap |
| Hover/press states, menus, marquee, pulses, first-paint reveals | **Plain CSS** | Zero JS, runs before scripts load |

Plain `<script>` tags of vendored files work fine (no bundler needed). If the project already uses a framework (React etc.), the same ideas apply with `@gsap/react` / `motion/react`. Don't add a library for one effect CSS can do.

## Principles (the why behind every recipe)

1. **Motion explains, it doesn't decorate.** Every animation should say something: this arrived, this is pressable, this is now active, time is passing (progress bar), this is a process (scene). If you can't name what it communicates, cut it.
2. **One choreography per moment.** The hero gets one sequence (logo wipe → fly into nav → image settle → text rise → controls). Sections each get one reveal. Don't stack five effects on one element.
3. **Ease out on entry, ease in-out on travel.** Entrances: `power3.out` / `expo.out` / `cubic-bezier(0.2,0.7,0.2,1)` / `[0.22,1,0.36,1]`. Things moving from A to B (logo flight, menu wipe, drums on a conveyor): `power3.inOut` / `cubic-bezier(0.76,0,0.24,1)`. Linear only for progress bars, marquees and dash flows.
4. **Small distances, real durations.** Rise 12-32px (or `yPercent: 55` for split words), scale from 1.07-1.3 down to 1, blur 4-6px → 0. Entrances 0.6-1.2s, hovers 0.2s, staggers 0.05-0.09s. Bigger moves look cheap.
5. **Reveal once.** Scroll reveals use `once: true` / `inView` - re-hiding content when the user scrolls back is irritating.
6. **Never hide content behind JavaScript failure.** Initial hidden states set by JS (`gsap.set`, `animate(..., {duration:0})`) or by CSS animations that end visible. If JS fails, content is still readable.
7. **Reduced motion is a first-class design.** Read `prefers-reduced-motion` once (`var reduce = matchMedia(...).matches`). With it on: no intro, no Lenis, no reveals, no loops, no autoplay - but every control still works instantly (tabs swap, carousel dots switch photos). Mirror it in CSS with a `@media (prefers-reduced-motion: reduce)` block that sets final states.
8. **Only animate `transform`, `opacity`, `clip-path` (and `filter` sparingly).** Never animate width/height/top/left on HTML. For SVG, `attr` tweens on small elements are fine.
9. **Pause what nobody sees.** Autoplaying scenes/carousels start when the section is visible (IntersectionObserver, threshold ~0.35) and defer advancing while off-screen.
10. **Clean up.** Wrap replayable animations in `gsap.context()` and `ctx.revert()` before replaying; `gsap.killTweensOf()` before restarting a tween on the same element.

## Workflow

1. **Read the page first.** Identify the moments: first paint/hero, section headings, card grids, media, tabs/toggles, process/how-it-works, maps, logos/partners, nav/menu. Note the brand colors and tone (industrial/corporate → crisp expo eases, no bounce on text; playful → more `back.out`).
2. **Pick at most one signature effect per moment** from the catalog below. Fewer, better.
3. **Write the markup hooks** (classes / ids / `data-*`, server-side word split for headings), with accessible state (`aria-pressed`, `aria-label`, `aria-expanded`).
4. **Write the CSS** (hover/press states, first-paint reveals, reduced-motion block).
5. **Write one JS file** organized as small named IIFEs per feature (`intro`, `header`, `heroCarousel`, `siteMotion`, `markets`, `processSection`...), each guarding for its elements and for `reduce`.
6. **Verify in a browser:** scroll the whole page with DevTools Performance or just watch for stutter, test with reduced motion emulated, test mobile width, check the console. See "Performance traps" below.

## Effect catalog (details + code in references/patterns.md)

- **Intro logo flight** - white screen, logo wipes in with clip-path, then flies (measured with `getBoundingClientRect`) into the nav logo slot while the screen fades. ~3s total; skipped entirely for reduced motion.
- **Hero settle** - hero image starts at `scale(1.14)` and settles to 1 over 2.8s; headline/CTA fade up with staggered delays timed to the intro (CSS `.rv`, `.rv-1`, `.rv-3`).
- **Hero carousel** - crossfade 1.2s + slow Ken Burns zoom (1.08 → 1 over the slide's lifetime); progress bars (`scaleX` 0→1, linear) at the bottom of the hero double as navigation; lazy-load next slide via `data-src`.
- **Word-by-word headings** - server splits words into `<span><span class="w">`; GSAP rises them with blur, stagger 0.07, on `top 88%`. One accent word colored.
- **Clip-path frame reveal** - a media frame opens from `inset(18% 8% 0% 8% round 20px)` while the image inside de-zooms 1.3 → 1 (`expo.out`).
- **Directional tab wipe** - switching tabs wipes the new image in from the side of the clicked tab, with a brightness flash and description blur-in.
- **Card entrances + spring hover** - per-grid `inView` stagger rise; hover lifts `y:-6, scale:1.015` with a spring (stiffness 320, damping 22).
- **Animated SVG process scenes** - a looping "how it works" story in 3 scenes with step tabs + progress bars; each scene = an entry timeline + ambient loops (waves, clouds, gauges, dash flows), all in a `gsap.context`.
- **Mobile menu** - burger morphs to a cross, panel drops via `clip-path`, links follow with `--i`-indexed transition delays.
- **Marquee** - duplicated track, `translateX(-50%)` linear 40s, edge fade with `mask-image`, pause on hover.
- **Ambient pulses** - map pins with an expanding ring; brand logos grayscale → color on hover.
- **Smooth scroll** - Lenis synced to ScrollTrigger; in-page `#anchor` links scroll with an offset for the fixed header.

## Performance traps (learned the hard way)

- **Filters on many elements kill scroll.** A grayscale filter on every map tile (~18 GPU surfaces) plus a header `backdrop-filter` made scrolling past the map stutter. Put one filter on the container instead.
- **Don't run camera "fly" animations while the user may be scrolling** (e.g. Leaflet `flyTo` between locations). Frame everything once with `fitBounds({animate:false})`.
- **CSS animations override GSAP transforms.** If an element has a CSS `animation` on `transform` (like the hero settle), remove that class before GSAP animates it.
- **Lenis needs GSAP's clock**: `gsap.ticker.add(t => lenis.raf(t*1000))`, `gsap.ticker.lagSmoothing(0)`, `lenis.on('scroll', ScrollTrigger.update)`, and `ScrollTrigger.refresh()` after setting up reveals.
- **`will-change: transform`** only on elements that really animate often (split words), not globally.
- **Large images**: lazy-load slides that aren't visible; only preload the next one.
- **Map/iframe wheel capture**: disable `scrollWheelZoom` so the page scroll isn't hijacked.

## Accessibility checklist

- Reduced-motion path tested (DevTools → Rendering → Emulate `prefers-reduced-motion`).
- Autoplaying content has visible controls; state exposed with `aria-pressed`; SVG scenes have a changing `aria-label` describing what's shown.
- Focus-visible outlines remain (motion must not hide focus).
- No flashing faster than 3 times per second over large areas (blink loops stay small: beacons, status dots).
- Content order and meaning don't depend on the animation.

## Output

When building, deliver: the markup hooks, the CSS (including the reduced-motion block), and one well-commented JS file of named feature IIFEs. Explain in a sentence per moment what the motion communicates. Then verify in a browser if one is available.
