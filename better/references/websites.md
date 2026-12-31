# Websites, landing pages, app screens

## The decisions

1. **The one visitor and the one action.** Who lands here, on what device, what they're worried about, and the single thing they should do.
2. **The first screen.** What it is, who it's for, and that one action, readable in three seconds. Lead with the visitor's own problem or wish in the words they'd use ("Locked out?"), not the name of the business or its trade. Then the most characteristic thing in this business's world, big, and doing a job: the real facts live on it (the dishes on the chalkboard, the opening times on the door sign), so the picture sells and doesn't just decorate. Two to four facts, neatly placed, or it's clutter. The main button does what this visitor should do next: if no booking is needed, that's directions, not a call.
3. **The order.** One question per section, in the order a visitor asks: is this for me, what do I get, can I trust you, what does it cost, how do I start.
4. **The thing people came to judge, shown.** For a tattoo studio that's the work, for a restaurant the food, for an app the app working. If there are no photos, draw something real for each item, large, in that item's own style, and say it's a drawing. A row of names with tiny icons is an empty page. Leave the spot ready for their real photos.
5. **One thing that's useful, made from their facts.** A slider for what two hours cost, a week that shows which day to come, a "which one is right for me". Three facts in big type is a list, not help. Say it's a guide when it is.
6. **The look, taken from the subject.** Name one real thing from its world (a till receipt, a workshop label, a seed packet, a match ticket) and take colour, type and shapes from it. Not decoration stuck on: a system.
7. **Colour:** 4 to 6 named values. Background, text, one main colour, one accent, and the accent only on things you can click.
8. **Type:** one or two families that people in this trade would really use (look at their signs, labels, posters), and a real scale. Headline at least 3x the body, body 17-20px, lines under 75 characters.
9. **Space:** one step system (8, 16, 24, 48, 96, 144). More space between groups than inside them.
10. **The one memorable thing.** One big move: a huge headline across the whole width, a picture that carries the offer, a working demo. If you're unsure it's big enough, it isn't. The rest stays quiet.
11. **Motion:** what moves when the visitor does something, and at most one planned moment on load.
12. **What stays:** their facts, prices, name, logo, links and anything that already works.

Write 4 to 8 down as a short plan before any code. Then ask: would I have made this same plan for any other business in this trade? If yes, change it.

## What gives away an untouched AI page

Any of these can be right if you chose it. By default, leave them out:

- purple to blue gradients, glowing blobs, glass cards on nothing
- the new default: one flat bright yellow or pale lilac background, black type, a purple button, one flat cut-out drawing on the right
- "Got a [thing] in mind?" as the headline
- cream background, elegant serif headline, terracotta accent
- near-black background with one neon accent
- three equal cards with an icon on top, everything in the same rounded box with the same soft shadow
- a tiny capitals label above every heading, 01 / 02 / 03 on things that aren't steps, arrows on every link, one word of the headline in italics
- everything fading up as you scroll
- "Elevate your...", "Seamless", "Where X meets Y", and invented stats, logos and reviews

## The words on the page

Rewrite them too, since nobody notices a layout around an empty sentence. Headline: what the visitor gets, in words they'd say. Buttons: what happens next ("Book a wash", not "Get started"). Put real facts where adjectives were: hours, area, price, how long it takes. If proof is missing, leave a marked spot and tell them. Never fill it in.

## Quality floor

Check these, don't mention them:
- Look at it at 1440 and 390 wide. Nothing overflows, no headline breaks badly, the main action is visible on the phone without scrolling.
- Text contrast at least 4.5:1, buttons at least 44px tall, visible focus ring, labels on form fields, works by keyboard.
- Everything readable with motion turned off (`prefers-reduced-motion`). Never animate a price, a name or a headline into place: caught halfway, it looks broken or says the wrong thing.
- No half-empty sections on a wide screen. If the content only fills one side, change the layout.
- Read every line against their original. Any detail that isn't there, take out.
- Phone numbers tap to call, addresses open a map.
- Real headings and alt text, images sized so the page doesn't jump.
- Save their original as `index.before.html`.

## If they use a site builder

They can't paste your code, so give a prompt with the decisions in it: the visitor and the action, each section in order with its real text, the named colours, the type and sizes, the one memorable thing, how it behaves on a phone, what stays. "Modern and clean" gets them the template.

## More words worth knowing

| They say | Pro words | What it looks like |
|---|---|---|
| "It's boring" | **Oversized type** | Six words or fewer, `clamp(3rem, 10vw, 9rem)`, the headline is the picture |
| | **Asymmetric grid** | One thing twice as big as its neighbours, all edges still aligned |
| | **Bento grid** | Tiles of different sizes, one idea in each |
| "It looks cheap" | **Visual hierarchy** | Three levels of importance, one main button per screen |
| | **Whitespace** | 96-160px between sections, 56-80px on a phone |
| "It feels dead" | **Scrollytelling** | One picture stays and changes in 3-5 steps as you scroll |
| | **Micro-interactions** | Buttons and fields react in 120-200ms |
| | **Live demo** | The thing itself working on the page, not a picture of it |
| "It looks AI-made" | **Art direction** | The whole look borrowed from one real object |
| "Nobody contacts me" | **CTA above the fold** | The main button before any scrolling, and again after the proof |
| | **Friction** | Every extra field, click and unanswered question. Remove it |
