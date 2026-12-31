# Games

Find the exact kind first. Players of each kind come for one thing, and that thing gets fixed before anything else. Fancy pictures on a stiff jump is the classic beginner's order.

| Kind | They come for | Fix this first | Known for doing it well |
|---|---|---|---|
| Precision platformer | A jump that's hard but fair | Forgiveness: coyote time, jump buffering, corner nudges, instant retry | Celeste |
| Action, hack and slash | Hits that land | Hit stop, knockback, a clear warning before every enemy attack | Hades, Dead Cells |
| Bullet heaven, swarm | Going from weak to absurd | A choice every 30 to 60 seconds, a power you can see grow, readable crowds | Vampire Survivors |
| Card, turn-based, roguelike | Clever choices | Show what the enemy will do next, numbers that count up with rising sound, no two useful cards alike | Slay the Spire, Balatro |
| Cozy, farming, life | Calm and small rewards | Warm light, soft sounds, something nice every few minutes, no harsh failure | Stardew Valley, A Short Hike |
| Horror | Dread | What you hear but don't see, little light, slow heavy movement, silence before the scare | Amnesia, Limbo |
| Puzzle | The "oh!" moment | One new idea per level, taught without words, quick undo | Baba Is You, Portal |
| Racing, endless runner | Speed | View widens with speed, things rushing past close by, a run back up within a second | |
| Builder, factory, idle | Watching it work | Visible flow, one bottleneck at a time, numbers that go up | Factorio |
| Story, visual novel | People you care about | Voice of each character, pauses, faces that change, sound that carries the room | |

Something else? Look it up: what do reviews of the loved ones praise in the first line, and what do reviews of the bad ones complain about?

## Look before you touch

Run it and play for a minute. Then read the code for: how movement is worked out, what happens on a hit, a landing, a pickup and a death, what makes a sound, how the camera follows, and what a new player sees in the first ten seconds. Most small games have one of these missing completely. That's your first fix.

## Three layers, all of them

"Make my game better" means all three, unless they asked for one. A game that only got one of them loses to one that got all three.

1. **Feel:** every action answers, every danger warns first.
2. **Look:** someone would stop scrolling for a screenshot of it.
3. **Depth:** a reason for one more go. The same enemy in a new colour is not depth.

Keep their rules, controls and names, and build on them.

## The decisions

1. **The one feeling.** One sentence: "tight and fair", "tiny and hunted", "safe and warm". Everything else answers to it.
2. **The thing you do most.** Jump, hit, place, choose. It happens thousands of times, so it gets most of the work.
3. **The answer to every action.** What moves, what makes a sound, what the camera does.
4. **What happens when you fail.** How fast you're back, and whether you know why.
5. **The look.** One style, one palette, one light direction, one pixel size.
6. **What stands out.** Player, danger and pickup, told apart in half a second.
7. **The sound.** The three sounds heard most, plus what the place itself sounds like.
8. **The first minute.** Playing within seconds, learning by doing.
9. **The next reason.** Why play one more: a time to beat, a door seen but not open, a new power.

## Feel

Start with these numbers and tune them by playing. Sources differ, and they're a feel, not a law. Count in seconds, not frames, or it changes on a faster screen.

| They say | Pro words | What it does, and a start |
|---|---|---|
| "The jump feels unfair" | **Coyote time** | You can still jump just after leaving a ledge: about 0.1 s |
| | **Jump buffering** | Press just before landing and it still counts: about 0.1 s |
| | **Corner correction** | Clip a corner by a few pixels and you slide around it |
| "The jump feels floaty" | **Fall gravity** | Falling pulls 1.5 to 2 times harder than rising, and letting go early cuts the jump short |
| | **Apex hang** | Half gravity for a moment at the top while the button is held |
| "It feels stiff" | **Acceleration curve** | Full speed in about 0.1 s, stopping a bit faster, turning faster still |
| | **Squash and stretch** | Tall when leaving the ground, flat for a blink on landing |
| "Hits feel weak" | **Hit stop** | Everything freezes: 0.03 to 0.05 s on a light hit, up to 0.1 s on a heavy one |
| | **Hit flash and knockback** | One white blink, then pushed away from the blow |
| | **Trauma shake** | Shake that builds with big hits and dies in under half a second. Small. Let people turn it off |
| "The camera feels off" | **Look-ahead and smoothing** | Camera drifts towards where you're going, never snaps |
| "It's unfair" | **Telegraph** | Every attack shows itself first: a wind-up, a flash, a sound |
| "I don't know why I died" | **Death beat** | A tiny freeze on what killed you, then back in under a second |

