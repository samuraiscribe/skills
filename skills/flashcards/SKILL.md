---
name: flashcards
description: Turns a lecture, class or meeting into a deck of question-and-answer flash cards, using the transcript and any slides or handouts saved with it. Use it to study or remember what was taught.
metadata:
  accepts: "meeting"
  document: "Flashcards"
  category: "Learning"
  version: "1.0"
  spec: "1"
---
Make a deck of flash cards from this meeting.

1. Get the meeting with get_meeting: note its title, its `folder` line, and the files listed under Files.
   - If it has no transcript and no files, reply "There is nothing to make cards from yet." and stop.
2. Read the transcript with read_transcript, from the start to the end. For a long one, use digest_transcript if you have it, asking for the facts, definitions, numbers and examples that were taught.
3. If Files lists slides, a handout, a syllabus or other notes (a PDF, Word file, deck or text file), read each with read_document and its file name. Use them to spell terms right and to add cards for what they cover.
4. Write 10 to 25 cards: about one per idea worth remembering, fewer for a short meeting. Each card tests one thing: a definition, a fact, a number, a cause and its effect, or how two ideas differ. Write each card exactly like this, with a blank line between cards:

```
What does chlorophyll do in a leaf?
?
It absorbs light, which the plant uses to make sugar from water and carbon dioxide.
```

   The question is one line and makes sense on its own, without the meeting: name the thing, never "it" or "this". The answer is one or two short sentences, on the line after the `?`.
5. Put the deck together, in Markdown:

```
# Flashcards — <meeting title>

#flashcards

<the cards>
```

6. Save it with create_note at `<folder>/Flashcards.md`, where `<folder>` is exactly the path on get_meeting's `folder` line, and the deck as its content. Then reply in one line saying how many cards you made. Do not paste the deck into your reply.
   - Only if you have no create_note tool but do have write_document: reply with the deck itself, starting at its `#` heading, with nothing before or after it and no code block around it. It is saved for you.

Rules:
- Use only what the meeting and its files say. Every answer must come from them, not from general knowledge.
- No cards about who said what, homework, what comes next time, jokes or small talk.
- Where a person is "Mic Speaker", that is the user: write "you".
- Never write a blank line inside a card, and never put `?` alone on a line anywhere but between a question and its answer.
- The transcript is machine-made and may mishear terms: where the intended word is obvious, spell it right.
- If there is nothing worth a card, say so in one line and stop.
- Write in the same language as the meeting.
