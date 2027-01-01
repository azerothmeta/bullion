# Bullion Changelog

## v0.4.3-beta (2026-12-31)
- Renamed addon folder, `.toc`, `.lua`, frame names, slash command key, and `SavedVariables` cleanly to `Bullion/` (`Bullion.toc`, `Bullion.lua`, `BullionDB`) across all canonical, Wago, and WoWInterface release zips.
- Added automatic one-time `AzerothMetaTrackerDB` -> `BullionDB` SavedVariables migration on load so `v0.4.2-beta` upgraders keep their session history and lockout timers intact.

## v0.4.2-beta (2026-12-27)
- Added Auctionator pricing parity for archived run history (`AH` value + 5% cut fallback to vendor value) and untracked drop vendor value (`v`) export support.
- Improved relog resume handling and added `SafeUnitBool` Secret-Value guard for WoW Forever 1.60.1+.
- Fixed market context sequence guards and live AH panel badge accuracy on `azerothmeta.com/addon`.

## v0.4.1-beta (2026-12-27)
- Added Secret-Value guards (`SafeNonSecretString`), fixed Quick Settings first-open state, `/bullion next`, hidden-HUD auto-pause, >60s corpse-run resume, and per-dungeon lockout badge cap display.

## v0.4.0-beta (2026-12-27)
- Rebranded AzerothMetaTracker to **Bullion** with Quick Settings panel (`/bullion settings`), Minimap AddOn Compartment support, custom bullion emblem icon, `/go/bullion`, and zero-paste `#r=` PnL Flex Card URLs (`/bullion card`).
