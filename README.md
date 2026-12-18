# StickSense Script Gen (Claude Code plugin)

Script Gen turns Claude into the writer's room for a long-form, faceless YouTube channel. It takes you from "what should my next video be?" to a fact-checked script and a paste-ready upload sheet, one stage at a time, and it stops at every step so you stay in charge.

It was built for **StickSense**, a stick-figure animation channel about strange true history. It works for any long-form channel (10 minutes or more): you describe your own channel in one file, and Script Gen follows it.

## What it does

```mermaid
flowchart LR
    A["0. Check your<br/>last numbers"] --> B["1. Pitch ideas<br/>from proven outliers"]
    B --> C["2. Title + thumbnail<br/>before any script"]
    C --> D["3. Outline"]
    D --> E["4. Script +<br/>recording file"]
    E --> F["5. Fact check"]
    F --> G["6. Scene list, description,<br/>tags, upload sheet"]
    G --> H["7. Publish<br/>checklist"]
    H --> I["48 hours later:<br/>REVIEW"]
```

| Mode | What you give it | What you get |
|---|---|---|
| **NEW VIDEO** | Your last numbers and some outlier videos from your niche (optional) | 6 ideas, 3 title + thumbnail packages, an outline, a full script with visual cues, a clean recording file, a fact check, a scene list, a description, tags and an upload sheet |
| **REPACKAGE** | A live video's title, description or script and its numbers | 3 new title + thumbnail packages, scored |
| **REVIEW** | The video's numbers 48 hours after upload | What to keep, the one thing to change, and an updated channel log |
| **DIAMOND** | Any script, outline or narration | A Story Diamond screen (wow fact, feeling, curiosity, proof), line-by-line fixes, and a stronger version saved next to the original |
| **BUILD VIDEO** | Your recorded voiceover MP3 | The finished animated video (needs [Stick Animation Studio](https://github.com/daboadvertising/stick-animation-studio)) |

At every gate (pick an idea, pick a package, approve the outline, approve the fact check) Claude stops, waits for you, and gives you the exact next message to send.

The rules it follows come from what worked for StickSense and from research into the biggest outlier videos in its niche:
- **Packaging first:** title and thumbnail are chosen and scored (curiosity, clarity at phone size, payoff) before a word of script is written.
- **Thumbnails:** one character caught mid-act, an extreme face, 2-4 words with one red word, a light background. No collages, crowds, riddles or bare numbers.
- **The first minute:** viewers leave at 0:06-0:15 if the video stops to summarise. So the first 30 seconds stay inside the scene, a moving character and a cut every 2-3 seconds hold the first minute, and background facts wait until after 1:00.
- **The Story Diamond (v1.1):** every script must land four transfers, each 2+ out of 3: a wow fact, a feeling, curiosity held to the payoff, and proof of the title's promise.
- **Retention:** the first 5 seconds show the thumbnail moment, a re-hook every 60-90 seconds, the payoff at 85-95% of the runtime, and an ending within 20 seconds of it.
- **Facts first:** no invented quotes or numbers; every claim is marked SOLID, DISPUTED or UNSURE and the shaky ones are rewritten before you record.

## Install (Claude Code)

1. In Claude Code, run:
   ```
   /plugin marketplace add daboadvertising/StictSense-Script-Gen
   /plugin install sticksense-script-gen@sticksense
   ```
2. Open Claude Code in the folder where you want to keep your channel's files (for example `~/my-channel`).
3. Run `/sticksense-script-gen:setup`. Claude asks a few questions about your channel and writes two files there:
   - `channel-profile.md`: your lane, audience, voice, numbers, targets, thumbnail look and rules.
   - `channel-log.md`: one line per video, with its 48-hour numbers.

   Want to try it first? Answer "use the StickSense example" and edit later.
4. Run `/sticksense-script-gen:new-video`.

**To build the animation too (optional):**
```
/plugin install stick-animation-studio@sticksense
/stick-animation-studio:setup
```
Stick Animation Studio needs Python 3.9+, Node 18+ and ffmpeg. Its setup command checks them and installs the rest.

## Commands

| Command | What it does |
|---|---|
| `/sticksense-script-gen:setup` | Create or edit your channel profile and channel log |
| `/sticksense-script-gen:script-gen` | Start and choose a mode |
| `/sticksense-script-gen:new-video` | The full pipeline, Stages 0-7 |
| `/sticksense-script-gen:repackage` | New title and thumbnail for a live video |
| `/sticksense-script-gen:review` | 48-hour review, e.g. `/sticksense-script-gen:review Frankenstein. Impressions 900, CTR 3.1%, watched 28%, at 0:30 61%, returning 2%` |
| `/sticksense-script-gen:diamond` | Screen and strengthen a script with the Story Diamond |
| `/sticksense-script-gen:build-video` | Build the video from your voiceover MP3 |

You can also just talk to Claude ("let's make a new video", "review my numbers") and it will use Script Gen.

## Your files

Script Gen keeps everything in the folder you work in:

```
my-channel/
├── channel-profile.md   ← your channel. Edit this whenever your numbers or rules change.
├── channel-log.md       ← every video and its 48-hour numbers
├── ideas/               ← each stage's output (pitches, packages, outline, script, fact check, assets)
└── upload/              ← one upload sheet per video, ready to paste into YouTube
```

You never need to edit the plugin. Everything about your channel lives in `channel-profile.md`, and where the profile and the plugin disagree, your profile wins.

## Use it on claude.ai instead (no Claude Code)

Everything except BUILD VIDEO also works on claude.ai.

1. **Download the skills:** [script-gen.zip](downloads/script-gen.zip) and [story-diamond.zip](downloads/story-diamond.zip) (on each page, click the download button).
2. **Turn on skills:** in Claude, open Settings > Capabilities and turn on code execution ("Create and edit files").
3. **Upload them:** click Plugins in the sidebar (or Customize > Skills), then Add > Upload, and choose each ZIP. Don't unzip them first.
4. **Make a Project** and follow [claude-ai/project-instructions.md](claude-ai/project-instructions.md): upload your channel profile and log to the Project and paste the instructions in.

Skills you upload on claude.ai also appear in Claude Code when you sign in with the same account.

## What's inside

| Path | Contents |
|---|---|
| `skills/script-gen/SKILL.md` | The method: modes, Stages 0-7, gates, REVIEW, REPACKAGE and BUILD VIDEO |
| `skills/story-diamond/SKILL.md` | The Story Diamond: scoring table, tools for each transfer, DIAMOND mode and the interactive diamond |
| `downloads/` | Both skills as ZIP files, ready to upload on claude.ai |
| `skills/script-gen/templates/` | Blank channel profile, channel log and upload sheet |
| `commands/` | The slash commands above |
| `examples/sticksense/` | The real StickSense channel profile, channel log, style guide and an upload sheet, to show what filled-in files look like |
| `claude-ai/` | The same instructions for a Claude.ai Project |

## Honest notes
- Nobody can promise views or click-through. Script Gen gives you A/B title and thumbnail variants to test once a video passes about 1,000 impressions.
- Always read the fact check and the sources before you publish. Claude marks what it's unsure of, but you're the publisher.
- The StickSense numbers in `examples/` are that channel's, not targets for yours.

## Licence
Free and open source under the **MIT licence** (see `LICENSE`).
