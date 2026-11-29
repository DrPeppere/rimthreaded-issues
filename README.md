# RimThreaded Overclocked: bug reports and mod compatibility

Bug reports and the mod compatibility list for **RimThreaded Overclocked**, the multithreading mod for RimWorld 1.7
([Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3847430588)).

- **[Report board](REPORTS.md)**: every report sent from the game, and where it stands.
- **[Mod compatibility](COMPATIBILITY.md)**: mods that RimThreaded patches itself, and mods that cannot be used with it.
- **[Searchable view](https://drpeppere.github.io/rimthreaded-issues/)**: both lists in one page, with search and color filters.

| Color | On the report board | On the compatibility list |
|---|---|---|
| 🟡 | Unread: the report landed, not looked at yet | Being checked |
| 🟢 | Patched: fixed in RimThreaded | Patched: RimThreaded fixes this mod's problems itself |
| 🔴 | Incompatible: caused by a mod that cannot be used with RimThreaded | Incompatible: do not use together |
| ⚪ | Not RimThreaded: also happens without it | Has a problem of its own on 1.7 |

## How to report (no account needed)

**Easiest, from any browser:** the [Report a problem form](https://drpeppere.github.io/rimthreaded-issues/#send). Describe what happened, attach your `Player.log` and `ModsConfig.xml` if you can, and paste a link to your save. You get a report number right away.

**From the game:**

1. In RimWorld: **Options > Mod settings > RimThreaded Overclocked > Report a problem**.
2. Write what happened, keep the boxes you are happy to share (mod list, errors, PC specs), and click **Send**.
3. The game tells you your report number. Within a few minutes it shows up on the [report board](REPORTS.md) as 🟡,
   and its color changes as it is checked.

Your Windows user name, home folder and PC name are removed before anything is sent, and the window shows exactly
what the report contains. Reports are anonymous. The board only shows the report number, date, versions, how many
mods were active, the mods involved and a short summary; logs stay private.

**Can't open the game, or want to send your save too?** Zip your save (`Saves\<name>.rws`, which also holds your mod
list and load order) and `Logs\Player.log` from
`%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios`, upload the zip to Google Drive, OneDrive
or Dropbox, and post the link on the Workshop page. With a GitHub account you can also
[open an issue here](https://github.com/DrPeppere/rimthreaded-issues/issues/new?template=bug_report.yml) and attach
the zip.

## What happens next

Each report is read and tested. Problems caused by RimThreaded are fixed in the mod. Problems in another mod are fixed
inside RimThreaded where that is safe (each such fix has its own off switch), or the mod is listed as incompatible.
Problems that also happen without RimThreaded are marked ⚪.
