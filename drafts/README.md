# Drafts

Skills here are not published: they did not pass qualification on Samurai
Scribe's built-in local model (Qwen 3.5 4B), and nothing is shipped untested.
The app never lists them.

| Skill | What goes wrong on the local model |
|---|---|
| [auto-find-tags](auto-find-tags/SKILL.md) | Ran 9 Dec 2026, three rounds of wording, 48 runs (`qualify_tag_skills`). On the four meetings a tag fits it always found it (32 of 32) and stopped in a vault with no tags, but it adds loose tags: a second, wrong tag in 13 of those 32 (`product`, `lecture`, `sales`), tagged a dinner conversation that fits nothing in 6 of 8 runs, and twice made up a tag not on the list (`client/lumen`). Not fit for the 4B as written; untried on a cloud model. |
| [apply-tags](apply-tags/SKILL.md) | Ran 9 Dec 2026, three rounds of wording, 56 runs. As a processing step with tags in its field it tagged the meeting right in 7 of 8 runs; by hand one, two and `#Client Acme, Weekly` were right in most. But each round's wording broke a case the last had fixed: with no tags given it twice took the meeting's people as tags and twice copied its own example; after `a.b` was refused it tagged `a` and `b`, or `none`; one wording merged `Client-Acme Weekly` into one tag. An empty `$ARGUMENTS` reads as nothing, and `[$ARGUMENTS]` fixed that case alone. Splitting and checking tags is not a model's job: an app step that adds a profile's tags itself would do this every time. |
| *(earlier)* | follow-up-email passed in October 2026 once the app kept a draft that could not be sent as it stands from reaching the user (`draft_email` refuses placeholders, transcript labels, empty sections, the user's own address and addresses not invited). |

These were written for the connections added in October 2026 and have not run
against a live account yet. Each tool name comes from the service's own source
or documentation; the arguments marked in each still need a real `tools/list`.

| Skill | What is not yet known |
|---|---|
| [action-items-to-todoist](action-items-to-todoist/SKILL.md) | Nothing beyond qualification: tool names and fields are from Doist's own source. |
| [action-items-to-clickup](action-items-to-clickup/SKILL.md) | The task tool's field names beyond `name` and the list id. |
| [meeting-notes-to-notion](meeting-notes-to-notion/SKILL.md) | Where a page with no `parent` lands. |
| [call-notes-to-attio](call-notes-to-attio/SKILL.md) | The search, note and task tools' argument names: Attio documents only the tool names. |

Calendly was tried and taken out: its server lets apps register, then refuses
any sign-in that returns to `http://127.0.0.1`, which is how every desktop
sign-in returns (`scripts/check_connections.py --register` shows it). It needs
an https return address — a page on `hub.samuraiscribe.com` that hands the
browser back to the app — before it can come back.

A Jira skill is waiting on one question: Atlassian's v2 address may offer two
general tools (`discover`, `execute`) rather than its own, unless asked for
`?tools=all`, and a skill can only list tools by name.

To move one to `skills/`, make it pass on short, medium and long meetings —
including one where it has nothing to report — and say what you tested in the
pull request.

## Qualifying action-items-to-monday

Published on 30 Nov 2026 without this run, at Karl's call, as an exception
to the rule above: it passed six runs on the local model against a stand-in
server built from monday's open-source toolkit, but has not met a live board.
These steps still confirm it; run them with `QUALIFY_SKILLS_DIR=<this repo>/skills`.

It needs a monday.com account. Use a test workspace: every run adds real items.

1. In monday.com, make a board named **Weekly product sync** (the title of the
   app's `weekly-product-sync` fixture) in a workspace you can throw away.
2. From the app repository's `rust_backend` on `dev`, list the hosted server's
   real tools, signing in once on monday's page when the link is printed:

   ```bash
   QUALIFY_STATE_DIR=~/.samurai-qualify QUALIFY_CONNECT=monday QUALIFY_LIST_TOOLS_ONLY=1 QUALIFY_SKILLS_DIR=<this repo>/drafts cargo test --release --test summary_qualification qualify_the_skill_library -- --ignored --nocapture
   ```

   In `monday-tools.md` beside the report (`.dev/qualification/…`), check that
   `search` takes `searchType` (with `BOARD`) and `searchTerm`, that
   `create_item` takes `boardId`, `name` and `columnValues` with `groupId`
   optional, and that `create_update` takes `itemId` and `body`. Fix the skill
   first if any differs.
3. Run the skill, approving its actions as they come:

   ```bash
   QUALIFY_STATE_DIR=~/.samurai-qualify QUALIFY_CONNECT=monday QUALIFY_APPROVE=1 QUALIFY_SKILLS=action-items-to-monday QUALIFY_SKILLS_DIR=<this repo>/drafts cargo test --release --test summary_qualification qualify_the_skill_library -- --ignored --nocapture
   ```

   The test build reads the local model from the checkout's own `models/llm`
   (link it to the app's models folder if it is empty). It runs on
   `weekly-product-sync` only; add
   `"action-items-to-monday" => vec!["weekly-product-sync", "dipco-s02"]` to
   `tried_on` in that test to also run it on a meeting with no action items.
4. Pass means: on **Weekly product sync**, three new items in the top group
   (release notes, the PDF export crash, the pricing page copy), named without
   the owner, no person, status or date set, each with one update
   `From the meeting "Weekly product sync" on <date>. Owner as said in the meeting: …`
   — Lena, Omar, and "you" for the third; on `dipco-s02`, the reply
   "No action items to add." and no monday.com call in the report.
5. Run it once more from the app itself (Connections → monday.com → Connect,
   then copy this folder into the vault's `Skills/` and run it from the Skills
   page on a real meeting), to see the approval cards: two per item, since both
   tools write.
6. Then move the folder to `skills/`, add `tested_with`, list it in the main
   README and take its row out of this file.

