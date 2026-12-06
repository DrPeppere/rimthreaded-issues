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
| <a id="report-14"></a>**14** | 🟡 Unread | 2026-12-06 | m221 | 1.7.5028 | 603 | (not read yet) |  |  |
| <a id="report-13"></a>**13** | 🟢 Patched | 2026-12-05 | m221 | 1.7.5028 | 623 | Fixed in m222 (passed all release checks; the Workshop upload follows shortly). Tested with your 623-mod list: (1) Ideology certainty errors on colonists and world pawns, caused by Way Better Romance's per-race age curve being changed by two threads at once: 120+ errors before, 0 after; (2) Intimacy - Socio Butterfly conversation error: gone; (3) pawn drawing errors: 37 before, 0 after. In our test the colony ran faster (1,085 to 1,216 TPS) and lost no colonists. Not RimThreaded: the InspirationTweaks error and the Visible Error Logs patch error also happen without it. Thank you for the report. | [Way Better Romance](https://steamcommunity.com/sharedfiles/filedetails/?id=2877731755), [Intimacy - Socio Butterfly](https://steamcommunity.com/sharedfiles/filedetails/?id=3630896210) | m222 |
| <a id="report-12"></a>**12** | 🟢 Patched | 2026-12-01 | m215 | 1.7.5021 | 51 | Vanilla Gravship Expanded gravhulk could not launch with RimThreaded (no power, fuel 0/0). Cause was in RimThreaded; fixed in m217 (on the Workshop now). On the sent save a real launch and landing now matches the game without RimThreaded exactly: same cargo and crew, same fuel use, all 32 parts working, power and full fuel after landing. Also fixed: Raycast Lighting door errors on that save. Note: the colony on this save dies to a bear and anomaly creatures with or without RimThreaded. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-10"></a>**10** | 🟢 Patched | 2026-12-01 | m215 | 1.7.5021 | 43 | Vanilla Gravship Expanded gravhulk could not launch with RimThreaded (no power, fuel 0/0). Cause was in RimThreaded; fixed in m217 (on the Workshop now). On the sent save a real launch and landing now matches the game without RimThreaded exactly: same cargo and crew, same fuel use, all 32 parts working, power and full fuel after landing. Also fixed: Raycast Lighting door errors on that save. Note: the colony on this save dies to a bear and anomaly creatures with or without RimThreaded. | [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) |  |
| <a id="report-9"></a>**9** | 🟢 Patched | 2026-12-01 | m214 | 1.7.5021 | 42 | Same Melee slowdown as report 7: fixed in m216 (on the Workshop now; our test with your list went from about 3,000 to 12,000 TPS). Thank you. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-8"></a>**8** | 🟢 Patched | 2026-12-01 | m215 | 1.7.5021 | 494 | Avoid Friendly Fire errors with RimThreaded: fixed in m217 (on the Workshop now); its shared status list is now locked, and a run of the sent mod list shows no Avoid Friendly Fire errors. Also fixed in m217: our report tool hid the player's name inside three mod ids, which made the sent mod list unusable for testing. | [Avoid Friendly Fire](https://steamcommunity.com/sharedfiles/filedetails/?id=3532871145) |  |
| <a id="report-7"></a>**7** | 🟢 Patched | 2026-11-30 | m214 | 1.7.5021 | 39 | Melee slowdown with mods that take their own locks: fixed in m216 (on the Workshop now). Off switch if needed: -rtclasslockorder=off. Thank you for the report. | [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | m216 |
| <a id="report-6"></a>**6** | 🟢 Patched | 2026-11-30 | 2.7.2.0 | 1.7.5021 | 384 | Fixed in m215 (2026-11-30). The load error was fixed in m214; m215 fixes the other three: (1) the SpeakUp crash; (2) Moyo 2.0 armor errors every tick; (3) the Nivarian Sterilizer slowdown: its glow effect only works on the main thread, so under RimThreaded it was remade every tick. Tested with your mod list: 4,200-6,000 TPS with the Sterilizer, against 650 before. Update RimThreaded on the Workshop to get it. | [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp), [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017), [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | m215 |
| <a id="report-4"></a>**4** | 🔴 Incompatible | 2026-11-28 | 2.7.2.0 | 1.7.5005 | 15 | Pawn jobs broke ('tried to get CurToil'), game unplayable. Cause: Butter++ takes over the game's tick list. Butter++ is now marked incompatible; turn it off when using RimThreaded. | [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | m210 |

_Updated 2026-12-06 09:46 UTC._
