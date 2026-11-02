# React and Sound

Two tabs for reaction streams: **React** is about pausing and talking over the video, **Sound** is about how it all sounds.

## The React tab

![React tab](images/sr-tab-react.png)

Three big buttons:

| Button | Key | What it does |
|---|---|---|
| **Pause to react** | **Space** | Pauses the video and sets the room up for talking: see below. Press again to carry on. |
| **Focus view** | **F** | The video flat and full-frame, so viewers can read small text. Press again for the room. |
| **Clean feed** | **F10** | Hides every on-screen button and message. |

### Pause to react

When you pause, Stream Rooms pauses a video it plays itself, or sends **Play/Pause** to the shared browser tab. What else happens is up to you:

- **Raise the lights while paused**: the house lights come up, like a cinema at the interval.
- **Jump to the Reaction camera while paused**: the room's Reaction camera, then back to the camera you were on.
- **Dim room lights while playing**: the room goes dark while the video plays.
- **Show webcam in the room (off = corner overlay)**: your webcam on the room's picture frame, or in a corner.

### Auto-duck when I talk

With **Lower the video while the mic hears me** on, the video's sound drops while you speak, so viewers hear you over it.

- Watch the **Mic** meter. It says "ducking" while the video is lowered, or **No microphone** when auto-duck can't hear you.
- Under **Advanced ▸**, set **Talk threshold** just below your speaking level (talk normally and watch where the meter goes).
- **Duck by** sets how far the video drops: 14 dB by default. Higher is quieter.

> **If starting the microphone ever froze the game**, the next start turns auto-duck off by itself and tells you. **Start without microphone.bat** next to StreamRooms.exe does the same on purpose.

## The Sound tab

![Sound tab](images/sr-tab-sound.png)

On top:

- **Video volume**: how loud the big screen is in the room.
- **Room ambience**: how loud the room's own background sounds are.

Under **Advanced ▸**:

| Setting | What it does |
|---|---|
| **Room acoustics** | How much of the room's echo you hear on the video's sound. |
| **Speaker FX** | The old speaker sound in rooms that have one (the Old Classroom). |
| **Audio delay** | Holds the sound back, in milliseconds. 150 ms by default. Raise it if the sound comes before the picture. |
| **Video delay** | Holds the picture back. Raise it if the picture comes before the sound. |

More on lip-sync on the [Big screen sources](Big-Screen-Sources#lip-sync) page. **Screen light** and **Screen glow** used to be here; they're on the Room tab now ([Room settings](Room-Settings#big-screen-light)).

## Getting the sound into OBS

Stream Rooms plays the video's sound through your normal speakers / headphones output, so OBS's **Desktop Audio** picks it up. To keep it on its own fader, add an **Application Audio Capture** source in OBS and pick StreamRooms.exe.
