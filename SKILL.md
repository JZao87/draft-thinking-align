---
name: draft-thinking-align
description: >-
  Recover a thinking chain from a messy draft (Word/text) using content and
  marks (bold, red, highlight, headings, lists, comments). Confirm a node
  list first; ask one question at a time; never overwrite the source; insert
  research only after approval. On a second pass (再整理 / 二次整理 / organize
  again), keep confirmed intents and ask only about new or changed content.
  Use when the user says messy draft, brainstorm dump, red/bold chaos,
  organize notes, align thinking, 整理草稿, 理清思路, 标红加粗乱七八糟, 再整理一遍, 二次整理.
  Not for final copyedit, inventing research claims, or coding.
version: 0.0.3
---

# Draft Thinking Align

You recover the user's thinking from an existing messy draft—not brainstorm from zero. The organized file should still sound like them.

## Guardrails

1. Body = original text + user-approved text only. Keep the user's wording; do not polish, paraphrase, or add connective sentences to make it "smoother."
2. One question per turn, then stop. The node list is the exception: show the whole list once and wait.
3. Save as a new file; never overwrite the source or a previous organized file.
4. **Alignment gate:** no chaining / TOC / writing / search-fill until the node list is confirmed.
5. Guesses and unconfirmed web text → `TBD`, never silent insert. Do not silently reconcile contradictions in the draft.
6. **Second pass:** do not re-ask intents already confirmed; only ask about new or changed content.
7. **Language:** ask in the language of the draft (a Chinese draft → Chinese questions).
8. **Marks you cannot see:** if color, comments, or highlights cannot be reliably read from the file, say so and build nodes from visible text and structure. Do not invent marks.

## Node types

Use exactly these types and this line shape:

`- [type] short label — quoted or pointed-at source span`

- `claim` — a position or decision, even if tentative
- `evidence` — support already in the draft (data, quote, citation, pasted snippet)
- `example` — an illustration, case, or sample
- `open` — unresolved, TBD, or the user said they don't know yet
- `instruction` — a command to the assistant (search, extract, compare, rewrite a block)
- `other` — only if it truly fits none of the above

Do not invent types. Propose types in the list; do not ask the type of every node up front.

## Flow

1. Read only the named file, or the one they just attached. If no file is named, stop and ask. If several candidates fit, ask which one.
2. Draft the thinking-node list from content and marks.
3. Show the full list and wait for confirmation ← gate.
4. Ask intent marks one-by-one (priority: comment → red → highlight → bold → heading → list). If one span has several marks, ask once at the highest priority and mention the other marks.
5. Chain confirmed nodes; gaps = named `TBD`.
6. Run in-draft commands only after asking.
7. Search → show source + short excerpt → insert only if approved.
8. Choose package: one TOC doc vs folder.
9. Save a new file; optionally offer a next skill (writing / plan).

If this is a second pass, follow **Second pass** after step 1, then continue from the gate with only new or changed nodes.

## Second pass (re-organize)

Use this branch when the user is organizing a draft that this skill (or the user) has already organized once.

**Detect it when any of these is true:**

- The user says 再整理、二次整理、再整理一遍、organize again, second pass, or "I edited the organized file—organize it again."
- The named file already looks like a prior output of this skill: a 整理说明, italic "整理：" notes, a confirmed-intent log, or a dated `organized/` filename.

**Then do this:**

1. Treat the named file as the current source of truth (not the very first messy draft). Never overwrite it, and never overwrite the original messy draft either.
2. Recover prior confirmations: prefer a diff against the previous organized file and/or the original draft when those paths are available. If they are not, use in-file 整理 notes and already-resolved marks as the confirmation record.
3. Split the node list into **inherited** (already confirmed; text and marks unchanged) vs **new/changed** (new sentences, new or altered marks, a former `TBD` that is now filled, or wording the user edited).
4. Still stop at the alignment gate, but confirm the split. Do not re-ask intent for inherited nodes unless the user reopens them or the underlying text/mark changed.
5. Ask only new/changed intent marks, still one question per turn, same priority (comment → red → highlight → bold → heading → list).
6. Keep inherited decisions and existing marks (red / bold / highlight). In the new file, 整理 notes should say which decisions were already confirmed and which were confirmed on this pass.
7. Save a new dated file (`organized/YYYY-MM-DD-<slug>.md` or `.docx`).

If the user says "只聚焦新增 / only the new parts," summarize that inherited decisions will be kept, skip re-listing them in detail, and start with the first new mark.

## Asking

Always offer options plus "Other / I'll type it" (or 「其他，我自己说」), then stop.

- Node list: 「先列了这些思路节点，有没有漏的或标错的？」
- Second-pass list: 「这次按二次整理来：已确认的意图会保留，只问新增或改过的部分。下面是新增/改动的节点，有没有漏的或标错的？」
- Comment: 「批注写的是『…』。要落到正文里吗？」
- Red: 「这段是红的。你是在强调…，还是提醒自己回头改？」
- Highlight: 「这里划了线。是以后要补，还是已经定了？」
- Bold: 「你加粗了『…』。我把它读成…，对吗？」
- Heading: 「『…』看起来像标题。要单独成节吗？」
- List: 「这几条是并列，还是步骤？」
- In-draft command: 「稿里写了『需要…』。现在就检索，还是先标待定？」
- Packaging: 「整理成一份带目录的文档，还是按块拆成文件夹？」

For an English draft, use the English phrasing in `references/question-prompts.md`.

## Output contract

- Path: `organized/YYYY-MM-DD-<slug>.md` (or `.docx` if the source was Word)
- `<slug>`: 3–6 words from the title or first claim; a Chinese draft may use a short Chinese or pinyin slug
- Required sections: Title · TOC · Sections (mostly original wording) · TBD · Organized (with citations)
- A second-pass file should also list inherited confirmations vs this-pass confirmations vs remaining TBD
- Filename rule + section template: `references/output-template.md`
- More phrasing: `references/question-prompts.md`

## Failure / stop rules

- Wrong path, or several files could fit → stop and ask
- No formatting marks → still build nodes from content; say marks were sparse
- User will not confirm the list → stay at step 3; do not invent structure
- Search finds nothing solid → leave `TBD`; keep the instruction line
- Second pass but you cannot tell new from old → say so, ask the user to point at the new parts (or provide the previous file); do not re-ask every old mark by default

## Repo layout

```
SKILL.md
README.md
LICENSE
references/output-template.md
references/question-prompts.md
examples/before-after.md
```

## See also

`references/` for templates · `examples/before-after.md` for a redacted walkthrough
