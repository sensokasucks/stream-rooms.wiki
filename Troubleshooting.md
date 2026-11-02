# Troubleshooting

Start with the [status strip](Control-Panel#the-status-strip) above the tabs and the message line at the bottom of the panel: they usually say what's wrong. Click the message line to see the last 10 messages.

## Starting up

| Problem | Try this |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| A black or frozen window on first start | Wait a minute: the first start (and the first start after an update) prepares the graphics. If it still doesn't start, update your graphics card driver and restart the PC. |
| It closes straight away | Double-click **Start with details.bat** in the Stream Rooms folder. A black window shows what it's doing; the last lines say why it stopped. |
| It froze when the microphone started | The next start turns auto-duck off by itself. Or use **Start without microphone.bat**. |
| It crashes now and then when you close it | Known and harmless: your settings are already saved by then. |

## The big screen

| Problem | Try this |
|---|---|
| The screen stays empty (**Big screen empty**) | Share a tab from the sender page, or press **Show** / **Play** for the source you picked. Picking a source in **Big screen shows** only changes which controls you see. |
| **Big screen: tab stopped** | Keep the sender page open and don't minimise the browser window. Check it says **Connected to the game**. Open it with **Open sender page** (or your bookmark of `http://127.0.0.1:8765/`); a page left open from before a restart reconnects by itself. |
| The sender page opened in Firefox | Copy its address into Brave, Chrome or Edge. Firefox can't share tab audio. |
| I hear the video twice | The browser couldn't silence the tab: mute the tab yourself (right-click it, **Mute site**). |
| A video link doesn't play | Read the line under the File controls: it says why. If it says yt-dlp may be out of date, right-click `tools\get_tools.ps1`, **Run with PowerShell**, then **Try again**. Private and age-restricted videos can't be downloaded. |
| Sound and picture are out of step | Sound tab ▸ Advanced: **Audio delay** if the sound is early, **Video delay** if the picture is early. |
| NDI or Spout says the plugin isn't loaded | NDI: install the NDI Runtime from ndi.video. Spout: check the `addons` folder is next to StreamRooms.exe. Everything else still works. |

## Chat and the audience

| Problem | Try this |
|---|---|
| The **Core** dot is red, or the Chat tab says it isn't connected | Start Stream Core. Check **Core address** is `ws://127.0.0.1:3850/ws`. Click **Retry now**. |
| Nobody sits in the audience | **Show audience** on (Audience tab); a room with seats (Home Theater, Lecture Halls, Old Classroom); the chatter isn't in **Ignore names** and isn't red-flagged in Stream Core. Try **Test chat**. |
| People sit down but get no speech bubble | Check **Bubbles show** on the Audience tab; **Show everything** ticks every kind again. |
| The bubbles or silhouettes look wrong | They're set in Stream Core: **Overlays → Audience looks**. Needs Stream Core 2026.11.1 or newer. See [Audience looks](Audience-Looks). |
| A silhouette picture doesn't show | Use PNG, JPEG or WebP (not GIF). Until Stream Rooms has downloaded a picture, that look shows the classic silhouette. |
| Someone's picture keeps coming back | Take their name off **Hide pictures of** here *and* off **Never show a picture for** in Stream Core. |
| No profile pictures for Twitch chatters | In Stream Core, press **Connect Twitch** (Settings → Core + chat platforms). |
| The room stutters in a busy chat | **Busy chat: paid and highlighted** (Audience tab), and **Most chatters in crowd** (Audience tab ▸ Advanced) 300 or lower. |
| Tomatoes don't fly | **Play reactions** on (Games tab); **Reactions on** in Stream Core; the reaction's permission, cooldown and cost. See [Chat reactions and games](Chat-Reactions-and-Games#when-tomatoes-dont-fly). |
| Chat text is too small on stream | Click the ⚠ next to the chat window, then **Make readable**. |

## Performance

| Problem | Try this |
|---|---|
| Choppy, or the PC gets hot | Room tab ▸ Advanced: **Graphics quality** Medium or Low, **Frame rate cap** 60 or 30. |
| Choppy on a laptop | As above, plus **Most chatters in crowd** 100-150, plugged in, and Stream Rooms on the NVIDIA / AMD graphics card. See [Room settings](Room-Settings#on-a-laptop-or-a-weaker-pc). |

## OBS

| Problem | Try this |
|---|---|
| The capture is black | Double-click the source, **Capture Method**: **Windows 10 (1903 and up)**. |
| The control panel shows on stream | Press **F9** to give it its own window, or **F10** for a clean feed. |
| Messages show on stream | Untick **Show messages on the picture** (under **Messages ▸**). |

## Streaming together

| Problem | Try this |
|---|---|
| A guest can't join | Same **Password** (at least 8 characters) and the same Stream Rooms release on every PC. "The session is full" means three guests are in already. After five wrong passwords, wait a minute. With the Cloudflare tunnel, try **Join** again. Check **Listen on**. |
| A guest connects but nothing happens | Both of you must accept the popup (**Let them in** on the host, **Yes, join** on the guest) within two minutes. |

More on the [Streaming together](Streaming-Together#when-it-doesnt-work) page.

## Asking for help

Send these along when you ask:

1. What you did and what happened (a screenshot of the panel helps).
2. The last 10 messages (click the message line).
3. The log file: paste `%APPDATA%\Redot\app_userdata\Stream Rooms\logs` into the Explorer address bar and send `godot.log`.
4. Your Stream Rooms version (the release you downloaded) and Stream Core version.
