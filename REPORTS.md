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
| <a id="report-6"></a>**6** | 🟠 Looking into it | 2026-11-30 | 2.7.2.0 | 1.7.5021 | 384 | Load error fixed in m214. A crash with SpeakUp (a fork of it) under RimThreaded is fixed and confirmed; it ships with the next build. Slowdown, two causes found with your mod list: (1) Moyo 2.0 armor errors every tick under RimThreaded: fixed, confirmed in testing. (2) The Nivarian Sterilizer (about 650 TPS with RimThreaded vs 5,400 without): its glow effect only works on the main thread, so on RimThreaded's worker threads it was thrown away and remade every tick. Fix written (such buildings now tick on the main thread); being built and tested now. | [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp), [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017), [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | m214 |
| <a id="report-4"></a>**4** | 🔴 Incompatible | 2026-11-28 | 2.7.2.0 | 1.7.5005 | 15 | Pawn jobs broke ('tried to get CurToil'), game unplayable. Cause: Butter++ takes over the game's tick list. Butter++ is now marked incompatible; turn it off when using RimThreaded. | [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | m210 |

_Updated 2026-11-30 18:20 UTC._
