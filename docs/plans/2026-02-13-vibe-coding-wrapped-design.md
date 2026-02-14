# Vibe Coding Wrapped — Design Document

## Overview

A Spotify Wrapped-style click-through web experience that reveals Craig's vibe coding stats from Dec 2025 through Feb 2026. Single standalone HTML file, zero dependencies, Spotify Wrapped aesthetic.

## Format

- Standalone `index.html` — all CSS/JS inline, no dependencies
- 13 full-screen cards, click/tap to advance
- Spotify Wrapped-style bold gradients, big numbers, personality reveals
- Mobile-first responsive (375px–1440px)

## Card Sequence

| # | Title | Key Stat | Gradient |
|---|-------|----------|----------|
| 1 | Intro | "Your Vibe Coding Wrapped" | Purple → Blue |
| 2 | Total Projects | 23+ projects across 4 IDEs | Pink → Orange |
| 3 | Files Created | 205,000+ files touched | Teal → Green |
| 4 | Your Stack | TypeScript main, Python side quest | Coral → Magenta |
| 5 | IDE Wars | Claude Code: 19 projects (winner) | Indigo → Violet |
| 6 | Topic Obsession | Okta Identity Governance (7+ projects) | Blue → Cyan |
| 7 | MCP Servers | 3 MCP servers, 63 tools in one | Green → Lime |
| 8 | Biggest Project | okta-manager-dashboard (16 commits, 20+ APIs) | Gold → Amber |
| 9 | Hackathon Hero | 6 interactive 3D security games | Red → Pink |
| 10 | Wildcards | Boggle, Caltrain, Workout, Trading | Purple → Blue |
| 11 | The Visualizer | claude-office pixel art simulator | Teal → Purple |
| 12 | Personality | "The Identity Architect" archetype | Rainbow |
| 13 | Summary | Key stats grid, shareable | Dark charcoal |

## Animations

- Card transitions: slide up + fade (300ms ease-out)
- Number counters: animated count-up via requestAnimationFrame
- Bar charts: CSS width transitions with staggered delays
- Text reveals: fade-in with upward motion, staggered per line
- Progress bar at top showing card position

## Interactions

- Click/tap anywhere to advance
- Left arrow / swipe to go back
- Keyboard: arrow keys, spacebar
- Progress indicator: thin bar at top

## Technical Constraints

- Single HTML file, all inline
- Pure vanilla JS, no frameworks
- CSS custom properties for theming
- System fonts (-apple-system, Segoe UI)
- No external resources or network requests

## Data Source

All stats are hardcoded based on filesystem analysis performed Feb 13, 2026. No dynamic data fetching.
