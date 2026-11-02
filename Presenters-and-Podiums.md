# Presenters and podiums

Rooms with podiums (the **Lecture Hall (Panel)**) can show up to four presenters: guests on camera, a vtuber, a PNGtuber page, someone from a [Together session](Streaming-Together), or a plain silhouette. Each podium can have a name tag above it and a picture on its front.

![The four podiums with name tags and podium pictures](images/sr-podiums.png)

All of it is on the **Presenters** tab.

![Presenters tab, with the podium picture's Advanced open](images/sr-tab-presenters.png)

## Picking who's on set

- **On set**: which podiums are used. They're numbered **1-4 from left to right as the audience sees them**.
- **Edit presenter**: which podium the settings below are for.

## What a podium shows

**Show** picks the picture. The tab then only shows the settings that matter for your choice.

| Show | What it is | Comes from |
|---|---|---|
| **Silhouette** | A plain silhouette. Add a chat name to make it a chatter. | Nothing needed |
| **Green screen** | A green panel, ready for keying in OBS | Nothing needed |
| **Camera** | A webcam | The sender page (pick the camera here) |
| **Tab / window** | A browser tab or a program window | The sender page |
| **Web page (transparent)** | A page such as a reactive PNGtuber, keyed out | The sender page |
| **NDI source** | Anything OBS sends over NDI | NDI (needs the NDI Runtime) |
| **Spout (this PC)** | VTube Studio and other Spout programs, with transparency | Spout |
| **Someone's avatar (Together)** | A person in your Together session, picked under **Whose avatar** | That person's sender page |

## Lighting and framing

| Setting | What it does |
|---|---|
| **Self-lit (light panel)** | The picture glows on its own instead of being lit by the room. |
| **Podium light** | The reading lamp on the podium, 0-300%. |
| **Zoom** | How big the picture is. |
| **Presenter up/down** | Moves the picture up or down to frame the face. |

## Chroma key (green screen)

For camera and tab pictures:

- **Chroma key** on or off, with the **key colour** to cut out.
- **Key similarity**: how close to the key colour a pixel must be to disappear.
- **Key smoothness**: softens the edge.
- **Spill removal**: takes the green glow off hair and shoulders.

Turn it off for NDI and Spout pictures that already have transparency. **Magenta (`#ff00ff`)** is often a safer key colour than green for colourful avatars.

## Name tags and podium pictures

- **Name tag**: a name shown above the picture, for example the presenter's channel name.
- **Podium picture**: a logo, avatar or badge on the front of the podium. **Browse...** picks a PNG, JPG, WebP or GIF (animated GIFs play), up to 3 MB. **Clear** removes it. Once a picture is chosen, its **Advanced ▸** holds **Picture size**, **Podium picture self-lit**, **Podium picture left/right** and **Podium picture up/down**. It sticks to the podium's real front, even a slanted one.

## Putting a chatter on a podium

**Chat name** takes one or more chat names, separated by commas (`kick:name` only matches on Kick). That chatter then sits on the podium instead of in the audience: things they throw come from the podium, and their messages pop up over it.

- **Chat-style silhouette** gives a silhouette podium their chat colour, profile picture and name.
- **Chat bubbles** shows their messages as speech bubbles over the podium.

Handy for a co-host who's in chat, or for a "guest of honour" from your community.

## Getting pictures onto the podiums

Camera, tab and web-page pictures come through the **sender page** (Source tab → **Open sender page**). It has a **Presenter feeds** row for each podium.

- **Cameras** start by themselves. The first time, the browser asks for camera permission: press **Allow cameras**.
- **Tabs / windows**: press that presenter's **Pick a tab or window** button and choose the tab or window.
- **Web pages (transparent)**, such as a reactive PNGtuber page:
  1. Press **1. Open page**. A small window opens with the page on the key colour.
  2. Press **2. Share it** and pick the tab called *Presenter N web page*.

Keep the sender page open while you stream.

## In a Together session

- What's on the podiums is shared with your guests (unless you untick **Presenters** under **Shared with guests**).
- A **Web page** or **Someone's avatar** podium shows for everyone.
- A podium showing **your own** camera, tab, NDI or Spout only exists on your PC, so guests see a silhouette there. To show a guest's camera to everyone, use **Someone's avatar (Together)** ([Streaming together](Streaming-Together#avatars-on-podiums-and-the-big-screen)).
- Chat can throw at presenters: `!tomato presenter2`, `!tomato podium2`.
