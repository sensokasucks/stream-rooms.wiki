# The control panel

The control panel is where every Stream Rooms setting lives. It sits over the room in the top-left corner. **Tab** shows or hides it; **F9** moves it into its own window so it never shows on stream.

![The control panel over the room](images/sr-panel-over-room.png)

Its tabs, left to right:

| Tab | What it's for | Page |
|---|---|---|
| **Source** | What the big screen shows | [Big screen sources](Big-Screen-Sources) |
| **Room** | Room, house lights, curtain, cameras, screen light, performance | [Room settings](Room-Settings) |
| **React** | Pause to react, focus view, clean feed, auto-duck | [React and Sound](React-and-Sound) |
| **Sound** | Volume, room ambience, acoustics, lip-sync | [React and Sound](React-and-Sound#the-sound-tab) |
| **Chat** | Connecting to Stream Core, the chat windows, the chat box on the picture | [Chat windows](Chat-Windows) |
| **Audience** | Seats, bubbles, chatter pictures, the crowd | [The audience](Audience) |
| **Seating** | Which platform sits where | [Seating by platform](Seating-by-Platform) |
| **Games** | Chat reactions, flashing lights, chat games boards | [Chat reactions and games](Chat-Reactions-and-Games) |
| **Presenters** | Podiums, name tags, podium pictures | [Presenters and podiums](Presenters-and-Podiums) |
| **Together** | Streaming with other streamers | [Streaming together](Streaming-Together) |

Every tab scrolls.

## The status strip

Above the tabs, on every tab, three coloured dots tell you at a glance whether things are working:

| Dot | Green | Amber | Red | Grey |
|---|---|---|---|---|
| **Core** | Stream Core is connected | | **Core not connected**: chat, bubbles and reactions stop | **Core off** (the Chat tab's **Connect** is unticked) |
| **Big screen** | Something is showing (**Big screen: tab**, **video**, **NDI**, **Spout**) | **Big screen empty** | **Big screen: tab stopped** (the browser tab stopped sending) | |
| **Together** | **Hosting** (with the number of guests) or **Joined** | Someone is waiting to join, or you are **Joining...** | **Together: problem** | **Together off** |

Click a dot to jump to its tab (Chat, Source or Together).

## The message line

The line at the bottom of the panel shows the latest message, for example "Address copied" or why a video didn't load. Problems are red and say what's wrong in words. Click it (or **Messages ▸**) to see the last 10 with their times. When Stream Core drops, or the browser tab stops sharing, a message says so.

Messages don't show on the room picture, because that's the window OBS captures. If you'd like them there anyway, tick **Show messages on the picture** under **Messages ▸**: each message then also shows for a few seconds at the bottom of the picture. Clean feed (**F10**) hides them either way.

## Things that work everywhere in the panel

- **Help on every control.** Hover over any control for a tooltip. The **yellow ?** beside it shows the same help as a line of text under the control, which is easier to read and works with the keyboard.
- **Exact numbers.** Click the number next to a slider (for example *75%*), type a value and press **Enter**.
- **Own window (F9)**, at the bottom, moves the panel into a separate window. Put it on your second monitor; then a window capture in OBS never shows it. It remembers where you left it.
- **Panel size**, at the bottom, makes everything 75% to 200% as big. **Ctrl+=** and **Ctrl+-** do the same.
- **Advanced ▸.** Each tab shows the controls you use while streaming. The set-up-once settings sit under an **Advanced ▸** button, closed until you click it (it then reads **Advanced ▾**). What you open stays open next time. The Room, React, Sound, Audience and Together tabs each have one, and so does each chat window, each big screen source and each podium picture.
- **Asks first.** Things a misclick can't undo ask before they happen: **Empty all seats**, a seating preset that would replace a plan you made by hand, and **Leave / stop hosting** while guests are in. The question opens as its own small window, so it never shows on stream.
- **Settings save by themselves.** There's no Save button. If the app crashes in the middle of a save, the next start uses the copy from the save before.

## Where settings are kept

Stream Rooms keeps its settings, downloaded pictures and logs in `%APPDATA%\Redot\app_userdata\Stream Rooms` (paste that into the Windows Explorer address bar to open it). The program folder holds no settings, which is why [updating](Home#updating-to-a-newer-version) never loses them.

| In that folder | What it is |
|---|---|
| `logs\godot.log` | What the app did last time. Useful when asking for help. |
| `silhouettes\` | Silhouette pictures, including the ones Stream Core's **Audience looks** page sends. |
| `settings.cfg` | Every panel setting, saved as you change it. |
