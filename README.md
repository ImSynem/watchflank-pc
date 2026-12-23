# Watchflank for PC

**[Download for Windows · v0.2.8 · 21.5 MB](https://github.com/ImSynem/watchflank-pc/releases/download/v0.2.8/Watchflank_0.2.8_x64-setup.exe)** · [Try the playable 2D replay & sample review](https://watchflank.com/coach/sample/) · [Releases](https://github.com/ImSynem/watchflank-pc/releases/latest) · [Watchflank for PC](https://watchflank.com/pc/r/gh-readme)

Windows 10 and 11, 64-bit · Public beta · 3 free AI Coach reviews

**[Free VALORANT Replay Check](https://watchflank.com/replay-check/)**: drop a `.vrf` replay in your browser for instant leaks, 2D round replay and one-click MP4 clips. Runs locally in WebAssembly with no upload or install.

**Install with Scoop**

```powershell
scoop bucket add watchflank https://github.com/ImSynem/watchflank-pc
scoop install watchflank
```

![Watchflank for PC](https://watchflank.com/og-pc.jpg)

**Free VALORANT live tracker for Windows** with an F2 overlay, OBS Browser Source rank widget, Crosshair Compare and a replay-based AI match coach. No Overwolf, no ads, 14 languages.

[Crosshair Generator](https://watchflank.com/crosshair-generator) · [AI Coach](https://watchflank.com/ai-coach)

## AI match coach · 3 free beta reviews

- **Start a review.** Keep the Riot Client open. On first launch, Live opens with your latest match Coach can review: click **Review this match**, or pick a recent match in Coach and click **Turn on & review this match**. If you already use Coach, click **Get my replays** once to allow automatic downloads.
- **Replay Auto-Fetch.** With **Review my matches** on and your permission, Watchflank fetches the replay for each coached match through the Riot Client. VALORANT can stay closed. When Riot provides the file size, Coach shows download progress in MB. The replay stays on your PC. One click on **Clear saved data** removes the copies Watchflank downloaded.
- **Read your review.** Once it’s ready, you’ll see your **Coach grade**, your **Top 3 RR leaks** ranked by rounds lost and one focus for your next match.
- **See what happened.** Open **How the coach knows** to see the facts behind each point, checked against the replay or Riot's match record. Watch each point on a tactical replay of the round at 0.5×, 1× or 2×.
- **Take a goal into your next match.** Get a **10 min practice** routine and a Range drill, track first-shot habits across reviews and see whether you reached your last goal. Coach writes reviews in all 14 app languages.

[![The Ascent review marks rounds 3, 9 and 17 on the map and timeline. Sova hit 14 of 24 first shots standing still and 3 of 23 while moving. Coach recommends stopping before firing.](https://watchflank.com/pc-shots/coach-review-025-1920.webp)](https://watchflank.com/coach/sample/)

**[Play the interactive 2D replay & sample review in your browser](https://watchflank.com/coach/sample/)**

## In agent select and in the match

- **Live roster.** See ranks, peaks, RR, K/D, headshot %, recent form and scout tags such as **Carry**, **Smurf?**, **Tilted?** and **One-trick**. See who's queued together, with likely duos marked as inferred. The enemy team appears as soon as Riot shares it. Check equipped Vandal, Phantom or melee skins, including enemy skins once the match loads.
- **F2 overlay.** Hold F2 for the scoreboard or choose **Toggle** to open and close it with a tap. Pick a custom key, size and position in **Settings › Overlay**.
- **OBS rank widget.** Open **Settings › Overlay › Streamer widget (OBS)** and copy the local Browser Source URL into OBS. Show rank, RR, session record and win streak in Glass, Pill, Minimal, Bar or Broadcast style. The widget runs on `127.0.0.1`.

![F2 scoreboard showing both teams’ ranks, peaks, K/D, headshot rates and recent results](https://watchflank.com/pc-shots/overlay-1716.webp)

## Between matches

- **Live after a match.** See the result, score and highlights like aces and clutches first. Coach highlights your next step in gold.
- **Crosshair Compare.** Open a crosshair from the [Crosshair Generator](https://watchflank.com/crosshair-generator) to go straight to **Compare** in Watchflank. Pick a second crosshair to see them side by side. Both stay in view when you swap sides or save one. You can also click **Paste from clipboard**. Watchflank never reads your clipboard automatically.
- **Daily Store, Night Market and Wishlist.** Star skins to highlight them in your offers. Play preview videos with finishers and effects on demand, or share your offers as wide or vertical cards.
- **Profile and Matches.** Compare your stats with players in your saved lobbies under **Vs your rank**. Filter your match history by map, agent or result to find a game.
- **Match detail.** Check Rating, KAST and ADR, trace economy swings and see who won each matchup in **Duels**. Step through rounds on the **Kill map** or switch to **Heatmap** for the whole match.
- **Friends and player lookup.** See who's in queue, check your record together or look up a player by Riot ID for rank, peak and recent form.
- **Share cards.** Save a match, rank-up, clutch or coach review as a wide (1.91:1) or vertical (9:16) PNG.

![A 13-9 win on Ascent earned 18 RR. Beside a 1v3 clutch and an ace, AI Coach shows Replay ready and a gold Review this match button.](https://watchflank.com/pc-shots/live-after-1920.webp)

## How it works

Watchflank reads the local Riot Client for ranks, matches and store offers. It doesn't read game memory, inject into or hook VALORANT, or send keys or clicks to VALORANT or the Riot Client.

Choose from 14 interface languages in **Settings › App**. Watchflank tells you when an update is ready. To remove saved matches, player notes and coach reviews in one click, go to **Settings › Saved data › Clear saved data**.

## Requirements

- Windows 10 and 11, 64-bit
- Microsoft Edge WebView2 is built into Windows 11 and installed automatically by the Windows installer, or offered on first launch for Scoop installs.
- No separate Visual C++ download is needed.

<details>
<summary>Windows shows “Unknown publisher” or a SmartScreen warning</summary>

The public beta installer is unsigned. After verifying your download below, follow the prompt you see.

- **Attachment Manager** may show “Unknown publisher”. Select **Run**.
- **Microsoft Defender SmartScreen** may show “Windows protected your PC”. Select **More info**, then **Run anyway**.
- **Smart App Control** can block unsigned installers without offering an exception for a single app. Check its status in **Windows Security › App & browser control › Smart App Control**.

</details>

## Verify your download

The 0.2.8 installer is 21.5 MB (21,514,603 bytes). Open PowerShell in the folder where you saved the installer and run

```powershell
Get-FileHash -LiteralPath '.\Watchflank_0.2.8_x64-setup.exe' -Algorithm SHA256 | Select-Object -ExpandProperty Hash
```

Compare the result with the SHA-256 in [SHA256SUMS.txt](https://github.com/ImSynem/watchflank-pc/releases/download/v0.2.8/SHA256SUMS.txt) for version 0.2.8. Uppercase and lowercase letters are equivalent.

```text
97df6e3d096265f0542d907dcb78d57ab6e1760c86425a4244b7112c81172c37
```

## Feedback and bug reports

Open an issue on [GitHub Issues](https://github.com/ImSynem/watchflank-pc/issues/new/choose) or email **support@watchflank.com**.

**Copy diagnostics** in **Settings › App** copies Watchflank's log with player and match IDs stripped, ready to paste into a report.

## Privacy

What Watchflank saves stays on your PC. When you turn on **Review my matches** and ask for a review, Watchflank sends an anonymous summary of that match (no player names or Riot IDs) to write the review. Read the [privacy policy](https://watchflank.com/privacy).

---

Watchflank isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
