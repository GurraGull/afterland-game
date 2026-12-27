# Afterland for Windows

An early test version of a survival game with tameable dinosaurs. Windows 10 or 11, 64-bit.

## [Download the launcher](https://github.com/GurraGull/afterland-game/raw/main/Afterland-Launcher.exe)

1. Save **Afterland-Launcher.exe** where you will find it again, such as the desktop. Your browser may say the file is uncommon. In Edge, choose **⋯**, **Keep**, **Show more**, **Keep anyway**.
2. Open it. Windows shows "Windows protected your PC", because the launcher is not signed by a publisher Windows knows. Choose **More info**, then **Run anyway**. This happens once.
3. Choose **Install and play**. The first download is about 190 MB, and the game needs about 270 MB on disk. Later updates only fetch what changed.

From then on, open the launcher when you want to play. It finds new versions by itself, and you choose when to install them.

## Play together

You both need exactly the same version. If your friend plays an older one, choose it in the list. Before you join a friend for the first time, start a game of your own once.

To join: your friend opens their world and chooses **Esc, Host co-op, Internet, Create invite, Copy invite**. You choose **Join co-op, Internet, Paste invite, Join game** on the title screen. An invite works once and lasts 10 minutes.

## Your worlds

Installing, updating or removing a version never changes your saved games. The launcher copies them to `%LOCALAPPDATA%\Afterland Launcher\backups` before a different version of the same series starts. To bring your world to a new series, such as 0.65 to 0.66, choose **Bring an earlier journey** on the title screen.

## If something goes wrong

- **Windows blocks the launcher and there is no "Run anyway".** Smart App Control is probably on. It refuses all unsigned programs, and there is no exception for a single one. Turning it off lowers the protection of the whole computer. On a Windows without the updates from April 2026 it cannot be turned on again without resetting Windows, so update first or let it be.
- **The game disappears or will not start.** An antivirus program may have taken it. See its history, then choose Install again.
- **The screen stands still when you open a world.** The first time can take a few minutes. Windows may say that the game is not responding.
- **The game is slow.** Press F3 to lower the graphics quality.

When you report a problem, say which version and graphics card you have. **Saved games** in the launcher opens the folder with `stutter-diary.csv` and logs. The launcher's own log is `%LOCALAPPDATA%\Afterland Launcher\launcher.log`. Do not send `afterland-visitor.key` or `relay.json`.

## Privacy

The launcher only talks to GitHub, to fetch the version list and the files. Co-op over the internet uses PeerJS and a Google server to connect the players, and your friend can see your IP address.

To remove everything, delete the launcher and the folder `%LOCALAPPDATA%\Afterland Launcher`. Your worlds are in `%APPDATA%\Godot\app_userdata`.

---

## På svenska

1. [Hämta launchern](https://github.com/GurraGull/afterland-game/raw/main/Afterland-Launcher.exe) och lägg den till exempel på skrivbordet.
2. Öppna den. Windows varnar för en okänd utgivare. Välj **Mer information** och sedan **Kör ändå**. Det händer bara första gången.
3. Välj **Installera och spela**.

Ni måste ha samma version för att spela ihop. Dina sparade spel ändras aldrig av en uppdatering.
