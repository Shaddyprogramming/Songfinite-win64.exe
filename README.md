# Songfinite

A desktop music player in pixel pink, for your own files and for YouTube links: playlists, karaoke lyrics that follow the
song, offline copies, listening stats, mini players, and an endless radio made from your taste. Written in Rust, with
[egui](https://github.com/emilk/egui) drawing the window and [mpv](https://mpv.io) playing the music.

## Download

**[Download Songfinite 1.41.2 for Windows](https://github.com/Shaddyprogramming/Songfinite-win64.exe/releases/download/v1.41.2/Songfinite.Setup.exe)** (Windows 10 and 11, 64-bit)

Run `Songfinite Setup.exe`. It needs no administrator, and asks where Songfinite should live. The playback engine and
yt-dlp are inside. Songfinite offers to fetch the two other helper programs, for YouTube and for HD copies, when it starts.

- It leaves three programs in Songfinite's folder: `Songfinite.exe`, `Updater.exe` and `Uninstall.exe`. Windows Settings >
  Apps starts the last one too.
- When Songfinite is there already, the setup shows both versions and one press on UPDATE does the rest, in the same folder and
  with the same shortcuts. That also goes for the old Python version.
- Your songs, playlists, lyrics, settings, stats and offline copies stay where they are, and the new version goes on with them.
- When something goes wrong while it unpacks, the version you had is still there, untouched.

Windows warns about a setup it has not seen before, because it is not signed: More info, then Run anyway.

## Updates

Every time Songfinite opens, a small window looks at the home page for a newer version while the large one gets ready:

| The home page has | What happens |
| --- | --- |
| the same version | "All fine!" for a moment, and Songfinite opens |
| a newer one | UPDATE fetches it, puts it in place and opens Songfinite again; CONTINUE WITHOUT UPDATING asks again a day later |
| an older one | "Welcome ShaddyGames, developing a new version?" |

Without the internet it opens all the same. Settings > General switches it off. `Updater.exe`, or "Songfinite Updater" in the
Start menu, does the same whenever you like, also when Songfinite itself no longer opens. It only takes a setup from
Songfinite's own releases on GitHub, over a secure connection.

## Set up once

Only to build it yourself. It is the same as for SG3: if that one compiles on your computer, so does this.

```powershell
winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
winget install --id Rustlang.Rustup -e
rustup update stable
```

It needs Rust 1.95 or newer; `rustc --version` tells you which one you have. The first build takes several minutes. After
that, only what you changed is compiled.

## In VS Code

Open this folder, then:

| Press | To |
| --- | --- |
| `Ctrl+Shift+B` | compile and open the app |
| `F5` | the same, with breakpoints |
| Terminal > Run Task > Make the setup | make everything there is to give away |
| Terminal > Run Task > Run the tests | see whether everything still works |

Or in a terminal: `cargo run`, `cargo test`.

Close the installed Songfinite first. Both use the same songs, and only one of them can be open.

## The setup

One command makes both the setup and the uninstaller:

```powershell
cargo run --release -p songfinite-packer
```

It leaves this in `bin`:

| File | What it is |
| --- | --- |
| `Songfinite Setup.exe` | installs or updates Songfinite; the one file to give away |
| `Uninstall.exe` | takes Songfinite off again; the setup puts one beside the app too |
| `Songfinite\Songfinite.exe` | the app by itself, to run without installing |
| `Songfinite\Updater.exe` | looks for a newer Songfinite and puts it in place |

- The playback engine and yt-dlp are downloaded into `lib` the first time and packed along. `--no-engine` leaves them out;
  Songfinite then offers to fetch them on its first start.
- `--quiet` behind the setup or the uninstaller does it without a window, in the folder where Songfinite is or the usual one.
- Uninstalling keeps your songs, playlists and stats, unless you tick that they should go as well.
- `vulkan-1.dll` beside the app only stands in where the graphics driver brings none, because the engine does not start without
  one. Where there is one, that is used.
- The version is the one in `Cargo.toml`. That is the only place to change it for the app and the setup; the web pages and the
  download link in this file have their own.

## Signing in with Google

It is optional. The keys that tell Google "this is Songfinite" are `CLIENT_ID` and `CLIENT_SECRET` in
`crates\core\src\google.rs`. They belong to an OAuth client of the kind "Desktop app" in the
[Google Cloud console](https://console.cloud.google.com/apis/credentials), with the YouTube Data API switched on.

Take the two keys out before this code goes anywhere public. With both empty, signing in is switched off, and the radio still
learns your taste from what you play, or from the YouTube sign-in of a browser on your computer.

## Using it

| Press | To |
| --- | --- |
| `Space` | play or pause |
| `Left`, `Right` | 5 seconds back or on; with `Shift` it is 30 |
| `Ctrl+Left`, `Ctrl+Right` | the song before, the next song |
| `Ctrl+Up`, `Ctrl+Down` | louder, softer |
| `M`, `S`, `R` | mute, shuffle, repeat |
| `[`, `]` | slower, faster |
| `L`, `D` | make the song a favourite, keep it offline |
| `V`, `F` | show the video, full screen |
| `B` | loop a part: once for where it starts, again for where it ends, again to stop |
| `E`, `T` | the sound panel, the sleep timer |
| `Ctrl+N`, `Ctrl+Shift+N` | add songs, a new playlist |
| `Ctrl+V` | add the link you copied |
| `Ctrl+F` | search |
| `Ctrl+L`, `Ctrl+I` | the lyrics library, the listening stats |
| `Ctrl+M`, `Ctrl+Shift+L` | the mini player, the floating lyrics |
| `Ctrl` + wheel | makes the mini player larger or smaller, like pulling its edges |
| `Ctrl+T`, `Ctrl+,` | day or night, the settings |
| `Up`, `Down`, `Page Up`, `Page Down`, `Home`, `End` | go through the songs; with `Shift`, pick all on the way |
| `Enter`, `Shift+F10` | play the song, open its menu |
| `F2`, `Alt+Enter`, `Delete` | edit the playlist, edit the song, take the song out |

The media keys of your keyboard work too, also while another window is in front.

Files and folders can be dropped on the window. Watched folders and storage locations are looked after: a song you put there
shows up by itself.

## Your data

Everything is in `Documents\ShaddyGames\Songfinite`, in the same files the old version used:

| Where | What |
| --- | --- |
| `library.json`, `playlists.json` | your songs and playlists |
| `settings.json`, `window.json` | every setting, and where the window was |
| `stats.json` | what you heard, and when |
| `media`, `covers`, `icons` | offline copies, covers, and the pictures you gave songs and playlists |
| `lyrics` | the lyrics, one `.lrc` or `.txt` for each song; in `previous`, what they were before |
| `radio_*.json` | your taste, your likes and dislikes, and the last radio page |
| `engine` | the helper programs: libmpv, yt-dlp, Deno and ffmpeg |
| `songfinite.log` | when something fails, the reason is here |

To move to another computer, copy that folder.

## Helper programs

| Program | What it is for |
| --- | --- |
| libmpv | plays everything; it is needed |
| yt-dlp | reads YouTube and other sites; Songfinite looks for a newer one every third day |
| Deno | yt-dlp needs it to open YouTube links reliably |
| ffmpeg | keeps the full quality in offline copies |

When one is missing, a card in the window offers to get it.

## Where things are

```
crates\core       the player without a window: library, playlists, queue, playing, YouTube, radio, lyrics, stats
crates\look       how it looks: colours, letters, pixel glyphs, buttons, fields, movement
crates\app        the windows, the mini players and the panels
crates\updater    the updater
crates\setup      installing, updating and removing Songfinite, and the window for it
crates\packer     makes the setup and the uninstaller
crates\vulkan     the small vulkan-1.dll for computers without one
assets            the icon, the fonts, and what Windows shows about the programs
```

The settings with their first values are in `crates\core\src\defaults.json`. Colours are in `crates\core\src\tables.rs`.

## The tests

`cargo test --workspace` runs them all. Many compare with answers that the old Python version gave, so a change that would
make Songfinite behave differently shows up. One of them plays real songs and only runs when you ask for it; the first line
of `crates\core\tests\plays.rs` says how.

## The web pages

`index.html`, `privacy.html` and `terms.html` are the home page. Every installed Songfinite looks at the `songfinite-version`
and `songfinite-download` lines at the top of `index.html` each time it opens, and fetches the setup from there. So:

1. Make a release on GitHub with the tag `v` and the version, such as `v1.41.2`, and put `Songfinite Setup.exe` in it. GitHub
   turns the space into a dot, so its link ends in `Songfinite.Setup.exe`.
2. Try that link in a browser.
3. Put the pages online after that, with the new version and link in them.
