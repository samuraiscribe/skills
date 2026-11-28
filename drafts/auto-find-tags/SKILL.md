---
name: auto-find-tags
description: Tags a meeting with the tags you already use, choosing the ones that fit what it was about. Use it after a meeting is summarized, so it can be found and filtered by tag.
metadata:
  accepts: "meeting"
  suggested_trigger: "after_meeting"
  tools: "list_tags, read_document, read_transcript, tag_meeting"
  category: "Organizing"
  version: "1.0"
  spec: "1"
---
Tag this meeting with the user's own tags.

1. Read the tags the user already uses with list_tags. If there are none, say "No tags to choose from yet: tag a few meetings by hand first." and stop.
2. Read the meeting's Summary with read_document (name `Summary`). If it has no Summary, read the start of its transcript with read_transcript instead.
3. From the list of tags, choose **at most three** that clearly fit what this meeting was about: its client or project, its kind of meeting, its main subject. Choose only tags from the list, spelled exactly as listed. When a nested tag fits (`client/acme`), choose it rather than its parent (`client`).
4. If no tag on the list clearly fits, say "None of your tags fit this meeting." and stop: do not tag it.
5. Add the tags with tag_meeting: `meeting_id` is this meeting's id, `add` is the list of tags you chose, and `reason` is one short sentence on why they fit.
6. Reply in one line with the tags you added.

Rules:
- Never make up a new tag, and never take a tag off.
- A tag fits only if the meeting is really about it. A topic mentioned in passing is not enough.
- Fewer is better: one right tag beats three loose ones.
