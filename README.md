<div align="center">

# Minecraft AutoWindowSize Mod — Consistent UI & Window Mastery for Windows ✨

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://MOHDBILA.github.io/minecraft-autowindowsize-mod/)

[![system](https://img.shields.io/badge/System-Windows_11-14b8a6?style=plastic&labelColor=0d1117)]() [![users](https://img.shields.io/badge/Users-3.4K-2dd4bf?style=plastic&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Maintained-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-5.1%2B_%2F_7%2B-0d9488?style=plastic&labelColor=0d1117)]()

</div>

---

Your modpack's careful UI design deserves better than a random window size at launch. This Forge client-side mod turns window dimensions into a deliberate, repeatable choice: auto-sizing and centering on startup, minimum-size locking, fixed-window freezing, borderless mode, three always-on-top tiers, and 128 resolution presets across 8 aspect ratios, plus 5 keybinds and 17 commands for instant control. Every player sees the same canvas, so your layouts stay consistent on every screen — install it alongside your pack and let the window behave.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Every screen, every player, the same layout.**

You know the feeling: you've hand-tuned a dozen mod GUIs into a perfect arrangement, then a player joins on a 4K monitor with the window dragged half off-screen, and the whole stack collapses into overlapping panels. AutoWindowSize exists so you never have to chase that ghost again. It handles the OS-level window itself — launch sizing, centering, locking, framing — and stays out of the way of everything else.

**Launch behavior, scripted for your pack**
- **Sized and centered on startup** — after a configurable grace period (1.5 s by default) the window snaps to your chosen resolution (1280×720 out of the box) and lands center-screen, without jostling the loading splash.
- **Onboarding presets for pack authors** — flip a one-time flag and the very first launch can start fullscreen, maximized, or borderless. The flag resets itself, so veterans get their own preferences on every subsequent session.
- **Persistent start-up toggles** — players can permanently choose "start fullscreen," "start maximized," or "start borderless" for future launches.

**Size, held to your terms**
- **Minimum size lock** — the window may grow as large as the user likes, but it can't be dragged below your tuned dimensions. Layout integrity preserved.
- **Fixed window size** — freeze the window at its exact current footprint; the maximize affordance is neutralized at the OS level, so there's no phantom "maximized but not really" state to break your UI math.
- **One-click centering** — snap the window to the middle of whichever monitor it currently occupies.

**128 ready-made resolutions, 8 ratios deep**
Sixteen presets per aspect ratio across 16:9, 16:10, 4:3, 5:4, 21:9, 3:2, 2:1, and 9:16 — plus a custom input field. Presets that exceed the display, undercut the configured minimum, or match the current size are automatically retired so the grid stays honest.

**Window dressing that behaves**
- **Borderless mode** — strips the title bar and chrome across windowed, maximized, and pseudo-fullscreen states.
- **Three tiers of always-on-top** — off, normal (GLFW floating), and force (re-claims focus each frame, able to sit above other top-most windows such as classroom monitoring utilities).
- **State cycling** — a single button or keybind rolls windowed → maximized → fullscreen.
- **Position memory** — optionally persist window position and footprint between sessions instead of forcing center; plays nicely with auto-fullscreen and auto-maximize.

**Built for modpack ergonomics**
- **Native settings home** — a "Window Management & Resolution Settings" screen lives under Options → Accessibility Settings, deliberately placed there so mods that replace the video settings screen stay compatible.
- **Five unbound keybinds** for settings, centering, borderless, state cycling, and top-mode cycling — all with chat feedback when pressed.
- **Seventeen commands** under the `/aws` banner, covering toggles, status, info, resolution setting with tab-completion, config folder access, and more.
- **Client-side only** — nothing needed on the server. Drop it in, launch, and the window is under your control.

**A note on compatibility**: this is a desktop-modern-Minecraft affair — Windows, macOS, and Linux. Windows is the thoroughly trodden path; macOS and Linux support is experimental and borderless/always-on-top edge cases may surface. Mobile and Bedrock are out of scope entirely.

## Installation

Getting Auto Window Size into your client is as gentle as a sunrise over a freshly generated world — no command-line rituals, no arcane dependencies, just a jar finding its home.

**✂️ The one true path:**
- Grab the release jar that matches your Forge build (the filename wears its Minecraft version proudly, like `AutoWindowSize-<version>.jar`).
- Drop it into your `.minecraft/mods/` folder — the same warm spot where all your other client-side companions live.
- Confirm you're running Minecraft with Forge 47.x or newer. That's the soil this mod grows in.
- Launch the game. Within moments the window will settle itself to 1280×720 at the center of your screen — a quiet hello from the mod.
- Want to reshape the experience? Wander to **Options → Accessibility Settings → Window Management & Resolution Settings** and make the window yours.

**🧩 For modpack authors assembling a curated world:**
Bundle the jar straight into your pack's `mods/` directory. Because it's strictly client-side, players won't need to touch anything server-side — and your carefully tuned GUI layouts will greet every one of them at the same resolution. If you'd like a gentle nudge on first launch, the onboarding flag in the startup config lets you stage a one-time "start fullscreen / maximized / borderless" moment, then quietly steps aside.

**🛠️ A couple of field notes from experienced tinkerers:**
- If another mod replaces the video settings screen (looking at you, Embeddium-style renderers), the entry point still lives safely under Accessibility Settings — no digging required.
- Wipe nothing manually when upgrading. The mod carries its own migration scrollwork and will tidy older configs on its own.
- Keep the jar name intact. Renaming it to something cryptic won't break the game, but it makes future troubleshooting a scavenger hunt.

Slip it in, boot up, and let your windows behave like they actually respect your screen. That's the whole ritual.

## Compatibility

AutoWindowSize is a client-side-only mod, which already puts it on friendly terms with nearly everything else you might have installed. It only touches the OS-level window and leaves the game's rendering pipeline alone, so renderers, shader packs, and HUD mods generally won't notice it's there.

**The usual suspects play nicely.** Mods that replace or restyle the video settings screen — Embeddium and its kin — are accounted for by moving the entry point into Options → Accessibility Settings, so the button doesn't get swallowed. Modpack builders who lean on performance mods can keep their usual loadout intact.

**Forge, version 47.x or newer.** That's the home turf. Neighbouring Forge versions may work but haven't been walked through every edge case, so treat anything else as a gentleman's agreement rather than a guarantee.

**Window-adjacent mods.** Anything else that also juggles window size, borders, or always-on-top behavior could, in theory, wrestle with AutoWindowSize over the same handles. If you notice two mods fighting for control of the window, give the other one priority and let AutoWindowSize's startup delay (default 1.5s, adjustable) give it room to settle first.

**Platform notes.** Desktop Minecraft only — Windows, macOS, and Linux. Windows gets the full tour; macOS and Linux are along for the ride and may hiccup on borderless mode, always-on-top, and window state detection. Mobile/Bedrock is out of scope entirely.

**Known rough edges, stated plainly.** Windows Snap (split-screen tiling) can misbehave while minimum size lock is engaged — the window may resist snapping to half the screen. Temporarily lift the lock, arrange your windows, then re-engage. Windowed borderless mode still has a few edge cases around resizing and position; maximized and fullscreen borderless are solid.

**On modpacks and servers.** No server-side installation needed, ever. Pack authors can use the one-time onboarding flag to set a first-launch window state for every player, then let it quietly retire. That's the whole point: your carefully arranged UI shows up the same way on every screen in the pack.

**If something clashes**, the settings screen's debug toggle writes detailed diagnostics to the log — the first place to look before blaming the mod.

## Credits

This mod exists because a handful of stubborn people refused to accept "just resize the window manually" as a design philosophy.

**The Architect** — Every preset ratio, every locked pixel, every borderless edge case traced back to one builder who wanted modpack screens to behave the same on a 4K beast and a aging laptop. The 128-preset grid and the three-tier always-on-top ladder are their fingerprints.

**The Launch Tinkerers** — The startup delay, the auto-fullscreen/maximize/borderless toggles, and the one-time onboarding flag were shaped by pack authors who needed a first-launch experience that just *worked* without a config lecture. Their field notes became the `[startup]` group.

**The Command Line Crew** — Seventeen commands and tab-completion didn't appear by magic. Testers who lived in chat rather than menus pushed for `/aws status`, `/aws info`, and explicit `true`/`false` arguments so scripts and muscle memory could both win.

**The Compatibility Wardens** — Moving the settings entry into Accessibility Settings, dodging screen-replacement mods, and the config auto-migration logic all came from players who reported conflicts before they became folklore. Their bug reports read like detective novels.

**The Translators** — Twenty languages of tooltips, config labels, and About-page prose. They turned "window lock" into something that made sense in every locale without losing the joke.

**The Crash Test Dummies (affectionate)** — Everyone who enabled minimum-size lock, tried Windows Snap, hit the edge cases, and wrote it up anyway. You found the seams so the rest of us could pretend they weren't there.

**And You** — Whether you're a pack author tuning a first-launch flow or a player who just wants their GUI to stop wandering, this mod was built for the moment you stop thinking about window size entirely. That's the whole point.

*Built with Forge, patience, and an unreasonable number of aspect ratios. If you spot a rough edge, the door's open — bring a repro case and a sense of humor.*

## License

Auto Window Size is released under the MIT License — the same wide-open, do-whatever-you-want terms that have carried countless community projects before it. In plain terms: you're welcome to use it, fold it into a modpack, ship it alongside your own work, study the source, learn from it, remix it, and build something new on top of it. No permission slips, no royalties, no gatekeeping.

The one request is simple and familiar: keep the copyright notice and the license text with any copy or substantial portion of the mod. That's the whole deal — credit where credit is due, and the door stays open for everyone after you.

The software comes with no warranty of any kind, express or implied. The author isn't liable for damages or other claims arising from the mod or its use. That's standard legal shielding, not a statement about the mod's quality — it's built carefully and tested on Windows, with macOS and Linux marked experimental.

Modpack authors: you're warmly invited to bundle Auto Window Size directly into your packs. No need to ask first, no special arrangement required. Just carry the notice and license along with the distribution, and you're set. The same goes for anyone forking, translating, or extending the project — the door is open, and contributions in that spirit are genuinely welcome.