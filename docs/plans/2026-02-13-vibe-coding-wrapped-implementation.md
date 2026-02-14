# Vibe Coding Wrapped — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single `index.html` file that delivers a 13-card Spotify Wrapped-style click-through experience showcasing Craig's vibe coding stats from Dec 2025–Feb 2026.

**Architecture:** Single HTML file with all CSS and JS inline. CSS custom properties define per-card gradient themes. JS manages card state, transitions, animations (count-up counters, staggered reveals, bar charts). Navigation via click/tap/keyboard/swipe.

**Tech Stack:** Vanilla HTML5, CSS3 (custom properties, keyframes, transitions), vanilla JavaScript (no dependencies)

---

### Task 1: HTML scaffold + CSS reset + card container system

**Files:**
- Create: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Create the base HTML with card container**

Write the full HTML document with:
- `<!DOCTYPE html>`, viewport meta, title "Vibe Coding Wrapped"
- `<style>` block with CSS reset (box-sizing, margin 0, padding 0)
- CSS custom properties on `:root` for all 13 gradient pairs
- `.wrapped-container` — full viewport, overflow hidden, position relative
- `.card` — position absolute, inset 0, display flex, flex-direction column, align-items center, justify-content center, opacity 0, pointer-events none, transition
- `.card.active` — opacity 1, pointer-events auto, transform translateY(0)
- `.card.exit` — opacity 0, transform translateY(-30px)
- `.progress-bar` — fixed top, height 3px, background white, z-index 100, transition width 300ms
- 13 empty `<div class="card" data-card="N">` elements inside `.wrapped-container`
- Each card div gets its own gradient via inline style or CSS class (`.card-1` through `.card-13`)
- `<div class="progress-bar">` element
- Empty `<script>` block

**Step 2: Add the JS navigation engine**

Inside the `<script>` block, write:
- `let currentCard = 0; const totalCards = 13;`
- `function showCard(index)` — clamps index 0–12, removes `active`/`exit` from all cards, adds `active` to target, updates progress bar width as `((index + 1) / totalCards) * 100 + '%'`
- `function nextCard()` — `showCard(currentCard + 1)`, increments currentCard
- `function prevCard()` — `showCard(currentCard - 1)`, decrements currentCard
- Click handler on `.wrapped-container`: `nextCard()`
- Keydown handler: ArrowRight/Space → nextCard, ArrowLeft → prevCard
- Touch swipe detection: track touchstart/touchend X, swipe left → next, swipe right → prev (threshold 50px)
- Call `showCard(0)` on DOMContentLoaded

**Step 3: Verify in browser**

Run: `open /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`
Expected: 13 gradient backgrounds you can click through, progress bar advancing at top. All cards empty but navigable.

