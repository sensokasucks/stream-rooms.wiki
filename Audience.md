# The audience

When chat comes in from [Stream Core](Using-with-Stream-Core), everyone who chats gets a seat in the room: a head-and-shoulders silhouette in their colour, with their name, and a speech bubble when they talk. Kick, Twitch and YouTube chatters' profile pictures fill the head. Emotes (Twitch, BetterTTV, FrankerFaceZ, 7TV, Kick, emoji) show in the bubbles, and animated ones move.

How the bubbles and silhouettes **look** (colours, shapes, your own silhouette pictures, a look for mods or subs) is set in Stream Core's dashboard: see [Audience looks](Audience-Looks). Everything else about the audience is on the **Audience** tab.

![Audience tab](images/sr-tab-audience.png)

## While you're live

| Control | What it does |
|---|---|
| **Show audience** | Seats chatters, and says how many seats are taken ("12 / 80 seats taken"). |
| **Test chat** | Fills seats with made-up chatters. Now and then one sends a paid or highlighted message, so you can see the colours. |
| **Empty all seats** | Everyone leaves their seat. It asks first. They sit down again when they next chat. |
| **New chatters sit** | *Anywhere (random)*, *Front row first, from the middle*, or *Front row first, random seat in the row*. |
| **Bubble size** | How big the speech bubbles are. |
| **Audience looks in Stream Core...** | Opens Stream Core's Audience looks page in your browser. |
| **Name tags** | Names under the silhouettes on or off. |
| **Chatter pictures (everywhere)** | Profile pictures in the heads. Off here turns them off everywhere, the chat windows included. |

### Bubbles show (busy chat)

For a very busy chat, pick which messages get a speech bubble. Tick any mix of:

- **Text messages**: ordinary messages with words in them,
- **Emote-only**: messages that are nothing but emotes,
- **Paid**: Super Chats, Kicks and Bits,
- **Highlighted**: Twitch highlighted messages and gigantified emotes,
- **Replies**: messages that answer someone.

Untick **Animated emotes** to show every emote as a still picture, which is lighter on the PC. A chatter whose message gets no bubble still sits down, and the chat windows always show every message.

Two buttons set it in one click:

- **Busy chat: paid and highlighted**: only those two, with still emotes. Use it when a raid hits.
- **Show everything**: every box ticked again.

### Hiding someone's picture

**Hide pictures of** lists names whose picture is never shown, one per line. A name matches the display name or the login; write `kick:name` (or `twitch:` / `youtube:`) for one platform only.

Mid-stream it's quicker to press **Hide a picture...** under it: it lists the people seated now, newest first, and adds the one you pick.

This is the same list as Stream Core's **Never show a picture for**: names you add here are added there too, so Core's chat overlay hides them as well. To show someone again, take the name off in **both** places, or it comes back the next time Stream Rooms connects.

## Advanced settings

Under **Advanced ▸** on the Audience tab:

| Setting | What it does |
|---|---|
| **Idle timeout** | Minutes without chatting before someone leaves their seat. When every seat is taken, the quietest person makes room. |
| **Seat spacing** | Room between seated chatters along a row, 1 m by default. Seats closer than that to a taken one stay empty, so nobody sits shoulder to shoulder. That means fewer seats than places: the Lecture Hall's front pews seat every other place (38 instead of 79). 0.5 m uses every seat. The room reloads when you change it. |
| **Bubble time** | How long a bubble stays up. |
| **Colour paid and highlighted messages** | On by default: Super Chats, Kicks and Bits get a gold bubble, and Twitch "Highlight My Message" a purple one, like on Twitch. A "Gigantify an Emote" message shows its emote big. The chat windows' boxes follow this tick too. |
| **Show empty seats** | Marks the free seats. |
| **Hide !commands in bubbles** | `!tomato` and friends don't get a bubble. |
| **Regulars' titles on name tags** | "Name · Regular": titles from Stream Core's chat games streaks (*Regular*, *Die-hard*, *Legend*). |
| **Ignore names** | Bots that never get a seat or show in the chat windows. |
| **Colour chatters by** | Their chat colour, their name, or their platform, with a colour picker per platform. |
| **Colour-blind safe colours** / **Brand colours** | Switch the platform colours. |

### The filler crowd

The **Crowd** block (Lecture Hall tiers, balcony and gallery) sets the muted extra people who make a big room feel full:

| Setting | What it does |
|---|---|
| **Filler crowd** | The extra people on or off. |
| **Crowd fullness** | How many of the crowd seats they fill. |
| **Crowd timeout** | How long a chatter keeps a crowd seat without chatting. |
| **Most chatters in crowd** | The most chatters seated in the crowd at once. 300 for new installs; 0 shows as **No limit**. On a laptop, 100-150. If you used Stream Rooms before this setting existed, your old value stays (usually No limit): lower it if a busy chat makes the room stutter. |
| **Crowd chatters move down** | Chatters in the crowd move into free main seats. |
| **Filler people in empty main seats** | The main seats get filler people too, until chatters take them. |

## How the audience behaves

- **One seat per chatter.** A chatter keeps their seat while they keep chatting. After the **Idle timeout** they leave.
- **At most 16 bubbles at once.** However fast chat goes, a new bubble ends the oldest. Pictures and emotes kept in memory are limited too, so a long, busy stream doesn't slowly eat up the PC's memory. Chat that piles up during a hitch is worked through over the next few frames instead of all at once.
- **Bubbles make room.** When bubbles would overlap on screen, the newest wins: older ones slide up out of its way, and one that would have to move more than a couple of bubble heights fades out early instead.
- **Readable from far away.** Bubbles grow with distance so you can read them from the balcony. Silhouettes right in front of the camera fade out so your view stays clear, and name tags fade out on seats far from the camera, so a wide shot isn't covered in names.
- **Red-flagged chatters** (Stream Core → **People → Red flags**) leave their seat and the chat windows, and Core sends nothing more from them. **Unflag** them in Core to let them back.
- **Presenters' chat names.** A chatter named on a podium ([Presenters and podiums](Presenters-and-Podiums)) sits on the podium instead of in the audience.
- **Moving seats.** Chatters can type `!seat front`, `!seat back` and `!swap @name` (Stream Core chat games). Keeping platforms apart is on [Seating by platform](Seating-by-Platform).

## Rooms with seats

Chatters sit down in the Home Theater, the Old Classroom and both Lecture Halls. In rooms without seats (the Studio, for example), chat still shows in the chat windows, and the [chat box on the picture](Chat-Windows#chat-box-on-the-picture) can show it too.
