# Built That Way Shorts

Name an odd shape. Claude builds the wrong version in 3D, lets it fail & shows why the real one works.

A Claude Code skill from [The Build Room](https://www.skool.com/the-build-room-3564).

![Four frames from the example film: Why are manhole covers round?](preview.jpg)

**[Download the zip](https://github.com/leoatfireplace/built-that-way-shorts/raw/main/download/fireplaceugc-built-that-way-short.zip)** or **[open the PDF guide](GUIDE.pdf)**

## Install

You need Claude Code & a paid Claude plan, Python 3.9+ and [FFmpeg](https://ffmpeg.org/download.html).

Mac or Linux

```
git clone https://github.com/leoatfireplace/built-that-way-shorts.git ~/.claude/skills/fireplaceugc-built-that-way-short
```

Windows (PowerShell)

```
git clone https://github.com/leoatfireplace/built-that-way-shorts.git "$HOME\.claude\skills\fireplaceugc-built-that-way-short"
```

No git? Download the zip, unzip it & move the `fireplaceugc-built-that-way-short` folder into `.claude/skills`.

Then run these one at a time:

```
pip install playwright
```

```
playwright install chromium
```

Restart Claude Code.

## Try it

```
Make a short about why manhole covers are round
```

```
Why is there a bend in the pipe under my sink?
```

## Good to know

- Everything is drawn on your computer. No video credits.
- Check the reason with a real source before you post. Popular answers are often half true.
- You record the voice. Leave a short pause between scenes & the cuts follow it.
- Tested on Linux, without a real voice recording. If something breaks on Windows or Mac, open an issue with the error.
- The fonts & libraries have their own licenses, listed in `LICENSES.txt`.
- Read `SKILL.md` before you install. Do that with any skill, including this one.

## More

- Lessons & help: [The Build Room on Skool](https://www.skool.com/the-build-room-3564)
- Videos: [Leo Gabriel on YouTube](https://www.youtube.com/@leogabrielnow)
