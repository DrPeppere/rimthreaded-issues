# Mod compatibility

Mods tested or reported with RimThreaded Overclocked (RimWorld 1.7). Inspired by Combat Extended's list of supported mods.

| Color | Meaning |
|---|---|
| 🟢 Patched | works: RimThreaded fixes its problems itself (each fix has its own off switch) |
| 🔴 Incompatible | do not use together with RimThreaded |
| 🟡 Being checked | reported, being tested |
| ⚪ Not RimThreaded | has a problem of its own on 1.7, also without RimThreaded |

A mod that is not listed has not shown a problem so far (RimThreaded is tested with over 1,300 mods). Found one? Send a report from the game; it shows up on the [report board](REPORTS.md).

## 🔴 Incompatible (17)

| Mod | packageId | What | Since | Reports |
|---|---|---|---|---|
| [Biomes! Islands](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Biomes%21+Islands) | `biomesteam.biomesislands` | On the original RimThreaded's list (2021); newest version is for 1.5 |  |  |
| [Butter++](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Butter%2B%2B) | `olli.butterplusplus` | Takes over the game's tick list, so pawn jobs break ('tried to get CurToil'). Turn it off when using RimThreaded | m210 | [#4](REPORTS.md#report-4) |
| [Doors Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3532342422) | `jecrell.doorsexpanded` | On the original RimThreaded's list (2021), not retested yet |  |  |
| [Dreamer's Dream](https://steamcommunity.com/sharedfiles/filedetails/?id=3584984139) | `qarsoonmeel.dreamersdream` | On the original RimThreaded's list (2021), not retested yet |  |  |
| [IsoRim Project Z](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=IsoRim+Project+Z) | `Peren.IsoRimProjectZ` | Its region search breaks map generation ('Region is already closed', then a crash) |  |  |
| [Multiplayer](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Multiplayer) | `rwmt.Multiplayer` | Needs a game that runs on one thread in a fixed order |  |  |
| [Overclock](https://steamcommunity.com/sharedfiles/filedetails/?id=3828406061) | `soap.overclock` | A multithreading mod of its own: it ticks pawns in parallel on its own worker pool and rewrites the tick lists. Two schedulers cannot share the tick lists. Use Overclock or RimThreaded, not both. RimThreaded warns about it in game from the next build. |  |  |
| [Pawnmorpher](https://steamcommunity.com/sharedfiles/filedetails/?id=1786466855) | `tachyonite.pawnmorpherpublic` | On the original RimThreaded's list (2021), not retested yet |  |  |
| [Prepatcher](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Prepatcher) | `zetrith.prepatcher` | Rewrites the game's code at load, which RimThreaded also does |  |  |
| [Prisoner Arena](https://steamcommunity.com/sharedfiles/filedetails/?id=2022581505) | `mlie.prisonerarena` | On the original RimThreaded's list (2021), not retested yet |  |  |
| [RimThreaded (the original)](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=RimThreaded+%28the+original%29) | `majorhoff.rimthreaded` | This is a newer version of RimThreaded: use one or the other, not both |  |  |
| [RimUhiversi](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=RimUhiversi) | `vexedtrees980.rimuhiversi` | On the original RimThreaded's list (2021); no current version |  |  |
| [RocketMan](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=RocketMan) | `krkr.rocketman` | Takes over pawn ticking and caching itself (RimThreaded has its own) |  |  |
| [Terrain Movement Modkit](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Terrain+Movement+Modkit) | `pyrce.terrain.movement.modkit` | On the original RimThreaded's list (2021); newest version is for 1.4 |  |  |
| [Time Control](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Time+Control) | `dame.timecontrol` | Changes the game's tick loop |  |  |
| [Turn It On and Off](https://steamcommunity.com/sharedfiles/filedetails/?id=2007163386) | `ryder.turnitonoff` | On the original RimThreaded's list (2021), not retested yet |  |  |
| [Windows](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Windows) | `Owlchemist.Windows` | On the original RimThreaded's list (2021); newest version is for 1.4 |  |  |

## 🟡 Being checked (5)

| Mod | packageId | What | Since | Reports |
|---|---|---|---|---|
| [Avoid Friendly Fire](https://steamcommunity.com/sharedfiles/filedetails/?id=3532871145) | `falconne.AFF` | Report 8: its shared pawn-state list is filled from several threads at once under RimThreaded (empty entries, then errors every tick and in the pawn overlay). Fix inside RimThreaded in progress. |  | [#8](REPORTS.md#report-8) |
| [CAI 5000 - Advanced AI + Fog Of War (continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=3673768803) | `Krkr.rule56` | Its job log failed with RimThreaded on: it reads a helper step RimThreaded added when replaying job changes. Fixed in RimThreaded (direct calls instead); being tested. |  |  |
| [SQUISHY Melee](https://steamcommunity.com/sharedfiles/filedetails/?id=3839642536) | `local.gunrecoil.melee` | With RimThreaded m214/m215: FPS about 1 once pawns fight (lock order with the mod's own lock). Fix confirmed, in release checks; turn SQUISHY Melee off until the next build. |  | [#7](REPORTS.md#report-7), [#9](REPORTS.md#report-9) |
| [Vanilla Gravship Expanded - Chapter 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3799737423) | `vanillaexpanded.gravship2` | With RimThreaded m215: gravcore/gravhulk does not see VGE fuel tanks and bridge, can't launch (report 10). Being investigated. |  | [#10](REPORTS.md#report-10) |
| [World Tech Level](https://steamcommunity.com/sharedfiles/filedetails/?id=3414187030) | `m00nl1ght.WorldTechLevel` | Fixed in RimThreaded (it now changes shared game code after every other mod's patches); tested on a 1,500-mod list. The fix ships with the next update. |  |  |

## 🟢 Patched (45)

| Mod | packageId | What | Since | Reports |
|---|---|---|---|---|
| [Achtung!](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Achtung%21) | `brrainz.achtung` | 1 fix inside RimThreaded (off switch: -rtmodfix:AchtungCleanRoomReport=off) | 2026-11 |  |
| [Adaptive Storage Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3033901359) | `adaptive.storage.framework` | 1 fix inside RimThreaded (off switch: -rtmodfix:AsfGuiOverlayList=off) | 2026-11 |  |
| [Alpha Animals](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Alpha+Animals) | `sarg.alphaanimals` | 1 fix inside RimThreaded (off switch: -rtmodfix:VefDigForbidCorpse=off) | 2026-11 |  |
| [Alpha Genes](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Alpha+Genes) | `sarg.alphagenes` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Alpha Memes](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Alpha+Memes) | `Sarg.AlphaMemes` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Character Editor](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Character+Editor) | `void.charactereditor` | 1 fix inside RimThreaded (off switch: -rtmodfix:CharacterEditorIcon=off) | 2026-11 |  |
| [Combat Extended](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Combat+Extended) | `CETeam.CombatExtended` | 5 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Dubs Bad Hygiene](https://steamcommunity.com/sharedfiles/filedetails/?id=836308268) | `Dubwise.DubsBadHygiene` | 1 fix inside RimThreaded (off switch: -rtmodfix:DbhBedpanReserve=off) | 2026-11 |  |
| [Dynamic Trade Interface](https://steamcommunity.com/sharedfiles/filedetails/?id=3020706506) | `zeracronius.dynamictradeinterface` | Orbital trades opened from the comms console (and trades a colonist walks up to) showed a blank trade screen with RimThreaded: the colonist's job runs on a worker thread and the trade window could not set itself up there. Fixed in m212. | m212 |  |
| [Giddy-Up 2](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Giddy-Up+2) | `MemeGoddess.GiddyUp` | 3 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [GrimWorld 40,000 - Framework](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=GrimWorld+40%2C000+-+Framework) | `Grimworld.Framework` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Hospitality](https://steamcommunity.com/sharedfiles/filedetails/?id=753498552) | `Orion.Hospitality` | 3 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Hospitality: Casino](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Hospitality%3A+Casino) | `Adamas.HospitalityCasino` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [I will be back](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=I+will+be+back) | `HaiLuan.IWBB` | 1 fix inside RimThreaded (off switch: -rtmodfix:IwbbStaleCandidate=off) | 2026-11 |  |
| [Immortals](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Immortals) | `fridgeBaron.Immortals` | 1 fix inside RimThreaded (off switch: -rtmodfix:ImmortalsSpawnedCorpseRez=off) | 2026-11 |  |
| [Infusion 2](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Infusion+2) | `sk.infusion` | 1 fix inside RimThreaded (off switch: -rtmodfix:InfusionSoothed=off) | 2026-11 |  |
| [Mankinds Finest](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Mankinds+Finest) | `Phonicmas.RimDark.MankindsFinest` | 3 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Modern Social Tab](https://steamcommunity.com/sharedfiles/filedetails/?id=3740700588) | `astryl.ModernSocialTab` | Works. Faster with large colonies since m213. | m213 |  |
| [Moyo 2.0 - Blood Stained Business](https://steamcommunity.com/sharedfiles/filedetails/?id=3756132017) | `Nemonian.MY2` | Its armor lookup table broke under RimThreaded and then errored every tick (big slowdown). Fixed inside RimThreaded since m215 (off switch -rtmodfix:MoyoArmorCompDirect=off) | m215 | [#6](REPORTS.md#report-6) |
| [Nivarian Race](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Nivarian+Race) | `keeptpa.nivarianrace` | The Sterilizer's glow effect only works on the main thread, so under RimThreaded it was remade every tick (about 8x slower). Since m215 buildings whose mod code checks for the main thread tick on the main thread (4,200-6,000 TPS instead of 650; off switch -rtguardlane=off) | m215 | [#6](REPORTS.md#report-6) |
| [Pick Up And Haul](https://steamcommunity.com/sharedfiles/filedetails/?id=1279012058) | `Mehni.PickUpAndHaul` | Fixes inside RimThreaded (off switch: -rtmodfix:<name>=off). Since m215 they also work for forks of Pick Up And Haul (for example the Memegoddess fork) | 2026-11 |  |
| [Resource Readout+](https://steamcommunity.com/sharedfiles/filedetails/?id=3844147232) | `cruesoe.resourcereadoutplus` |  | m214 |  |
| [RimFridge: Now with Shelves!](https://steamcommunity.com/sharedfiles/filedetails/?id=2898411376) | `rimfridge.kv.rw` | 1 fix inside RimThreaded (off switch: -rtmodfix:RimFridgeCacheLock=off) | 2026-11 |  |
| [Shield Generators](https://steamcommunity.com/sharedfiles/filedetails/?id=2540563802) | `neronix17.shieldgenerators` | 1 fix inside RimThreaded (off switch: -rtmodfix:CoolingPlugFast=off) | 2026-11 |  |
| [Smarter Construction](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Smarter+Construction) | `dhultgren.smarterconstruction` | 1 fix inside RimThreaded (off switch: -rtmodfix:ScPositionCacheLock=off) | 2026-11 |  |
| [SpeakUp](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=SpeakUp) | `jpt.speakup` | 4 fixes inside RimThreaded, all shipped (the 4th, the crash in report 6, since m215). Forks of SpeakUp are detected too (off switch: -rtmodfix:<name>=off) | 2026-11 | [#6](REPORTS.md#report-6) |
| [Trade UI Revised](https://steamcommunity.com/sharedfiles/filedetails/?id=2683622537) | `hobtook.tradeui` | Works with RimThreaded on its own. The blank trade screen reported with it came from Dynamic Trade Interface when both were loaded; fixed in m212. | m212 |  |
| [Vanilla Events Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1938420742) | `VanillaExpanded.VEE` | 1 fix inside RimThreaded (off switch: -rtmodfix:VeeCargoShipCopies=off) | 2026-11 |  |
| [Vanilla Expanded Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2023507013) | `OskarPotocki.VanillaFactionsExpanded.Core` | 5 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Factions Expanded - Empire](https://steamcommunity.com/sharedfiles/filedetails/?id=2938820380) | `OskarPotocki.VFE.Empire` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Factions Expanded - Insectoids 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3309003431) | `OskarPotocki.VFE.Insectoid2` | 1 fix inside RimThreaded (off switch: -rtmodfix:Vfei2WallDestroy=off) | 2026-11 |  |
| [Vanilla Factions Expanded - Tribals](https://steamcommunity.com/sharedfiles/filedetails/?id=3079786283) | `OskarPotocki.VFE.Tribals` | 1 fix inside RimThreaded (off switch: -rtmodfix:VfeTribalsNoUi=off) | 2026-11 |  |
| [Vanilla Furniture Expanded](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vanilla+Furniture+Expanded) | `VanillaExpanded.VFECore` | Sitting at furniture that faces a direction (ExtendedSitFacing) could error when the joy job ended in the same tick its sound played; this is the mod's own timing, which RimThreaded now guards. | m212 |  |
| [Vanilla Memes Expanded](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vanilla+Memes+Expanded) | `VanillaExpanded.VMemesE` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Psycasts Expanded](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vanilla+Psycasts+Expanded) | `VanillaExpanded.VPsycastsE` | 3 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Quests Expanded - Drone Factory](https://steamcommunity.com/sharedfiles/filedetails/?id=3733951755) | `vanillaquestsexpanded.dronefactory` | Works. Faster idle job search since m213. | m213 |  |
| [Vanilla Races Expanded - Archon](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vanilla+Races+Expanded+-+Archon) | `vanillaracesexpanded.archon` | 1 fix inside RimThreaded (off switch: -rtmodfix:TranscendentDoubleWeapon=off) | 2026-11 |  |
| [Vanilla Races Expanded - Insector](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vanilla+Races+Expanded+-+Insector) | `vanillaracesexpanded.insector` | 1 fix inside RimThreaded (off switch: -rtmodfix:Harmony3Binding=off) | 2026-11 |  |
| [Vanilla Skills Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3400246558) | `vanillaexpanded.skills` | 2 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Social Interactions Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2439736083) | `VanillaExpanded.VanillaSocialInteractionsExpanded` | 4 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vanilla Trading Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2785616901) | `VanillaExpanded.VanillaTradingExpanded` | Works. Settlement-news error worked around since m213. | m213 |  |
| [Vanilla Traits Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2296404655) | `VanillaExpanded.VanillaTraitsExpanded` | 3 fixes inside RimThreaded (off switch: -rtmodfix:<name>=off) | 2026-11 |  |
| [Vehicle Interior Framework](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=Vehicle+Interior+Framework) | `Chaotic.RVInterior` | Works. Faster idle job search since m213. | m213 |  |
| [World Presets](https://steamcommunity.com/workshop/browse/?appid=294100&searchtext=World+Presets) | `azravos.worldpresets` | 1 fix inside RimThreaded (off switch: -rtmodfix:Harmony3Binding=off) | 2026-11 |  |
| [Xenomorphtype](https://steamcommunity.com/sharedfiles/filedetails/?id=3596077324) | `niz.xenomorphtype` | 1 fix inside RimThreaded (off switch: -rtmodfix:XmtDrawPosDriver=off) | 2026-11 |  |

_Updated 2026-12-01 18:03 UTC._
