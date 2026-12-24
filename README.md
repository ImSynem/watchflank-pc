# Watchflank for PC

**[Download for Windows · v0.2.8 · 21.5 MB](https://watchflank.com/pc/r/gh-readme-dl)** · [Free Browser Replay Check](https://watchflank.com/replay-check/) · [Interactive 2D Coach Sample](https://watchflank.com/coach/sample/) · [Releases](https://github.com/ImSynem/watchflank-pc/releases/latest) · [Website](https://watchflank.com/pc/r/gh-readme)

Windows 10 and 11, 64-bit · Free live tracker + 3 free AI Coach reviews · No Overwolf, no ads, 14 languages

[![Watchflank for PC](https://watchflank.com/og-pc.jpg)](https://watchflank.com/pc/r/gh-readme)

**Free VALORANT live tracker for Windows** with an F2 scoreboard overlay, OBS rank widget, Crosshair Compare, playable 2D round replays, one-click MP4 clips, and a replay-based AI match coach.

## Try it in your browser right now (zero install)

Drop any `.vrf` replay into **[Watchflank Replay Check](https://watchflank.com/replay-check/)** to spot moving first shots, untraded deaths, and your biggest round-losing habits on a smooth 2D tactical minimap with live utility. Everything parses locally inside your browser with zero uploads, and exports a square MP4 clip or Discord share card in one click.

[![Free VALORANT Replay Check in your browser](https://watchflank.com/replay-check/og.jpg)](https://watchflank.com/replay-check/)

| Playable 2D tactical replay & MP4 clip export (sample match) | One-click Discord Share Card (sample match) |
|---|---|
| ![Playable 2D tactical replay clip from a synthetic Ascent sample match](assets/replay-check-2d-demo.gif) | ![1280x720 Discord Share Card from a synthetic Ascent sample match](assets/replay-check-share-card.png) |

## Install

- **Direct Windows installer (recommended):** [Download Watchflank 0.2.8 (21.5 MB)](https://watchflank.com/pc/r/gh-readme-dl) ([SHA256SUMS.txt](https://github.com/ImSynem/watchflank-pc/releases/download/v0.2.8/SHA256SUMS.txt))
- **Install with Scoop** (Scoop manages updates automatically):

```powershell
scoop bucket add watchflank https://github.com/ImSynem/watchflank-pc
scoop install watchflank
```

[Crosshair Generator](https://watchflank.com/crosshair-generator) · [AI Coach](https://watchflank.com/ai-coach)

## AI match coach · 3 free beta reviews

- **Start a review.** Keep the Riot Client open. On first launch, Live opens with your latest reviewable match: click **Review this match**, or pick any recent Competitive, Unrated, or Swiftplay match from the last 7 days for a one-click review even before its replay is saved on your PC.
- **Replay Auto-Fetch.** With **Review my matches** on and your permission, Watchflank fetches the replay for each coached match through the Riot Client while VALORANT stays closed. Replays stay on your PC, and **Clear saved data** removes every downloaded copy in one click.
- **Read your review with 2D proof.** See your **Coach grade**, your **Top 3 RR leaks** ranked by rounds lost, deterministic **Economy** and **Match story** rows, and **How the coach knows** facts checked against the replay and Riot's match record. Watch every point on a smooth 2D tactical replay with live smokes, walls, mollies, and recon darts, then export a square MP4 clip in one click.
- **Track goals across matches.** Get a targeted practice drill, track up to four goals across reviews with honest slip-back tracking, and export clean **GOAL REACHED** Discord share cards in all 14 app languages.

[![Sample Coach review with playable 2D tactical replay on Round 17 showing Viper wall, smoke, and trade distance](assets/coach-028-sample-2d.png)](https://watchflank.com/coach/sample/)

**[Open the interactive 2D replay & sample Coach review in your browser](https://watchflank.com/coach/sample/)**

## In agent select and in the match

- **Live roster.** See ranks, peaks, RR, K/D, headshot %, recent form, and scout tags such as **Carry**, **Smurf?**, **Tilted?**, and **One-trick**. See who is queued together, with likely duos marked as inferred. The enemy team appears as soon as Riot shares it. Check equipped Vandal, Phantom, and melee skins, including enemy skins once the match loads.
- **F2 overlay.** Hold F2 for the scoreboard or choose **Toggle** to open and close it with a tap. Pick a custom key, size, and position in **Settings › Overlay**.
- **OBS rank widget.** Open **Settings › Overlay › Streamer widget (OBS)** and copy the local Browser Source URL into OBS. Show rank, RR, session record, and win streak in Glass, Pill, Minimal, Bar, or Broadcast style on `127.0.0.1`.

![F2 scoreboard showing both teams' ranks, peaks, K/D, headshot rates, and recent results](https://watchflank.com/pc-shots/overlay-1716.webp)

## Between matches

- **Live after a match.** See the result, score, and highlights like aces and clutches first, with AI Coach ready in one click.
- **Crosshair Compare.** Open a crosshair from the [Crosshair Generator](https://watchflank.com/crosshair-generator) to go straight to **Compare** in Watchflank, pick a second crosshair side by side, or click **Paste from clipboard** (Watchflank never reads your clipboard automatically).
- **Daily Store, Night Market, and Wishlist.** Star skins to highlight them in your offers, play finisher previews on demand, or share offers as wide or vertical cards.
- **Profile, Matches, and Match Detail.** Compare your stats with players in your saved lobbies under **Vs your rank**, inspect Rating, KAST, ADR, Duels, Kill map, and Heatmap, and look up any player by Riot ID.
- **Share cards.** Save a match, rank-up, clutch, or Coach review as a wide (1.91:1) or vertical (9:16) PNG.

![Post-match Live summary on Ascent beside a 1v3 clutch, an ace, and one-click AI Coach review](https://watchflank.com/pc-shots/live-after-1920.webp)

## How it works

Watchflank reads the local Riot Client for ranks, matches, and store offers. It does not read game memory, inject into or hook VALORANT, or send keys or clicks to VALORANT or the Riot Client.

Choose from 14 interface languages in **Settings › App**. Direct installs check for updates quietly in the system tray when closed, and Scoop installs let Scoop manage updates. To remove saved matches, player notes, and Coach reviews in one click, go to **Settings › Saved data › Clear saved data**.

## Requirements

- Windows 10 and 11, 64-bit
- Microsoft Edge WebView2 (built into Windows 11, installed automatically by the Windows installer, or offered on first launch for Scoop installs)
- No separate Visual C++ download needed

<details>
<summary>Windows shows "Unknown publisher" or a SmartScreen warning</summary>

The public beta installer is unsigned. After verifying your download below, follow the prompt you see.

- **Attachment Manager** may show "Unknown publisher". Select **Run**.
- **Microsoft Defender SmartScreen** may show "Windows protected your PC". Select **More info**, then **Run anyway**.
- **Smart App Control** can block unsigned installers without offering an exception for a single app. Check its status in **Windows Security › App & browser control › Smart App Control**.

</details>

## Verify your download

The 0.2.8 installer is 21.5 MB (21,514,603 bytes). Open PowerShell in the folder where you saved the installer and run:

```powershell
Get-FileHash -LiteralPath '.\Watchflank_0.2.8_x64-setup.exe' -Algorithm SHA256 | Select-Object -ExpandProperty Hash
```

Compare the result with the SHA-256 in [SHA256SUMS.txt](https://github.com/ImSynem/watchflank-pc/releases/download/v0.2.8/SHA256SUMS.txt) for version 0.2.8 (uppercase and lowercase letters are equivalent):

```text
97df6e3d096265f0542d907dcb78d57ab6e1760c86425a4244b7112c81172c37
```

## Feedback and bug reports

Open an issue on [GitHub Issues](https://github.com/ImSynem/watchflank-pc/issues/new/choose) or email **support@watchflank.com**.

**Copy diagnostics** in **Settings › App** copies Watchflank's log with player and match IDs stripped, ready to paste into a report.

## Privacy

What Watchflank saves stays on your PC. When you turn on **Review my matches** and ask for a review, Watchflank sends an anonymous summary of that match (no player names or Riot IDs) to write the review. Read the [privacy policy](https://watchflank.com/privacy).

---

Watchflank is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
