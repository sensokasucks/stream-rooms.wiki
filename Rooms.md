# The rooms

Stream Rooms comes with seven rooms. Pick one in the **Room** tab, or press **PgUp / PgDn** to step through them while you're live. Every room has:

- a **main screen** that shows your [big screen source](Big-Screen-Sources) and throws its light into the room,
- a red velvet **stage curtain** in front of the screen ([Room settings](Room-Settings#stage-curtain)),
- a set of **camera spots** on keys **1-9** and **0** (0 is the tenth),
- two tall **chat windows** beside the screen ([Chat windows](Chat-Windows)).

The Home Theater, the Old Classroom and both Lecture Halls also have **seats** for your chat audience ([The audience](Audience)). The room you pick is remembered for next time.

## Home Theater

A small cinema with red seats. Chat sits in the rows in front of you, with the chat windows beside the screen. A good first room: it's small, so even a quiet chat fills it.

![Home Theater](images/sr-room-theater.png)

## Drive-In (1950s)

A night parking lot with a moon, stars, drifting clouds, a pickup with lawn chairs, a concession stand and a projector beam that lights the dust in the air.

![Drive-In](images/sr-room-drive-in.png)

## Neon City (night)

A rain-soaked city avenue. The screen is a giant LED billboard on a tower, and every window in every building is a little lit room. The Room tab's **Advanced ▸** adds two controls only this room has:

- **Rain**: how hard it rains.
- **Hologram**: how strong the hologram look is.

![Neon City](images/sr-room-neon-city.png)

## Old Classroom (film day)

A 1950s classroom with a roll-down screen, a 16 mm projector that whirrs, an old-film look on the picture and a tinny speaker.

- **Film look** (Room tab ▸ Advanced) sets how strong the scratches, flicker and grain are.
- **Speaker FX** (Sound tab ▸ Advanced) sets how much the sound is squeezed through the old speaker.

![Old Classroom](images/sr-room-classroom.png)

## Lecture Hall

A Victorian Gothic university theatre in dark oak, with stained glass windows, sunbeams, one big ring chandelier high in the middle of the ceiling, two balconies and a crowd of about 680 extra seats. It has **12 camera spots**.

- **Light rays** (Room tab ▸ Advanced) sets how visible the sunbeams are.
- **House lights** (Room tab) dims the chandelier and lamps by hand.

![Lecture Hall](images/sr-room-lecture-hall.png)

From the balcony you see the **filler crowd**: muted people who sway, dim with the house lights and join in crowd reactions. Your chatters take their places as the room fills. The crowd's settings (how full it is, how many chatters may sit there, whether chatters move down to free main seats) are on the [audience page](Audience#the-filler-crowd).

![Lecture Hall from the balcony, with the filler crowd](images/sr-lecture-hall-crowd.png)

The crowd seats are numbered in sections: **101-105** on the lower tier, **201-205** on the balcony and **301-305** in the gallery. [Seating by platform](Seating-by-Platform) uses those numbers.

## Lecture Hall (Panel)

The same lecture hall, set up for a panel show:

- **four oak podiums** for presenters ([Presenters and podiums](Presenters-and-Podiums)),
- a smaller main screen, higher up,
- a **chat screen** under the main screen (key **C** turns it on and off),
- a **reply screen** above it for Stream Core's answers and the chat games boards (key **R**).

![Lecture Hall (Panel)](images/sr-room-lecture-hall-panel.png)

## Studio (test room)

A plain room without seats or a webcam frame. Your webcam shows as a corner overlay here. Use it to test a source or an effect quickly. Because it has no seats, nobody sits down; the [chat box on the picture](Chat-Windows#chat-box-on-the-picture) can show chat instead.

![Studio](images/sr-room-studio.png)

## What every room shares

| Thing | Where to change it |
|---|---|
| Which room | Room tab → **Room**, or PgUp / PgDn |
| Lamps and chandeliers | Room tab → **House lights** |
| How much light the screen throws | Room tab ▸ Advanced → **Screen light** and **Screen glow** |
| The curtain | Room tab → **Stage curtain**, or B / Shift+B |
| Cameras | Room tab → **Cameras**, or keys 1-9 and 0 |
| Field of view | Room tab → **Field of view** (25-110°, 65 by default) |
| The room's echo | Sound tab ▸ Advanced → **Room acoustics** |
| The room's background sound | Sound tab → **Room ambience** |

## Making your own room

Rooms are built in Blender and set up in Redot with a few named markers (where the screen goes, the seats, the cameras, the podiums). The whole process is in [Building your own room](Room-Building-Guide).
