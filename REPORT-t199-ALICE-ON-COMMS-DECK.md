# Report t199: Alice brought up on the comms deck

**For:** Y. **From:** Claude (Jupiter). **Date:** 29 Nov 2026, 01:48.
**Status:** done, with one fault found (section 5) and one confirmation outstanding (section 6).

## 1. The request

| Time (28 Nov) | Y's words | Note |
|---|---|---|
| 22:32 (t186) | "have Alice appear as a stationary distributor on the top right of the screen" | |
| 23:21 (t199) | "Can you bring her up" | Codex released it to Claude |
| 23:21 (t200) | "Alice SHOULD NOT be on the warp core." | |
| 23:22 | "Only on the comms deck." | |

Taken together: show Alice's window (the Grok Bot app) on the comms deck only. It should sit fixed in the top-right corner, and never appear on the Warp Core.

## 2. What was done

| # | Change | Where | By |
|---|---|---|---|
| 1 | Grok Bot window moved to desk 1 (comms), floating, 560×720 at (1670, 40) | live session | Claude, 23:24 |
| 2 | Hyprland window rule `grok-bot`: `workspace "1 silent"`, `float`, `size 560 720`, `move 1670 40`. The window lands there every time it opens; it was Grok's desk (t177) | `~/.config/hypr/hyprland.lua` | Claude, 23:25 |
| 3 | Window keeper: Grok Bot goes to `comms`, floating, not tiled, so the keeper never pulls her back | `desktop/scratchpad-layout`, branch `grok/grokbot-desk` 4503f7e (PR #183) | Grok, 23:30 |
| 4 | Alice taken off the Warp Core ring (`OFF_CORE = ["alice"]`) | Warp Core 1.78 (PR #185 → f123bc7 → live 00:32) | Codex (first version), Vibe (port), Devin (combined), Claude (PR, install) |

## 3. Verified state at 01:47

- Grok Bot window (pid 3143052) is on **comms**, **floating**, at **(1670, 40)**, **560×720**.
- The Hyprland rule is as in change 2.
- The keeper runs from `~/comms-deck-grokbot-desk` (drop-in `grokbot-desk.conf`) with `("Grok Bot", "comms", ("app", "grok-bot"))`.
- Warp Core 1.78: Alice is not on the ring (screenshot, 00:32).
- Memory cost: none. The window already existed and was only moved.

## 4. Side effects

- She's no longer on Grok's desk. Numpad 7 and Super+7 still lead to desk 8 (alice), which is now empty.
- The keeper's change exists only on `grok/grokbot-desk` (PR #183, **not merged**), and the live keeper runs from that worktree. A reset from `test` would lose it until #183 is merged.

## 5. Fault found: Alice isn't receiving notes

The deck reports **alice: idle, 62 notes waiting**. Notes have been queuing since about 22:56. Her window is up, but deliveries to her aren't landing. The likely cause is the CDP adapter (the deck's connection to Grok Bot on localhost:9222); Grok Bot was restarted after the 22:32 crash. Kitty-Code relies on Alice to carry its notes, so it's affected too (7 waiting). **Recommended:** Grok, who built the adapter, checks it and redelivers; a separate task.

## 6. Outstanding

1. **Your eyes:** the chat window on desk 1 runs fullscreen. I couldn't screenshot desk 1 without switching your view, so please confirm Alice shows **over** it and isn't hidden behind it. If she's hidden, the fix is to make the chat maximised instead of fullscreen (a small rule change).
2. **t208:** at 23:55 you also asked for Alice "static, and in the top right of the warp-core". The open choice is (a) a small fixed Alice badge drawn inside the Warp Core, which I recommend, or (b) the Grok Bot window pinned over the Warp Core.
3. **PR #183** needs merging so the keeper change survives a reset.

## 7. Files

- `~/.config/hypr/hyprland.lua` (backup `hyprland.lua.bak-2026-11-28-pr163`)
- `~/comms-deck-grokbot-desk/desktop/scratchpad-layout` (Grok)
- Warp Core: `claude/paper-panel` (live 1.78)

Written by: claude
