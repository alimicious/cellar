# What's new in Cellar

Downloads are on the [releases page](https://github.com/alimicious/cellar/releases). Versions before 1.2.4 aren't available to download.

## 1.6.0 (2026-12-31)
- **Set up EA games in one go.** **File → Set Up EA Games…** downloads the right Wine, makes a bottle, installs Steam and the EA app, and brings over EA games you already have in another bottle without downloading them again. Then you sign in to Steam and the EA app, and play.
- **New runtime: Wine with DXMT** (458 MB, Apple silicon). It runs Steam, DirectX 10 and 11 games and the EA app, with nothing to get from Apple.
- **The EA app opens properly** in a Wine with DXMT bottle: no blank windows, no freezing while Steam starts, and Cellar opens it again if it crashes at start or after it updates itself.
- **Cellar tells you** when an EA game is in a bottle where the EA app can't work, with a **Set Up…** button next to it.

## 1.5.6 (2026-12-31)
- **The original Cellar icon is back**: the wine swirl, instead of the glass C from 1.5.4.

## 1.5.5 (2026-12-30)
- **Apple's D3DMetal 4.0 beta 4 works in Set Up.** Cellar 1.5.4 refused it with "missing nvngx.dll". Apple ships that file under another name, and Cellar now knows both. It's only for DLSS, so a download without it is fine too.

## 1.5.4 (2026-12-30)
- **Wine Staging downloads again.** Installing it failed with "The download failed (HTTP 404)" because the file had been renamed. Cellar now also checks that it got the right file before unpacking it.
- **Wine with D3DMetal can be installed again, with one extra step.** The copy of Apple's D3DMetal that Cellar used to download was taken down. You now get it from Apple yourself: click **Set Up** under **Runtimes**, download "Evaluation environment for Windows games 4" from Apple's site (you need to sign in with an Apple Account), and choose the `.dmg`. Cellar checks it and puts it in place. If you already have Wine with D3DMetal installed, nothing changes.
- **Clearer errors.** If a download is gone, Cellar says so. If Wine can't start because **Rosetta** is missing, Cellar tells you before it makes the bottle.
- **More games show up by themselves.** Cellar finds Unreal Engine games that keep their program deep in their folder, and uses Steam's names for your games.
- **Playtime** is no longer counted twice when the same game is in two bottles.
- **A new app icon.**
- **Updates are signed with a new key.** You can update straight to this version, or any later one, from 1.2.5 or newer.

## 1.5.3 (2026-11-03)
- **Cellar tells you when a game draws with OpenGL.** Those games don't run in Wine Staging bottles yet: the Wine version Cellar uses hides most of the Mac's OpenGL features from them, so they crash or say the graphics card is too old. Cellar now says so before you play, when Steam starts one, and on the bottle's page. If the game has a Mac version, play that.
- DirectX games, DirectX 9 included, aren't affected.

## 1.5.2 (2026-11-01)
- **An FPS counter for every game.** Apple's FPS counter only appears in games that draw with Metal, so DirectX 9 games in Wine Staging bottles had none. With the **FPS counter** on, Cellar now shows their frame rate itself, in a small panel at the top right of the screen.
- **The FPS shortcut is Fn-Shift-F9** on a Mac keyboard, where F9 is a media key. It works for Apple's counter and for Cellar's new one.
- **Known issue:** Cellar's counter may not show over a game that changes the screen's resolution to go full screen. Play in a window or borderless window to see it.

## 1.5.1 (2026-10-29)
- **DirectX 12 game still crashing after the update?** Updating Cellar doesn't change bottles you already have, so a game in a Wine Staging bottle still crashes. Cellar now says so when a DirectX 12 game crashes in a bottle that can't run it, and shows four steps, each with its button: download **Wine with D3DMetal**, make a new bottle on it, install Steam there and sign in, install the game there and press Play.
- **Copy It Over** brings an installed Steam game across from the old bottle instead of downloading it again. It's an APFS copy: instant, with no extra disk space.
- A Wine Staging bottle with a game that needs DirectX 12 says so on its page, with **Show Steps**.
- The launch doctor no longer suggests `-dx11` for games that ignore it.

## 1.5.0 (2026-10-29)
- **New runtime: Wine with D3DMetal.** It runs **Steam** together with Apple's **D3DMetal**, for DirectX 11 and **DirectX 12**. Before, you had to pick one: the Game Porting Toolkit had D3DMetal but couldn't run Steam, and Wine Staging ran Steam but had no good DirectX 12.
  - Games that run only on DirectX 12 now play from Steam's Play button.
  - Download it under **Runtimes** (554 MB, Apple silicon). Cellar asks you to accept Apple's D3DMetal licence first, then downloads D3DMetal 4.0 beta 3 alongside.
  - It's dappermint's build of Wine 11.19 with CodeWeavers' open-source CrossOver changes, which D3DMetal needs. Both downloads are checked against fixed checksums.
- **Steam** works in the new runtime just like in Wine Staging: **Install Steam**, sign in, play.
- **The launch doctor** points DirectX 12 games that fail in Wine Staging to the new runtime.

## 1.4.0 (2026-10-29)
- **32-bit games get further.** Older games used to hang with no window. In Wine Staging bottles, DirectX 9 now draws through OpenGL, and Steam's overlay is off in 32-bit games (64-bit games keep it).
- **Updating from the wrong place:** if Cellar was opened straight from where it was unzipped, it now says to move it into Applications first, instead of a "read only" error.
- **Known issue:** 32-bit games still often crash or hang at start on macOS 27, because of how Rosetta switches between 32- and 64-bit code.

## 1.3.1 (2026-10-29)
- **Performance notices.** While a game plays, Cellar tells you what's costing it frames, and what to do about it:
  - **Retina mode** is on for the game. It draws up to four times the pixels
  - **Low Power Mode** is on
  - your Mac is **running hot** and slowing itself down
  - your Mac is **short of memory** and swapping to disk

  You get a notification while the game is in front, and a **While you play** panel in the bottle.
- A game's own quality setting and the four things above decide the frame rate.

## 1.3.0 (2026-10-29)
- **Game Settings** for each game: Windows version, FPS counter, Retina mode, AVX, DXVK and launch options can follow the bottle or be set for that game alone. Find it under **⋯ Options** on the wheel.
- **Playtime:** each game shows how long you've played it and when, even when you start it from Steam. The wheel opens on the game you played last.
- **Anti-cheat badge** for games with EasyAntiCheat, BattlEye and similar, which can't run on a Mac.
- **Launch doctor:** when a game quits as it starts, Cellar says why (Steam not running, AVX needed, Visual C++ missing, DirectX 11 or 12 trouble, a crash) and offers a one-click fix.
- **Copy and paste:** ⌘C, ⌘V and the other ⌘ shortcuts work in Windows programs, and Option works as Alt.
- **FPS counter:** the frame rate only, or the full Metal HUD. Press Shift-F9 in a game to hide or show it.

## 1.2.5 (2026-10-29)
- **Cellar updates itself.** **Update and Restart** downloads the new version, checks its signature, installs it and reopens Cellar. Open games keep running, and macOS doesn't ask for **Open Anyway** again.
- Updates are signed with an Ed25519 key. Cellar installs only a download that matches it, has Cellar's identity and the promised version, and has an intact code signature.
- Cellar is now signed with its own certificate, so macOS remembers permissions such as the microphone across updates. It asks once more after you install 1.2.5.

## 1.2.4 (2026-10-29)
- **Check for Updates** looks at this public repository, so it finds new versions. Before, it always said there was no release.

## 1.2.3 (2026-10-29)
- **Microphone works.** macOS now asks once, the first time a game or Steam uses it. Before, it turned Cellar down without asking.
- **Headphones reminder.** Windows programs keep the sound output they started with, so when you switch output while a game runs, Cellar tells you to restart the game.

## 1.2.2 (2026-10-29)
- **Logs stay small.** A DirectX 11 game could fill one log with over a gigabyte of graphics warnings. Those warnings are now off, any log over 16 MB is cut down while the game runs, and each bottle keeps its newest 30 logs.

## 1.2.1 (2026-10-28)
- **Install Steam works on a new bottle.** It no longer stops at "Failed to load steamui.dll". A bottle stuck there finishes Steam's update the next time you open Steam from Cellar.

## 1.2.0 (2026-10-28)
- **Cellar → Check for Updates…**, plus a quiet check once a day when Cellar opens. When there's a newer version, light runs round the window's edge and a card shows what's new.

## 1.1.0 (2026-10-28)
- **The current Windows Steam client runs** in Wine Staging bottles: sign-in, library, downloads, multiplayer and lobbies. Getting there took three fixes, all built in:
  - **No more hang at start-up:** proxy auto-detection is turned off in every bottle.
  - **Steam's windows draw:** a small stand-in starts Steam's web helper the way Chromium needs on a Mac.
  - **DirectX 11 games start:** DXVK is set up in Wine Staging bottles, and a new **DXVK** setting turns it off.
- **Install Steam** runs Steam's first update and puts the fixes in before you see Steam.
- Game Porting Toolkit bottles explain that the current Steam client can't run there.
- Each bottle's games on a wheel of covers, with Steam box art.

## 1.0.1 (2026-10-28)
- New app icon, a new sidebar, and a dock with search, quick actions (⌘K) and runtimes.
- Steam's helper programs no longer show up as games, and games are named after their install folder.

## 1.0.0 (2026-10-28)
- First version. Download Wine Staging or Apple's Game Porting Toolkit, create bottles, run `.exe`, `.msi` and `.bat` files, and see each bottle's programs.
- Per-bottle settings, Wine's tools in a menu, and a log for every run.
