# Decisions Log

Append-only record of meaningful decisions and why they were made. `/level-up` Phase 2 (Method interview) writes scoped automation specs here. You can also append manually whenever you decide something worth remembering.

**Format per entry:**

```
## YYYY-MM-DD — Short title

**Decision:** what was decided.

**Why:** the reasoning, constraints, and what would change your mind.

**Alternatives considered:** what else was on the table.

**Owner:** who's accountable.
```

Keep it terse. Future-you will thank present-you for capturing the *why*, not just the *what*.

---

## 2026-07-12 — Build a web-based Evil Apples on a shared economy

**Decision:** Pursue a browser version of Evil Apples that shares the same account, coins, cake, and owned decks as the mobile app. Phased build: Phase 0 Foundation (web SDK, web auth + account linking, wallet service, restore the truncated `version1_actions.js`), then Phase 1 web clone, Phase 2 economy expansion, Phase 3 tournament rework, Phase 4 Kahoot-style live mode. Roadmap artifact: https://claude.ai/code/artifact/a0659271-677c-428a-a449-b0229738fe49

**Why:** The backend already makes the hard part cheap. Coins, cake, and deck ownership live on the same MongoDB User record both apps read; the login token works over HTTP and sockets; the round engine, economy, and store API are reusable as-is. Sharing the economy needs no DB, auth, or currency-model changes. The real cost is a full front-end rebuild (the RN UI does not port to web), and Arena gives a head start on the card gameplay. Only economy gap is real-money purchases on web, which need an additive Stripe branch since browsers can't produce Apple/Google receipts. A web store also dodges the 30% app-store cut. Effort: ~9–13 months single track, ~6–8 two tracks, less AI-assisted. Would reconsider if mobile revenue/retention doesn't justify a second platform, or if the bespoke API protocol proves costlier to wrap than estimated.

**Alternatives considered:** Do nothing (stay mobile-only); a separate web economy not shared with mobile (rejected — sharing is the whole value and is nearly free here); fold everything into the existing server vs. keep Arena as its own service (leaning: keep services separate, bridge the wallet).

**Owner:** Mitchell.

---

## 2026-07-12 — Coin/cake economy runs on a faucet-and-sink model; tournaments use virtual currency, not cash

**Decision:** Adopt a source/sink price ledger for coins (soft, earned) and cake (hard, mostly bought). Rework Evil Apples Arena tournaments to buy in with coins and pay prizes in coins and/or cake, dropping real-money Stripe entirely. Add new sinks (cosmetics, entry tickets, UGC decks) and win-only prestige (titles, badges, trophy cosmetics) so winnings have a purpose. Ledger artifact: https://claude.ai/code/artifact/529783d6-5b2f-4136-b26f-b89badde0f3e

**Why:** Tournaments mint currency into an economy shared with mobile, so without sinks and a rake the currency inflates and winning stops feeling good. Cosmetics and status are the right prizes because they are infinite-supply and never break game balance; power-ups as prizes would snowball. A per-tournament rake (target 5–15%) makes tournaments net-deflationary. Cake stays scarce (≤2–4 free/day) so the real-money pack stays the main faucet. Prices in the ledger are a proposed starting schedule anchored to live values (`INITIAL_COINS=20`, `INITIAL_CAKE=4`, wildcard doubling, daily/video cake, BAD); tune against live balance trends. Would revisit the rake and faucet caps if weekly net coin flow trends positive.

**Alternatives considered:** Keep real-cash prizes (rejected — Mitchell wants no real cash in Arena, and it removes Stripe Connect/KYC/tax burden); make power-ups the main prize (rejected — pay-to-win snowball); decks as the only sink (rejected — too thin once a player owns Buy All Decks).

**Owner:** Mitchell.

---
