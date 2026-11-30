---
name: flashcards
description: Turns a lecture, class or meeting into a deck of question-and-answer flash cards, using the transcript and any slides or handouts saved with it. Use it to study or remember what was taught.
metadata:
  accepts: "meeting"
  document: "Flashcards"
  category: "Learning"
  tested_with: "local"
  version: "1.0"
  spec: "1"
---
Make a deck of flash cards from this meeting and save it as a note with create_note. The deck goes in the note, never in your reply.

1. Get the meeting with get_meeting: note its title, its `folder` line, and the files listed under Files.
   - If it has no transcript and no files, reply "There is nothing to make cards from yet." and stop.
2. Read the transcript with read_transcript, from the start to the end. For a long one, use digest_transcript if you have it, asking for the facts, definitions, numbers and examples that were taught.
3. If Files lists slides, a handout, a syllabus or other notes (a PDF, Word file, deck or text file), read each with read_document and its file name. Use them to spell terms right and to add cards for what they cover.
4. Decide whether anything is worth a card: a definition, a fact, a number, a reason, a decision, or how two ideas differ. If the meeting is only chat (weekends, travel, food, jokes), reply "Nothing in this meeting to make cards from." and stop. Do not call create_note.
5. Write 10 to 25 cards, fewer for a short meeting, one idea each. Every card is exactly three lines, and cards are separated by one blank line:

```
What does chlorophyll do in a leaf?
?
It absorbs light, which the plant uses to make sugar from water and carbon dioxide.
```

   - Line 1, the question: makes sense on its own, without the meeting. Name the thing, never "it" or "this".
   - Line 2: only `?`.
   - Line 3, the answer: one or two short sentences.
6. Call create_note with:
   - path: `<folder>/Flashcards.md`, where `<folder>` is exactly the path on get_meeting's `folder` line
   - content: `# Flashcards — <meeting title>`, a blank line, `#flashcards`, a blank line, then the cards
   Then reply in one line: how many cards you made. Do not repeat the cards.
   - Only if you have no create_note tool but do have write_document: reply with that content itself, starting at its `#` heading, with nothing before or after it and no code block around it. It is saved for you.

Rules:
- Use only what the meeting and its files say. Every answer must come from them, not from general knowledge.
- No cards about who said what, homework, or what the next class or meeting will cover.
- Where a person is "Mic Speaker", that is the user: write "you".
- The transcript is machine-made and may mishear terms: where the intended word is obvious, spell it right.
- Write in the same language as the meeting.
