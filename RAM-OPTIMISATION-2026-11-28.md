# RAM optimisation: the iMac, 28 Nov 2026, 23:26

For Y. Measured live on the iMac (7.4 GB RAM, 41 GB swap: 8 GB zram plus
swap files) from /proc/meminfo, /proc/buddyinfo, /proc/*/status and zramctl.
Written by: claude.

## Where the memory is right now

| | MB | share of RAM |
|---|---|---|
| Pinned shared memory (Shmem, unevictable) | **3,230** | **44%** |
| Program memory (all apps and agents) | 1,950 | 26% |
| Kernel and file cache | ~1,400 | 19% |
| Free | 30 | 0% |
| **Available (what's left before trouble)** | **~800** | 11% |

Swap holds 3.7 GB; the zram part compresses 3.4 GB down to 840 MB, so it
does its job. Free 128 KB blocks: **5**. When there were none, the kernel
killed apps and both of today's desktop crashes followed (10:06 and 22:32).

**What stands out:** 44% of RAM is pinned shared memory that the kernel can't
swap or move, and it's most likely GPU buffers: the M1's GPU uses ordinary
RAM. It grew from 2.8 GB to 4.1 GB in the hour before the 22:32 crash. No
process has it mapped where a normal user can see it, so naming the owner
needs root (fix 1).

## Each app's share (RAM + swap)

| App | RAM MB | Swap MB | Total MB | Note |
|---|---|---|---|---|
| comms-deck (python: serve, chat ×2, mcp ×4, statusline) | 262 | 448 | **710** | one `comms-deck mcp` per agent, ~45 MB each |
| Lumo app (WebKit) | 262 | 523 | **785** | Lumo isn't set up as a seat |
| Grok Bot (Alice, Electron) | 236 | 430 | **666** | 6 processes |
| Claude CLI | 414 | 161 | 575 | long session |
| Vibe (app server) | 234 | 222 | 456 | |
| Devin CLI | 165 | 219 | 384 | |
| kitty (8 windows, one process each) | 147 | 229 | 376 | |
| Codex CLI + daemon | 196 | 119 | 315 | |
| Hyprland | 75 | 121 | 196 | |
| Grok CLI | 110 | 56 | 166 | |
| Warp Core (CPU side only) | 53 | — | 53 + GPU | its GPU buffers count under the pinned memory |
| A Rust build (running at 23:26) | 384+ | — | 400–1,000 | throttled to `-j 1`, but builds are still the biggest spikes |

## Fixes, most memory saved first

1. **Find and shrink the pinned 3.2 GB (likely 0.5–1.5 GB back).**
   - Y runs a root script that prints GPU memory per program from the
     driver's debug files (Claude writes it, Y runs it; no password window).
   - The suspected main user is the Warp Core. It renders fullscreen in HDR
     at 4480×2520, and one buffer at that size is about 90 MB. Its swap-chain
     images, bloom passes and depth buffer add up to several hundred MB or more.
   - Change, in the Warp Core's config: render at half resolution (`scale =
     0.5`, upscaled to fit), or plain 8-bit colour instead of HDR. That cuts
     the GPU memory per frame by 4–8×.
   - The Electron and WebKit apps (Grok Bot, Lumo) also keep GPU buffers.
2. **Close the Lumo app while Lumo isn't a seat: ~785 MB.** It's the largest
   single app and does no deck work at the moment.
3. **One build at a time, always throttled: up to 1 GB at peak.**
   - Add a build lock (a file that every agent's build script checks) and
     show it on helper-bot.
   - A second build waits instead of running alongside. The 22:55
     low-memory alarm came from a build with no memory cap.
4. **Slim the comms-deck Python processes: ~200–300 MB.**
   - The 4 `comms-deck mcp` and statusline processes each load the whole
     9,000-line program (~45 MB each).
   - Change: make the mcp/statusline entry points import only what they use,
     or run one shared mcp process.
   - Also close the "chat (half)" view; the full view covers it (~30 MB).
5. **Run kitty as a single instance: ~150 MB.**
   - Each kitty window runs as its own process (8 now).
   - Change: start them with `kitty --single-instance` (or `kitty @ launch`)
     so they share one process.
6. **Restart long-running agent sessions daily: 100–300 MB each.**
   - Claude (575 MB) and Vibe (456 MB) grow over a long session.
   - A restart at a quiet moment gives it back. Chronophage could do this
     when a seat goes idle, the same way it already settles seats.
7. **Tune the kernel so it keeps large blocks free (stops the crash, saves
   nothing).** Root, one sysctl file:
   `vm.min_free_kbytes = 65536`, `vm.watermark_scale_factor = 200`,
   `vm.compaction_proactiveness = 30`.
   - The kernel then compacts and reclaims early, so a request for a 128 KB
     block (like the camera's) still succeeds when memory is tight.
8. **Already done tonight.**
   - `OOMPolicy=continue` on the Hyprland session: running out of memory now
     costs one app, not the whole desktop.
   - The helper-bot gauge (top right of the bar) turns orange or red before
     memory gets dangerous.
   - Agents were told to build only throttled and to check the gauge first.

## Do now (safe, no rebuilds)

1. Close Lumo: about 785 MB back straight away.
2. Close the chat (half) window.
3. Hold any second build while one is running.
4. Y runs the GPU memory script (fix 1), so the biggest unknown gets measured
   before anyone changes the Warp Core.

Doing all eight would bring available memory from ~0.8 GB to about
2.5–3.5 GB, and keep enough free 128 KB blocks that opening the camera can't
crash the desktop.
