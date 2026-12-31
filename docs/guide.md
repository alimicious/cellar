# Cellar setup guide

From nothing to playing a Windows Steam game in about 15 minutes. Back to the [README](../README.md).

**The short version:** install Rosetta → install Cellar → **Runtimes** → download **Wine Staging**, or set up **Wine with D3DMetal** for DirectX 12 games → **⌘N**: make a bottle on it → **Install Steam** → sign in → install a game → **Play**.

## Contents
1. [Before you start](#before-you-start)
2. [Install Rosetta](#1-install-rosetta)
3. [Install Cellar](#2-install-cellar)
4. [Get a runtime](#3-get-a-runtime)
5. [Create a bottle](#4-create-a-bottle)
6. [Install your games](#5-install-your-games)
7. [Play](#6-play)
8. [Bottle settings](#bottle-settings)
9. [Updating Cellar](#updating-cellar)
10. [If a game won't start](#if-a-game-wont-start)
11. [Where things are](#where-things-are)
12. [Removing things](#removing-things)

---

## Before you start

| You need | Notes |
|---|---|
| macOS 26 or later | Cellar uses macOS 26's Liquid Glass design |
| A Mac with Apple silicon | Recommended. Intel Macs can use the Wine Staging runtime only |
| Rosetta 2 | Wine and Windows games are Intel code |
| About 4 GB free, plus room for games | Wine with D3DMetal is 1.3 GB unpacked (Wine Staging 703 MB), a bottle about 335 MB, Steam about 1.8 GB. The Game Porting Toolkit, if you add it, is another 780 MB |

**Won't work:** games with kernel-level anti-cheat, like many online shooters and battle royales. No translation layer can run them.

## 1. Install Rosetta

Skip this if you've run an Intel app on this Mac recently. Otherwise, or if Cellar says it can't start Wine, run this in Terminal:

```bash
softwareupdate --install-rosetta --agree-to-license
```

## 2. Install Cellar

1. Download **Cellar-x.y.z.zip** from the [latest release](https://github.com/alimicious/cellar/releases/latest) and unzip it.
2. Drag **Cellar** into **Applications** and open it.
3. The first time, macOS says it can't check the app, because Cellar isn't notarized by Apple. Click **Done**, go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to Cellar, and confirm. You only do this once.

## 3. Get a runtime

1. Click the **Runtimes** button in the dock at the bottom-left of the sidebar.
2. Click **Download** on the runtime you need. You can have more than one. **Wine Staging** is the quickest to start with. **Wine with D3DMetal** has a **Set Up** button instead, because it needs a file from Apple:
   - Click **Open Site** and sign in with your Apple Account. It opens the right search on [Apple's site](https://developer.apple.com/download/all/?q=Evaluation%20environment%20for%20Windows%20games).
   - Download **Evaluation environment for Windows games 4**. If there are several, take the newest that starts with 4.
   - Back in Cellar, click **Choose…** and pick the `.dmg`. You don't need to open it.
   - Click **Download Wine**.
3. Wait for the download, then **Unpacking…**, then **✓ Installed**. On a fast connection that's a minute or two.

| | **Wine with D3DMetal** (458 MB, plus Apple's file) | **Wine with DXMT** (458 MB) | **Wine Staging** (184 MB) | **Game Porting Toolkit** (228 MB) |
|---|---|---|---|---|
| **Steam** | ✅ | ✅ | ✅ | ❌ The current Steam client crashes on it |
| DirectX 11 games | ✅ through D3DMetal | ✅ through DXMT | ✅ through DXVK | ✅ through D3DMetal |
| DirectX 12 games | ✅ through D3DMetal 4.0 (beta) | ❌ | ❌ No good path | ✅ through D3DMetal 3.0 |
| DirectX 9 and older games, regular apps | ✅ | ✅ | ✅ | ✅ |
| Macs | Apple silicon only | Apple silicon only | Apple silicon and Intel | Apple silicon only |
| Best for | **Steam** and its games, DirectX 12 | Games that need the **EA app** | Steam on Intel Macs, older games | Games from installers, without Steam |

## 4. Create a bottle

1. Press **⌘N**, or click **+** in the dock (⌘K) and pick **New Bottle**.
2. Name it (for example "Steam"), choose **Wine with D3DMetal** for Steam (**Wine Staging** on an Intel Mac), keep **Windows 10**, then click **Create**.
3. Wait until **Setting up Windows…** goes away: about a minute and a half with Wine with D3DMetal, 25 seconds with Wine Staging.

**What's a bottle?** A separate Windows install with its own C: drive and settings. One bottle can hold Steam and all its games. Give launchers (Epic, EA, Battle.net) and any game that needs special settings a bottle of their own. Bottles are listed in the sidebar.

## 5. Install your games

### From Steam (in a Wine with D3DMetal or Wine Staging bottle)
1. Click **Install Steam** on the bottle's page, or **+** in the dock → **Install Steam**. Cellar then:
   - installs Steam
   - lets it update itself (about 330 MB, a few minutes, shown as **Updating Steam…**)
   - puts in the fix that lets Steam's windows draw
   - pins Steam to the bottle
2. Open **Steam**, sign in (the QR code with the Steam mobile app works, and Steam Guard may ask you to confirm a new device), then install games as you would on Windows.
3. Play from Steam. Multiplayer and lobbies work. The first time you play a game, Steam may show **Running install script** for about a minute while it installs Visual C++ and DirectX for it.

> **Always open Steam from Cellar.** Steam's updates undo the fix that lets its windows draw. Cellar puts it back every time it opens Steam, so open Steam from Cellar, not from anywhere else.

### Games that need the EA app
These need a bottle of their own, and Cellar makes it for you (1.6.0 and later, Apple silicon):
1. Choose **File → Set Up EA Games…** and click **Set Up**. Cellar downloads **Wine with DXMT** (458 MB), makes a bottle called **EA Games**, installs Steam, brings over EA games you already have in other bottles without downloading them again, and installs the EA app from the game. Leave it to work: it takes a few minutes. If a step fails, **Continue** carries on from there.
2. Click **Open Steam**, and sign in to Steam and the EA app. The EA app may close and open again by itself the first time, while it updates.
3. Play from Steam. No EA game yet? Install it from Steam in this bottle, and Steam installs the EA app when you first play it.

> **Open Steam from Cellar here too.** Cellar opens the EA app along with it, in a way that lets its window draw.

### From an installer (GOG, standalone games)
1. Click **Run Program…** (⌘O), or **+** in the dock → **Run Program**, and pick the game's `setup.exe` or `.msi`.
2. Go through the installer. When it closes, the game appears in the bottle.

## 6. Play

A bottle's programs are a wheel of covers: Steam games show their box art, everything else a cover made from its icon.
- **Pick a game:** click a cover, use the **‹ ›** buttons, or press **← →**.
- **Start it:** **Play**, click the centred cover again, or press **Return**.
- **More:** the **⋯ Options** button, or right-click a cover:
  - **Game Settings…**: this game's own Windows version, Retina mode, FPS counter, AVX, DXVK and launch options (for example `-dx11` or `-windowed`)
  - **Pin to Top / Unpin**
  - **Show in Finder**
- **Playtime:** under each game's title, how long you've played and when. It counts games started from Steam too, while Cellar is open.
- **Search:** the search button in the dock (⌘F) filters the bottle's programs by name.

While something runs, it's listed under **Running** with **Log** and **Quit**. **Stop All** closes everything in the bottle.

**If a game quits as it starts,** Cellar says why and offers a fix when there is one. Games with kernel anti-cheat get a badge on their cover, because that anti-cheat can't run on a Mac.

**While you play,** Cellar lets you know when Retina mode, Low Power Mode, heat or low memory are costing frames. It shows a notification while the game is in front, and a **While you play** panel in the bottle.

**Microphone:** the first time a game or Steam uses it, macOS asks whether Cellar can use the microphone. Click **Allow**. Test it in **Steam → Settings → Voice → Test Microphone**.

**Headphones:** Windows programs keep the sound output they started with. Connect headphones **before** opening Steam or a game. If you switch while playing, Cellar shows a reminder: quit the game and open it again.

### The dock

| Button | Shortcut | Does |
|---|---|---|
| Search | ⌘F | Filters the bottle's programs |
| **+** | ⌘K | Frosts the window and shows action tiles: Run Program, New Bottle, Install Steam (until Steam is installed), C: Drive, Wine Settings. With no bottle open: New Bottle and Runtimes. Press a tile's number to pick it, **Esc** to close |
| Runtimes | | Download or remove runtimes |

---

## Bottle settings

On each bottle's page, under **Settings**. They apply the next time a program starts.

| Setting | What it does | Default |
|---|---|---|
| Windows version | The version programs see (10, 8.1, 7, XP) | Windows 10 |
| Synchronization | MSync, ESync or Off. MSync is fastest on macOS | MSync |
| Retina mode | Full display resolution: sharper, harder on the GPU | Off |
| FPS counter | Apple's Metal HUD over games: the frame rate only, or everything it measures. Games that draw with OpenGL (DirectX 9 games in Wine Staging bottles) get Cellar's own frame-rate counter at the top right instead. **Fn-Shift-F9** hides and shows either one in a game | Off |
| Command as Control | ⌘C, ⌘V and the other ⌘ shortcuts work in Windows programs, and Option works as Alt | On |
| Advertise AVX | For newer games that won't start without AVX | Off |
| **DXVK** (Wine Staging) | DirectX 10 and 11 through DXVK. Needed for DirectX 11 games | **On** |
| Ray tracing (Wine with D3DMetal, Game Porting Toolkit) | DirectX 12 ray tracing through D3DMetal, M3 or later | Off |

## Updating Cellar

- **1.2.5 and later** update themselves. When there's a new version, a card offers **Update and Restart**. Cellar also checks once a day when it opens, and on **Cellar → Check for Updates…**.
- Updates are signed, and Cellar checks the signature before installing anything. Open games keep running while Cellar restarts.
- **1.2.4 and older:** download the [latest release](https://github.com/alimicious/cellar/releases/latest), then drag the new **Cellar** into **Applications**, choosing **Replace**, and click **Open Anyway** once more.
- Your bottles, runtimes, Steam and games stay where they are.

---

## If a game won't start

Try these in order.

| Symptom | Try |
|---|---|
| Steam's window is black | **Wine Tools → Stop All Windows Programs**, then open Steam from Cellar again |
| Steam opens for a few seconds, then closes | The bottle uses the Game Porting Toolkit. Make a **Wine with D3DMetal** bottle for Steam (**Wine Staging** on an Intel Mac) |
| The EA app stalls while installing, crashes or is blank | It needs a bottle of its own. Choose **File → Set Up EA Games…** (Cellar 1.6.0 and later, Apple silicon). It sets everything up and brings over EA games you already have, without downloading them again |
| "Failed to load steamui.dll" | Steam's first update never ran. Click OK, **Wine Tools → Stop All Windows Programs**, then open Steam from Cellar: it finishes the update before Steam opens (1.2.1 and later) |
| "Failed to initialize graphics" or a DirectX 11 error (Wine Staging) | Check **DXVK** is on in the bottle's settings |
| DirectX 12 game won't start (Wine Staging) | Make a **Wine with D3DMetal** bottle, install Steam there and play it from that bottle. From 1.5.1 Cellar shows these steps, and **Copy It Over** brings an installed Steam game across without downloading it again. Some games also run with Launch Options `-dx11` |
| A DirectX 12 game still crashes after updating Cellar | Updating doesn't change existing bottles: one made with Wine Staging stays on it. Follow the row above |
| An OpenGL game crashes at start, or says "No OpenGL framebuffer support" | Cellar's Wine can't run games that draw with OpenGL yet: it hides most of the Mac's OpenGL features from them. Play the game's Mac version if it has one |
| Microphone doesn't work | Allow it when macOS asks. If you clicked Don't Allow: **System Settings → Privacy & Security → Microphone → Cellar** on, then restart the game |
| Sound comes out of the speakers with headphones on | Connect headphones before opening Steam or the game, or quit and reopen it after switching |
| Closes right away | Turn on **Advertise AVX** |
| Low frame rate | Set the game's own graphics to **Low** first: it's the biggest win. Then check the **While you play** notices, and turn on the **FPS counter** to see the difference |
| Hangs while starting | Set **Synchronization** to **Off** |
| Old game complains about Windows | Set **Windows version** to **Windows 7** |
| Blurry on a Retina display | Turn on **Retina mode** |
| Something's stuck | **Stop All** |

**Still stuck?** **Wine Tools → Show Logs in Finder**. Each run has a log, and the end of it usually says why it failed. Unity games also keep their own log in the bottle at `drive_c/users/<you>/AppData/LocalLow/<studio>/<game>/Player.log`.

Reporting it? Open an [issue](https://github.com/alimicious/cellar/issues) with the game, what happened, and the end of the log. Logs contain file paths with your Mac's username, so check before you attach one.

---

## Where things are

| What | Where |
|---|---|
| A bottle's C: drive | Bottle page → **C: Drive**, or `~/Library/Application Support/Cellar/Bottles/<id>/drive_c` |
| Steam games | `drive_c/Program Files (x86)/Steam/steamapps/common/` in the bottle |
| Logs | `~/Library/Logs/Cellar/`, one folder per bottle. Cellar keeps each bottle's newest 30, and cuts any log over 16 MB down to its first and last 2 MB |
| Runtimes and DXVK | `~/Library/Application Support/Cellar/Runtimes/` |
| Steam box art cache | `~/Library/Caches/Cellar/Covers/` |

## Removing things

- **A Steam game:** uninstall it in Steam (right-click it → **Manage → Uninstall**), so Steam's library stays in sync.
- **A bottle:** Settings → **Move Bottle to Trash…**. Everything in it goes, including games and any saves stored there. You can put it back from the Trash.
- **A runtime:** Runtimes → **Remove**. Delete the bottles that use it first.
- **Cellar:** quit it, delete Cellar from **Applications**, then delete `~/Library/Application Support/Cellar`, `~/Library/Logs/Cellar` and `~/Library/Caches/Cellar`.
