# Using Stream Rooms with Stream Core

Stream Rooms draws the room. **Stream Core** is a separate free program that reads your Kick, Twitch and YouTube chat and decides what chat is allowed to do. Together they give you an audience that talks, throws tomatoes and plays games. Stream Core has its own wiki: **[github.com/sensokasucks/flavr-leftovers/wiki](https://github.com/sensokasucks/flavr-leftovers/wiki)**, with an install guide on its Home page.

> **Versions:** Stream Rooms 2026.11.1 goes with **Stream Core 2026.11.1**. Older Core versions still give you chat, but not the [Audience looks](Audience-Looks) page.

## Connecting

1. Start Stream Core first (**START Stream Core.bat**).
2. Start Stream Rooms. On the **Chat** tab, **Connect** is ticked and the **Core address** is `ws://127.0.0.1:3850/ws`.
3. The **Core** dot turns green and the Chat tab says **Connected to Stream Core.**

If Core starts later or restarts, Stream Rooms connects again by itself.

## What you get

| Feature | Set up in Stream Rooms | Set up in Stream Core |
|---|---|---|
| Chatters sit in the audience with speech bubbles | [The audience](Audience) | Connect your platforms (**Settings → Core + chat platforms**) |
| How bubbles and silhouettes look | | **Overlays → Audience looks** ([Audience looks](Audience-Looks)) |
| Chat windows beside the screen | [Chat windows](Chat-Windows) | |
| Profile pictures in the heads | **Chatter pictures (everywhere)** | Pictures card; **Connect Twitch** for Twitch pictures |
| One hide list for pictures | **Hide pictures of** | **Never show a picture for** (the same list) |
| Tomatoes, confetti, signs, the stadium wave | [Games tab](Chat-Reactions-and-Games) | **Settings → Reactions** |
| Polls, predictions, trivia, the hype meter | **Boards in the corner** | **On stream → Chat games** |
| Core's answers to commands | Reply screen, **Stream Core replies** per window | **Settings → Chat commands** |
| Running the curtain remotely | | **Live controls → Stage curtain**, or `!curtain` from mods |
| Keeping trolls out | Nothing to set | **People → Red flags** |
| Paid and highlighted bubbles | **Colour paid and highlighted messages** | Nothing to set |

## Why answers show on the reply screen

Stream Core reads all three platforms but doesn't post its answers into Kick or YouTube chat ("@quietfox: you have 175 points"). Its answers show on Stream Rooms' reply screen, in chat windows with **Stream Core replies** on, and on Core's replies overlay in OBS.

## Red-flagged chatters

Stream Core's **People → Red flags** page has a list of phrases. Whoever says one is red-flagged: they leave their seat, their lines leave the chat windows, and Core sends nothing more from them. There's nothing to set up in Stream Rooms. **Unflag** them in Core to let their chat through again.

## Together sessions

Each streamer in a [Together session](Streaming-Together) runs their own Stream Core for their own chat. With **One audience for everyone's chat**, the guests' Stream Rooms send their chat to the host, so everyone's viewers share one audience.

## Without Stream Core

Stream Rooms works fine on its own: the big screen, rooms, curtain, presenters and Together all work. There's simply no audience, no chat windows, no reactions from chat and no chat games. The Games tab's **Test here** buttons still play every effect.
