# TrustChain · Direct Vote

An interactive, single-file frontend simulation of a decentralized direct voting dashboard built for desktop and mobile. Users can explore live election tallies across multiple electoral tiers, cast simulated votes, inspect contract or voter addresses, and review historical election archives.

> **Note:** This is a frontend prototype and data simulation. All vote counts, transaction hashes, block numbers, and smart contract records are simulated client-side for demonstration purposes and do not connect to a live blockchain or real election system.

## Features
- **Live Overview Dashboard:** Real-time animated vote counters, party leaderboard with percentage bars, Chart.js bar visualization, and a streaming transaction feed across 6 electoral scopes.
- **Direct Vote Terminal:** Step-by-step voting flow with demo voter address generation, dynamic state/district selectors, candidate cards, and confirmation modal.
- **Ledger Explorer & Vote Tracker:** Inspect contract records or look up personal simulated vote history by voter address.
- **Immutable Archive:** Browse sample historical election states and jump straight into their contract breakdown.
- **Responsive Mobile UI:** Glassmorphic dark-mode layout with desktop tab navigation and a fixed mobile bottom navigation bar.

## Tech Stack
- **HTML5 & Vanilla JavaScript (ES6+)**
- **Tailwind CSS** (via CDN)
- **Chart.js** for live data visualization
- **Font Awesome** for icons

## Running Locally
No build tools or dependencies required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser.
