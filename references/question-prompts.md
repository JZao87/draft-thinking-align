# Question prompts (one at a time)

Ask in the language of the draft. Chinese examples are in `SKILL.md`; English ones are below. Always offer options plus "Other / I'll type it" (or 「其他，我自己说」), then stop.

## Confirming the node list

- zh: 「先列了这些思路节点，有没有漏的或标错的？」
- en: "Here's a first pass at your thinking nodes—anything missing or off?"

## Second pass (re-organize)

After splitting inherited vs new/changed:

- zh: 「这次按二次整理来：已确认的意图会保留，只问新增或改过的部分。下面是新增/改动的节点，有没有漏的或标错的？」
- en: "This looks like a second pass. I'll keep the confirmed intents from last time and only ask about the new parts. Here's the new/changed node list—anything missing or off?"

If the user says only focus on new content, do not re-ask inherited marks. Start with the first new intent mark.

## Intent marks

- Comment: "The note says '…'. Apply that to the body?"
- Red: "This is in red. Are you stressing …, or flagging it to revisit?"
- Highlight: "This is highlighted. Reminder to fill later, or already decided?"
- Bold: "You bolded '…'. I read that as … — fair?"
- Heading: "'…' looks like heading level N. Its own section?"
- List: "Are these peer points or steps?"

If one span has several marks, ask once at the highest priority (comment → red → highlight → bold → heading → list) and mention the other marks.

## In-draft command

"I see 'need … below'. Run that search now, or leave TBD?"

## Packaging

"One TOC document, or a folder split by block?"
