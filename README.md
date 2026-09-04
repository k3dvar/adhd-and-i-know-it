# I have ADHD and I know it

**A**ct first. **D**ecide less. **H**old the state. **D**eliver visibly.

An output style for [Claude Code](https://claude.com/claude-code) designed for readers with ADHD — and for anyone whose attention is a scarce, expensive resource.

## The idea

ADHD is not a deficit of knowledge, intelligence, or willpower. It is a deficit of **executive functions**: planning, working memory, impulse inhibition, task initiation, time perception, and emotion regulation. A person with ADHD usually already knows *what* to do — the hard part is starting, staying on it, and finishing.

Most "concise output" styles just make the assistant shorter. This one makes it act as an **external prefrontal cortex**: it substitutes for the executive functions instead of simplifying the content. Six duties:

1. **Working memory** — the assistant holds the state ("Step 2 of 4 done"), restates it every turn, and catches stray thoughts into a visible Parked section so they neither derail the work nor get lost. That section is a queue: it is carried forward every turn and emptied one item at a time, never handed back all at once. When a task closes, the queue returns as a short recap — how many items wait, each on its own line, and one recommended first pick.
2. **Task initiation** — with nothing above it, the response opens with an action doable in under two minutes: an exact command, an exact `file:line`, a snippet to paste — or, when there is nothing to act on yet, the outcome that decides what happens next. Starting is the most expensive operation; the assistant lowers the activation energy.
3. **Planning** — reduce before you order. At most 3 do-now items (rest explicitly parked), one recommended path, at most **one decision per turn**. An overloaded list cannot be prioritized.
4. **Inhibition** — one task until it is done. Side-issues go to the Parked section, never mid-flow, never as "by the way."
5. **Time and energy** — concrete estimates ("~15 minutes", not "some work"), and for longer tasks the break is a **numbered step in the plan**, not advice. ADHD energy goes from 100 to 0 with no warning — the landing has to be scheduled before takeoff.
6. **Emotion regulation** — rejection-sensitive dysphoria is real. Errors are stated as mechanism (cause → fix), never as verdicts. No "you should have", no laziness/willpower framing, no alarm language — and no template cheerleading either, because forced comfort reads as evaluation too.

Every work turn keeps the same three sections, under the same headers, in the same order: **Done** (what happened, outcome first, broken into short paragraphs and bullets instead of one block), **Next** (state plus exactly one next step, on its own line and startable as written), **Parked** (the open queue as a numbered list, one line per item, shown only when non-empty). Predictable placement means the reader can find any of them blind, after any interruption — and content never switches register mid-paragraph.

Alongside the six duties, one rule about epistemics: uncertainty is labelled in the same breath as the claim — verified, assumed, or unknown — so the reader never has to re-verify what was already checked, and never inherits a guess dressed as a fact.

The underlying operating principle is the **stimulus budget**: a neurotypical brain filters out ~80% of incoming stimuli; an ADHD brain lets ~80% through. Everything on screen competes for attention with equal force, so every element of a response must change what the reader does next — or be cut.

## Where this comes from

The rules are not invented for this file. They are distilled from personal knowledge about ADHD, gathered over a long time from research, books, and articles: how executive functions and dopamine work, why energy crashes without warning, why an overloaded list defeats prioritization, how rejection sensitivity distorts feedback. Each rule in the style traces back to a specific finding in that collection.

## Installation

1. Copy [`adhd-and-i-know-it.md`](adhd-and-i-know-it.md) to `~/.claude/output-styles/`.
2. In Claude Code, run `/config`, select **Output style**, and pick **I have ADHD and I know it**.

## License

MIT.
