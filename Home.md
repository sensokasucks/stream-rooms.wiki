# Stream Rooms: install it and get it running

Stream Rooms puts your stream in a 3D room. A big screen shows the video you're watching, the screen lights up the room, and your chatters sit in the seats as an audience with speech bubbles. You capture the Stream Rooms window in OBS and stream it.

This page takes you from nothing to Stream Rooms on your stream, one small step at a time. It's written for people who aren't comfortable with computers, so every step is a click or a double-click. **It takes about 10 minutes, once.** After that, starting it is one double-click.

*For Stream Rooms 2026.11.1 (released 2 November 2026).*

![The Home Theater with chat in the seats](images/sr-room-theater.png)

> **Already installed?** Jump to [Every time you stream](#every-time-you-stream), or pick a feature from the menu on the right. [Feature guide](#feature-guide) at the bottom of this page lists them all.

---

## Before you start

You need:

- **A Windows PC (64-bit)** with a graphics card that can run games. A modest one is fine: the settings can be turned down for slower PCs (see [Room settings](Room-Settings#performance-this-pc)).
- **Brave, Chrome or Edge** as a web browser. Stream Rooms uses it to show a browser tab on its big screen. Firefox can't share a tab's sound, so it won't do for this.
- **OBS** (or XSplit) to put Stream Rooms on your stream.
- **Stream Core** if you want your chat in the room: the audience, speech bubbles, tomatoes and chat games. It's optional. Without it Stream Rooms still works, just without chat. Stream Core has its own install guide on [the Stream Core wiki](https://github.com/sensokasucks/flavr-leftovers/wiki).

> **Version 2026.11.1 and Stream Core:** the look of the audience (bubble colours, silhouettes) is now set in Stream Core's dashboard, on its **Audience looks** page. That page needs **Stream Core 2026.11.1 or newer**. With an older Stream Core, chat still works and the audience keeps the look it had.

You don't need to install anything else. Stream Rooms comes as a ready-made folder.

> **Tip: pick one home for your stream tools.** This guide uses a folder called `C:\StreamTools`. Putting Stream Rooms, Stream Core and your other tools side by side there makes them easy to find later. Avoid `Program Files` and OneDrive folders.

---

## Step 1: Download Stream Rooms

1. Go to **[github.com/sensokasucks/stream-rooms/releases](https://github.com/sensokasucks/stream-rooms/releases)**.
2. The newest version is at the top, with a green **Latest** label next to it. Scroll down to its **Assets** list.
3. Click **StreamRooms_2026.11.1_win64.zip** (the `.zip` whose name starts with `StreamRooms`) to download it. It's about 150 MB.

Ignore the two files called **Source code**: those are for programmers.

> **Can't see any Assets?** Click the small **Assets** heading to open the list.

## Step 2: Unzip it

1. Open your **Downloads** folder.
2. Right-click the zip file you just downloaded and choose **Extract All...**
3. Where it asks for a folder, type `C:\StreamTools\StreamRooms` and click **Extract**.
4. Open that folder. You should see **StreamRooms.exe**, a **tools** folder, and a couple of files whose names start with **Start**.

Keep everything in this folder together: StreamRooms.exe needs the files next to it. If you want it on your Desktop, right-click **StreamRooms.exe**, choose **Show more options** (Windows 11), then **Send to → Desktop (create shortcut)**.

> **Don't run it from inside the zip.** If you double-click the zip instead of extracting it, Windows only shows a preview, and Stream Rooms won't start properly from there. Always use **Extract All** first.

## Step 3: Start it the first time

1. If you use Stream Core, start that first (double-click **START Stream Core.bat**). Stream Rooms connects to it by itself.
2. Double-click **StreamRooms.exe**.

> **"Windows protected your PC"?** Windows warns about programs it doesn't know yet. Click **More info**, then **Run anyway**. You only see this the first time.

> **The first start is slow.** The screen may stay black or still for a minute while your PC prepares its graphics. That only happens the first time (and after an update). Give it a moment.

When it's ready, you see a room, with the **control panel** in the top-left corner.

![Stream Rooms with the control panel open](images/sr-panel-over-room.png)

**Handy keys:** **Tab** shows or hides the control panel. **F11** switches fullscreen. **PgUp / PgDn** change the room. **1** to **9** jump between camera spots. All the keys are on the [Hotkeys](Hotkeys) page.

## Step 4: Put a video on the big screen

The big screen shows a tab from your web browser (for example a YouTube video), with its sound.

1. In the control panel, click the **Source** tab.
2. Click **Open sender page**. A page called **Stream Rooms sender** opens in your browser.
3. On that page, click the orange **Share a tab or window** button.
4. Your browser asks what to share. Pick the tab with your video, make sure **Share tab audio** is switched on, and click **Share**.
5. Within a second or two, the video appears on the big screen in the room.

![The sender page. It says "Connected to the game" when Stream Rooms is running.](images/sr-sender-page.png)

Keep the sender page open while you stream. It can sit behind other tabs, but don't minimise the whole browser window.

> **The sender page opened in Firefox?** Copy its address (`http://127.0.0.1:8765/`), open Brave, Chrome or Edge, and paste it there instead.

> **Hearing the video twice?** Mute the video's tab in your browser (right-click the tab, **Mute site**). Stream Rooms plays the sound itself.

Other things the big screen can show (a video file, a YouTube link, OBS through NDI, VTube Studio through Spout) are on the [Big screen sources](Big-Screen-Sources) page.

## Step 5: Connect your chat (if you use Stream Core)

1. In the control panel, click the **Chat** tab.
2. Make sure **Connect** is ticked. Next to it, it should say **Connected to Stream Core.** The **Core** dot in the strip above the tabs turns green.
3. Click **Test chat** to see made-up chatters take seats and talk. That's how you know it works.

![The Chat tab. Connect is at the top, next to the address of Stream Core.](images/sr-tab-chat.png)

> **It says "Not connected"?** Check that Stream Core's black window is open, that **Core address** says `ws://127.0.0.1:3850/ws`, and click **Retry now**.

## Step 6: Add Stream Rooms to OBS

1. In OBS, under **Sources**, click the **+** button and choose **Window Capture**.
2. Name it "Stream Rooms" and click **OK**.
3. In **Window**, pick the one that says **[StreamRooms.exe]: Stream Rooms**, and click **OK**.
4. Right-click the source in OBS, choose **Transform → Fit to screen**.

Now hide the control panel from your viewers: click on the Stream Rooms window and press **F9**. The control panel moves into its own separate window, which OBS doesn't capture. Put it on your second monitor if you have one. Press **F9** again to bring it back. (Or press **F10** for a "clean feed" that hides all buttons.)

> **The capture is black in OBS?** Double-click the source and change **Capture Method** to **Windows 10 (1903 and up)**.

> **XSplit:** add a **Screen Capture** source and pick the Stream Rooms window.

You're done. Your stream now shows the room.

---

## Every time you stream

1. Start **Stream Core** first (if you use it). On YouTube, paste today's live link on Core's **Live controls** page.
2. Double-click **StreamRooms.exe**.
3. In the **Source** tab, click **Open sender page** and share your video tab.
4. Check the **Core** and **Big screen** dots above the tabs are green.
5. Start OBS.

Your settings (room, camera spots, chat windows) are remembered from last time. To close Stream Rooms, just close its window.

> **A nice way to go live:** close the stage curtain with **B** and type a sign ("Starting soon"), start OBS, then press **Shift+B** for the big reveal. More on the [Room settings](Room-Settings#stage-curtain) page.

## Optional extras

- **Watching together:** the **Together** tab lets up to four streamers share one room. Everyone must have the same version of Stream Rooms: when one of you updates, all of you update. See [Streaming together](Streaming-Together).
- **Playing a video file or YouTube link directly:** in the **Source** tab, pick **File or URL** under **Big screen shows**, paste the link and click **Play**. This uses the helper programs in the `tools` folder, which come included, so leave that folder where it is.
- **NDI (from OBS)** needs the free **NDI Runtime** from [ndi.video](https://ndi.video). Skip it unless you know you want it.
- **Presenters on podiums** (guests on camera, a vtuber, a PNGtuber): see [Presenters and podiums](Presenters-and-Podiums).

## Updating to a newer version

Your settings are stored separately from the program, so updating never loses them.

1. Close Stream Rooms.
2. Download the new zip ([Step 1](#step-1-download-stream-rooms)).
3. Extract it into a **new** folder, for example `C:\StreamTools\StreamRooms-new`. Don't extract on top of the old one.
4. Start the new **StreamRooms.exe**. The first start is slow again while your PC prepares its graphics.
5. Once it works, delete the old folder and rename the new one to `StreamRooms`.

Read the release notes on the Releases page before you update: they say when Stream Core needs updating too. **2026.11.1 needs Stream Core 2026.11.1** for the Audience looks page.

If you stream together with others, remind them to update too: different versions can't join each other.

## If something goes wrong

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| A black or frozen window on first start | Wait a minute: the first start prepares the graphics. If it still doesn't start, update your graphics card driver (NVIDIA, AMD or Intel's website) and restart the PC. |
| It closes straight away, or you don't know what it's doing | Double-click **Start with details.bat** in the Stream Rooms folder. A black window shows what the game is doing. Send a photo of the last lines to whoever helps you. |
| It froze when the microphone started | Close it and use **Start without microphone.bat** instead. (The next normal start also turns that feature off by itself.) |
| The big screen stays empty | Keep the sender page open and don't minimise the browser. The sender page should say **Connected to the game**. Use Brave, Chrome or Edge. |
| No chat or audience | Start Stream Core first. In the Chat tab, **Connect** ticked, then **Retry now**. |
| Choppy or slow | Room tab, open **Advanced ▸**, then set **Graphics quality** to Medium or Low, and **Frame rate cap** to 60 or 30. |
| Sound and video out of step | Sound tab, **Advanced ▸**: change **Audio delay** or **Video delay** a little at a time. |
| A friend can't join you in Together | You must both have the same version and type the same password (at least 8 characters). |

More fixes are on the [Troubleshooting](Troubleshooting) page.

Stream Rooms only listens on your own PC (`127.0.0.1`) unless you host a Together session. Its settings and log files are in `%APPDATA%\Redot\app_userdata\Stream Rooms`.

---

## Feature guide

Each page goes into one part of Stream Rooms in depth.

**Using Stream Rooms**

- [The rooms](Rooms): the seven rooms and what's special about each.
- [Hotkeys](Hotkeys): every key.
- [The control panel](Control-Panel): the status strip, the message line, Advanced folds, panel size.
- [Big screen sources](Big-Screen-Sources): a browser tab, a video file or YouTube link, NDI, Spout, lip-sync.
- [Room settings](Room-Settings): room, house lights, stage curtain, cameras, screen light, performance.
- [React and Sound](React-and-Sound): pause to react, focus view, auto-duck, volume and acoustics.

**Chat in the room** (needs Stream Core)

- [Chat windows](Chat-Windows): the four chat windows and the chat box on the picture.
- [The audience](Audience): seats, speech bubbles, chatter pictures, busy chat, the filler crowd.
- [Audience looks](Audience-Looks): bubble colours and silhouettes, set in Stream Core.
- [Seating by platform](Seating-by-Platform): keep Kick, Twitch and YouTube chatters apart.
- [Chat reactions and games](Chat-Reactions-and-Games): tomatoes, effects, flashing lights, chat games boards.
- [Using Stream Rooms with Stream Core](Using-with-Stream-Core): everything the two do together.

**Shows with more people**

- [Presenters and podiums](Presenters-and-Podiums): up to four presenters, name tags, podium pictures.
- [Streaming together](Streaming-Together): up to four streamers in one room.

**Help**

- [Accessibility](Accessibility)
- [Troubleshooting](Troubleshooting)
- [Quick reference](Quick-Reference)
- [Building your own room](Room-Building-Guide) (Blender to Stream Rooms)
