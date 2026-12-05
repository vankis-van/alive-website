# Alive Web Design - pattern recipes

Working code extracted from a production site (vanilla JS, GSAP 3 + ScrollTrigger, Lenis, Motion One global build, Tailwind). Adapt ids/classes; keep the structure.

## Contents
1. Setup and file structure
2. Intro logo flight
3. Hero settle (CSS first-paint reveal)
4. Hero carousel with progress bars
5. Smooth scroll (Lenis + ScrollTrigger)
6. Word-by-word headings
7. Clip-path frame reveal
8. Card entrances + spring hover
9. Directional tab wipe
10. Autoplaying SVG process scenes
11. Mobile menu morph
12. Marquee, pulses, hover polish
13. Reduced-motion CSS block

---

## 1. Setup and file structure

```html
<script src="/assets/vendor/gsap.min.js"></script>
<script src="/assets/vendor/ScrollTrigger.min.js"></script>
<script src="/assets/vendor/lenis.min.js"></script>
<script src="/assets/vendor/motion.min.js"></script>   <!-- exposes window.Motion -->
<script src="/assets/js/home.js"></script>
```

```js
(function () {
    'use strict';
    var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    gsap.registerPlugin(ScrollTrigger);

    (function intro() { /* ... */ })();
    (function heroCarousel() { /* ... */ })();
    (function siteMotion() { if (reduce) return; /* Lenis, reveals */ })();
    (function markets() { /* tabs: always work; animate only if !reduce */ })();
})();
```

Each feature: guard for its elements (`if (!el) return;`), then for `reduce`. Interactive features keep working under reduced motion; only the animation is skipped.

## 2. Intro logo flight

Markup: a fixed white `.intro` screen containing `#introLogo`, and the real nav logo `#navLogo`.

```css
.intro { position: fixed; inset: 0; z-index: 1000; background: #fff;
         display: flex; align-items: center; justify-content: center; pointer-events: none; }
.intro-logo { clip-path: inset(0 100% 0 0); } /* hidden until wiped in */
```

```js
(function intro() {
    var screen = document.getElementById('intro');
    var flying = document.getElementById('introLogo');
    var navLogo = document.getElementById('navLogo');
    if (!screen) return;
    if (reduce || !flying || !navLogo) { screen.style.display = 'none'; return; }
    gsap.set(navLogo, { opacity: 0 });
    gsap.timeline({ delay: 0.3 })
        .fromTo(flying, { clipPath: 'inset(0 100% 0 0)', x: -16 },
            { clipPath: 'inset(0 0% 0 0)', x: 0, duration: 1.2, ease: 'power2.inOut' })
        .set(flying, { clipPath: 'none' }, '+=0.6')
        .add(function () {               // measure at flight time, not at load
            var from = flying.getBoundingClientRect();
            var to = navLogo.getBoundingClientRect();
            gsap.to(flying, { x: to.left - from.left, y: to.top - from.top,
                scale: to.height / from.height, transformOrigin: '0 0', duration: 1.1, ease: 'power3.inOut' });
        })
        .to(screen, { backgroundColor: 'rgba(255,255,255,0)', duration: 0.9, ease: 'power2.inOut' }, '<0.2')
        .set(navLogo, { opacity: 1 }, '>0.1')
        .set(screen, { display: 'none' });
})();
```

Keep the whole intro under ~3s and never on every page - home only.

## 3. Hero settle (CSS first-paint reveal)

Runs before JS; delays are timed to end of the intro (~2.5s).

```css
.hero-img { transform: scale(1.14); animation: rvImg 2.8s cubic-bezier(0.2,0.7,0.2,1) 2.5s forwards; }
@keyframes rvImg { to { transform: scale(1); } }

.rv   { opacity: 0; transform: translateY(18px); animation: rvUp 0.9s cubic-bezier(0.2,0.7,0.2,1) forwards; }
.rv-1 { animation-delay: 3.55s; }
.rv-3 { animation-delay: 3.9s; }
@keyframes rvUp { to { opacity: 1; transform: none; } }
```

## 4. Hero carousel with progress bars

Slides are stacked absolutely-positioned `<img class="hero-slide">` (first one also has `.hero-img`; others use `data-src` for lazy load). Bars sit at the bottom of the hero, centered, and are the navigation.

