# Bug report board

Every report sent from the game (**Options > Mod settings > RimThreaded Overclocked > Report a problem**) gets a row here. The game tells you your report number after sending. Find it below to see where it stands.

| Color | Meaning |
|---|---|
| 🟡 Unread | landed, not looked at yet |
| 🟠 Looking into it | read, cause not found yet |
| 🟢 Patched | fixed in RimThreaded |
| 🔴 Incompatible | a mod that cannot be used with RimThreaded |
| ⚪ Not RimThreaded | also happens without RimThreaded (another mod's own bug, or vanilla) |

Reports are anonymous. This page only shows the number, date, versions, how many mods were active, the mods involved and a short summary. Logs and saves stay private.

Patched and incompatible mods are collected in [COMPATIBILITY.md](COMPATIBILITY.md). Searchable view of both: [drpeppere.github.io/rimthreaded-issues](https://drpeppere.github.io/rimthreaded-issues/).

| Report | Status | Date | RimThreaded | RimWorld | Mods | Summary | Mods involved | Fixed in |
|---|---|---|---|---|---|---|---|---|
| <a id="report-7"></a>**7** | 🟠 Looking into it | 2026-11-30 | m214 | 1.7.5021 | 39 | Looking into it. Your game slows to about 1 FPS / 20 TPS after 30-60 s of play (Linux, 39 mods, build m214). The report was sent about 12 s into play, so it has no slowdown profile yet; the log only shows harmless load errors from mods no longer in the list (FPS+, an older RimThreaded add-on). We are loading your exact mod list on our test PC to reproduce it. If you can, please send another report after the slowdown has lasted a minute (the profile is then included), and try m215 (out today). |  |  |
| <a id="report-6"></a>**6** | 🟢 Patched | 2026-11-30 | 2.7.2.0 | 1.7.5021 | 384 | Fixed in m215 (2026-11-30). The load error was fixed in m214; m215 fixes the other three: (1) the SpeakUp crash; (2) Moyo 2.0 armor errors every tick; (3) the Nivarian Sterilizer slowdown: its glow effect only works on the main thread, so under RimThreaded it was remade every tick. Tested with your mod list: 4,200-6,000 TPS with the Sterilizer, against 650 before. Update RimThreaded on the Workshop to get it. | [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp), [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017), [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | m215 |
| <a id="report-4"></a>**4** | 🔴 Incompatible | 2026-11-28 | 2.7.2.0 | 1.7.5005 | 15 | Pawn jobs broke ('tried to get CurToil'), game unplayable. Cause: Butter++ takes over the game's tick list. Butter++ is now marked incompatible; turn it off when using RimThreaded. | [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | m210 |

_Updated 2026-11-30 23:50 UTC._
