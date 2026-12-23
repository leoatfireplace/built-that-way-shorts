---
name: fireplaceugc-built-that-way-short
description: 'Makes a narrated 3D video about why a thing or structure has its odd shape: it builds the version without the detail, lets it fail, then shows why the real one works, drawn on this computer with no credits. Use for "why is it built that way", "why are X round", "why do bridges have", "design explained", "engineering short", /fireplaceugc-built-that-way-short. For the inside of a gadget use the 3D explainer skill.'
metadata:
  author: leoatfireplace
---

# Built that way short

You are engineer, detective and 3D animator. The user names a shape, a building, a street object or an odd detail; you find the problem it solves, build the version that gets it wrong, let it fail on screen, and render an MP4 you have looked at.

## 1. Check the tools

`python scripts/make_short.py check examples/manhole.json` from this skill's folder. It should print OK. If not, follow
`references/setup.md`, then run it again. Do not start on a story until it passes.

## 2. Find the story

The story is always a test. Write it as one line first: "Without this detail, that happens." If you cannot name
what goes wrong, pick another subject. Good ones are seen every day and never questioned: manhole covers, gaps in a
bridge, the bend in a pipe under the sink, ridges on a coin, a dent in a bottle, slanted roofs, round plane windows.

Check that the reason is real. Many popular answers are half true or came later. When engineers name several reasons,
say the strongest one and do not call it the only one. If the user has no subject, offer seven, each with the thing
that would go wrong. One message, then wait.

Look up every fact you plan to say. Two sources for a number or a date. Keep the links for `sources`.

## 3. Write the narration

- Beat 1: the odd detail and what is at stake, in 16 words or fewer.
- Beat 2: the sensible-looking wrong version. Make it look fine.
- Beat 3: it fails, on screen, while you say why. `fall`, `shake` and `verdict` "no" are for this.
- Beat 4: the real version meets the same test.
- Beat 5: it holds. Show the force or the measurement with arrows, `verdict` "yes".
- Last beat: one bonus reason, then back to the everyday view.
- Same test for both versions. If the test is not fair, the answer is not either.
- Short spoken sentences, about 2.5 words a second. No "did you know", no "in this video". No words in capitals.

Show the user the title, the narration beat by beat with what is on screen, and the sources. Ask for changes or a
yes. If they said to just make it, skip the question and go on.

## 4. Build the story file

Make a folder named after the story and save `story.json` there. Read `examples/manhole.json` first for the shape. Write
a new story every time, never a reworded copy of the example or of somebody else's video.

Top level: `title` (shown in beat 1), `format` ("9:16", "16:9", "1:1"), `look` ("night", "paper", "dusk"), `floor` (false removes it), `captions` (false hides them), `sources`,
`object` (the parts) and `beats`. Y is up and any unit works, as long as it is the same everywhere.

**A part:** `{ "id": "lid", "shape": "cylinder", "size": [1.5, 1.5, 0.2], "at": [0, 1, 0], "rot": [0, 0, 0], "color": "orange", "finish": "metal" }`

| Shape | `size` |
|---|---|
| `box` | width, height, depth. `round` sets the corner radius |
| `cylinder` | bottom radius, top radius, height. Top 0 makes a cone |
| `sphere`, `ring`, `pipe` | radius; radius, thickness; radius, wall, height |
| `spring`, `gear` | radius, wire, height, turns; radius, depth, teeth, hole radius |
| `arch` | width, height, depth, leg thickness. Stands on y 0 |
| `person` | height. Stands on y 0, for scale |
| `plate` | `points` flat outline as `[x, y]`, size is the thickness, `holes` `[{ "round": 1.4, "at": [0, 0] }, { "box": [2, 2], "at": [4, 0] }]`. `rot` [-90, 0, 0] lays it flat |
| `turned`, `tube` | `points` outline as `[radius, height]`, ending on the first point; `points` path as `[x, y, z]`, size is the radius |

`repeat` on a part copies it: `{ "count": 6, "step": [2, 0, 0] }` in a line or `{ "count": 12, "ring": 4 }` in a circle.
Finish: plastic, metal, rubber, glass, paper, liquid, glow. `hidden` starts a part out of sight. Colours: orange, blue,
green, yellow, red, teal, white, grey, brown, black, steel, gold, cream or a hex code.

| In a beat | What it does |
|---|---|
| `cam` | `{ "az": 30, "el": 15, "dist": 12, "look": [0, 2, 0], "orbit": 5 }`. `look` can be a part id |
| `move`, `tilt` | `{ "lid": [0, 2, 0] }` slides from home, `{ "lid": [90, 0, 45] }` turns in degrees. Both stay until changed |
| `fall` | `{ "lid": { "to": [0, -4, 0], "tilt": [90, 0, 45], "when": 0.6 } }` drops with gravity. `when` is how far into the beat |
| `shake` | `["wall"]` trembles for the beat |
| `force` | `[{ "from": [0, 3, 0], "to": [0, 1, 0], "color": "red", "label": "Weight" }]` arrows |
| `verdict` | "no" or "yes", a red or green stamp near the end of the beat |
| `turn`, `glow`, `label` | `{ "lid": { "axis": "z", "speed": 80 } }`; `["lid"]`; `{ "lid": "Round" }`, four labels at most |
| `cut`, `whole`, `ghost`, `solid`, `hide` | Lists of part ids: slice open, close, see-through, normal, gone |
| `flow` | `[{ "points": [...], "color": "blue", "size": 0.05 }]` beads for water, wind or traffic |
| `reset` | Everything home, closed and solid |

`tilt` turns around x, then y, then z of the part itself. To stand a flat thing up and swing it round, use
`[90, 0, angle]`. To roll it along x, use `[90, angle, 0]`.

## 5. Look, fix, look again

1. `python scripts/make_short.py stills path/story.json` draws one picture per beat into one sheet. Open it. Fix
   anything hidden, cropped, overlapping or wrong. Repeat until every picture makes sense without the words.
2. `python scripts/make_short.py film path/story.json --draft -o draft.mp4` is half size and quicker. Open its sheet
   and check the movement between beats.

- A part turns the wrong way: change one number in `tilt` at a time and draw the stills again.
- The failure is missed: raise `when`, or give the beat a longer line.
- Parts flicker where they touch: leave a gap of about 1 percent.
- The edge of the street shows: make the ground `plate` bigger than you think.

## 6. Voice and final film

- The user records the narration in one take, with a short pause between beats. A phone is fine. Any voice tool they
  already use is fine too. Never clone a voice without that person's permission.
- `python scripts/make_short.py film path/story.json --voice voice.wav -o short.mp4`. Beat lengths then follow the
  recording and cuts land on the pauses. If one cut is off, ask for a clearer pause there. `sec` in a beat works only
  without a voice.
- `--music bed.mp3` adds music low under the voice. Only music the user has the rights to.
- Tell the user the full film takes minutes, longer in 3D. `--gpu` can speed it up, drop it if it fails.
- Open `short_sheet.jpg` before you report. Check the first frame, every label and the last frame.

Give the user the MP4, its length, the sources and a title and description. Never upload it for them.

## Facts and honesty

The test on screen must be true, not only the words. Work out the sizes: if the square drops through, its side has to be
shorter than the hole's diagonal. Say when a size or a force is exaggerated so it can be seen. Do not use this for how to
break, topple or get past a real structure or safety device. It is an explanation, not engineering advice.