```html
<div class="absolute inset-x-0 bottom-0 z-[2] flex justify-center gap-1" role="group" aria-label="Hero photos">
  <button type="button" class="hero-dot px-1 py-4" aria-label="Show photo 1 of 3" aria-pressed="true">
    <span class="block h-1 w-10 overflow-hidden rounded-full bg-white/30">
      <i class="hero-bar block h-full origin-left scale-x-0 bg-white"></i>
    </span>
  </button>
  <!-- ... -->
</div>
```

```js
(function heroCarousel() {
    var slides = document.querySelectorAll('.hero-slide');
    var dots = document.querySelectorAll('.hero-dot');
    var bars = document.querySelectorAll('.hero-bar');
    if (slides.length < 2 || !dots.length) return;
    var seconds = 6, current = 0, timer = null;
    var paused = reduce;   // no autoplay for reduced motion; dots still work

    function load(n) { var img = slides[n]; if (img.dataset.src && !img.getAttribute('src')) img.src = img.dataset.src; }

    function startTimer(delay) {
        if (timer) timer.kill();
        timer = null;
        bars.forEach(function (bar, i) { gsap.set(bar, { scaleX: i === current && paused ? 1 : 0 }); });
        if (paused) return;
        timer = gsap.fromTo(bars[current], { scaleX: 0 }, { scaleX: 1, duration: seconds, delay: delay || 0,
            ease: 'none', onComplete: function () { show((current + 1) % slides.length); } });
    }

    function show(n) {
        if (n === current) return;
        load(n); load((n + 1) % slides.length);
        var prev = slides[current], next = slides[n];
        slides[0].classList.remove('hero-img');      // CSS animation would override GSAP transforms
        gsap.killTweensOf([prev, next]);
        gsap.to(prev, { opacity: 0, duration: reduce ? 0 : 1.2, ease: 'power2.inOut' });
        gsap.fromTo(next, { opacity: 0 }, { opacity: 1, duration: reduce ? 0 : 1.2, ease: 'power2.inOut' });
        if (!reduce) gsap.fromTo(next, { scale: 1.08 }, { scale: 1, duration: seconds + 1.2, ease: 'none' });
        dots[current].setAttribute('aria-pressed', 'false');
        dots[n].setAttribute('aria-pressed', 'true');
        current = n;
        startTimer();
    }

    dots.forEach(function (dot, i) { dot.addEventListener('click', function () { show(i); }); });
    window.addEventListener('load', function () { load(1); });
    startTimer(3.6);   // first bar starts when the hero controls fade in
})();
```

## 5. Smooth scroll (Lenis + ScrollTrigger)

```js
var lenis = new Lenis({ lerp: 0.1, smoothWheel: true });
lenis.on('scroll', function () { ScrollTrigger.update(); });
gsap.ticker.add(function (time) { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);

document.addEventListener('click', function (event) {
    var link = event.target.closest && event.target.closest('a[href^="#"]');
    var target = link && document.getElementById(link.getAttribute('href').slice(1));
    if (!target) return;
    event.preventDefault();
    lenis.scrollTo(target, { offset: -72, duration: 1.2 });   // offset = fixed header height
});
```

```css
html { scroll-behavior: smooth; }               /* fallback when Lenis is off */
html.lenis, html.lenis body { height: auto; }
.lenis.lenis-smooth { scroll-behavior: auto !important; }
```

Call `ScrollTrigger.refresh()` at the end of setup. Skip Lenis entirely under reduced motion.

## 6. Word-by-word headings

Split on the server (or once in JS) so there's no flash of unsplit text. Outer span keeps the space; inner `.w` moves.

```php
// <h2 class="split ..."><span><span class="w">Word</span> </span>...</h2>
$html .= '<span><span class="w ' . ($i === $accent ? 'text-orange' : '') . '">' . e($word) . '</span>' . ($i < $last ? ' ' : '') . '</span>';
```

```css
.w { display: inline-block; will-change: transform; }
```

```js
gsap.utils.toArray('h2.split').forEach(function (heading) {
    gsap.fromTo(heading.querySelectorAll('.w'),
        { opacity: 0, yPercent: 55, filter: 'blur(6px)' },
        { opacity: 1, yPercent: 0, filter: 'blur(0px)', duration: 0.8, ease: 'power3.out', stagger: 0.07,
          scrollTrigger: { trigger: heading, start: 'top 88%', once: true } });
});
```

## 7. Clip-path frame reveal

A rounded media frame "opens" while the photo inside de-zooms - feels like a camera pulling back.

