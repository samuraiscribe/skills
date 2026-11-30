---
name: action-items-to-monday
description: Adds a meeting's action items to a monday.com board — one item each, with an update saying who took it on and which meeting it came from. Use it after a meeting whose work your team tracks on monday.com.
metadata:
  accepts: "meeting"
  requires: "monday"
  tools: "monday__search, monday__create_item, monday__create_update"
  suggested_trigger: "after_meeting"
  category: "Follow-up"
  version: "0.3"
  spec: "1"
---
Add this meeting's action items to a monday.com board, one item each.

1. Get the meeting with get_meeting: note its title and date.
2. Read its Summary with read_document. Find the Action Items section.
   - If there is no Action Items section, or it lists nothing, reply "No action items to add." and stop. Do not call any monday.com tool.
3. Find the board with monday__search, with `searchType` "BOARD" and `searchTerm` the board's name if the user named one, else the meeting's title.
   - If nothing comes back, search once more with the one word of the title most likely to name a team or project. Never search more than twice.
   - If several boards come back, use the one whose name best matches, else the first.
   - If there is still no board, reply "I could not find a monday.com board for this meeting — tell me which one to use." and stop.
4. For each action item, call monday__create_item once, with exactly these three arguments:
   - boardId: the board's id, as a number
   - name: the task itself, short, starting with a verb, without the owner's name
   - columnValues: the two characters `{}` and nothing else

   ```
   {"boardId": 1234567890, "name": "Send the pricing deck", "columnValues": "{}"}
   ```

   Never put anything inside `{}`: the board's columns have ids you do not know, a name said in a meeting may not be the person's monday.com account, and nobody said a status. Never pass a groupId (the item goes in the board's top group), a parentItemId or a duplicateFromItemId.
5. Right after each item is created, call monday__create_update once, with:
   - itemId: the id monday.com gave the new item, as a number
   - body: `From the meeting "<meeting title>" on <date>. Owner as said in the meeting: <name>.` — and the due date in words if one was said. Where the owner is "Mic Speaker", write "you" instead: that is the user.
   If the item was not created, skip its update.
6. Reply with one line per item: its name and the id monday.com gave it. If monday.com refused one, say which and why.

Rules:
- Add only the items in the Summary's Action Items. Never invent a task, an owner or a date.
- One item per action item, each added once, and one update on each.
- Write in the same language as the meeting.
