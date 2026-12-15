# Konpo

A fast, lightweight music player for macOS, built for people who keep their music
as files in folders — not in a library that wants to "manage" everything for you.

Point Konpo at your music folder and it shows you your folder tree exactly as it
is on disk. Click an album, see its tracks, press play. That's it. It's quiet,
dense, keyboard-friendly, and stays out of your way.

Then pick how it plays: a slim, modern mini player, or **Classic mode** — the
full Winamp-style player, equalizer and playlist editor, drawn pixel for pixel
from any classic `.wsz` skin. One click switches between them.

**[Download the latest version](https://github.com/halebop17/konpo/releases/latest)** ·
free · macOS 14 or later · Apple silicon and Intel ·
[monokern.app/konpo](https://monokern.app/konpo)

![Konpo's library window with the classic player in front of it, in Konpo's own skin: the player, the equalizer and the playlist editor docked in a stack](images/library-and-classic.png)

### Why I made it

I'm a big fan of [foobar2000](https://www.foobar2000.org/), but I wanted something
even more minimal — and built around keyboard-focused control from the ground up.
Konpo is that player: you can browse, pick a track, and play without ever reaching
for the mouse.

I also grew up with Winamp, so Konpo can be both: a quiet modern player, or the
real Winamp stack with your old skins (see [Classic mode](#classic-mode-load-any-classic-winamp-skin-wsz)).
And I always loved its MilkDrop visualizer — so I brought that back too. Konpo's visualizer is powered by
[Butterchurn](https://github.com/jberg/butterchurn), a WebGL reimplementation of
MilkDrop. It's completely optional and stays out of your face: it lives in its own
window, and until you open it, it uses **no memory at all** — nothing spins up
unless you ask for it.

---

## What it does

- **Plays your local files** — ALAC, AAC/M4A, MP3, FLAC, WAV, AIFF, and more.
- **Browses your folders as-is** — your on-disk folder structure *is* the library.
  No importing, no scanning your whole drive, no database to babysit.
- **Album view** — a cover grid of every album under the folder you've selected,
  with live search. Multi-disc albums are folded into one entry whether they're
  laid out as `Album/CD1`, `Album/CD2` or as sibling `Album (CD1)` folders.
- **CUE sheets** — an album ripped to one big file with a `.cue` beside it shows
  up as its separate tracks, with titles and performers from the sheet, and
  plays through gaplessly. (A sheet that names `album.wav` still finds
  `album.flac`.)
- **Gapless playback** — albums mixed to run continuously play with no gap between
  tracks.
- **ReplayGain** — evens out loudness using the ReplayGain tags already in your
  files (FLAC, MP3, M4A/ALAC), by track or by album, with a preamp and clipping
  prevention. Settings → Playback. Konpo never scans or rewrites your files.
- **Album art** — shows embedded artwork, or a `cover.jpg` / `folder.jpg` sitting
  in the album folder. Click the art to open it full-size in its own window.
- **Track details** — album, year, codec, sample rate, bit depth, channels, and
  duration for the selected track.
- **Playlists** — make your own playlists alongside the folder view. Right-click a
  track *or* a whole folder to add it. Playlists are saved automatically.
  Bring playlists in with **File › Import Playlist…** (or drop an `.m3u` /
  `.m3u8` onto the playlist list), and take them out again with right-click ›
  **Export as M3U…** — they open in foobar2000, VLC and friends.
- **Up Next** — queue tracks, folders or albums to play after the current track
  (**Q**, or **⇧Q** to play next; also in every right-click menu). They show in
  the art panel, where you can drag to reorder, ⌫ to remove, or double-click to
  play now. When Up Next runs out, playback carries on where it was.
- **A visualizer** — an optional Winamp/MilkDrop-style visualizer in its own
  window (see below). It only spins up when you open it, so it never slows the app
  down otherwise.
- **Mini player** — **⌥⌘M** swaps the window for a slim bar that floats above
  everything: transport, a scrolling title, the little spectrum and the time.
  Drag it anywhere; right-click for options; the expand button (or ⌥⌘M) brings
  the full window back. Prefer the old look? **⇧⌘M** opens the **Classic**
  player instead (below).
- **Equalizer** — a 10-band EQ with presets (Rock, Pop, Classical, Dance,
  Bass, Treble, Vocal) and your own saved ones, in its own window: **⇧⌘E**, the
  sliders button in the titlebar (lit while the EQ is on), or Window ›
  Equalizer. With the EQ off it isn't in the audio path at all.
- **A little spectrum** — optional Winamp-style bars (or a scope — click to
  switch) next to the track title. Settings → Playback. It stops completely when
  paused or hidden.
- **Media keys & Control Center** — the play/pause and next/previous keys on your
  keyboard work, and the current track shows up in Control Center and on the lock
  screen.

## Three ways to browse

![The Konpo main window — folder list on the left, track list in the middle, and album art plus track details on the right](images/app-window.png)

Switch with the **Folders / Albums / Playlists** buttons at the top of the
sidebar, or with **⌘1**, **⌘2**, **⌘3**.

- **Folders** — the folder tree on the left, that folder's tracks in the middle.
- **Albums** — a grid of album covers for everything under the folder selected in
  the tree, so picking *Rock* shows Rock's albums and picking your top-level
  folder shows all of them. Click an album (or press Return) to play it straight
  through. Press **⌘F** to jump to the search box and filter by album name. The
  art panel becomes the album's tracklist while it plays, and the folder tree can
  be tucked away with the toggle in the top-left of the grid.
- **Playlists** — your own playlists, in the order you added things.

Multi-disc albums show up as one album with **CD 1** / **CD 2** headers in the
tracklist, and play through in disc order.

## Making it yours

- **Accent color** — open Settings (**⌘,**) → Appearance and pick the highlight color used
  throughout the app.
- **Resize the columns** — drag the thin dividers after the *Title* and *Artist*
  column headers to give long track names more room. The *Album* column gives up
  space so the window doesn't have to grow.
- **Resize the sidebar** — drag the divider between the folder list and the track
  list.
- **Album-art panel size** — three little dots in the top-right of the art panel
  set it to Small, Medium, or Large. Handy if you want a bigger cover or a more
  compact view.

## The visualizer

![The Konpo visualizer — a full-window MilkDrop-style animation reacting to the music](images/visualizer.png)

Open it with the waveform button in the top-right, from the **Window** menu, or
with **⇧⌘V**. It reacts live to whatever's playing.

- It comes with a big pack of built-in presets that cycle automatically.
- **Right-click** inside the visualizer to **Choose Preset Folder…** and point it
  at your own folder of Butterchurn presets, or switch back to **Use Built-in
  Presets**.
- Closing the window frees it completely — with the visualizer closed, Konpo is
  back to being a lean little player.

## Classic mode: load any classic Winamp skin (.wsz)

![Konpo's classic mode in its own default skin — the player, the equalizer and the playlist editor docked in a stack](images/classic-mode.png)

Konpo's compact player comes in two styles. **Modern** is the slim bar;
**Classic** is the old three-window stack — player, equalizer and playlist
editor — drawn pixel for pixel from a classic skin. Click the **bolt** button
in the library window's toolbar, or press **⇧⌘M** (Window › Classic Player).
⇧⌘M again goes back to the library, and ⌥⌘M swaps the classic player for the
slim mini player. Your library window stays exactly as it is.

- **Skins** — drop a `.wsz` file on any Konpo window, or double-click one in
  Finder, and it's installed and used. Pick between them in **View › Skins** (or
  the classic player's menu). Konpo ships with its own skin only; *Get More
  Skins…* opens the [Winamp Skin Museum](https://skins.webamp.org/), with
  thousands to choose from. Skins with custom shapes (`region.txt`) keep them.
- **The playlist editor is the play queue** — what's playing and what comes
  next, with Up Next right after the current track. Drag to reorder, ⌫ to
  remove, drop files to add; the menus along the bottom sort, randomize, save it
  as a playlist or export an M3U.
- **Docking** — the windows snap to each other and to the screen edges; drag the
  player and everything docked to it comes along. Shade any window with a
  double-click on its title bar.
- **Size** — 1×, 2× or 3× from **View › Size**, or **⌃D** for double size.
- **Sharp on Retina** — skins scale by whole numbers only and are never
  smoothed, so every skin pixel stays a crisp square.
- **Winamp keys** — in the classic windows Z X C V B (previous, play, pause,
  stop, next) always work, along with J, S, R, T and ⌃D.
- **Lean** — nothing classic is loaded until you switch to it, and switching back
  lets it all go.

Konpo isn't affiliated with Winamp or the Winamp Skin Museum; every skin
belongs to the person who made it.

---

## Keyboard shortcuts

Konpo is built to run entirely from the keyboard — you can browse albums, pick a
track, and start playing without touching the mouse.

### Getting around

| Key | What it does |
| --- | --- |
| **J** (or ⌘J) | Jump to file — type a few letters of any file under your music folder; **↩** plays it, **⇧↩** plays it next, **⌘↩** shows it in the folders, **⇧⌘R** reveals it in Finder |
| **Tab** | Switch focus between the folder list and the track list (a colored edge shows which one the keys are driving) |
| **↑ / ↓** | Move up and down in whichever list is focused |
| **→** | In the folder list: open a folder, or jump over to its tracks |
| **←** | In the folder list: close a folder / go up one · In the track list: jump back to the folders |
| **Return** | Play the selected track — or, in Album view, play the selected album |

### Playback

| Key | What it does |
| --- | --- |
| **Space** | Play / pause (whenever a list or the album grid has focus, so it stays available for typing in the search box) |
| **⌘→ / ⌘←** | Next / previous track |
| **⌥⌘→ / ⌥⌘←** | Jump forward / back 10 seconds in the current track |
| **S** | Shuffle on / off — the playing track keeps playing; turning it off picks the original order back up from there |
| **R** | Repeat: off → all → one |
| **Q / ⇧Q** | Add the selected track, folder or album to Up Next / play it next |
| **Z X C V B** | Previous / play / pause / stop / next — Winamp's keys, off by default (Settings → Playback → Winamp keys) |
| **T** | Switch the time on the right of the seek bar between track length and time remaining (or just click it) |

### Windows & view

| Key | What it does |
| --- | --- |
| **⌘1 / ⌘2 / ⌘3** | Switch to Folders / Albums / Playlists |
| **⌘F** | Search albums (in Album view) |
| **⌘B** | Show / hide the album-art panel |
| **⇧⌘V** | Open / close the visualizer |
| **⇧⌘E** | Open / close the equalizer (the classic one while the classic player is up) |
| **⌥⌘M** | Swap the main window for the mini player and back (from the classic player: swap it for the mini player) |
| **⇧⌘M** | Swap the main window for the classic player and back (from the mini player: swap it for the classic player) |
| **⌥⌘P** | Open / close the classic playlist editor (Classic style) |
| **⌃D** | Classic player: double size on / off |
| **⌘,** | Settings — appearance, playback, updates |
| **⌘O** | Open a music folder |
| **⌘R** | Refresh the current folder from disk |
| **⇧⌘R** | Reveal in Finder — the selected folder, album or track (or the playing track). Also in every right-click menu |

Your dedicated media keys (play/pause, next, previous) work too.

---

## Tips

- **First run:** press **⌘O** and choose your top-level music folder. Konpo
  remembers it (and the last album you were on) for next time.
- **Pick up where you left off:** quit mid-track and Konpo reopens that track at
  the same spot, paused — press Space to carry on. Turn it off in Settings.
- **Playlists live next to folders:** use the **Folders / Playlists** switch at the
  top of the sidebar. Right-click any track or folder to add it to a playlist, or
  to start a new one.
- **New music shows up on its own:** Konpo watches your music folder, so adding,
  removing or renaming files updates the tree, track list and album grid within
  a couple of seconds. ⌘R still refreshes by hand; turn watching off in Settings.
- **Big collections are fine:** Konpo loads folders lazily, so pointing it at a
  huge music tree stays snappy.
