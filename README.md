# Watchflank for PC

**A free VALORANT tracker and AI match coach for Windows with no Overwolf and no ads.** See your team's rank, peak, RR, equipped skins and recent form in agent select, both teams through the match, a Hold or Toggle scoreboard overlay on one key, and replay-based AI match coaching with no OBS recording.

### [Download for Windows](https://github.com/ImSynem/watchflank-pc/releases/latest) · [watchflank.com/pc](https://watchflank.com/pc)

Version 0.1.12 public beta · 18.9 MB · Windows 11, 64-bit

## What's in 0.1.12

- **AI match coach (3 free beta reviews).** Reads your downloaded VALORANT replay directly on your PC with no OBS recording and no video upload, delivering round-by-round coaching tied to verified replay events in under a minute.
- **Live scoreboard in agent select and in the match.** Ranks, peaks, RR, recent form, K/D and headshot rate for your team in agent select, and both teams as soon as the match loads.
- **Hold or Toggle overlay on one key.** Press or hold F2 (or any key you pick) to bring the scoreboard over the game.
- **Equipped weapon skins.** See each player's equipped Vandal, Phantom or melee skin with its rarity.
- **Look up any player.** Search any Riot ID (`Name#TAG`) from Friends to see their rank, peak, recent form and last three acts.
- **Post-match share card.** One click turns any match into a PNG you can copy to clipboard or save.
- **Profile, history and match detail.** Every past act, Vs your rank, weapons, players you keep meeting, full scoreboards with Rating/KAST/ADR, rounds, economy, duels and Kill map.
- **Daily Store and Night Market.** Every offer with its rarity tier, plus on-demand skin preview videos with finishers and effects.
- **Crosshairs library.** Filter ready-made crosshairs or save your own codes and copy in one click.
- **Built-in updates and local privacy.** Watchflank notifies you when a new release is ready and clears all saved data (including match reviews) in one click from **Settings › Saved data**.

## How it works

Watchflank reads the local Riot Client running on your PC to ask Riot directly for the ranks, matches and store it shows, and reads downloaded replays locally on your PC when you ask for an AI match review.

- No Overwolf and no ads.
- No OBS recording and no video upload.
- No game memory reads.
- No injection and no hooks into VALORANT.
- No keys or clicks sent to VALORANT or the Riot Client.

## Requirements

- Windows 11, 64-bit
- Microsoft Edge WebView2 Runtime (built into Windows 11)

<details>
<summary>See a Windows SmartScreen prompt on first install?</summary>

During the public beta, the `.exe` installer is unsigned, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**. Future updates arrive directly through the in-app updater. If Windows Smart App Control is set to **On** in Windows Security, it can block unsigned beta installers until our Microsoft Store package ships.
</details>

## Verify your download

Each release lists the installer's SHA-256 in its notes and in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\Watchflank_0.1.12_x64-setup.exe -Algorithm SHA256
```

## Feedback and bug reports

Open an issue on [GitHub Issues](https://github.com/ImSynem/watchflank-pc/issues/new/choose) or email **support@watchflank.com**.

**Copy diagnostics** in **Settings › App** copies Watchflank's log with player and match IDs stripped, ready to paste into a report.

## Privacy

What Watchflank saves stays on your PC. When you turn on **Review my matches** and ask for a review, Watchflank sends an anonymous summary of that match (no player names or Riot IDs) to write the review. Read the [privacy policy](https://watchflank.com/privacy).

---

Watchflank isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
