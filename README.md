# JJ-Audio

A free music and video player for Windows that brings back the look and feel of the classic Jet-Audio 4.

![JJ-Audio](screenshots/main.png)

## Download

1. Open the [latest release](https://github.com/hanulso78/jj-audio-release/releases/latest) and download
   `jj-audio-<version>-win64.zip`.
2. Unzip it into any folder you like (for example `C:\JJ-Audio`).
3. Run `jj-audio.exe`.

There is nothing to install. Keep all the files in the folder together. The `ffmpeg` folder is needed for
video, DVD, Blu-ray and internet radio.

**Requirements:** Windows 10 or 11, 64-bit.

The program's menus and messages are in Korean.

## Updates

JJ-Audio checks for a new version once a day when it starts. When one is out, it shows what's new and asks
whether to update. Click **Yes**, and it downloads the new version, installs it and restarts by itself.

You can also check any time: right-click the main window and choose **쭌쭌이 오디오 → 업데이트 확인**
(JJ-Audio → Check for updates). To turn off the daily check, untick **시작할 때 업데이트 확인**
(Check for updates at startup) in the same menu.

Updates are signed, and JJ-Audio installs only files that match the signature.

## What it does

### Music

- Plays MP3, AAC / M4A / M4B, OGG, Opus, FLAC, WAV, APE, WavPack, WMA, Musepack, TTA, TAK, DSD (DSF / DFF),
  MKA, AC3, DTS, AMR and more, plus tracker modules (MOD, S3M, XM, IT, UMX).
- Albums and playlists, repeat and shuffle, A-B repeat, sleep timer and alarm. The album manager marks the
  song that is playing.
- Internet radio, with a built-in station search (see below).
- Audio CDs: play, look up track names and rip to files.
- Burn an audio CD that plays in any CD player: right-click the main window and choose **기능 → 오디오 CD 굽기**
  (Tools → Burn audio CD). Songs that would not fit on the inserted disc turn red, and burning stays off until
  they fit.
- Records what you hear to a file.
- Album art window: shows the picture inside the song file, or `cover.jpg` from the same folder. Right-click the
  main window and choose **창 → 앨범 그림 창 숨기기/보기** (Window → Show/hide album art).
- Recent files menu (**최근 연 파일**) in the right-click menu.

### Internet radio

Right-click the main window and choose **기능 → 인터넷 방송 찾기** (Tools → Find internet radio), or use
**인터넷 방송 추가** (Add internet radio, Ctrl+R) in the album manager. Search by
name, country or genre and double-click a station to listen. The list comes from
[radio-browser.info](https://www.radio-browser.info). The Korean broadcasters KBS, MBC and SBS are listed
first and play through their official streams.

![Internet radio search](screenshots/radio.png)

### Sound

- 20-band equalizer with presets, reverb, 3D surround, wide stereo and bass boost.
- Extra effects: headphone virtual surround, headphone crossfeed, room reverb from impulse response files,
  automatic volume levelling, preamp with limiter, and speed and key change.
  Open them with the fader icon next to **Wide** on the sound effects panel.

### Spectrum and lyrics

- The classic dot spectrum, plus bars, curves, spectrogram, oscilloscope, 3D waterfall, piano keys,
  loudness meter and more, in a window you can resize or make full screen.
- Lyrics in time with the song, from `.LRC` files, song tags or an online lyrics server.

| Lyrics | Spectrum | Remote |
|---|---|---|
| ![Lyrics](screenshots/lyrics.png) | ![Spectrum](screenshots/spectrum.png) | ![Remote](screenshots/remote.png) |

![Visualizers](screenshots/visualizer.png)

### MIDI, karaoke, retro and game music

- MIDI and karaoke files with lyrics, through Windows or a **SoundFont (SF2)** of your choice
  (Preferences → MIDI output device → SoundFont). The SoundFont player has GS reverb and chorus.
- Also plays game MIDI formats: Doom MUS, HMP and XMI.
- Shows the notes being played on a piano keyboard, following key changes.
- AdLib and other chip music (IMS, ROL, SOP, CMF, VGM, Furnace and more), with a choice of sound chip
  emulators: Nuked OPL3, DOSBox, MAME, Ken Silverman, ymfm, and the transistor-level YMF262-LLE and
  YM3812-LLE (very accurate, but they need a fast PC).
- Game console music: NSF (NES), SPC (SNES), GBS (Game Boy), HES, KSS, AY, SAP, GYM and Mega Drive VGM.
- Loops: tracker modules and VGM return to the song's own loop point. With **repeat one** they loop forever;
  otherwise game music fades out after two loops.

### Video, DVD and Blu-ray

- Plays common video files (MP4, MKV, AVI, TS and more), including 4K and HDR video.
- Subtitles from SMI, SRT and ASS files, or built into the video. ASS subtitles keep their fonts, colors and
  positions, and so do SMI and SRT subtitles that carry position, size and color tags.
- Drop a subtitle file on the video to use it. After adjusting the subtitle sync (`,` / `.`), save the subtitle
  file with the new timing from the right-click menu (**자막 → 싱크 맞춘 자막 파일 저장**).
- Deinterlacing for TV recordings and DVDs.
- DVDs from an ISO image or a `VIDEO_TS` folder, with the disc menu, titles, chapters, audio tracks and subtitles.
- Blu-ray discs from an ISO image or a `BDMV` folder, with titles, chapters, audio tracks and subtitles.
  Blu-ray menus are not shown, and copy-protected discs cannot be played.
- The **비디오CD** (Video CD) button opens a DVD or Blu-ray from a disc drive or a mounted ISO image.
  When more than one is found, pick it from a menu. Eject unmounts a mounted image.

| Video with seek bar and subtitles | Playback info (Tab) |
|---|---|
| ![Video](screenshots/video.png) | ![Playback info](screenshots/video-info.png) |

Move the mouse to the bottom of the video to show the seek bar, with a small preview of the moment under the
mouse. Right-click the video for every option. Playback resumes where you left off, and the screen stays on while
a video is playing.

- **Bookmarks:** press K to mark the current position. Bookmarks show on the seek bar and in the **책갈피** menu.
- **Mini window:** press N to keep the video in a corner of the screen, always on top.
- **Save a clip:** set a range with `[` and `]`, then press Ctrl+S to save it as a GIF or MP4.

When you open a video from Windows Explorer, only the video window appears. To bring up the main window, open the
video window's window menu (the box at the top left, or right-click the title bar) and choose **메인 창 보이기**
(Show main window).

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | Back / forward 5 seconds (Ctrl: 30 seconds, Alt: 1 minute) |
| ↑ / ↓, mouse wheel | Volume |
| Enter, double-click | Full screen (Esc to leave) |
| Page Up / Page Down | Previous / next chapter |
| X / C / Z | Slower / faster / normal speed |
| `,` / `.` | Subtitle earlier / later |
| Ctrl+E | Save a snapshot |
| K, Ctrl+K | Bookmark this position / manage bookmarks |
| N | Mini window (Esc to leave) |
| `[` / `]`, `\` | Start / end of the A-B range, clear it |
| Ctrl+S | Save the range as a GIF or MP4 |
| Tab | Playback info |

### Looks

- **Screen size:** JJ-Audio follows the Windows display scale. To make it bigger or smaller, right-click the
  main window and choose **모양 → 화면 크기** (Look → Screen size), from 100% to 300%.
- The original Jet-Audio skins: Default, Gold, Silver, Ivory, White, Gold2 and Silver2.
- Menus and dialogs can look like Windows 3.1, 95, 98, 2000, OS/2, Mac OS, BeOS and more.
- Remote control window, tray icon and global hotkeys, and previous / play / next buttons in the taskbar preview.
- Dialogs remember their size and splitter positions.
- Windows snap like magnets to the screen edges and to each other while you move or resize them. Windows
  snapped to the main window move with it. Turn this off in Preferences → Display.
- Crisp redrawn icons and lit LED buttons at any screen size.

![Window styles](screenshots/styles.png)

## Questions and feedback

Ask questions, report problems or suggest ideas in the [JJ-Audio group](https://groups.google.com/g/jj-audio).

## Removing JJ-Audio

Delete the folder. Settings are kept in the registry under `HKEY_CURRENT_USER\Software\jjaudio` and in
`%APPDATA%\jjaudio`; delete those too if you want to remove everything.

## License

JJ-Audio is free software under the GNU General Public License, version 2 or later. The source code is at
[github.com/hanulso78/jj-audio](https://github.com/hanulso78/jj-audio). The libraries it uses and their licenses
are listed in `README-RELEASE.txt` inside the download.

Jet-Audio is a trademark of COWON Systems, Inc. JJ-Audio is an independent project and is not affiliated with COWON.
