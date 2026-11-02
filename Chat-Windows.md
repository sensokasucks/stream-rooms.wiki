# Chat windows

Your chat shows in the room on tall chat windows beside the big screen, and, in the Lecture Hall (Panel), on a chat screen and a reply screen. Everything here needs [Stream Core](Using-with-Stream-Core), which reads your Kick, Twitch and YouTube chat.

![Chat tab: one line per chat window](images/sr-tab-chat.png)

## Connecting to Stream Core

At the top of the **Chat** tab:

- **Connect**: tick it to connect to Stream Core. The line next to it says **Connected to Stream Core.** or what it's waiting for.
- **Retry now**: try again straight away instead of waiting.
- **Core address**: `ws://127.0.0.1:3850/ws` unless you moved Stream Core to another port or PC.
- **Test chat**: made-up chatters talk, take seats and now and then send a paid or highlighted message, so you can try everything without going live.

If Stream Core starts after Stream Rooms, or restarts, Stream Rooms connects again by itself. The **Core** dot in the [status strip](Control-Panel#the-status-strip) is green while connected.

## Settings for every window

Under **Chat windows**, three settings apply to all of them:

- **Pictures in chat windows**: chatters' profile pictures next to their names. (The Audience tab's **Chatter pictures (everywhere)** turns pictures off everywhere, chat windows included.)
- **Hide !commands**: leaves `!tomato` and the like out of the windows.
- **Keep each reply**: how long a Stream Core reply stays up, in seconds. 0 = until newer ones push it off.

## The four windows

Twitch asks for its chat to be kept apart from other platforms' chat, so every chat window picks its own platforms.

| Window | Where | Default |
|---|---|---|
| **Left of the screen** | A tall window left of the main screen, in every room | Twitch |
| **Right of the screen** | A tall window right of the main screen, in every room | Kick, YouTube and other |
| **Under the screen (C)** | The chat screen, Lecture Hall (Panel) | |
| **Above the screen (R)** | The reply screen for Stream Core's answers and the chat games boards, Lecture Hall (Panel) | Stream Core replies |

Each window is one line in the Chat tab:

- the **tick with its name** shows or hides it,
- the **platform ticks** (**Kick**, **Twitch**, **YouTube**, **Other**) pick what it shows. Tick one platform to give it a window of its own, or several to mix them. None ticked = no chat in that window. A warning shows (under Advanced) when Twitch is mixed with others,
- a small **⚠** appears when its text would be too small to read on a 1080p stream. Click it to open that window's settings, where **Make readable** is,
- **Advanced ▸** opens the rest of that window's settings.

![Chat tab with every window's Advanced open](images/sr-tab-chat-adv.png)

### A window's Advanced settings

| Setting | What it does |
|---|---|
| **Stream Core replies** | *Off*, *Always*, or *When there's no reply screen*: whether Core's answers to commands ("@quietfox: you have 175 points") show in this window. |
| **Replies to** | *Every platform's chatters* or *Only this window's platforms*. |
| **Header** | A title line at the top. Leave it empty to name it after what it shows ("Twitch chat"). |
| **Text size** | With the readability warning, and **Make readable**, which sets the size it suggests for a 1080p stream from the camera you're on. |
| **Background** | How dark the window behind the text is. |
| **Text outline** | An outline around letters, easier to read over a busy picture. |
| **Columns** | More than one column of messages. |
| **Width**, **Height**, **Gap to screen**, **Up / down** | Size and position (side windows only). |

## What a message looks like

- **Names** in the chatter's colour, with their profile picture when pictures are on.
- **Emotes** as pictures: Twitch, BetterTTV, FrankerFaceZ, 7TV, Kick and emoji. Animated emotes move (turn that off with **Animated emotes** on the Audience tab).
- **Replies**: a message sent with Kick's or Twitch's reply button shows a small "↩ replying to *Name*: what they said" line under the name, in the chat windows and in the speech bubble. YouTube live chat has no reply button, so its messages normally have no reply line.
- **Paid and highlighted messages** get a coloured box: gold for Super Chats, Kicks and Bits, purple for Twitch messages highlighted with channel points. **Colour paid and highlighted messages** on the Audience tab turns this on or off.
- **Red-flagged chatters** (set in Stream Core) leave the windows: their lines disappear and nothing more from them arrives.

![A reply in a speech bubble (left) and in the right-hand chat window](images/sr-chat-reply.png)

## Chat box on the picture

A chat box in a corner of the picture itself, like the chat games boards. It isn't part of the room, so it shows from every camera, in focus view and in clean feed: it's part of the show.

| Setting | What it does |
|---|---|
| **Chat box** | *Never* (default) turns it off. *Always* keeps it up. *Auto (when no chat window shows chat)* puts it up only while no window in the room shows chat, for example in the Studio, or with the side windows off. |
| **Shows** | Platform ticks, the same as a chat window's. |
| **Corner** (Advanced) | Bottom left by default; *Top right (shares it with the boards)*. |
| **Box width**, **Box height** (Advanced) | Shares of the picture. |
| Replies, header, text size, background, outline, columns (Advanced) | The same as a chat window's. |

## Chat games boards

Polls, predictions, the hype meter and the other boards go on the reply screen when the room has one, and on any chat window that shows Stream Core replies. Otherwise they show in the top-right corner. Their settings are on the Games tab: see [Chat reactions and games](Chat-Reactions-and-Games#chat-games-boards).
