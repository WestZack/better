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

Each one is a first try: same starting point, and for the /better column we only typed the ask and then "go". Every ask was run three times (the flyer and menu twice), and we picked the best looking /better result to show, next to the plain result from the same round. The photos, businesses and people are made up for the test.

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

1. **It works out exactly what you have.** Not "a game", but "a pixel art platformer you play in short tries". It looks at yours, and at what the best ones of that kind do.
2. **It guesses what you mean by better**, in plain words, so you can tell it when it's wrong.
3. **It asks two quick questions** about your thing. Answer with letters, or say `go` and it uses its guesses.
4. **It does it**, or writes you a finished prompt if you need another app.
5. **It hands you the words**: what a pro calls each change, and the prompt for next time.

Here's [the real first reply for the couch](examples/couch-chat.md).

More to try:

- `/better make my game better` in your game's folder
- `/better make my youtube thumbnail better` with the picture
- `/better this website looks cheap` with a link or the files
- `/better make my best man speech better`
- `/better my living room feels cold, just do it`

## Is it actually better?

In blind tests it came out ahead of plain "make it better" in **20 of 21** tries. The judges were Claude too, not people, so call it a good sign, not proof. It lost on a short email that was already fine. The first draft of this version lost as well, and that's in there too. On six more everyday things (a flyer, a menu, a resume, a workout plan, a video script and a shop listing) it won everything except the resume. We changed the resume rules, and they won on two new resumes, mostly by a little. After the first tests we also changed some rules, because it sometimes tidied so hard that a photo or a message lost its warmth. Those photo and email rules haven't been judged yet.

**[All the results, losses included](RESULTS.md)**

## What's inside

- `better/SKILL.md`: the steps
- `better/references/`: what a pro decides for pictures, video, finished video edits, websites, slides, flyers and menus, writing, games and everything else
- [`better/CREDITS.md`](better/CREDITS.md): the people whose ideas it builds on

## Credit

Made by [@zack.sta](https://www.tiktok.com/@zack.sta). MIT licensed, see [LICENSE](LICENSE). Not affiliated with Anthropic, OpenAI or Google.

The example website uses two free fonts under the SIL Open Font License: Grenze Gotisch (Omnibus-Type) and Alegreya Sans (Huerta Tipográfica).
