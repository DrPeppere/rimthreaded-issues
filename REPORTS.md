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
| <a id="report-12"></a>**12** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 51 | Vanilla Gravship Expanded gravhulk could not launch with RimThreaded (no power, fuel 0/0). Cause found in RimThreaded and fixed in a test build. On the sent save a real launch and landing with the fix now matches the game without RimThreaded exactly (same cargo and crew, same fuel use, all parts working after landing). Final checks, then it ships in the next update. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-10"></a>**10** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 43 | Vanilla Gravship Expanded gravhulk could not launch with RimThreaded (no power, fuel 0/0). Cause found in RimThreaded and fixed in a test build. On the sent save a real launch and landing with the fix now matches the game without RimThreaded exactly (same cargo and crew, same fuel use, all parts working after landing). Final checks, then it ships in the next update. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-9"></a>**9** | 🟢 Patched | 2026-12-01 | m214 | 1.7.5021 | 42 | Same Melee slowdown as report 7: fixed in m216 (on the Workshop now; our test with your list went from about 3,000 to 12,000 TPS). Thank you. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-8"></a>**8** | 🟠 Looking into it | 2026-12-01 | m215 | 1.7.5021 | 494 | Looking into it (m215, Linux, 494 mods). (1) Avoid Friendly Fire keeps one shared list of pawn states; with RimThreaded several threads change it at once, which leaves empty entries, and then every check of that list fails (about 2,000 errors in your log, also in its pawn overlay drawing). That one is ours: the fix inside RimThreaded is being written now. (2) Some ticks wait up to 1 second on the storyteller step: your mod list is now installed on our test PC (493 of 494) and runs next, with and without RimThreaded. If you can, send one more report with the save after the storyteller slowdown shows up (save upload works since 2026-11-30). | [Avoid Friendly Fire](https://steamcommunity.com/sharedfiles/filedetails/?id=3532871145) |  |
| <a id="report-7"></a>**7** | 🟢 Patched | 2026-11-30 | m214 | 1.7.5021 | 39 | Melee slowdown with mods that take their own locks: fixed in m216 (on the Workshop now). Off switch if needed: -rtclasslockorder=off. Thank you for the report. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-6"></a>**6** | 🟢 Patched | 2026-11-30 | 2.7.2.0 | 1.7.5021 | 384 | Fixed in m215 (2026-11-30). The load error was fixed in m214; m215 fixes the other three: (1) the SpeakUp crash; (2) Moyo 2.0 armor errors every tick; (3) the Nivarian Sterilizer slowdown: its glow effect only works on the main thread, so under RimThreaded it was remade every tick. Tested with your mod list: 4,200-6,000 TPS with the Sterilizer, against 650 before. Update RimThreaded on the Workshop to get it. | [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp), [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017), [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | m215 |
| <a id="report-4"></a>**4** | 🔴 Incompatible | 2026-11-28 | 2.7.2.0 | 1.7.5005 | 15 | Pawn jobs broke ('tried to get CurToil'), game unplayable. Cause: Butter++ takes over the game's tick list. Butter++ is now marked incompatible; turn it off when using RimThreaded. | [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | m210 |

_Updated 2026-12-01 07:36 UTC._
