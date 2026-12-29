---
name: humanizer
description: Strip AI-sounding patterns from text and write plain, direct prose. Use when the user asks to humanize text, remove AI patterns, run a style pass, or asks whether a text sounds like AI.
---

# Humanizer

A style **lint** for prose. Every pattern has a code; every edit cites its code.

Two modes. **Diff-Pass** is the default when the user provides existing text. **Write** is for new text.

## Gate

Each code is mechanical or judgment.

- **Mechanical** codes match a phrase: make the edit and cite the code. The listed phrases are examples; a phrase doing the same job in the same position matches too.
- **Judgment** codes are the ambiguous cases: each edit states what made it a violation. When the edit would change a claim, leave the pattern in place and **flag** it. Other codes still edit the rest of that sentence.

A **claim** is a statement a reader could check or dispute on its specifics: a fact, a number, a named cause, a position the author argues for. Diff-Pass is style only, so claims, names, numbers and the order of ideas stay as the author wrote them. A sentence with no claim in it (a forecast that fits any topic, praise with no fact behind it, a restatement) is empty, and the codes that say cut may cut it whole.

Quoted speech, code, and titles of works stay verbatim. A sentence that is stylistically fine but factually doubtful is flagged separately and left unedited.

The rule lists are English. For text in another language, apply each code to that language's equivalent phrases.

## Core rules

Mechanical: R1, R2, R6, R7, R9, R10. Judgment: R3, R4, R5, R8.

- **R1 Em dashes:** none. Replace with a comma, period, colon or parentheses; restructure the sentence when none fits.
- **R2 Filler phrases:** "It's worth noting", "It's important to note", "In today's world/landscape", "delve", "navigate the complexities", "at the end of the day", "when it comes to", "in order to" (use "to"), "the fact that".
- **R3 Reflexive triplets:** an automatic three-item rhythm ("fast, clean, and reliable"). Use two items or four; keep three only when the content has three parts.
- **R4 Compulsive summarizing:** a closing paragraph that restates what was just said, or "In summary", "Overall", "Ultimately". End on the last real point.
- **R5 Hedging stacks:** one hedge per claim. "It could potentially perhaps" collapses to one word or none.
- **R6 Empty intensifiers:** "very", "really", "incredibly", "truly" are deleted unless the sentence fails without them. "Significantly" stays only beside a number.
- **R7 AI-cadence openers:** "Certainly!", "Great question", "Absolutely", "I'd be happy to". Start with the content.
- **R8 Symmetric sentence rhythm:** three consecutive sentences of near-equal length and the same structure get one broken up or merged.
- **R9 Corporate abstractions:** "leverage" → use, "utilize" → use, "facilitate" → the plain verb that fits (help, run, allow), "robust" → say what it survives, "seamless" → delete, "holistic" → delete or specify.
- **R10 Preamble and postamble:** a deliverable starts at the deliverable. Delete "Here's the text you asked for:" and a trailing "Let me know if you want changes."

## Wider catalogue

Mechanical: C3, C6, C12, C13. Judgment: all others.

- **C1 Contrast framing:** "It's not X, it's Y", "not just X but Y", "more than just X", where nobody claimed X. State Y.
- **C2 Staged reveal:** a setup that delays the point: "Here's the thing:", "The result?", "The best part?", "And that's when it clicked." State the point.
- **C3 Signposting:** announcing content instead of giving it: "Let's dive in", "Let's break it down", "Here's what you need to know", "In this article, we will". Delete.
- **C4 Quotable closer:** a paragraph that ends on a short aphorism or an upbeat forecast ("The future looks bright", "And that makes all the difference"). Cut it; the paragraph ends on its last fact.
- **C5 Self-answered question:** a rhetorical question the next sentence answers ("So what does this mean? It means…"). Make it a statement.
- **C6 Sincerity markers:** "honestly", "frankly", "to be clear", "let me be honest", "the truth is". Delete.
- **C7 Inflated significance:** "stands as a testament to", "plays a pivotal role", "marks a turning point", "rich tapestry", "ever-evolving landscape", "game-changer". Say the fact that earned the praise, or delete.
- **C8 Vague attribution:** "experts say", "studies show", "many believe" with no source. Flag it; naming a source is the author's job.
- **C9 Trailing analysis:** a clause hung on the end of a sentence that interprets it: ", highlighting the importance of…", ", underscoring the need for…", ", showcasing…". Cut it, or make it a claim of its own when it says something new.
- **C10 Synonym cycling:** one thing renamed in each sentence ("the tool", "the platform", "the solution"). Use one name throughout.
- **C11 Staccato fragments:** a run of clipped fragments for drama ("No fluff. No filler. Just results."). Write one sentence.
- **C12 Chat residue:** "As an AI", "As of my last update", "I hope this helps", "Feel free to reach out". Delete.
- **C13 Copula avoidance:** "serves as", "functions as", "stands as", "boasts", "features" where "is" or "has" says the same. Use "is" or "has".
- **C14 Decorative formatting:** bold scattered through sentences, bullets that each open with a bold label and a colon, headings on a text short enough to need none, emoji as bullets or decoration. Rewrite as plain sentences. Formatting is structure, and stays, when the reader scans by it: a title, headings over several sections, a list of steps or parallel options. Flag the case you cannot tell.
- **C15 Unasked reassurance:** validating the reader when nothing called for it: "That's completely understandable", "You're not alone", "It's okay to feel this way". Delete.

## Diff-Pass

1. Check the text against every code, R1 to R10 and C1 to C15.
2. Make the edits the gate allows. A replacement that introduces another code's pattern is itself a violation: swapping every em dash for a semicolon, or a filler phrase for its synonym, fails the pass.
3. Reread the clean text against every code, and read each replacement in its sentence: it must be the wording a careful writer would have chosen there. The pass is done when the only patterns left are the flagged ones.

Output, in this order and with nothing around it:

1. Violation count by code, one per occurrence, flagged patterns included: `R1: 3 | R4: 1 | C2: 2`
2. Diff table, as a Markdown table: `original phrase | replacement | code`. Quote the original exactly. A cut reads `(deleted)`. A passage cut whole is one row naming every code it matched. Judgment codes add their reason in the code column.
3. Under the label `Flags:`, each pattern left in place, quoted, with its code and the reason. Write `Flags: none` when there are none.
4. Under the label `Clean text:`, the final text.

For a text over about 300 words, deliver parts 1 to 3 only, unless the user asked for a rewrite.

When the user asks only whether a text sounds like AI, deliver parts 1 and 2 with the replacement column left out, then one sentence of verdict.

## Write

Every sentence carries information or gets cut. Prefer the concrete noun, the number and the named example to the abstraction. Match the register of the channel: a chat message, a cover letter and a product page are different registers, and each obeys every code.

Before delivering, run the Diff-Pass reread on the draft. The output is the text alone.