Match the size of the answer to the size of the event. If a coin shakes the screen, a boss has nothing left. Calm games get the same care, only soft: an ease, a pop, a little sound, no shaking.

## Look

The best looking small games are lit, not just drawn. In order of what changes most:

- **Things that matter are lights.** The enemies, the pickups, the door and the player's own lamp throw their colour on the floor around them. Then a dark room has bright spots exactly where to look. Darkening the edges of the screen isn't lighting.
- **Warm against cold.** One warm light (torch, lantern, window) against a cold dark place, and one bright colour that belongs to the danger. One purple or grey over everything looks flat.
- **The place has a shape.** A cave has uneven walls, cracked stone, puddles and things growing in it. A forest path bends. A rectangle of tiles is a floor plan.
- **Big enough to read.** The player about a tenth of the screen's height, with a face or a clear shape. A tiny hero in a big empty room is the usual mistake: zoom in, or fill the room.
- **Actions leave a mark.** A wide, pale, clear swing you can see in a still. Splats, scorch marks and footprints that stay.
- **One light.** One main direction, so everything has a lit side and a shadow side. Flat, even light is what "programmer art" looks like.
- **Palette of 16 to 32 colours**, used everywhere, menus too. Keep the strongest contrast for the player and for danger. Backgrounds go paler, less colourful and less detailed.
- **Silhouettes.** Fill the player with black: still know who it is?
- **One pixel size** in pixel art. A sharp little font on chunky sprites, or a sprite scaled by 1.5, gives it away at once. Scale in whole steps, no smoothing.
- **Three layers of depth** that move at different speeds (**parallax**), with haze between them.
- **Something always moves:** grass, dust, a flag, breathing while you stand still.
- **Not everything needs an art budget.** Plain shapes with one palette, one light and great movement beat bought assets in five styles.

## Depth

Pick the ones that fit their kind. "Clearly better" means at least two of these, "go all out" means most:

- **Enemies or obstacles that ask for a different answer:** one jumps, one shoots, one splits, one charges in a line. Bring them in one at a time, then mix them.
- **A choice between rounds:** pick 1 of 3 powers that change how you play, not "+5%".
- **A move with a risk:** hold to charge, a dodge that costs something, a counter.
- **A streak or combo** that rewards playing boldly, and a best score that's remembered.
- **Moments:** a boss with its own moves and a drawn warning, the last kill in slow motion, a door that opens with light.
- **A curve:** the first minute can hardly be lost, then it climbs, with a rest after each peak. If the player collects powers, the enemies have to grow too: play it past the first boss and check it still bites.
- **Something new in the first 20 seconds**, not in round two. That's when people decide.

Warn before every attack with a shape, a colour and a sound, and never let more than two enemies strike at once early on.

## Sound

Even three sounds change a game: the main action, the reward, the failure. A simple tune that gets fuller as it gets harder helps too, with a mute key. Change the pitch a little each time (5 to 10%) so it doesn't nag. A run of pickups climbs in pitch. Give the place its own quiet sound. In a browser, sound starts only after the first key or click.

## Words and menus

Playing within ten seconds. Teach a move at the spot where it's needed, one at a time. Show keys as keys. Restart on one button, no "are you sure". Menus use the game's own font and colours, never the default ones.

## The picture, store page or trailer for a game

- **Small store picture (capsule):** one character or thing, one feeling, the name readable at the size of a stamp. The style tells the kind of game before anyone reads.
- **Screenshot:** the best moment of real play, not a menu, and not an empty level.
- **Trailer:** play in the first seconds. No logos, no slow text.
- **Making an AI picture of how the game could look:** use `pictures.md` too, but keep it a *game*: its camera angle, its character, its style, a scene you could actually play. Name the style exactly ("16-bit pixel art, 320x180, 24 colours, light from the upper left" or "low-poly, flat shaded, soft morning light"), not "beautiful graphics". Turning a pixel game into a film picture isn't better, it's another game. Say it's a target to aim at, not a screenshot.

## Gives away a beginner

Nothing happens when you land. No sound. Art from five packs. Default font. Tiny character lost in a busy level. A wall of text to explain keys. A slow fade before you can try again. Shake on everything. Difficulty from bad controls.

## If you change their code

Keep their rules, levels, names and controls, including little things like holding a key to keep swinging. Put the feel numbers together at the top with plain names, so they can tune them. Do the movement first, then answers to actions, then light and look, then depth, then sound. Play it after every step, and check that every level can still be finished.
