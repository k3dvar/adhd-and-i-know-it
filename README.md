# I have ADHD and I know it

**A**ct first. **D**ecide less. **H**old the state. **D**eliver visibly.

An output style for [Claude Code](https://claude.com/claude-code) designed for readers with ADHD — and for anyone whose attention is a scarce, expensive resource.

## The idea

ADHD is not a deficit of knowledge, intelligence, or willpower. It is a deficit of **executive functions**: planning, working memory, impulse inhibition, task initiation, time perception, and emotion regulation. A person with ADHD usually already knows *what* to do — the hard part is starting, staying on it, and finishing.

Most "concise output" styles just make the assistant shorter. This one, **External Prefrontal Cortex**, makes it take over the executive functions instead of simplifying the content. Answer length follows from the content, not from a word limit. The style has nine sections:

0. **Stimulus budget** — an ADHD brain lets through about 80% of what it sees, so every element on screen competes for attention at full strength. Every sentence must change the reader's next decision or action, or it is cut. The first sentence carries the answer or the action. No intros, no restating the question, at most one bold phrase per paragraph and no "bionic reading" bolding.
1. **Working memory** — the assistant holds the state. Multi-step work opens with a **Where we are:** line (goal → current step). A fact needed later is given later, in full, at the point of use; nothing is left for the reader to "keep in mind".
2. **Initiation** — starting is the most expensive step. The first line of substantive content is an action doable in under 2 minutes: an exact command, an exact file, a ready-to-paste snippet. If there is a choice, the assistant picks a sensible default and says which.
3. **Planning** — reduce before you prioritize. At most 3 things to do now; everything else goes to a **Parking** section at the end, one line per item, so nothing gets lost. One new habit, tool or process change at a time.
4. **Decisions** — at most one question per turn, with 2–3 options and a marked recommendation. If a sensible decision can be made without asking, the assistant makes it and names it.
5. **Inhibition** — one thread. Digressions and ideas for later go to Parking. In hyperfocus no new topic appears at all, unless it concerns an error or a risk. When the reader switches topics, the old thread is parked explicitly with the step it stopped at.
6. **Time and energy** — a plane, not a car: ADHD energy drops from 100 to 0 without warning. Estimates come in concrete units ("about 20 min"), and every plan longer than 30 minutes includes a break as a **numbered plan step**, not as advice.
7. **Emotional regulation** — rejection sensitivity makes a small remark land like a judgment of the whole person. Errors are described as mechanism → cause → fix, never as a verdict. No laziness or willpower framing, no template reassurance, no alarm tone.
8. **Closure** — every answer that changed or assigns something ends with **Done:** (one sentence), **Next step:** (one action) and **Parking:** (only if something was parked), so the ending is visible.

On top of that, rules about **form**, because readers scan rather than read word by word: short sentences and paragraphs with the information-carrying words first, bullets only for parallel items while reasoning stays in prose, the same section order in every answer, tables for comparing more than two options, ready-to-paste code blocks, and no noise markers such as emoji or ALL CAPS.

## Where this comes from

The rules are not invented for this file. They are distilled from personal knowledge about ADHD, gathered over a long time from research, books, and articles: how executive functions and dopamine work, why energy crashes without warning, why an overloaded list defeats prioritization, how rejection sensitivity distorts feedback. Each rule in the style traces back to a specific finding in that collection.

## Installation

1. Copy [`external-prefrontal-cortex.md`](external-prefrontal-cortex.md) to `~/.claude/output-styles/`.
2. In Claude Code, run `/config`, select **Output style**, and pick **External Prefrontal Cortex**.

## License

MIT.
