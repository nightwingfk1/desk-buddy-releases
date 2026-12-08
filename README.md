<p align="center">
  <img src="assets/demo.gif" alt="Mewbar: a tiny pixel cat on the Windows taskbar sniffs an icon, gets a pat, knocks a mug off an icon, then gets the zoomies" width="792">
</p>

<h1 align="center">Mewbar</h1>

<p align="center">
  <b>A tiny pixel cat that lives on your Windows taskbar.</b><br>
  It wanders between your icons, naps, chases mice, knocks things off, and plays little games with you.<br>
  <sub>Formerly <b>Desk Buddy</b>: <a href="#desk-buddy-is-now-mewbar">same cat, new name</a>.</sub>
</p>

<p align="center">
  <a href="https://github.com/nightwingfk1/mewbar-releases/releases/latest/download/Mewbar.exe"><b>⬇ Download Mewbar.exe</b></a>
  &nbsp;·&nbsp; Windows 10 / 11 &nbsp;·&nbsp; free &nbsp;·&nbsp; about 68 MB &nbsp;·&nbsp; no installer
</p>

---

## What it does

- **Lives on your taskbar.** It walks the whole width of it on a fully see-through window, sniffs and bats at your
  icons (they wobble), perches on them and naps beside them. Only the cat itself catches your clicks: everything
  around it clicks through to whatever is underneath.
- **You adopt it.** On the first start you pick a kitten at a little shelter, give it a name, and it arrives on your
  taskbar in a carrier box.
- **Play with it.** Click to pat it, drag to pick it up and throw it, double-click and it picks a fight with your
  cursor. Throw it a ball and it brings it back. Draw shapes with your cursor above it and it learns tricks.
- **It's a cat.** It knocks a mug off an icon while looking you in the eye, gets the zoomies, naps in a patch of
  sunlight, sleeps in silly positions, lies on top of your clock, and slow-blinks at you.
- **Visitors.** Now and then a friend drops by to play, and a mouse tears a hole in your taskbar and the chase is on.
  Very, very rarely, a UFO comes for it.
- **Mini-games and a shop.** Three 30-60 second games (a runner, a stacker and a reflex game) in a small strip above
  the taskbar. Coins buy hats, coats, furniture it lives with (a bed, a fish tank, a box to hide in...) and gear
  (a greatsword, a katana, an umbrella, and **DRAGON SOUL**, which turns it into a little fire-breathing dragon in
  one of five colours).
- **A head start on the dragon.** Open the shop and type **DRAGON**: 500 coins, once.
- **Keeps you company while you work.** A focus timer (15, 25 or 50 minutes) where it sits quietly by an hourglass,
  then holds up a BREAK! sign. It dances when music plays and pants when your PC is working hard.
- **Follows the calendar.** Halloween, Diwali, Holi, Christmas and New Year, Ramzan, Eid and Bakri Eid, its adoption
  day and your birthday, each with decorations and a limited hat. Optional Salah (prayer) reminders.
- **More than one screen?** Its world can span all your side-by-side taskbars, and it jumps across the gap between them.

<p align="center">
  <img src="assets/mouse.gif" alt="A mouse tears a hole in the taskbar; the cat chases it over the icons, catches it and offers it to you for coins" width="792">
</p>

## Getting started

1. [Download **Mewbar.exe**](https://github.com/nightwingfk1/mewbar-releases/releases/latest/download/Mewbar.exe)
   and put it wherever you like (your Desktop or Documents is fine).
2. Double-click it. There's nothing to install.
3. **Windows may warn you** ("Windows protected your PC") because the app isn't signed yet. Click
   **More info → Run anyway**. If **Smart App Control** is on, Windows may block it with no way past the warning;
   that's a limit of unsigned apps, sorry.
4. Adopt your kitten, then **right-click it** for the menu: games, the shop, the focus timer, settings.

Handy to know:

| | |
|---|---|
| **Click** | a pat |
| **Double-click** | it fights your cursor (**Esc** ends it) |
| **Drag** | pick it up; let go while moving to throw it |
| **Right-click** | the menu |
| **Ctrl + Alt + G** | hide it / bring it back |
| **Esc** in a game | boss key: the game vanishes instantly |
| Type **DRAGON** in the shop | 500 coins, once: a head start on DRAGON SOUL |

Settings → **Start at login** makes it turn up every time you start your PC.

## Privacy

Everything stays on your PC: **no accounts, no ads, no telemetry**.

- It only goes online to check for updates: once a day (you can turn that off in Settings → MORE), or when you
  click CHECK NOW. It sends nothing about you, just the request.
- To dance it reads only **how loud** your speakers are, never what's playing.
- It notices **that** a key was pressed (to react to typing), never which key.
- It looks at the taskbar's pixels to find your icons; those pictures stay in memory and are never saved.
- Your progress is one file on your PC: `%APPDATA%\Mewbar\save.json`.

## Updating

**Settings → Check for updates…** downloads the newest version from this page, checks it against its published
SHA-256 checksum and restarts. Your cat, coins and everything else stay. You can also turn on
**Check for updates daily**. Or update by hand: quit Mewbar from its menu, replace your `Mewbar.exe` (or
`DeskBuddy.exe`) with the new one, start it.

## Desk Buddy is now Mewbar

Same cat, new name (from version 1.8.0). If you already have Desk Buddy there's nothing to do: it updates itself as
usual, and your cat, its name, coins and everything else come along.

- Your save is **copied** to `%APPDATA%\Mewbar` the first time Mewbar starts. The old `%APPDATA%\DeskBuddy` folder
  stays as a backup (with a note in it); delete it whenever you like.
- **Start at login** switches over by itself, so it never starts twice.
- An updated copy keeps its file name, `DeskBuddy.exe`, so your shortcuts and pinned icon keep working. New downloads
  are called `Mewbar.exe`.

## Uninstall

Turn off **Start at login**, choose **Quit** from the menu, delete `Mewbar.exe` (or `DeskBuddy.exe`), and delete the
`%APPDATA%\Mewbar` folder (and `%APPDATA%\DeskBuddy`, if it's still there).

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/nightwingfk1/mewbar-releases/issues) or say hi in
[Discussions](https://github.com/nightwingfk1/mewbar-releases/discussions).

---

<sub>Every release's `Mewbar.exe.sha256` holds the file's SHA-256 checksum. The Salah reminders' city list is
from <a href="https://www.geonames.org">GeoNames</a> (CC BY 4.0). macOS isn't supported yet.</sub>