**Step 4: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git init && git add index.html && git commit -m "feat: scaffold card container with navigation engine"
```

---

### Task 2: Shared animation utilities (CSS + JS)

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Add CSS animation classes**

Add to the `<style>` block:
- `.fade-up` — opacity 0, transform translateY(20px). When `.card.active .fade-up` → opacity 1, translateY(0), transition 600ms ease-out. Stagger with `--delay` custom property: `transition-delay: var(--delay, 0ms)`
- `.stat-number` — font-size clamp(48px, 12vw, 96px), font-weight 800, line-height 1.1
- `.stat-label` — font-size clamp(16px, 4vw, 24px), font-weight 400, opacity 0.9, max-width 600px, text-align center
- `.stat-sublabel` — font-size clamp(14px, 3vw, 18px), font-weight 300, opacity 0.7, margin-top 8px
- `.card-content` — display flex, flex-direction column, align-items center, gap 16px, padding 40px 24px, text-align center, color white, font-family system font stack
- `.bar-chart` — width 100%, max-width 500px, display flex, flex-direction column, gap 12px
- `.bar-row` — display flex, align-items center, gap 12px
- `.bar-label` — min-width 120px, text-align right, font-size 14px, color white
- `.bar-fill` — height 32px, border-radius 16px, background rgba(255,255,255,0.3), transition width 1s ease-out, with `--target-width` custom property
- `.card.active .bar-fill` — `width: var(--target-width)`
- `.bar-value` — font-size 14px, color white, margin-left 8px

**Step 2: Add JS count-up utility**

Add to `<script>`:
```javascript
function animateCount(element, target, duration = 1500, suffix = '') {
  let start = 0;
  const startTime = performance.now();
  function update(now) {
    const elapsed = now - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
    element.textContent = Math.floor(eased * target).toLocaleString() + suffix;
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}
```

Modify `showCard` to call `triggerAnimations(index)` which finds all `[data-count]` elements in the active card and calls `animateCount` on them.

**Step 3: Verify**

Open in browser, confirm cards still navigate. Animation classes ready but no visible content yet.

**Step 4: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: add animation utilities (fade-up, count-up, bar chart CSS)"
```

---

### Task 3: Cards 1–4 (Intro, Projects, Files, Stack)

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Card 1 — Intro**

Inside `.card[data-card="1"]`:
```html
<div class="card-content">
  <div class="fade-up" style="--delay: 0ms">
    <div style="font-size: clamp(14px, 3vw, 18px); text-transform: uppercase; letter-spacing: 4px; opacity: 0.8;">Dec 2025 — Feb 2026</div>
  </div>
  <div class="fade-up" style="--delay: 300ms">
    <div style="font-size: clamp(36px, 10vw, 80px); font-weight: 800; line-height: 1.1;">Your Vibe<br>Coding<br>Wrapped</div>
  </div>
  <div class="fade-up" style="--delay: 800ms">
    <div style="font-size: clamp(14px, 3vw, 16px); opacity: 0.6; margin-top: 32px;">Tap anywhere to begin</div>
  </div>
</div>
```

**Step 2: Card 2 — Total Projects**

```html
<div class="card-content">
  <div class="fade-up" style="--delay: 0ms">
    <div class="stat-sublabel">In just 3 months, you built</div>
  </div>
  <div class="fade-up" style="--delay: 200ms">
    <div class="stat-number" data-count="23" data-suffix="+">0</div>
  </div>
  <div class="fade-up" style="--delay: 400ms">
    <div class="stat-label">projects</div>
  </div>
  <div class="fade-up" style="--delay: 600ms">
    <div class="stat-sublabel">across 4 different IDEs</div>
  </div>
</div>
```

**Step 3: Card 3 — Files Created**

```html
<div class="card-content">
  <div class="fade-up" style="--delay: 0ms">
    <div class="stat-sublabel">You touched</div>
  </div>
  <div class="fade-up" style="--delay: 200ms">
    <div class="stat-number" data-count="205000" data-suffix="+">0</div>
  </div>
  <div class="fade-up" style="--delay: 400ms">
    <div class="stat-label">files</div>
  </div>
  <div class="fade-up" style="--delay: 600ms">
    <div class="stat-sublabel">That's a lot of node_modules</div>
  </div>
</div>
```

**Step 4: Card 4 — Your Stack (bar chart)**

```html
<div class="card-content">
  <div class="fade-up" style="--delay: 0ms">
    <div class="stat-label" style="margin-bottom: 16px;">Your tech stack</div>
  </div>
  <div class="fade-up bar-chart" style="--delay: 200ms">
    <div class="bar-row">
      <span class="bar-label">Next.js + TS</span>
      <div class="bar-fill" style="--target-width: 90%;"></div>
      <span class="bar-value">7 projects</span>
    </div>
    <div class="bar-row">
      <span class="bar-label">Python</span>
      <div class="bar-fill" style="--target-width: 65%;"></div>
      <span class="bar-value">5 projects</span>
    </div>
    <div class="bar-row">
      <span class="bar-label">React + Vite</span>
      <div class="bar-fill" style="--target-width: 50%;"></div>
      <span class="bar-value">4 projects</span>
    </div>
    <div class="bar-row">
      <span class="bar-label">Kotlin</span>
      <div class="bar-fill" style="--target-width: 12%;"></div>
      <span class="bar-value">1 project</span>
    </div>
  </div>
  <div class="fade-up" style="--delay: 600ms">
    <div class="stat-sublabel" style="margin-top: 24px; font-style: italic;">"TypeScript main with a Python side quest"</div>
  </div>
</div>
```

**Step 5: Verify**

Open in browser. Click through cards 1–4. Confirm: intro text fades in, project counter animates up to 23+, files counter hits 205,000+, bar chart bars grow.

**Step 6: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: add cards 1-4 (intro, projects, files, stack)"
```

---

### Task 4: Cards 5–7 (IDE Wars, Topic Obsession, MCP Servers)

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Card 5 — IDE Wars (bar chart)**

Bar chart with:
- Claude Code: 19 projects (bar at 100%)
- VSCode: 10 projects (bar at ~53%)
- Cursor: 7 projects (bar at ~37%)
- Copilot: 2 projects (bar at ~11%)
- Sublabel: "Claude Code was your weapon of choice"

**Step 2: Card 6 — Topic Obsession**

Big dramatic text reveal:
- Small sublabel: "Your #1 obsession"
- Giant text: "OKTA IDENTITY GOVERNANCE" (font-size clamp(28px, 8vw, 64px), font-weight 900, letter-spacing -1px)
- Stat: "7+ projects dedicated to identity, access & governance"
- Sublabel italic: "You really said 'least privilege or nothing'"

**Step 3: Card 7 — MCP Servers**

- Counter: "3" (big number)
- Label: "MCP servers built"
- Three items listed vertically with fade-up stagger:
  - "OIGMCP — 63 tools covering full Okta IGA API"
  - "OktaMCP2 — Okta MCP for Claude Desktop"
  - "MCPgateway — Multi-server routing gateway"
- Sublabel: "You didn't just use AI — you gave AI tools"

**Step 4: Verify**

Click through cards 5–7 in browser.

**Step 5: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: add cards 5-7 (IDE wars, topic obsession, MCP servers)"
```

---

### Task 5: Cards 8–10 (Biggest Project, Hackathon, Wildcards)

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Card 8 — Biggest Project spotlight**

- Small label: "Your magnum opus"
- Project name: "okta-manager-dashboard" (large, bold)
- Stats grid (2x2 or vertical list):
  - "16 commits"
  - "20+ Okta API endpoints"
  - "5 color themes + dark mode"
  - "100% AI-assisted"
- Sublabel: "A production-grade manager self-service portal, built entirely with Claude Code"

**Step 2: Card 9 — Hackathon Hero**

- Counter: "6" (big number)
- Label: "interactive 3D security games"
- List with staggered fade:
  - "Oktaverse — 3D identity feature explorer"
  - "PAM Simulator — privileged access workflow"
  - "Trivia Horse — competitive security quiz"
  - "OPA Learning Game — credential vaulting puzzles"
- Sublabel: "You turned cybersecurity into a video game"

**Step 3: Card 10 — Wildcard Projects**

- Label: "Sometimes you just gotta vibe"
- Grid or staggered list of unexpected projects:
  - "Boggle — word game trainer"
  - "Caltrain App — Kotlin Android app"
  - "Workout App — fitness tracker"
  - "Fidelity Gains — investment tracker"
  - "Trading Dashboard — market analytics"
- Sublabel: "Not everything has to be about identity governance"

**Step 4: Verify**

Click through cards 8–10.

**Step 5: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: add cards 8-10 (biggest project, hackathon, wildcards)"
```

---

### Task 6: Cards 11–13 (Visualizer, Personality, Summary)

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Card 11 — The Visualizer**

- Small label: "Most meta project of the year"
- Title: "Claude Office Visualizer" (large)
- Description: "A pixel art office simulator that watches your AI code in real-time"
- Stats:
  - "PixiJS + FastAPI + WebSocket"
  - "11 whiteboard display modes"
  - "Real-time day/night city skyline"
- Sublabel: "You built a game to watch yourself build games"

**Step 2: Card 12 — Personality Archetype**

- Small label: "Your vibe coder archetype is..."
- Big reveal (largest text): "The Identity Architect"
- 5 traits with staggered fade-in (--delay 400ms apart):
  - "Builds tools that build tools"
  - "Obsessed with governance & access control"
  - "Multi-IDE explorer who chose Claude Code"
  - "Gamifies everything"
  - "Ships fast — 23 projects in 3 months"

**Step 3: Card 13 — Summary / Share Card**

Dark charcoal background with white/accent text. Grid layout:
- Title: "Your 2025–2026 Wrapped"
- 3x2 stats grid:
  - "23+ projects"
  - "205K+ files"
  - "4 IDEs"
  - "3 MCP servers"
  - "7+ Okta projects"
  - "6 3D games"
- Archetype badge: "The Identity Architect"
- Footer: "Made with vibes and Claude Code"
- Small text: "craigverzosa — vibe coder"

**Step 4: Verify**

Full click-through of all 13 cards. Confirm animations, counters, transitions all work smoothly on both desktop and simulated mobile viewport.

**Step 5: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: add cards 11-13 (visualizer, personality, summary)"
```

---

### Task 7: Polish — transitions, mobile, final QA

**Files:**
- Modify: `/Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped/index.html`

**Step 1: Tune card transitions**

- Add `will-change: transform, opacity` to `.card` for GPU acceleration
- Ensure exit animation (previous card slides up and fades) looks smooth
- Add slight scale effect on card enter (0.98 → 1.0) for depth

**Step 2: Mobile polish**

- Test at 375px width — ensure all text is readable, bars don't overflow
- Add `-webkit-tap-highlight-color: transparent` to prevent blue flash on iOS
- Add `user-select: none` on cards to prevent text selection on tap
- Add `touch-action: pan-y` to allow vertical scroll but capture horizontal swipe
- Ensure `clamp()` values work at all breakpoints

**Step 3: Add "tap to continue" hint**

- Small pulsing indicator at bottom of each card (except card 13)
- CSS pulse animation on opacity
- Hidden on card 1 (it has its own "Tap anywhere to begin")

**Step 4: Final full QA**

Open in browser and click through all 13 cards. Check:
- All counters animate correctly
- All bar charts grow on card enter
- All fade-up elements stagger correctly
- Progress bar reaches 100% on card 13
- Back navigation works (left arrow)
- Swipe works in mobile viewport
- Summary card looks shareable

**Step 5: Commit**

```bash
cd /Users/craigverzosa/Documents/vibecraft/vibe-coding-wrapped && git add index.html && git commit -m "feat: polish transitions, mobile support, final QA"
```
