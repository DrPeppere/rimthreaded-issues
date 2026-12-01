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
| <a id="report-12"></a>**12** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 51 | Your save for report 10 (VGE gravship launch), thank you. Followed under report 10. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-10"></a>**10** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 43 | Thank you, your save arrived (report 12). Found so far: under RimThreaded the Vanilla Gravship Expanded grav engines ran their power check on worker threads, where VGE's engine reports 0 power, and the engine's list of connected parts could be rebuilt by two threads at once, so far parts (bridge, fuel tanks) dropped out of the link check with no error. A fix is written; we are now loading your save with and without it and comparing what the engine sees (fuel tanks, bridge, launch check). Result and fix follow here. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-9"></a>**9** | 🟠 Looking into it | 2026-12-01 | m214 | 1.7.5021 | 42 | Same cause as report 7, fixed in RimThreaded m216. On your mod list with the fix: 11,500-12,800 TPS at 12 FPS; with the fix switched off: about 3,000 TPS at 3 FPS. The Workshop update is waiting on a Steam sign-in on our side and follows as soon as it is back; until then turning SQUISHY Melee off avoids it. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-8"></a>**8** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 494 | Looking into it (m215, Linux, 494 mods). Found so far: (1) Avoid Friendly Fire keeps one shared list of pawn states; with RimThreaded several threads add to it at once, which leaves empty entries, and then every check of that list fails (about 2,000 errors in your log, also in its pawn overlay drawing). That one is ours: a fix inside RimThreaded is being written. (2) Some ticks wait up to 1 second on the storyteller step; we are loading your save with your mod list to find which incident or mod causes that. Your save did not reach us: the save upload on our side was not switched on, our fault; it works now. If you can, send one more report with the save after the storyteller slowdown shows up. | [Avoid Friendly Fire](https://steamcommunity.com/sharedfiles/filedetails/?id=3532871145) |  |
| <a id="report-7"></a>**7** | 🟠 Looking into it | 2026-11-30 | m214 | 1.7.5021 | 39 | Fixed in RimThreaded m216 (passed its release checks today). With your exact mod list and colony, all 11 colonists alive: 7,300-10,400 TPS and about 12 FPS (before: 450-980 TPS, 1-2 FPS; without RimThreaded: about 4,800 TPS). Cause: a RimThreaded lock and SQUISHY Melee's own lock were taken in opposite orders, so drawing waited 100 ms several times per frame. The Workshop update is waiting on a Steam sign-in on our side and follows as soon as it is back; until then turning SQUISHY Melee off avoids it. Off switch if anything looks wrong: -rtclasslockorder=off. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-6"></a>**6** | 🟢 Patched | 2026-11-30 | 2.7.2.0 | 1.7.5021 | 384 | Fixed in m215 (2026-11-30). The load error was fixed in m214; m215 fixes the other three: (1) the SpeakUp crash; (2) Moyo 2.0 armor errors every tick; (3) the Nivarian Sterilizer slowdown: its glow effect only works on the main thread, so under RimThreaded it was remade every tick. Tested with your mod list: 4,200-6,000 TPS with the Sterilizer, against 650 before. Update RimThreaded on the Workshop to get it. | [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp), [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017), [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | m215 |
| <a id="report-4"></a>**4** | 🔴 Incompatible | 2026-11-28 | 2.7.2.0 | 1.7.5005 | 15 | Pawn jobs broke ('tried to get CurToil'), game unplayable. Cause: Butter++ takes over the game's tick list. Butter++ is now marked incompatible; turn it off when using RimThreaded. | [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | m210 |

_Updated 2026-12-01 04:57 UTC._
