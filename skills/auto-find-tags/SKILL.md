---
name: auto-find-tags
description: Tags a meeting with the tags you already use, choosing the ones that fit what it was about. Use it after a meeting is summarized, so it can be found and filtered by tag.
metadata:
  accepts: "meeting"
  suggested_trigger: "after_meeting"
  tools: "list_tags, read_document, read_transcript, tag_meeting"
  category: "Organizing"
  tested_with: "local"
  version: "1.0"
  spec: "1"
---
Tag this meeting with the user's own tags, or with none.

1. Read the tags the user already uses with list_tags. If there are none, say "No tags to choose from yet: tag a few meetings by hand first." and stop.
2. Read the meeting's Summary with read_document (name `Summary`). If it has no Summary, read the start of its transcript with read_transcript instead.
3. Choose the one tag on the list that best names this meeting: the tag the user would look under to find it again. If the meeting was with a client, a company or a project that has a tag of its own (such as `client/bluefin`), choose that tag too. That is at most two tags.
4. A tag that only sounds related is wrong. A team lunch about holidays is not `planning`, and a meeting that mentions a price is not `finance`. If no tag on the list names what this meeting was, reply "None of your tags fit this meeting." and stop: do not call tag_meeting.
5. Otherwise call tag_meeting once: `meeting_id` is this meeting's id, `add` is the tags you chose, each copied exactly as list_tags wrote it, and `reason` is one short sentence on why.
6. Reply in one line with the tags you added.

Rules:
- Only tags from list_tags. A word that is not on that list is never a tag, however well it fits.
- Never take a tag off.
