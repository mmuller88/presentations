# presentations

Standalone HTML slide decks for conference talks.

## Talks

| Event | Path | URL |
|-------|------|-----|
| AWS Community Day NL 2026 (accepted) | [`aws-community-day-nl-2026/`](aws-community-day-nl-2026/) | https://mmuller88.github.io/presentations/aws-community-day-nl-2026/ |
| AWS Community Day DACH 2026 (Berlin waitlist) | [`aws-community-day-dach-2026/`](aws-community-day-dach-2026/) | https://mmuller88.github.io/presentations/aws-community-day-dach-2026/ |
| ServerlessDays Milan 2026 | [`milan-2026-ai-factory/`](milan-2026-ai-factory/) | https://mmuller88.github.io/presentations/milan-2026-ai-factory/ |
| AI Builder Community Intro | [`ai-builder-intro/`](ai-builder-intro/) | https://mmuller88.github.io/presentations/ai-builder-intro/ |
| KI Stammtisch Intro (17 Nov 2026) | [`ai-builder-meetup-2026-11-17/`](ai-builder-meetup-2026-11-17/) | https://mmuller88.github.io/presentations/ai-builder-meetup-2026-11-17/ |
| KI Stammtisch Intro (16 Dec 2026) | [`ai-builder-meetup-2026-12-16/`](ai-builder-meetup-2026-12-16/) | https://mmuller88.github.io/presentations/ai-builder-meetup-2026-12-16/ |
| KI Stammtisch (Talk) | [`ki-stammtisch/`](ki-stammtisch/) | https://mmuller88.github.io/presentations/ki-stammtisch/ |
| AI Builder Meetup #3 — ChatGPT Ads (7 Oct 2026) | [`ai-builder-meetup-3-chatgpt-ads/`](ai-builder-meetup-3-chatgpt-ads/) | https://mmuller88.github.io/presentations/ai-builder-meetup-3-chatgpt-ads/ |
| KI Stammtisch — Hanseatic Hackathon 2026 | [`ki-stammtisch-hanseatic-2026/`](ki-stammtisch-hanseatic-2026/) | https://mmuller88.github.io/presentations/ki-stammtisch-hanseatic-2026/ |
| KI Stammtisch — re:Invent 2026 KI | [`ki-stammtisch-reinvent-2026/`](ki-stammtisch-reinvent-2026/) | https://mmuller88.github.io/presentations/ki-stammtisch-reinvent-2026/ |

## Conventions

- One folder per talk: `event-slug/`
- Entry point: `index.html` (Reveal.js + Tailwind CDN, no build step)
- Assets in `assets/` (diagrams, screenshots only)
- Local preview:

```bash
cd <talk-folder>
python3 -m http.server 8080
```

## GitHub Pages

Enable once after merge: **Settings → Pages → Deploy from branch `main` / root**.

URL: `https://mmuller88.github.io/presentations/<talk-folder>/`
