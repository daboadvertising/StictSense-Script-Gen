---
description: Set up Script Gen for your channel: create your channel profile and channel log in this folder.
argument-hint: "[channel name or details]"
---
Set up Script Gen in the current working folder. Use the `script-gen` skill's templates in `<plugin root>/skills/script-gen/templates/`.

1. If `channel-profile.md` already exists here, show its Channel and Numbers sections and ask whether to edit it or keep it. Stop there if they keep it.
2. Otherwise ask, in plain language and in ONE message, only for what fills the profile:
   - channel name and art style (one line)
   - the lane: the kind of topics they make, and what every video must make the viewer feel
   - who watches (age, gender, where they come from) if they know
   - the voice of the narration
   - their numbers if they have them: CTR, % watched, % still watching at 0:30, returning viewers (or "no data yet")
   - 2-4 past videos or Shorts that did well
   - 3-5 peer channels in their lane
   - their thumbnail look (background, text colours) and any rule they always want followed
   Tell them they can answer "use the StickSense example" to start from `<plugin root>/examples/sticksense/channel-profile.md` and edit later.
3. Write `channel-profile.md` from the template with their answers. Keep the template's headings. Fill anything they skipped with a sensible default and mark it `(default, edit me)`.
4. Copy `templates/channel-log.md` to `channel-log.md` here if it doesn't exist. If they pasted past videos with numbers, add them as log lines.
5. Create empty `ideas/` and `upload/` folders.
6. Finish with what was created and the next step: `/sticksense-script-gen:new-video`.

Details from the user: $ARGUMENTS
