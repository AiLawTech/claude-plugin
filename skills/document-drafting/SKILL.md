---
name: document-drafting
description: Draft, revise and export an agreement with AI Lawyer. Use when the user asks to draft or write an agreement, contract, NDA, lease or similar document, to change a clause in a drafted agreement, to save a new version, or to get a PDF or Word file.
---

# Drafting an agreement

AI Lawyer drafts through a short dialogue: it asks questions, proposes an outline, then generates the text. Your job is to carry that dialogue faithfully and to hand over a draft the user knows is a draft.

## Start

Call `draft_agreement` with what the user wants, in their words: the kind of agreement, the parties, and anything they have already decided. Set `tone` only if they asked for a professional or a casual style.

## Carry the dialogue

AI Lawyer replies with a question, often with a suggested answer.

- **Pass each question to the user as it is.** Do not answer for them, and do not invent names, amounts, dates or addresses. If they accept the suggestion, send that.
- Send the user's answer back with `draft_agreement` and the same `agreement_id`.
- When the tool says the user may answer **Skip**, the remaining questions are optional. Ask whether they want to add anything, and send `Skip` if not.
- When it shows an outline and says the user may answer **Continue**, show the outline, ask whether it is right, and send `Continue` or their changes.

When the tool reports that the agreement is being generated, wait a minute or two and read it with `get_agreement`. A long text comes in several calls; continue from `next_line` until you have all of it.

## Hand over the draft

Tell the user:

- what was drafted and for whom
- which details came from their answers and which were left as AI Lawyer's standard wording
- what is still blank or bracketed and needs their decision

Say that it is an AI-generated draft for review, not advice from a licensed lawyer, and that a qualified lawyer should review it before anyone signs.

## Revise

To change the text, take the current version from `get_agreement`, make the change the user asked for and nothing else, and save the whole agreement with `save_agreement_version`. The earlier version is kept. Clause numbers are kept exactly as written; other formatting of the earlier version is not carried over, so tell the user if the layout will change.

A generated agreement cannot be sent back into the drafting dialogue. Changes after generation are made by saving a new version.

## Export

`export_agreement` returns a link to a PDF or Word file that works for 15 minutes. Give the link to the user exactly as written.

## Judgment

- **Never fill a blank with a plausible value.** A wrong party name or amount in a signed agreement is worse than a visible gap.
- **Do not promise that a clause will hold.** Whether it is valid depends on the jurisdiction and the facts.
- **Do not delete an agreement to start again** without asking. Deleting the chat of a drafted agreement deletes the agreement.
