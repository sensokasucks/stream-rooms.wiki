# Streaming together

Up to four streamers share one room: a **host** who runs the show and up to three **guests**. Everyone runs their own Stream Rooms, flies their own camera and streams their own view from their own OBS. Only small messages travel between the PCs, so it needs almost no bandwidth, unless you share video ([below](#the-hosts-live-tab)).

It's all on the **Together** tab.

![The Together tab while hosting, with one guest](images/sr-tab-together-host.png)

> **Everyone needs the same version.** Host and guests must all run the same Stream Rooms release. A different version is turned away with "Different Stream Rooms versions". When one of you updates, all of you update.

---

## Connecting

### 1. Pick how to connect

Nobody has to open ports on their router. Pick one in **Listen on**:

| Choice | How it works | Good for |
|---|---|---|
| **Cloudflare tunnel (hide my address)** | Hosting gets a one-off `something.trycloudflare.com` address. Nobody sees anybody's real address. | Most people. The address is new each session, and a brand-new tunnel sometimes needs a second try from a guest. |
| **Tailscale (else this PC only)** | Everyone joins the host's free [Tailscale](https://tailscale.com) network first. | Friends who stream together often. |
| **Any network** | Also lets PCs on your home network in. | Two PCs in the same house. |
| **This PC only** | Only this PC. | Testing two copies side by side. |

The Cloudflare tunnel uses `cloudflared.exe` from the `tools` folder, which comes with Stream Rooms.

### 2. Name and password

Everyone types **Your name** and the same **Password**. The host picks the password; it must be **at least 8 characters**. (A shorter password saved before this rule still works, but the tab asks you to pick a longer one before the next session.)

### 3. Host and join

1. The host clicks **Host a session**, then **Copy address**, and sends the address to the guests in a private message (Discord, for example). Never show it on stream.
2. Each guest pastes it into **Host address** and clicks **Join**.

### 4. Both of you confirm

Once the password checks out, two popups appear at the same time:

- **The host** sees: "Someone calling themselves "*Name*" wants to join your session. They know the password, but anyone can type any name: if you're not sure it's them, ask them first (for example on Discord). Let them in? Nothing is shared until you do." with **Let them in** and **Decline**.
- **The guest** sees: "You're connected to *Host name*. Is that who you meant to join?" with **Yes, join** and **No, leave**.

![The host's popup](images/sr-join-popup-host.png)

![The guest's popup](images/sr-join-popup-guest.png)

The names are what each person typed in **Your name**, so check them before you say yes. Both popups open as their own small window, so a name never shows on stream.

Nothing is shared and nothing syncs until both of you have said yes. Until then the guest waits in line, and the status line on both sides says what it's waiting for. If either of you declines or leaves, or nobody answers within two minutes, the connection closes with a message saying why.

**Leave / stop hosting** ends your part. While you host with guests in, it asks "Stop hosting?" first.

### Limits that protect the host

- At most **three guests**. A fourth is told "The session is full".
- After **five wrong passwords** from one place, joining from there pauses for a minute. Through the Cloudflare tunnel everyone counts as one place, so a real guest may have to wait that minute too.
- Pictures sent over the session (podium pictures, chatter pictures) larger than 4096 pixels either way are refused.
- **Nothing leaks on stream**: the address is never shown on screen (only dots), and the password never leaves your PC (only a scrambled check of it is sent).

---

## What's shared

- The **room**, the **stage curtain** and its look, and the **house lights**.
- **Presenters**: who's on set, what they show, name tags and podium pictures. A web page or **Someone's avatar** podium shows for everyone. A podium showing the host's own camera, tab, NDI or Spout only exists on the host's PC, so guests see a silhouette there.
- **Chat reactions** from every channel play for everyone.

Each person keeps their own camera, graphics settings, sound, chat windows and Stream Core.

**Shared with guests** (host only): untick **Room**, **Curtain and house lights** or **Presenters** to let every PC keep its own. Tick it again and the guests get the host's state back.

## Host and guests

- Guests can't change shared things; those controls are greyed out.
- The host can tick **Co-host** next to a guest to let them change the room, curtain and presenters too, or click **Remove**.
- **Show the others' cameras** shows a small floating camera in the room with each person's name, so you can see where everyone is looking.
- Every guest draws the whole room while streaming. When a guest joins on High or Custom graphics, the tab offers **Use Medium** (or **No thanks**).

![A guest's Together tab](images/sr-tab-together-guest.png)

![The same room on the guest's PC, from their own camera](images/sr-together-guest-view.png)

## One audience for everyone's chat

With **One audience for everyone's chat** ticked (host), every streamer's viewers sit in the same audience, and every stream shows the same people in the same seats with the same bubbles. The guests' Stream Rooms send their chat to the host, and the host's seating settings decide who sits where.

**Each streamer's viewers sit together** gives each streamer's viewers their own part of the room: halves for two streamers, quarters for three or four. Each guest's own chat windows still show only their own chat.

## Watching a video together

When the host plays a **web link** in **File or URL** ([Big screen sources](Big-Screen-Sources#a-video-file-or-youtube-link)), everyone watches it in sync:

- every PC downloads it itself (each needs the `tools` folder),
- everyone waits on the first frame, and the host starts them all at once,
- the host's pause, jumps and Stop reach everyone.

A video **file** on the host's PC can't reach the guests, so only the host sees it.

## The host's live tab

With **Send my shared tab to the guests** ticked (host), the tab shared in the host's sender page also goes to the guests' big screens, with its sound, through VDO.Ninja, straight from browser to browser (about 0.2 to 1 second behind).

Guests open their own sender page (the **Open sender page** button on the Together tab) and click **Watch the host's live feed**.

**Relay the live feed (hide addresses)** sends it through VDO.Ninja's relay servers instead, so the browsers don't see each other's addresses.

## Avatars on podiums and the big screen

Each person picks **My avatar** on their own Together tab:

- **Off**,
- **Camera** (and which camera),
- **Tab / window**,
- **Web page (transparent)** (and its address, for example a reactive PNGtuber page).

Their sender page captures it in its **My avatar** row and sends it to everyone in the session through VDO.Ninja. A camera starts by itself; a tab or web page needs a click in the sender page.

The host decides where avatars show, and every PC follows:

- **On a podium**: Presenters tab, set a podium's **Show** to **Someone's avatar (Together)** and pick the person under **Whose avatar** (anyone in the session, the host included). Chroma key and the other picture settings work as usual.
- **On the big screen**: Source tab, set **Big screen shows** to **Someone's avatar (Streaming together)** and pick the person under **Whose avatar**. Their avatar takes the big screen on every PC. It travels at the **Avatars** quality, so pick 720p there for this. **(nobody)**, or another source, goes back to the host's own.

![Source tab: someone's avatar on the big screen](images/sr-tab-source-peer.png)

![Presenters tab: podium 2 shows Mia's avatar](images/sr-presenters-avatar.png)

Your own avatar shows on your PC straight from your sender page (nothing travels). If the person isn't in the session right now, their podium waits until they join. NDI and Spout can't travel this way (they live in the game, not the browser); send those into OBS, and from there into a web page, for example a VDO.Ninja link.

![Podiums 1 and 2 waiting for Sen's and Mia's avatars, with Mia's floating camera in the hall](images/sr-together-podiums.png)

## Quality

Under the Together tab's **Advanced ▸**. The host picks the quality for everyone. Everything is sent once per viewer, so lower it on a slow upload.

![The Together tab's Quality block](images/sr-tab-together-quality.png)

| Setting | Choices | Rough upload per viewer |
|---|---|---|
| **Big screen to guests** | 480p, 540p, 720p, 1080p | 720p: 3-6 Mbps; 540p: about 2 Mbps |
| **Big screen frame rate** / **bitrate** | 15/30/60 fps; 500-10000 kbps | |
| **Avatars** | 240p, 360p, 480p, 720p | 480p: 0.5-1 Mbps; 240p: 0.2-0.4 Mbps |
| **Avatar frame rate** / **bitrate** | 15/20/30 fps; 100-3000 kbps | |

Changes apply while you're live. With three guests, multiply the upload by three.

## When it doesn't work

| Problem | Try this |
|---|---|
| "Different Stream Rooms versions" | Everyone updates to the same release. The message may show the same number on both sides; update both anyway. |
| Wrong password | Same password, at least 8 characters, typed exactly. After five tries, wait a minute. |
| "The session is full" | Three guests are in already. |
| Connects but nothing happens | Both of you must accept the popup (**Let them in** on the host, **Yes, join** on the guest) within two minutes. |
| Cloudflare tunnel won't connect | Try **Join** again: a brand-new tunnel sometimes needs a second try. |
| The host's tab doesn't show for guests | Host: **Send my shared tab to the guests** ticked. Guest: sender page open, **Watch the host's live feed** pressed. |
| A guest's PC struggles | **Use Medium** when offered, or lower **Graphics quality** on the guest's Room tab. |

> **A note on copyright:** when several channels watch the same video together, each one is broadcasting it. Only share videos you're allowed to stream.
