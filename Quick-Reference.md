# Quick reference

## Go-live checklist

1. Start **Stream Core** (on YouTube, paste this stream's link on Core's **Live controls**).
2. Start **StreamRooms.exe**.
3. **Source** tab → **Open sender page** → **Share a tab or window**.
4. Check the **Core** and **Big screen** dots are green.
5. Close the curtain (**B**) and type a **Sign** ("Starting soon").
6. Start OBS and go live.
7. **Shift+B** for the big reveal.

## Mid-stream

- **Space**: pause to react.
- **F**: focus view (the video full-frame).
- **1-9, 0**: cameras.
- **B**: curtain; **Be right back** button for breaks.
- Stream Core's **Live controls** page: credits, test alerts, the curtain, chat games.
- A raid or a very busy chat: **Busy chat: paid and highlighted** (Audience tab).

## Ending

1. Stream Core: **Live controls → Roll credits** (or **Play once**).
2. Close the curtain (**B**).

## Keys

| Key | Does |
|---|---|
| Tab | Panel on / off |
| Space | Pause to react |
| F | Focus view |
| B / Shift+B | Curtain / big reveal |
| 1-9, 0 | Cameras |
| PgUp / PgDn | Room |
| C / R | Chat screen / reply screen |
| F6 | Keyboard in the panel |
| F9 | Panel in its own window |
| F10 | Clean feed |
| F11 | Fullscreen |
| Ctrl+= / Ctrl+- | Panel size |
| Right mouse + WASD, Q/E, Shift | Free-look camera |

## Chat commands that reach the room

`🍅` `!tomato @name` `!tomato presenter2` `!targets` `!sign <text>` `!sleep` `!snack` `!phone` `!highfive @name` `!nothrow` `!throwok` `!seat front` `!seat back` `!swap @name` `!cheer` `!boo` `!launch` and, for mods, `!curtain open` / `close` / `reveal`.

## Ports

| Port | What |
|---|---|
| 3850 | Stream Core (Stream Rooms connects to `ws://127.0.0.1:3850/ws`) |
| 8765 / 8766 | Stream Rooms sender page |
| 7350 | Together sessions |

## Folders

| Where | What |
|---|---|
| `C:\StreamTools\StreamRooms` (or wherever you unzipped it) | The program. `tools\` holds ffmpeg, yt-dlp and cloudflared. |
| `%APPDATA%\Redot\app_userdata\Stream Rooms` | Your settings (`settings.cfg`), silhouette pictures, logs. |
