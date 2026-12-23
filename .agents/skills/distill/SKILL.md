---
name: distill
description: Use when the owner has settled what a product or game is, wants or refuses, or when a root page of rules (PRINCIPLES.md, KERNEL.md, RULES.md) is about to be written, changed, shortened or checked.
---

# Distill

A root page lets an agent that saw none of the discussion choose as the owner would. It holds only what no stronger AI can decide for the owner: what they want, why, and what they refuse. It is `PRINCIPLES.md` at the repository root by default; use another name where one fits the project better.

The stronger the model, the better the page should work. A rule may limit **what** is chosen: that is the owner's judgment, and only they change it. A rule that limits **how** only holds a better agent back.

## What earns a place

1. **A choice, not knowledge.** Someone sensible could have chosen the opposite.
2. **At the root.** Change it and the product is another product. The rest belongs on a page below.
3. **What and why, not how.** Not "filter before ranking" but "an opposite effect never qualifies, however prominent the report".
4. **One rule, many cases.** With "missing beats weak" on the page, "leave the size empty when none is documented" needs no line. A rule that keeps needing exceptions is the wrong rule.
5. **Clear words, clear order.** Terms are defined, and where two rules pull apart the page says which wins.
6. **Reads alone, and can be recited.** A rule is a bold claim that stands by itself, then one to three sentences on what it covers and why. What needs more is two rules, or detail for a page below.

Hard lines (law, money, what cannot be undone) are not left to interpretation: the page keeps the principle and points to the exact list in the project's CLAUDE.md, and a test or a permission enforces it. An item leaves the page only once that list has it. Where a step below gives an agent the page, it gives that list too.

If the page states its own bar for what belongs on it, that bar applies too.

## Steps

Start from the latest version on the remote. To rework a page with no new decision, start at step 2 with the rules it already has.

1. **Derive.** If an agent with only this page would already choose what was decided, the page stays as it is, with no new clause, entry or example. Tell the owner which rule covers it.
2. **Settle what is open.** Hold each remaining decision against every rule on this page and on the pages it answers to. Ask the owner about each collision, with your pick. Ask for any reason they did not give, with your best guess: a guess, marked or not, never goes on the page or into its proposed wording.
3. **Rewrite.** Correct the rule that was wrong; failing that, merge; add a rule last. Group what the touched rules say by the choice behind it, not by the thing it is about: "soldiers desert when unpaid" and "townsfolk leave over tax" are one choice, "everyone has needs, and leaves when they aren't met". Each choice becomes one rule, named after it, and a detail that is no choice moves to a page below. Leave the other rules as they are. Only a decision no existing rule could absorb makes the page longer.
4. **Account for every cut.** Each meaning you cut or reworded is either still derivable, or already on a page below that you opened and checked, or proposed for one word for word, or listed for the owner as gone.
5. **Test, if you cut or merged anything.** Turn each cut, and a few of the owner's past rulings, into a small real task (raw material in, copy or a design out), not a multiple choice, which gives the answer away. Give fresh agents the task with only the new page, and with no page. Failing with the page: mend the rule. Passing without it: the rule is a candidate to cut, unless it is a hard line.
6. **Show, then write.** Give the owner:
   - each changed rule as a pair, in the message itself: the old wording it replaces, then the new
   - what was cut, and where it lives now
   - collisions and open questions
   - words before and after, with the reason if it grew
   - test results, if step 5 ran

   Write once they agree to that wording, the root page as a commit of its own. "Update the page" asks for this proposal; it does not approve wording they have not seen. With no owner in the session, put the proposal in the Issue or pull request and change no page.
