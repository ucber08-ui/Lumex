# LUMEX Mini App — First Light

A responsive, dark cosmic Telegram Mini App / web prototype for LUMEX. Built with React + Vite, custom CSS artwork, and Lucide icons.

## Features in this prototype
- Responsive desktop/mobile interface in LUMEX black, violet, and electric-lilac palette
- Original CSS/SVG coin-core motif (circuit-engraved coin, orbital rings, floating platform)
- Tap/harvest points, energy meter, XP/level progression (demo state)
- Daily reward, mission list, arcade, universe realms, alliance invite/share
- Telegram WebApp SDK initialization and viewport expansion
- TON Connect placeholder modal (not yet connected)
- GitHub Pages deploy workflow

> Important: balances and rewards are demo-only, stored in React state. No real LMX token is minted, no wallet is connected, and no server/database is wired. Do not advertise these points as redeemable or on-chain tokens until backend, anti-abuse rules, tokenomics, and smart contract are implemented and audited.

## Run locally

```bash
npm install
npm run dev
```

Build:

```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages
1. Create a new GitHub repository named `lumex-mini-app` (or any name).
2. Upload/push all files from this folder to the repository's `main` branch.
3. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. The included workflow builds and deploys automatically after each push.
5. Wait for the Actions workflow to finish; your site URL appears in **Settings → Pages**.

## Add to Telegram
1. Open Telegram and message `@BotFather`.
2. Create a bot with `/newbot` and keep its token private.
3. In BotFather, configure the Mini App / Web App URL using the HTTPS GitHub Pages URL (or a custom domain).
4. Add a menu button pointing to the web app. Telegram requires a publicly accessible HTTPS URL.
5. For production, validate Telegram `initData` on a trusted backend before accepting user IDs or rewards.

## Next production steps
- Supabase database + secure server-side reward ledger
- Telegram `initData` validation
- TON Connect integration and verified LMX jetton contract
- Rate limits, energy regeneration, anti-bot/anti-sybil checks
- Real mission verification and reward claim API
- Terms, privacy policy, token disclosures, and security review
