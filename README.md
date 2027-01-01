# Bullion (`v0.4.3-beta`)

Lightweight, read-only WoW Forever 1.60.1+ & Classic Era companion addon by [Azeroth Meta](https://azerothmeta.com/go/bullion).

Tracks live gold/hr (Auctionator net 5% AH cut + vendor fallback), per-dungeon `X/5 hr` caps, Hardcore 24h dungeon lockouts, your personal **Next Best Run**, and shareable `#r=` PnL Flex Card URLs in a compact obsidian-and-gold HUD pill (`220x78`).

## Install
1. Download `Bullion-v0.4.3-beta.zip` from [azerothmeta.com/go/bullion](https://azerothmeta.com/go/bullion).
2. Extract the `Bullion` folder into `_forever_/Interface/AddOns/` (or `_classic_era_/Interface/AddOns/` if playing Classic Era).
3. Log in and confirm **Bullion** is enabled under **AddOns** (check *Load out of date AddOns* if on a newer PTR build).

## Frictionless Controls
- **Minimap AddOn Compartment:** Left-click to toggle the HUD, right-click to open the **Bullion Settings & Actions** panel.
- **Auto-Start & 60s Exit Auto-Pause:** Starts automatically when you enter a dungeon and pauses 60 seconds after you leave (cancels if you re-enter within 60s).

## Slash Commands (`/bullion` or `/bul`)
| Command | Action |
|---|---|
| `/bullion` | Toggle HUD visibility |
| `/bullion settings` | Open the Quick Settings & Actions panel |
| `/bullion card` | Copy a zero-paste PnL Flex Card URL (`#r=` fragment) |
| `/bullion hc` | Show per-character Hardcore 24h dungeon lockouts |
| `/bullion next` | Show your highest-GPH open dungeon from local history |
| `/bullion lockouts` | Print rolling 60-minute `X/5 hr` lockout timers |
| `/bullion summary` | Print live session totals and G/hr in chat |
| `/bullion export` | Open the auto-highlighted `AMT1:` JSON export modal |
| `/bullion history` | Show your last 5 archived runs |
| `/bullion debug` | Copy a 1-line diagnostic string for Beta feedback |
| `/bullion auto` | Toggle auto-start/pause on dungeon enter/exit |
| `/bullion reset` | Archive current run and reset (preserves lockouts) |
| `/bullion lock` | Toggle HUD drag lock |
| `/bullion help` | Show command help |
