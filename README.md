# Toll — beta builds

Toll is a turn-based card battler in the Element Clash universe. This repository holds only
the game's Windows and Android builds for beta testers; there is no source code here. Anyone with
the link can download them.

## Download and play

1. Open **[Releases](../../releases)** and download the newest `Toll-<version>.zip`.
2. Unzip it anywhere (your Desktop is fine; avoid a Temp folder).
3. Double-click **`Launcher.exe`**, then **PLAY**.

You download a zip only once. From 0.3.0 on, the launcher checks for a new build each time you
open it, downloads and installs it, then lets you play. Open the game through `Launcher.exe`;
a `Toll.exe` opened on an old build sends you to the launcher. **Coming from 0.2.0 or 0.1.0?**
Download the newest zip once by hand and unzip it over your old folder; your account and save
carry over.

Windows may show **"Windows protected your PC"**, because the game is not code-signed yet.
Click **More info**, then **Run anyway** (for `Launcher.exe` and `Toll.exe` the first time).
Some antivirus programs flag unsigned games the same way, especially one that downloads
updates; it is safe to allow it. In Avast: **Menu → Settings → General → Exceptions → Add
exception**, and add the folder you unzipped Toll into.

### On an Android phone (from 0.6.0)

1. On your phone, open **[Releases](../../releases)** and download the newest **`Toll.apk`**.
2. Open it to install. Your phone will ask you to allow installs from your browser or files app: allow it.
3. Open **Toll** and sign in with Google or your email: the same account as on PC.

There is no launcher on a phone: each new build comes as a new `Toll.apk`, installed over the old one. Play
with the phone held sideways. The report form is in **SETTINGS → SEND A REPORT**.

## System requirements

| | Minimum |
| --- | --- |
| OS | Windows 10 or 11, 64-bit |
| CPU | 64-bit Intel or AMD with SSE4.2 (roughly 2012 or newer) |
| Graphics | Vulkan support: Intel HD Graphics 500 series or newer, NVIDIA GeForce 600 series or newer, AMD Radeon HD 7000 series or newer, with current drivers |
| Memory | 4 GB RAM |
| Storage | 1 GB free (the game takes about 460 MB; an update needs room for a while) |
| Display | 1280 x 720 or larger (the window scales) |

No powerful graphics card is needed: the game is 2D. If it closes at once or shows a graphics
error, update your graphics drivers first, then tell us your laptop or graphics card model.

## Signing in

Create an account with your email or sign in with Google to keep your save (for Google the
game opens a browser tab; finish there and come back). Or play as a guest: nothing is saved
online then.

If signing in says **"A secure connection was blocked"**, your antivirus is scanning secure
connections (Avast's Web Shield does this). In Avast: **Menu → Settings → General → Exceptions
→ Add exception**, add `https://*.googleapis.com/*`, `https://*.github.com/*` (the launcher's
updates) and the folder you unzipped Toll into.

## Discord

Patch notes, known issues and the beta chat live on the **Toll: Element Clash** server:
**https://discord.gg/b2XK2Tc2WF**

## Reporting a bug or an idea

Press **F1** anywhere in the game: pick BUG, SUGGESTION or REQUEST, write what happened, and
send. It brings along the screen, the version and the end of the game's log, so we can find
the problem. You can also open an **[Issue](../../issues)** here.

## Privacy

What Toll keeps:

- **Your account:** your email address (and your Google name, if you sign in with Google),
  kept by Firebase, Google's service, so you can sign in.
- **Your player name**, so other players see it and no one else can take it.
- **Your save:** your settings, your characters and their levels, your gold, bag, mail and
  teams, your story progress, your account level and stamina, your missions, your
  recruitment pulls, your login bonus days, your shop coins and this week's buys, the drills
  you have cleared, and the codes you have redeemed (a code keeps only how many times it was
  claimed, not who claimed it).
- **Reports** you send with F1: your words, the screen, the game's version, the time, the end
  of the game's log, and a fight's seed.

On your computer only: the logs of your last 20 fights. If Discord is open, it shows
"Playing Toll" on your profile and nothing else.

Nothing is sold or shared. No ads, no tracking. **Settings → DELETE ACCOUNT** removes your
account, your save and your name at once. Reports you already sent are kept to fix the game;
open an Issue here to have them removed.

## What is in the beta

Sign-in and player names, the menus, every character's file (all twelve are yours in the
beta), practice fights, settings, and the F1 report form. Since 0.2.0: character levels and the
six-level ultimate ladder, your roster saved to your account, and tags on every file. Since
0.3.0: the launcher and its updates, Growth (feed study books to level a character to 20),
gold, the bag and its chests, mail with a welcome gift, up to five saved teams with team
practice fights, saved fight logs, keyboard controls, and Discord status. Since 0.4.0: story
mode chapters 1 to 3 with eight new enemies, sound effects, new art for nine characters with
pop-out cards, the first auras, effect icons in fights, and keyboard play in fights. Since
0.5.0: story chapters 4 to 7 and replays, stamina and Tonics, account levels, EVENTS (daily
stages, location events, the formidable foes and the Bureau Assessment), missions,
recruitment with test tickets, ascension to level 30 with its materials and the exchange, a
fighter's file on hold, Lyra's and Duke's attack effects, and smaller updates: from here the
launcher downloads only what changed. Since 0.6.0: Toll on Android phones, story chapters 8 to
12 (the end of Arc 1's exam), a new look with the menu down the left, a new BAG and EXCHANGE, a
new battle screen, recruitment reveals, new skill names, boss passives shown in fights, and a
gift letter in your MAIL. Since 0.7.0: story chapters 13 to 16, a third formidable foe, the
Bureau Handbook, a daily login bonus, the SHOP, ten Bureau drills, codes to redeem in MAIL,
reworked missions and a bigger stamina bar, ROSTER sorting, and smoother scrolling on phones.
Since 0.8.0: story chapters 17 to 20 (the end of Arc 1), two more formidable foes, four new
characters on two limited banners, level 40 and world level 3, daily stages and location events
at three difficulties, sweeps with Skip Tickets, cheaper replays, a balance pass, and new icons
in fights. Since 0.8.1: reworked fights against Mustafa and Seris, one look for every banner with a
summoning animation, both teams' Combat Power as a fight opens, picking who a heal goes to, a
countdown for AUTO, and an easier EXCHANGE. The next big one is 1.0.0, and we're taking our time with it.
