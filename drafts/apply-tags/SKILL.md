---
name: apply-tags
description: Adds the tags you name to a meeting, exactly those and no others. Use it to tag a meeting by name (/apply-tags Client-Acme Weekly), or as a processing step that always adds the same tags.
metadata:
  accepts: "meeting"
  argument-hint: "[tags]"
  tools: "tag_meeting"
  category: "Organizing"
  version: "1.0"
  spec: "1"
---
Add the tags named below to this meeting. Never choose a tag yourself.

Tags given for this run: $ARGUMENTS
Tags always added: none

1. Make the list of tags: the tags given for this run, then the tags always added (unless that line says none).
   - If there is a comma, the tags are separated by commas: `#Client Acme, Weekly` is two tags, `#Client Acme` and `Weekly`.
   - If there is no comma, each word is one tag: `Client-Acme Weekly` is two tags.
   - Write each tag exactly as given. Do not correct, translate or shorten it.
2. If the list is empty, reply "No tags given: name the tags to add, like /apply-tags Client-Acme Weekly." and stop. Do not call tag_meeting.
3. Call tag_meeting once: `meeting_id` is this meeting's id, `add` is the list of tags, and `reason` is "Tags you asked for."
4. If tag_meeting answers that a tag "is not a tag", call it again with the list minus that tag. Do not change the refused tag into another spelling. If no tag is left, reply "None of these can be a tag: <the tags>. A tag uses letters, numbers, - _ and /." and stop.
5. Reply in one line with the meeting's tags as tag_meeting answered them: "This meeting's tags are now: …", or "Once you keep the change, this meeting's tags will be: …" when it says the change waits for you. Then name any tag that was refused.

Rules:
- Add only the tags in the list. Never make up, guess or add a tag that is not in it, even if it would fit the meeting.
- Never take a tag off: do not use `remove`.
- The app spells the tags for you (`#Client Acme` becomes `Client-Acme`). Report them as it answers them.

To add the same tags every time, for example as a step of a processing profile that is only for one client, either put the tags in the step's Tags field, or copy this skill to a folder with a new name (`apply-tags-acme`, and the same on its `name:` line) and change "none" on the "Tags always added" line to the tags, separated by commas.
