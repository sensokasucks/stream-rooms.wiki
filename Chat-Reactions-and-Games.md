# Chat reactions and games

Chat can throw things at the stage, set off effects in the room and play games together. **Stream Core decides** who may do what (permissions, cooldowns, point costs, opt-outs); **Stream Rooms plays it**. If Stream Rooms can't play a reaction (for example reactions are off here), Core gives the points back.

![A tomato hits the screen](images/sr-reaction-tomato.png)

## What chat can type

| Typed in chat | What happens in the room |
|---|---|
| `🍅` | A tomato flies at the screen. `🍅🍅🍅` throws three. |
| `🍅 @bob` or `!tomato @bob` | At Bob's seat. His silhouette flinches. |
| `!tomato presenter2` / `!tomato podium2` | At presenter 2, or at their podium. |
| `!tomato webcam`, `!tomato chat`, `!tomato screen` | At the webcam frame, a chat window, the screen. |
| `!tomato x5` | Five at once (up to the reaction's limit). |
| `!targets` | Lists what the current room has to aim at. |
| `!sign GO TEAM` | A sign over your own head for 20 seconds. |
| `!sleep`, `!snack`, `!phone` | 💤, 🍿 or a lit-up phone at your seat. |
| `!highfive @name` | You both jump and high-five across the room. |
| `!nothrow` / `!throwok` | Opt out of (or into) being a target. |
| Kick emotes FLASHBANG, POLICE (🚨), ThisIsFine, DonoWall | A white flash, red and blue lights, cartoon fire on the stage, a big shout. |
| Any emote name as the object | Stream Core remembers every emote it has seen, so `KEKW` can fly as its picture. |

Which reactions exist, their triggers, costs and cooldowns are set in Stream Core: **Settings → Reactions** ([Chat reactions on the Core wiki](https://github.com/sensokasucks/flavr-leftovers/wiki/Chat-Reactions)).

## What the room can play

Throws (splat, bounce, stick, shatter), piles on the stage, rain, confetti, wiggles, cheering, the stadium wave, spotlights, room lights, camera shake, signs over heads, seat props (💤 🍿 📱), high fives, seat moves, cartoon stage fire and fireworks. Reactions can also throw pictures: a boot, or any picture you upload to Stream Core's Stored files.

![The stadium wave rolling through the audience](images/sr-reaction-wave.png)

Stream Rooms tells Core which effects the current room can play, so chat never asks for something the room can't do.

## The Games tab

![Games tab](images/sr-tab-games.png)

### Chat reactions

- **Play reactions**: the main switch. Off = nothing plays (and Core refunds any points).
- **Allow camera shake**.
- **Reaction size**: how big thrown things and effects are.

### Flashing lights (photosensitive viewers)

- **Flash strength** (0-100%): how bright flashes, police lights, flicker, fireworks and fire get.
- **Photosensitive-safe mode**: caps flashes at 30%, slows strobes to under three a second, turns FLASHBANG into a soft swell and turns camera shake off. While it's on and Flash strength is set higher, a note under it says so.

### Test any effect

A list of effects with **Test here** buttons, to try any effect in the current room without Stream Core or chat.

### Chat games boards

- **Boards in the corner**: *Auto (when no chat window shows them)*, *Always* or *Never*.
- **Board size**.

Polls, predictions, the hype meter, heist crews, trivia and ratings show as boards. They go on the reply screen when the room has one (Lecture Hall (Panel)) and on any chat window that shows Stream Core replies; otherwise in the top-right corner of the picture.

## Chat games

Chat games run in Stream Core (**On stream → Chat games**). What chat sees in Stream Rooms:

| Game | In the room |
|---|---|
| **Emote combos** | 3+ people using emotes of the same mood (laugh, hype, clap, love, sad, dance, shock, sleepy, bye) within 10 seconds: the crowd dances, cheers or wiggles, with matching effects. |
| **Hype meter** | Counts different people chatting; at 5, 10 and 20 people an effect fires. |
| **Cheer vs boo** | `!cheer` / `!boo` start a 30-second tug of war; the winning side gets confetti and a standing crowd, or a tomato rain and dim lights. |
| **Group launch** | Five people typing `!launch` within a minute: lights down, a spotlight, a countdown board, fireworks. |
| **Polls, predictions, trivia, ratings** | Boards on the reply screen or in the corner. |
| **Duels** | The loser gets a tomato. |
| **Seats** | `!seat front` / `!seat back` move you; `!swap @name` swaps seats. |
| **Streaks** | Regulars' titles (*Regular*, *Die-hard*, *Legend*) on name tags. |
| **Curtain** | Mods: `!curtain open` / `close` / `reveal`. |

Every command is on the [Chat games page of the Core wiki](https://github.com/sensokasucks/flavr-leftovers/wiki/Chat-Games).

## When tomatoes don't fly

1. **Play reactions** is on (Games tab).
2. The **Core** dot is green.
3. In Stream Core: **Settings → Reactions → Reactions on**, and **Send effects to** is *auto* or *Stream Rooms only*.
4. The reaction's permission, cooldown and point cost let that chatter use it.
5. The chatter didn't type `!nothrow`, and isn't red-flagged.