```js
gsap.timeline({ scrollTrigger: { trigger: frame, start: 'top 85%', once: true } })
    .fromTo(frame,
        { clipPath: 'inset(18% 8% 0% 8% round 20px)', y: 60, opacity: 0 },
        { clipPath: 'inset(0% 0% 0% 0% round 20px)', y: 0, opacity: 1, duration: 1.2, ease: 'expo.out' })
    .fromTo(image, { scale: 1.3 }, { scale: 1, duration: 1.6, ease: 'expo.out' }, 0);
```

## 8. Card entrances + spring hover (Motion)

Stagger per grid (parent element), not per page, so each grid plays when it arrives.

```js
var animate = Motion.animate, inView = Motion.inView, stagger = Motion.stagger;
var cards = Array.prototype.slice.call(document.querySelectorAll('.card'));
var groups = [];
cards.forEach(function (card) {
    if (groups.indexOf(card.parentElement) === -1) groups.push(card.parentElement);
    animate(card, { opacity: 0, y: 32 }, { duration: 0 });    // hidden by JS, so no-JS stays visible
    var lift = function (y, scale) {
        return function () { animate(card, { y: y, scale: scale }, { type: 'spring', stiffness: 320, damping: 22 }); };
    };
    card.addEventListener('pointerenter', lift(-6, 1.015));
    card.addEventListener('pointerleave', lift(0, 1));
});
groups.forEach(function (group) {
    inView(group, function () {
        animate(cards.filter(function (c) { return c.parentElement === group; }),
            { opacity: [0, 1], y: [32, 0] },
            { duration: 0.7, delay: stagger(0.08), ease: [0.22, 1, 0.36, 1] });
    }, { amount: 0.15 });
});
```

Pair with a CSS background tint on hover (`transition: background-color 0.2s`) so it works without JS.

## 9. Directional tab wipe

Content swaps immediately (works under reduced motion); then the visual follows the direction of travel.

```js
var direction = i > active ? 1 : -1;
// ...update aria-pressed, classes, text, image src...
if (reduce) return;
gsap.killTweensOf([image, desc]);
gsap.fromTo(image,
    { clipPath: direction > 0 ? 'inset(0% 0% 0% 100%)' : 'inset(0% 100% 0% 0%)', scale: 1.12, filter: 'brightness(1.15)' },
    { clipPath: 'inset(0% 0% 0% 0%)', scale: 1, filter: 'brightness(1)', duration: 1, ease: 'expo.out' });
gsap.fromTo(desc,
    { opacity: 0, y: 12, filter: 'blur(4px)' },
    { opacity: 1, y: 0, filter: 'blur(0px)', duration: 0.6, ease: 'power3.out', delay: 0.1 });
```

## 10. Autoplaying SVG process scenes

A "how it works" story: one inline SVG with scene groups `#sc1..#sc3` stacked (crossfaded with CSS `transition: opacity 0.7s`), step buttons with progress bars. Starts only when visible; doesn't advance while off-screen.

```js
var step = 0, started = false, visible = false, pendingAdvance = false, ctx = null;

function show(n) {
    step = n;
    // set aria-pressed + active classes on buttons; scene opacity/pointer-events; svg aria-label = labels[n]
    play();
}

function play() {
    if (ctx) ctx.revert();          // kills entry timeline AND infinite loops, restores attributes
    ctx = null;
    if (!started || reduce) return;
    var n = step;
    ctx = gsap.context(function () {
        var timeline = playScene(n);
        bars.forEach(function (bar) { gsap.set(bar, { scaleX: 0 }); });
        gsap.fromTo(bars[n], { scaleX: 0 }, {
            scaleX: 1, duration: Math.max(timeline.duration() + 1.6, 5), ease: 'none',
            onComplete: function () { if (visible) show((n + 1) % count); else pendingAdvance = true; }
        });
    }, section);
}

new IntersectionObserver(function (entries) {
    visible = entries[0].isIntersecting;
    if (!visible) return;
    if (!started) { started = true; play(); }
    if (pendingAdvance) { pendingAdvance = false; show((step + 1) % count); }
}, { threshold: 0.35 }).observe(section);
```

Scene builder idioms:

