# Samurai Scribe skills: the format

Spec version **1**. This is the contract a skill is written against: the file layout, the keys Samurai Scribe reads, and the tools a skill may tell the assistant to use. It is published as `SPEC.md` in the public skills repository (`samuraiscribe/skills`), and Samurai Scribe's own tests fail if the app's tools and the table below ever disagree.

## A skill is a folder

```
<skill-name>/
├── SKILL.md         required
├── examples/        optional: anything the instructions point to
└── references/
```

`SKILL.md` is the cross-tool [Agent Skills](https://agentskills.io) format: a YAML header between `---` lines, then the instructions in plain English (Markdown).

```markdown
---
name: meeting-prep-brief
description: Before a calendar meeting, writes a one-page brief from past meetings with the same people or on the same topic. Use it to get ready for a meeting.
metadata:
  accepts: "calendar_event, meeting"
  suggested_trigger: "before_meeting 15"
  category: "Preparation"
  tested_with: "local, cloud"
  version: "1.0"
  spec: "1"
---
Write a short brief for the meeting that is about to start.

1. Find earlier meetings about the same thing with search…
```

### Header

| Key | Required | Meaning |
|---|---|---|
| `name` | yes | Equal to the folder's name: lowercase letters, digits and single hyphens, at most 64 characters. |
| `description` | yes | What it does **and when to use it**, in one or two sentences. The assistant decides to use a skill from this line alone. |
| `metadata` | no | Samurai Scribe's settings, below. One level of `key: "value"` lines; values are quoted strings. |

Other top-level keys (`license`, …) and other `metadata` keys are allowed and kept exactly as written. That includes `allowed-tools`, which Samurai Scribe keeps but does not read: in the Agent Skills format and in Claude Code it pre-approves tools and narrows nothing, and here what a change may do without asking is the user's setting, never the skill's. List the tools a skill uses under `metadata: tools` instead.

### `metadata` keys

| Key | Meaning |
|---|---|
| `accepts` | What the skill is run on, comma-separated, in the order the app offers them when someone runs it: `meeting` (a meeting in the vault, transcribed or not), `calendar_event` (a calendar meeting, usually one coming up; the run is told its title, time, attendees with their addresses — the user marked `(you)` when known — and invitation), `note` (a note in the vault; the run is told its path, whether it may change it, and its text), `none` (nothing). `none` beside another word makes it optional: `"meeting, none"` runs on a meeting or on nothing. **Declare it**: without it the app guesses — a meeting if the skill has a `document` or suggests `after_meeting`, otherwise nothing. Words reserved for later: `notebook`, `folder`. The app skips a word it does not know, so a skill written for a newer version still runs; the repository's checks refuse one, so a typo fails its pull request. |
| `suggested_trigger` | When the author suggests running it. **Only a hint**: it prefills an automation the user may create. Installing a skill never makes it run by itself. Values: `after_meeting`; `before_meeting` or `before_meeting <minutes>`; `schedule <when>`, where `<when>` is `hourly`, `daily HH:MM`, `weekdays HH:MM` or a weekday and a time (`monday 09:00`), in the user's local time. |
| `requires` | Connections the skill needs, comma-separated **preset ids** from the repository's `connections/` folder (`linear`, `atlassian`), never a name a user gave their own connection. Until each is connected, the library shows **Needs <service> — Connect** on the skill, and an automation doesn't run it. |
| `tools` | The tools it uses, comma-separated: Samurai Scribe's own by name (`digest_transcript, write_document`, from the table under Tools) and those of the connections it requires as `<connection>__<tool>` (`linear__list_teams, linear__save_issue`). **A skill that lists any of the app's own tools is offered only those of them, wherever it runs** — the chat, Run, an automation or a processing step — which keeps a small model on its one job; one that lists none is offered all of them. Of a connection it lists any tool of, a run is offered only those, not the service's other tools, and the app shows them before you install. Every connection tool the instructions name must be listed here. |
| `document` | When the skill runs as a step of a meeting's processing, the name of the document its reply is saved as (`Summary`, `Follow-up email`). |
| `argument-hint` | What a run takes besides what it runs on, as Claude Code's skills say it: `"[language]"`. The skill then gets a field wherever it is run — the Skills page's Run, a menu that runs it, a processing step's row, an automation — labelled from the hint ("Language") and opening on what was given last time, and the chat shows the hint after its name (`/translate-transcript [language]`). What is given replaces `$ARGUMENTS` in the instructions (see below). Free text: there are no types or lists of choices, as in Claude Code. The app also reads it at the top of the header, where Claude Code puts it, so a Claude Code skill copied in works; write it here, since the Agent Skills format has no such key and claude.ai refuses a skill that puts one at the top. |
| `category` | A short label for browsing: `Preparation`, `Follow-up`, `Review`, `Sales`, `Learning`… |
| `tested_with` | `local`, `cloud`, or `local, cloud`: which kinds of model it was checked on. A skill marked `local` was qualified on the app's built-in local model. |
| `version` | The author's own version of the skill. |
| `spec` | The version of this format it was written for: `"1"`. |

**What a run is given follows from when it runs.** An automation after a meeting hands the skill that meeting, one before a calendar meeting hands it that event, and one on a schedule hands it the note the user picked for it, or nothing — so `accepts` should name what each automation a skill suits will give it. The app warns, but does not refuse, an automation that hands a skill something it does not say it accepts.

A meeting may not be transcribed yet: it can still have notes, documents, a calendar event, or a recording under way. A run on a meeting is told what the meeting holds, and a skill that cannot work without a transcript should check and say so ("If the meeting has no transcript yet, say so in one line and stop.").

**When a skill runs is never in the skill.** It runs when the user runs it, when its description fits what they ask the assistant, or when one of the user's own **automations** says so: after meetings, before calendar meetings, or on a schedule. An automation belongs to the user because "only meetings titled *Acme*" means something in one calendar and nothing in another.

Skills written before automations existed carried `trigger`, `schedule`, `minutes_before` and `title_contains` in `metadata`. The app turns those into automations once, keeps them in the file, and does not act on them again. Do not use them in new skills.

## Instructions

Write the steps the assistant should follow, naming the tools it should use. Small local models follow short numbered steps far better than prose. Say what the output must look like, and what to do when the material is not there ("If there are none, say so in one line and stop.").

A skill may change notes anywhere in the vault that the user lets AI edit (Settings → AI Apps → Folder Access; every folder of the vault starts editable, the folders beside it read only) — run in a chat, as a step of a meeting's processing, or by an automation alike. **Who approves** is what differs, and it is always the user's choice, never the skill's:

- **In a chat**, and a run started from the Skills page, changes follow the chat's mode: Ask (none), Review (each waits), Accept edits (edits and new notes apply, with undo), Auto.
- **As a processing step**, the step's row has two settings. *Inside meeting* (Auto unless changed) covers what it writes into the meeting — its documents, written as it runs, or held for review — and changes to the meeting's own notes. *Outside meeting* (Review unless changed; Ask or Accept edits) covers every other note. Its changes reach the vault when the step ends; a queue of meetings never stops for them.
- **By an automation**, the same two settings, on the automation.

Moves and deletes outside a meeting always wait for review, and so does any change to the Skills, Scripts and Dictionary folders.

### Changing a note in the vault

Name the note by its path relative to the vault, with no leading slash — `Weekly/W1_log.md`. Read it with `read_note` first, then change it with `edit_note`, giving `old_text` exactly as it is in the note and the `new_text` to put there; `content` replaces the whole note. The app forgives what a small model gets wrong — a leading `/`, a missing `.md`, the file name alone (`W1_log.md`) when only one note has it — and answers a wrong path with the notes of that name, but a skill that says the path plainly needs none of that.

A skill that works on one note says `accepts: "note"`: run from the Skills page it asks which note, and run in a chat it takes the note attached with `@` (or the one open). Text typed after the skill's name in a chat (`/weekly-todo Weekly/W1_log.md`) reaches it as its arguments (below).

### Arguments: `$ARGUMENTS`

As in Claude Code, a skill's instructions take what its run was given — what is typed after its name in a chat (`/translate-transcript German`), what is put in its field, what an automation or a processing step gives it — wherever they say `$ARGUMENTS`. With nothing given it is left empty, so say what to do then ("If no language is given above, ask the user which one, and stop."). Instructions that never say `$ARGUMENTS` are given what was typed at the end, as "For this run: …". Give the skill an `argument-hint` so the app offers a field for it. The assistant, running a skill itself with `use_skill`, passes them as `arguments`. Only `$ARGUMENTS` is replaced: Claude Code's `$0`, `$1` and named arguments are not, yet.

```markdown
---
name: weekly-todo
description: Ticks off what got done this week in a weekly log, and adds what came up. Use it on the week's log note.
metadata:
  accepts: "note"
---

1. Read the note with read_note.
2. For each task under "## To do" that is done, change `- [ ]` to `- [x]` with edit_note.
3. Add anything new under "## To do" as `- [ ] ` lines.
4. Say in one line what you changed.
```

## Tools

A skill may name these tools. Where it runs decides which are offered:

- **Chat**: the in-app assistant, whether the user ran the skill or an automation did.
- **AI apps**: Claude Desktop, Claude Code, Codex, Cursor and other MCP clients connected to Samurai Scribe.
- **Processing step**: the skill as a step of a meeting's processing profile.

| Tool | Chat | AI apps | Processing step | What it does |
|---|:-:|:-:|:-:|---|
| `search` | ✓ | ✓ | ✓ | Search everything, by name or content: transcripts (lines with meeting ids and times), every meeting's notes, titles, speakers, and the user's notes elsewhere — with the text of the PDFs, Word files, decks and text files beside them. With `meeting_id`, one meeting. |
| `list_meetings` | ✓ | ✓ | ✓ | Meetings by date or title, newest first. |
| `list_tags` | ✓ | ✓ | ✓ | Every tag the user's meetings carry, with how many meetings carry each, most used first. |
| `upcoming_meetings` | ✓ | ✓ | ✓ | Calendar meetings ahead, with attendees, linked to their meeting if one exists. |
| `get_meeting` | ✓ | ✓ | ✓ | One meeting: title, date, speakers, its notes and folder, and its calendar event's attendees as `Name <email>`, the user marked `(you)` when known. |
| `read_transcript` | ✓ | ✓ | ✓ | A meeting's transcript, a window at a time (`from_seconds`). |
| `speaker_stats` | ✓ | ✓ | ✓ | How the talking was shared: each speaker's share, turns, longest stretch, pace and questions asked, and which speaker is the user when known. |
| `digest_transcript` | ✓ |  | ✓ | Reads a whole meeting for one instruction and returns the notes; the way to read a long meeting on a small model. |
| `read_document` | ✓ | ✓ | ✓ | One of a meeting's notes by name: `Summary`, `Notes`, or any other in its folder — or, by its file name, the text of a PDF, Word file or deck there. |
| `list_folder` | ✓ | ✓ | ✓ | What a folder holds: folders, notes, and the files read as text. |
| `read_note` | ✓ | ✓ | ✓ | Any note's text, by its path — a meeting's included — or the text of a PDF, Word file, PowerPoint deck (slides and speaker notes) or text file. Files are read-only. |
| `create_note` | ✓ | ✓ | (✓) | Propose a new note. |
| `edit_note` | ✓ | ✓ | (✓) | Propose changes to a note. |
| `move_note` | ✓ | ✓ | (✓) | Propose moving a note. |
| `delete_note` | ✓ | ✓ | (✓) | Propose moving a note to the trash. |
| `edit_transcript` | ✓ | ✓ | ✓ | Propose changes to a meeting's transcript, read first with `read_document` (name `Transcript`): `replace` (find and replace everywhere), exact `edits`, or the whole `content`. Renaming a speaker on every line (`[[Speaker 2]]` → `[[Full Name]]`) names that person, unconfirmed until the user confirms; a line split from the one before it is headed `### ~ [[Name]]` and the app works out its time. An edit that drops much of the meeting is refused unless `allow_removal` is true. |
| `rewrite_transcript` | ✓ |  | ✓ | Propose a meeting's whole transcript changed for one instruction (misheard words, punctuation, consistent names and terms; with `allow_removal`, lines the user asked to remove), read and rewritten a part at a time to fit the model; a part that comes back with lines missing is left as it was. |
| `translate_transcript` | ✓ |  | ✓ | Propose a meeting's whole transcript in another `language`, translated a part at a time; every line keeps its time and speaker, and a part that comes back with lines missing, emptied or given to another speaker is left as it was. |
| `rename_person` | ✓ | ✓ | (✓) | Propose renaming a person the user has named, in every meeting they speak in. |
| `tag_meeting` | ✓ | ✓ | ✓ | Add tags to a meeting (`add`) or take them off (`remove`), normalized as the app's tag dialog does (`#Client Acme` → `Client-Acme`); answers the meeting's tags afterwards. On the meeting a processing step works on it applies at once, as `set_title` does; anywhere else it is an edit to the meeting's note, which the user reviews like any other. |
| `list_notebooks` | ✓ | ✓ | ✓ | The user's notebooks and the meetings in each. |
| `create_notebook` | ✓ | ✓ | (✓) | Propose a notebook. |
| `add_to_notebook` | ✓ | ✓ | (✓) | Propose adding meetings to a notebook. |
| `list_skills` | ✓ | ✓ | ✓ | The user's skills. |
| `use_skill` | ✓ | ✓ | ✓ | Another skill's instructions, with `arguments` in place of its `$ARGUMENTS`. |
| `create_skill` | ✓ | ✓ | (✓) | Propose a new skill. |
| `check_change` | ✓ | ✓ |  | Whether a proposed change was kept. |
| `read_memory` | ✓ | ✓ | ✓ | What the user asked the assistant to remember about them. |
| `remember` | ✓ |  |  | Propose a line for that memory. |
| `edit_memory` | ✓ |  |  | Propose changes to that memory. |
| `draft_email` | ✓ |  |  | Offer an email draft (to, subject, body, and the `meeting_id` it follows up) that the user opens in their mail app or Gmail with one click. Nothing is sent. A draft with a `[placeholder]` in it, or addressed to the user, is refused. |
| `write_document` |  |  | ✓ | Write a document into the meeting being processed. |
| `set_title` |  |  | ✓ | Name the meeting being processed. |

(✓): offered to a processing step unless its row's *Outside meeting* is Ask: these change something outside the meeting.

**A processing step has the chat's tools**, less four that cannot work there (`check_change`, `draft_email`, `remember`, `edit_memory`), plus `write_document` and `set_title`; a skill that lists its tools under `tools` is offered only those. What a step changes follows its row's two settings, *This meeting* and *Elsewhere*: applied when the step ends (Auto, Accept edits), or waiting for the user (Review) — and then **the run waits with it**: the steps after it, and the automations that follow a meeting's processing, run once the user has kept or discarded what waits. A step that changes the transcript or notes and writes no document ends with a sentence or two on what it changed, kept as the note on that change rather than saved as a document.

A skill meant for both the app and AI apps should read meetings with `read_transcript`, not `digest_transcript`. A connection's tools (once connected) are named `<connection>__<tool>`; a skill that uses them lists the connection in `requires` and the tools in `tools`, and its runs are offered only those.

## Connections (the repository's `connections/` folder)

A connection is an address, not code: the service runs its own MCP server, and the app connects to it.

```
connections/<id>/
├── connection.json
├── logo.png          a square PNG, 128–1024 px, as the brand ships it
└── logo-dark.png     optional, for dark mode
```

```json
{
  "id": "example-tracker",
  "name": "Example Tracker",
  "url": "https://mcp.example-tracker.com/mcp",
  "auth": "oauth",
  "description": "Turn action items into issues.",
  "category": "tasks",
  "suggested": { "create_issue": "ask" }
}
```

| Key | Meaning |
|---|---|
| `id` | Equal to the folder's name. What skills put in `requires`. |
| `name` | As the service writes its own name. |
| `url` | The service's own remote MCP server. |
| `auth` | `oauth` (the user signs in on the service's page) or `api_key` (the user pastes a key). |
| `client_id` | Only for a service that does not let apps register themselves: Samurai Scribe's public OAuth client id there. |
| `description` | One line, at most 120 characters, on what it is for beside meetings. Shown under its name. |
| `category` | How the app groups it: `tasks`, `docs`, `crm`, `scheduling`, `chat` or `files`. |
| `suggested` | Starting permissions for named tools: `allow` or `ask`. Any tool not named starts at Allow if the server marks it read-only, else Ask. A preset can never start a tool at "allow in automatic runs". |

Only services with an official remote MCP server are listed. Logos are used to name the service, following its brand guidelines.
