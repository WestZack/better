# /better

**Type `/better` and what you want. It figures out what "better" means for your thing, then does it.**

"Make it better" gives you the average, because the AI has to guess everything you left out. /better makes those decisions the way a pro would, and tells you the words for them so you can ask for it yourself next time.

It works on anything: photos, thumbnails, websites, apps, games, flyers, menus, slides, speeches, video scripts, shop listings, AI pictures, AI video, your living room.

![The same trip bill app: before, plain make it better, and /better](examples/app.jpg)

![The same couch photo: before, plain make it better, and /better](examples/couch.jpg)

![The same YouTube thumbnail: before, plain make it better, and /better](examples/thumbnail.jpg)

![The same tattoo studio website: before, plain make it better, and /better](examples/website.jpg)

![The same small sword game: before, plain make it better, and /better](examples/game.jpg)

![A bake sale flyer and a restaurant menu: before, plain make it better, and /better](examples/flyer-menu.jpg)

These were made with the version from December 30 and 31. Each one is a first try: same starting point, and for the /better column we only typed the ask and then "go". Every ask was run three times (the flyer and menu twice), and we picked the best looking /better result to show, next to the plain result from the same round. The photos, businesses and people are made up for the test.

**[See the exact prompts behind each one](examples/PROMPTS.md)**

Want to click around? Download [examples/try-it](examples/try-it) and open the files in your browser. The game is playable: arrow keys to move, space to swing.

## Get it

### Claude app or claude.ai

1. **[Download better.zip](https://github.com/WestZack/better/raw/main/better.zip)**. Don't unzip it.
2. In Claude, click **Plugins** in the sidebar (or go to [claude.ai/plugins](https://claude.ai/plugins)), then **Add**, then **Upload plugin**, and pick the zip.
3. Still see **Customize** in your sidebar instead? Go to **Customize**, **Skills**, **+**, **Create skill**, **Upload a skill**. If uploading isn't there at all, turn on code execution in Settings first.
4. Start a new chat and type `/better` and what you want. If the slash doesn't do anything, type "use better" instead.

### Claude Code

Paste this into Claude Code:

```
Download https://github.com/WestZack/better and copy its "better" folder into my personal skills folder (~/.claude/skills/better). Then tell me when I can type /better.
```

### ChatGPT, Gemini or any other AI

Open **[PASTE-PROMPT.md](PASTE-PROMPT.md)**, copy the box, and paste it at the start of a chat. Then type `/better` and what you want.

## How to use it

```
/better make this photo better, i'm selling my couch on facebook marketplace
```

1. **It works out exactly what you have.** Not "a game", but "a pixel art platformer you play in short tries". It looks at yours, at what people love about the best ones of that kind, and at what yours is missing.
2. **It guesses what you mean by better**, in plain words, so you can tell it when it's wrong.
3. **It asks two quick questions** about your thing. Answer with letters, or say `go` and it uses its guesses.
4. **It does it**, or writes you a finished prompt if you need another app.
5. **It hands you the words**: what a pro calls each change, and the prompt for next time.

Here's [a real first reply, for the couch](examples/couch-chat.md), from an earlier version.

Not quite there? Send one word back, like `bolder`, `calmer` or `more real`, and it turns just that.

More to try:

- `/better i'm making a travel app, make it better`
- `/better make my game better` in your game's folder
- `/better make my youtube thumbnail better` with the picture
- `/better this website looks cheap` with a link or the files
- `/better make my best man speech better`
- `/better my living room feels cold, just do it`

## Is it actually better?

We took jobs /better had never been practiced on: a birthday toast, a hot sauce listing, a reply to an upset customer, a fun run poster, a piano teacher's website, a bill splitting app and a brick breaker game. Each was made with plain "make it better", with the /better before this one, and with this one. Then judges compared them without knowing which was which, and used the apps and played the games.

| Judges put this /better | Ahead | Tie | Behind |
|---|---|---|---|
| against plain "make it better" | **40** | 3 | 11 |
| against the /better before it | **36** | 3 | 15 |

It won every time on the website, the app and the game. On short writing it's closer: 14 ahead, 3 ties, 10 behind. The judges were Claude too, not people, so call it a good sign, not proof.

**[All the results, losses included](RESULTS.md)**

## What's inside

- `better/SKILL.md`: the steps
- `better/references/`: what a pro decides for pictures, video, finished video edits, websites, slides, flyers and menus, writing, games and everything else
- [`better/CREDITS.md`](better/CREDITS.md): the people whose ideas it builds on

## Credit

Made by [@zack.sta](https://www.tiktok.com/@zack.sta). MIT licensed, see [LICENSE](LICENSE). Not affiliated with Anthropic, OpenAI or Google.

The example website uses two free fonts under the SIL Open Font License: Grenze Gotisch (Omnibus-Type) and Alegreya Sans (Huerta Tipográfica).