```js
function playScene(n) {
    var tl = gsap.timeline();
    tl.fromTo('#sc' + (n + 1), { scale: 1.07, svgOrigin: '380 260' }, { scale: 1, svgOrigin: '380 260', duration: 1.4, ease: 'expo.out' }, 0);
    var sway = { yoyo: true, ease: 'sine.inOut' };
    var loop = function (target, from, to) {
        to = Object.assign({ repeat: -1 }, to);
        return from ? gsap.fromTo(target, from, to) : gsap.to(target, to);
    };
    // Entry: ship sails in, then coupling pops
    tl.fromTo('#ship', { x: -560 }, { x: 0, duration: 2.8, ease: 'power3.out' }, 0.1);
    // Ambient: bobbing, drifting clouds, blinking beacon (steps(1) = hard blink)
    loop('#ship', { y: -2 }, Object.assign({ y: 2, duration: 1.6 }, sway));
    loop('#beacon', null, { opacity: 0.2, duration: 0.6, yoyo: true, ease: 'steps(1)' });
    // Liquid levels: tween SVG attributes, bottom-anchored
    tl.fromTo(rect, { attr: { y: bottom, height: 0 } }, { attr: { y: y, height: h }, duration: 1.1, ease: 'power3.out' }, 0.8);
    // Flow in a pipe: dashed stroke marching
    loop('#pipeFlow', { strokeDashoffset: 0 }, { strokeDashoffset: -104, duration: 1.6, ease: 'none' });
    return tl;
}
```

Vary loop durations per element (`2 + (i % 4) * 0.35`) so repeated things never move in lockstep - that is what makes a scene feel alive rather than mechanical.

## 11. Mobile menu morph

```css
.menu-icon i { position: absolute; left: 0; width: 100%; height: 2px; background: currentColor;
  transition: transform .4s cubic-bezier(.76,0,.24,1), opacity .2s; }   /* bars sit at top: 0 / 6px / 12px */
.menu-btn:active { transform: scale(0.92); }
/* Move the outer bars to the middle with translateY, not `top`, so the morph stays on the compositor. */
.menu-btn[data-open='true'] .menu-icon i:nth-child(1) { transform: translateY(6px) rotate(45deg); }
.menu-btn[data-open='true'] .menu-icon i:nth-child(2) { opacity: 0; transform: scaleX(0); }
.menu-btn[data-open='true'] .menu-icon i:nth-child(3) { transform: translateY(-6px) rotate(-45deg); }

.mobile-menu { clip-path: inset(0 0 100% 0); visibility: hidden;
  transition: clip-path .45s cubic-bezier(.76,0,.24,1), visibility 0s linear .45s; }
.mobile-menu[data-open='true'] { clip-path: inset(0 0 -40px 0); visibility: visible;
  transition: clip-path .55s cubic-bezier(.76,0,.24,1), visibility 0s; }
.mobile-menu a { opacity: 0; transform: translateY(-12px); transition: opacity .2s, transform .2s; }
.mobile-menu[data-open='true'] a { opacity: 1; transform: none;
  transition: opacity .45s cubic-bezier(.2,.7,.2,1) calc(.12s + var(--i) * .05s),
              transform .45s cubic-bezier(.2,.7,.2,1) calc(.12s + var(--i) * .05s); }
```

Set `style="--i:0"`, `--i:1`... on links. JS only toggles `data-open`, `aria-expanded`, `aria-label`, and closes on link click. `visibility` delayed on close keeps it out of the tab order once hidden.

## 12. Marquee, pulses, hover polish

```css
.mq { overflow: hidden; mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent); }
.mq-track { display: flex; width: max-content; animation: mq 40s linear infinite; } /* content duplicated twice */
.mq:hover .mq-track { animation-play-state: paused; }
@keyframes mq { to { transform: translateX(-50%); } }

.brand img { filter: grayscale(1); opacity: .55; transition: filter .2s, opacity .2s; }
.brand img:hover { filter: none; opacity: 1; }

.pin b { position: absolute; inset: -12px; border-radius: 50%; background: var(--c); opacity: .25;
         animation: pinPulse 2.2s ease-out infinite; }
@keyframes pinPulse { 0% { transform: scale(.4); opacity: .45; } 100% { transform: scale(1.6); opacity: 0; } }

a:focus-visible, button:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }
```

## 13. Reduced-motion CSS block

Everything that animates in CSS gets a final, static state here.

```css
@media (prefers-reduced-motion: reduce) {
    .mq-track, .pin b { animation: none; }
    .pill, .card, .scn, .brand img,
    .menu-icon i, .menu-btn, .mobile-menu, .mobile-menu a { transition: none !important; }
    .intro { display: none; }
    .rv, .hero-img { opacity: 1; transform: none; animation: none; }
}
```
