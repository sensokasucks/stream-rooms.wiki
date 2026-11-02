# Room settings: look, curtain, cameras, performance

The **Room** tab holds the room itself and how it looks.

![Room tab](images/sr-tab-room.png)

On top, the things you use while streaming:

- **Room**: pick the room ([The rooms](Rooms)). PgUp / PgDn do the same.
- **House lights**: dims the room's lamps and chandeliers by hand.
- **Stage curtain**: **Close**, **Open**, **Reveal**, **Be right back** and the **Sign** text ([below](#stage-curtain)).
- **Cameras**: one button per camera spot, the same as keys 1-9 and 0.
- **Field of view**: how wide the camera sees, 25° to 110° (65° by default). Lower zooms in.

Under **Advanced ▸**: the curtain options, the big screen's light, the room's own looks, seeing into the room from outside, and the whole performance block.

![Room tab with Advanced open](images/sr-tab-room-adv.png)

## Big screen light

- **Screen light**: how much light the big screen throws into the room, onto the seats, walls and audience. Turn it down if a bright video washes the room out.
- **Screen glow**: how bright the picture itself glows.

## Room looks

Some rooms have looks of their own. They only appear when that room is picked:

| Control | Room | What it does |
|---|---|---|
| **Light rays** | Lecture Hall, Lecture Hall (Panel) | How visible the sunbeams are |
| **Rain** | Neon City | How hard it rains |
| **Hologram** | Neon City | How strong the hologram look is |
| **Film look** | Old Classroom | Scratches, flicker and grain on the picture |

## See into the room from outside

**See into the room from outside (instead of black)**: if you fly the free-look camera out through a wall, the wall is cut away instead of everything going black. Handy for a dramatic outside shot.

---

## Stage curtain

A red velvet curtain hangs in front of every main screen. Use it to hide the screen while you set up, for "be right back", or for a big reveal when you go live.

| Button / key | What happens |
|---|---|
| **Close** or **B** | Hides your screen: the picture, its light on the room and, with **Mute stream sound while closed**, the sound. Focus view shows the curtain too. |
| **Open** or **B** | Opens it again. |
| **Reveal** or **Shift+B** | Lights down, a spotlight, a drum roll, and the curtain sweeps open. |
| **Sign** | Text on a board hanging on the closed curtain ("Starting soon", "Back in 5"). |
| **Be right back** | Fills in the sign and closes the curtain in one click. |

![The curtain closed with a "Be right back" sign](images/sr-curtain-closed.png)

**Curtain options**, under **Advanced ▸**:

| Option | What it does |
|---|---|
| **Curtain in rooms** | Off = no curtain at all. |
| **Start closed** | The app starts behind the curtain, ready for a reveal when you go live. |
| **Mute stream sound while closed** | The video's sound goes quiet while the curtain is closed. |
| **Reveal dims the lights** | The reveal turns the house lights down first. |
| **Curtain colour** | Any colour you like. |
| **Curtain speed** | How fast it opens and closes. |
| **Curtain sounds** | The swoosh and the drum roll. |

**Other ways to run the curtain:**

- Stream Core's dashboard: **Live controls → Stage curtain** (works without chat games).
- Mods in chat: `!curtain open`, `!curtain close`, `!curtain reveal`, or just `!curtain` to toggle (needs chat games on in Stream Core).
- In a Together session the curtain is shared: the host's curtain is everyone's curtain (unless the host unticks **Curtain and house lights** under **Shared with guests**).

---

## Cameras

Every room has camera spots on keys **1-9** and **0** (the tenth). The Lecture Hall has 12; the Room tab shows a button for each. One of them is the room's **Reaction camera**, which [Pause to react](React-and-Sound#pause-to-react) jumps to.

To look around freely, hold the right mouse button and use **W A S D**, **Q / E** and **Shift** ([Hotkeys](Hotkeys#free-look-camera)). **Field of view** works for every camera.

---

## Performance (this PC)

Under the Room tab's **Advanced ▸**. These are remembered on this PC, not per room, so a guest on a weaker PC can set them lower without changing anything for you.

| Setting | Choices | What it does |
|---|---|---|
| **Graphics quality** | **High**, **Medium**, **Low**, Custom | **High** is what the rooms are built with. **Medium** drops bounce light and makes fog and shadows lighter. **Low** also drops fog, ambient occlusion and reflections, and draws the 3D at 75% size, scaled up with FSR. Changing any switch below it makes it **Custom**. |
| **Frame rate cap** | 30, **60** (default), Unlimited | Set it to your stream's frame rate. On a 144 Hz screen, Unlimited makes the graphics card draw far more frames than the stream needs. |
| **V-Sync** | On / off | Stops tearing on your own screen. |

### On a laptop or a weaker PC

1. **Graphics quality** Medium or Low.
2. **Frame rate cap** 60 or 30.
3. **Most chatters in crowd** (Audience tab ▸ Advanced) about 100-150.
4. On a busy chat, press **Busy chat: paid and highlighted** on the Audience tab.
5. Run it plugged in, and make sure Stream Rooms and OBS use the NVIDIA (or AMD) graphics card, not the built-in one (Windows Settings → Display → Graphics).
