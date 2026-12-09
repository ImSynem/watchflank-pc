# Watchflank for PC

**A free, lightweight VALORANT tracker for Windows.** See every player's rank, peak, RR and recent form in agent select and through the match, bring the scoreboard over the game on one key, and keep your profile, matches and store in one place. No Overwolf, no bloat.

### [⬇ Download for Windows](https://github.com/ImSynem/watchflank-pc/releases/latest) · [watchflank.com/pc](https://watchflank.com/pc)

Version 0.1.11 public beta · 10.2 MB · Windows 11, 64-bit

## What's in 0.1.11

- **Live scoreboard in agent select and in the match.** Ranks, peaks, RR, recent form, K/D and headshot rate for your team, and the enemy team as soon as the game shows them.
- **Overlay on one key.** Hold F2 (or any key you pick) to bring the scoreboard over the game, or switch to Toggle.
- **Equipped weapon skins.** The Vandal, Phantom or melee skin each player has equipped, with its rarity.
- **Look up any player.** Type a Riot ID as Name&#35;TAG on Friends to see their rank, peak, recent form and last three acts.
- **Post-match share card.** One click turns a match into a picture you can copy or save as a PNG.
- **Profile, history and match detail.** Your rank across acts, stats by queue, agent and map, full scoreboards, rounds, economy, duels and a Kill map.
- **Daily Store and Night Market.** Every offer with its rarity, plus skin preview videos with finishers and effects before you buy.
- **Auto-updates.** Watchflank tells you when an update is ready and asks before it restarts.
- **One-click Clear saved data.** Settings › Saved data shows what Watchflank keeps on your PC and clears it all at once.

## How it works

Watchflank reads the Riot Client running on your PC, the same way other VALORANT trackers do, and uses it to ask Riot for the ranks, matches and store it shows.

- No game memory reads.
- No injection and no hooks into VALORANT.
- No keys or clicks sent to VALORANT or the Riot Client, and it never picks an agent for you.
- No Overwolf required.

## Requirements

- Windows 11, 64-bit
- Microsoft Edge WebView2 Runtime (built into Windows 11)

## Verify your download

Each release lists the installer's SHA-256 in its notes and in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\Watchflank_0.1.11_x64-setup.exe -Algorithm SHA256
```

The hash should match the one on the release.

## Report a bug

Open an issue on [GitHub Issues](https://github.com/ImSynem/watchflank-pc/issues/new/choose) or email **support@watchflank.com**.

**Copy diagnostics** in Settings › App copies Watchflank's log and any error record, with player and match IDs stripped, ready to paste into your report.

## Privacy

What Watchflank saves stays on your PC. Read the [privacy policy](https://watchflank.com/privacy).

---

Watchflank isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
