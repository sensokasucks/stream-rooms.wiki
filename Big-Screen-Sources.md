# Big screen sources

The **Source** tab decides what the big screen shows. It shows one source at a time.

![Source tab, showing the browser tab source](images/sr-tab-source.png)

**Big screen shows** picks the kind of source, and only that source's controls appear below it:

| Choice | Best for | Sound? | Needs |
|---|---|---|---|
| **Browser tab (sender page)** | YouTube, Twitch VODs, any website | Yes | Brave, Chrome or Edge |
| **NDI (OBS / NDI Tools)** | Anything OBS can show, with OBS doing the work | Yes | The free NDI Runtime and the DistroAV plugin in OBS |
| **Spout (programs on this PC)** | VTube Studio, OBS with Spout2, TouchDesigner, some games | No | The other program's Spout output |
| **File or URL** | A video file, or a YouTube link played inside Stream Rooms | Yes | The `tools` folder (comes with Stream Rooms) |
| **Someone's avatar (Streaming together)** | A guest's camera or avatar on the big screen | No | A Together session ([Streaming together](Streaming-Together#avatars-on-podiums-and-the-big-screen)) |

Picking a kind only changes which controls you see, not the screen. Press **Show** or **Play** in that section (or share a tab from the sender page) to put it up. The list follows whatever starts playing and remembers your last pick. Each source's help text and its "by itself" ticks are under its **Advanced ▸**.

**On the big screen now:** under the list always says what is really showing, whichever controls are open: for example *Browser tab, "YouTube - ..." (30 fps)*, *NDI, OBS (MAIN)* or *Nothing.* The **Big screen** dot in the [status strip](Control-Panel#the-status-strip) says the same in colour.

---

## A browser tab (recommended)

The sender page is a small web page that Stream Rooms serves on your own PC. It shares one browser tab, with its sound, into the game.

1. Click **Open sender page**. It opens `http://127.0.0.1:8765/` in your browser.
2. Click **Share a tab or window**, pick the tab (for example YouTube) and leave **Share tab audio** on.
3. The tab shows on the big screen within a second or two.

Keep the sender page open. It can sit behind other tabs, but don't minimise the whole browser window: browsers slow down hidden windows. **Stop sharing** ends it.

![The sender page](images/sr-sender-page.png)

### Everything on the sender page

| Part | What it does |
|---|---|
| **Quality** | 540p, 720p (default) or 1080p for the shared tab. Higher is sharper but heavier on the PC. |
| **FPS** | 24, 30 (default) or 60 frames per second. 30 is plenty for most videos. |
| **Send tab audio to the game** | Sends the tab's sound to Stream Rooms, which plays it in the room. |
| **Start webcam** | Your webcam shows on the room's picture frame, or as a corner overlay in rooms without one. |
| **Presenter feeds** | One row per podium for cameras, tabs and web pages ([Presenters and podiums](Presenters-and-Podiums#getting-pictures-onto-the-podiums)). |
| **My avatar** | In a Together session, captures the avatar you picked and sends it to the others ([Streaming together](Streaming-Together#avatars-on-podiums-and-the-big-screen)). |
| **Watch the host's live feed** | For Together guests: shows the host's shared tab on your big screen. |
| **Streaming together** status | When you host, says your guests get your shared tab too. |

### No double sound

The sender page asks the browser to silence the shared tab and sends its sound to the game instead, so you hear it once, from the room. If the browser can't, both the sender page and the Source tab warn you; then mute the tab yourself (right-click the tab, **Mute site**).

### Only your sender page can use the big screen

Each time Stream Rooms starts it makes a new secret key and writes it into the sender page, and it only takes pictures and sound from a page with that key. Another website open in your browser can't put its own picture on your big screen. Nothing changes for you: open the page with **Open sender page** (or your bookmark) as usual. A sender page left open while you restart Stream Rooms picks up the new key by itself.

---

## A video file or YouTube link

![Source tab, File or URL](images/sr-tab-source-file.png)

1. Pick **File or URL** in **Big screen shows**.
2. Type a file path or paste a web link, or click **Browse...** to pick a file.
3. Click **Play**.

Links, and files that aren't already `.ogv`, are converted first with **yt-dlp** and **ffmpeg** from the `tools` folder, at the height picked next to **Loop** (720p by default). **Pause / resume**, **Stop** and **Loop** control playback.

While a video downloads or converts, a line under the controls says so with a running clock ("Downloading... 1:12", "Converting... 0:40"), then "Ready". If it fails, the line says why in plain words (for example that yt-dlp may be out of date, or the video is private or age-restricted) with a **Try again** button. What yt-dlp and ffmpeg printed is under **Details ▸**, for when you ask for help. Nothing about it shows on stream.

Limits that keep your PC safe: downloads stop at **2 GB** or **4 hours** per video, so a link can't fill your disk. Closing the app during a download stops it straight away.

> **yt-dlp out of date?** YouTube changes often. Right-click `tools\get_tools.ps1` in the Stream Rooms folder and pick **Run with PowerShell**: it downloads fresh copies of ffmpeg, yt-dlp and cloudflared. Then press **Try again**.

In a Together session, a **web link** the host plays is watched by everyone in sync ([Streaming together](Streaming-Together#watching-a-video-together)). A file on the host's PC only shows for the host.

---

## NDI (OBS / NDI Tools)

NDI is lighter on the PC than the sender page, because OBS does the work of encoding the picture.

1. In OBS, install the **DistroAV** plugin and turn on its NDI output (or add an NDI filter to one source).
2. In Stream Rooms, pick **NDI (OBS / NDI Tools)** in **Big screen shows**.
3. Choose the source and click **Show**. **Stop** lets go.

The status line right under the picker says what's going on (plugin missing, no sources found, what's showing).

![NDI with its Advanced settings open](images/sr-tab-source-ndi-adv.png)

Under **Advanced ▸**:

- **Sound buffer** (500 ms by default) rides out network hiccups but puts the sound that far behind. Lower it if lip-sync matters more than smoothness.
- **Reconnect to the last source by itself** brings it back when OBS starts after Stream Rooms.

NDI needs the free **NDI Runtime** from [ndi.video](https://ndi.video). Without it, the status line says the plugin isn't loaded, and everything else still works.

---

## Spout (programs on this PC)

Spout shows another program's picture straight from the graphics card: no delay, no blur, and with transparency. It works with VTube Studio, OBS with the Spout2 plugin, TouchDesigner and some games.

1. Turn on Spout output in the other program.
2. Pick **Spout (programs on this PC)** in **Big screen shows**.
3. Choose the sender and click **Show**.

The status line under the picker says what's showing. **Spout carries no sound.** **Show the last sender again by itself** (under **Advanced ▸**) brings it back when the program restarts.

---

## Lip-sync

The picture takes a longer path than the sound, so Stream Rooms holds the sound back **150 ms** by default. If they're still out of step, change **Audio delay** or **Video delay** under the Sound tab's **Advanced ▸**:

- the sound comes **before** the mouth moves → raise **Audio delay**,
- the sound comes **after** → raise **Video delay**.

Change a little at a time and watch someone talking.

## Your webcam

**Start webcam** on the sender page puts your webcam on the room's picture frame, or as a corner overlay in rooms without one (the Studio). **Show webcam in the room (off = corner overlay)** on the [React tab](React-and-Sound) switches between the two.
