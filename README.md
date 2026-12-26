# Songfinite

A desktop music player in pixel pink, for your own files and for YouTube links: playlists, karaoke lyrics that follow the
song, offline copies, listening stats, mini players, and an endless radio made from your taste.

Made by ShaddyGames. Free, for Windows 10 and 11 (64-bit).

## Download

**[Download Songfinite 1.41.2 for Windows](https://github.com/Shaddyprogramming/Songfinite-win64.exe/releases/download/v1.41.2/Songfinite.Setup.exe)**

1. Open the file you downloaded. It needs no administrator.
2. Windows may warn you, because the setup is not signed: press **More info**, then **Run anyway**.
3. Choose where Songfinite should live, and install.

The playback engine is inside. When Songfinite opens, it offers to fetch two small helper programs, for YouTube and for HD
copies. Say yes if you want to play YouTube links.

**Coming from an older version?** Run the new setup over it and press **UPDATE**. Your songs, playlists, lyrics, settings and
stats stay as they are.

## First steps

1. **Add music.** Press **ADD**, or drop files and folders on the window. For YouTube, copy a link and press `Ctrl+V`.
2. **Play it.** Double-click a song, or pick one and press `Enter`.
3. **Make a playlist** with `Ctrl+Shift+N`.
4. **Right-click** nearly anything to see what else it can do.

## What you can do

| | |
| --- | --- |
| **Lyrics** | Find the words of a song, sync them line by line in the Lyrics Studio, and sing along in full screen. |
| **Offline** | Press `D` to keep a YouTube song on your computer, as a video or an MP3. |
| **Radio** | Press **RADIO** for endless mixes made from your taste. Like, dislike or block what you hear, and it learns. |
| **Sound** | Press `E` for the ten band equalizer. There is speed, crossfade, gapless play and looping too. |
| **Sleep and wake** | Press `T` for the sleep timer. An alarm can wake you with music. |
| **Stats** | Press `Ctrl+I` to see what you heard and when. Wrapped turns a week, a month or a year into a little show. |
| **Folders** | Let Songfinite watch folders, disks, USB sticks and network shares. New songs show up by themselves. |

## The mini player

Press `Ctrl+M` to swap the big window for the mini player.

- It has eight shapes, from a full card with the video to a bubble in the corner. Right-click it to change the shape.
- Pull any edge or corner to resize it, or hold `Ctrl` and scroll over it. Everything inside grows along.
- `Ctrl+Shift+L` shows lyrics that float over whatever you are doing.

## Effects

Open the settings with `Ctrl+,` and go to **Look**.

- **Overdrive** makes everything dance to the beat, with flames, lasers and confetti.
- **Overkill** is far too much, on purpose: confetti cannons, fireworks, lightning, and a mini player on fire. Mute a song and
  watch the window break.
- **Effect strength** sets how wild it gets, from 25% to 200%.
- **Custom** lets you switch each effect on or off by itself.

Is it too heavy for your computer? Lower the strength, or set **Effects quality** to Light.

## Keyboard shortcuts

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

## Signing in with Google

It is optional. When you sign in, the radio can read the videos you liked, your playlists and the channels you follow. It can
only read them, never change them. Without it, the radio learns from what you play, or from the YouTube sign-in of a browser on
your computer.

## Updates

Songfinite looks for a newer version each time it opens. Press **UPDATE** and it fetches it, puts it in place and opens again.
You can switch this off in **Settings > General**.

If Songfinite itself no longer opens, start **Songfinite Updater** from the Start menu.

## Your data

Everything of yours is in `Documents\ShaddyGames\Songfinite`: songs, playlists, lyrics, stats, settings and offline copies.

- **Moving to another computer?** Install Songfinite there and copy that folder over.
- **Want a backup?** Copy the same folder somewhere safe.
- Songs you added from your own folders stay in those folders, so copy them as well.

## When something goes wrong

| Problem | Try this |
| --- | --- |
| A YouTube link will not play | Get the helper programs from the card that Songfinite shows, then open it again. |
| An offline copy is not in full quality | ffmpeg is missing. Get it from the same card. |
| The mini player or the window is slow | Settings, Look: set the effects quality to Light, or choose a calmer motion. |
| Something else fails | The reason is in `songfinite.log`, in the data folder above. |

## Uninstalling

Open **Windows Settings > Apps**, find Songfinite and uninstall it. Your songs, playlists and stats are kept, unless you tick
that they should go as well.
