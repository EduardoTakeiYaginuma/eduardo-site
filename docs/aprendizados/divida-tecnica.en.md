---
title: Technical debt is not mess
---

# Technical debt is not mess

<p class="lede">The academic research I did on technical debt management left me with a distinction I use every week: there is debt you take on and there is debt that accumulates, and treating them alike is the expensive mistake.</p>

## The metaphor is literal

Technical debt is a loan. You pull value forward — you ship today what would
have taken three weeks — and you pay interest later, in the form of every future
change to that code costing more than it should.

The metaphor is usually used as a polite synonym for bad code. It is not. A loan
has three properties that mess does not: it was a **decision**, it has a
**known value**, and it has a **repayment plan**. Code that is bad through
carelessness has none of the three. Calling both technical debt is exactly why
nobody can decide what to tackle first.

## What separates one from the other

The separating question is simple: **did anyone write down why it is like
this?**

When the answer is yes — a comment, an ADR, a line in the pull request — you
have debt you took on. It is traceable, its reason may have expired, and paying
it off is bounded work. When the answer is no, you do not have debt: you have
erosion. And erosion is not repaid, it is excavated.

In practice this became a personal rule. When I cut a corner, I write the corner
down alongside the code, in the cheapest form available:

```python
# SQLite here, not Postgres: the system runs offline at the event site, on one
# machine, and a single file is the whole backup story. Revisit when more than
# one terminal needs to sell at the same time.
DATABASE_URL = "sqlite:///./data/cantina.db"
```

It costs fifteen seconds. Six months later it is the difference between "why is
this like this?" and "the condition changed, we can switch".

## Compound interest is the real argument

The reason technical debt deserves management rather than complaint is that it
does not grow linearly.

An isolated shortcut costs a little on every change to that file. The problem is
that the next shortcut is taken *on top of* the first — and now the affected
area is larger, the test is harder to write, and the refactor has to undo two
things instead of one. This is how competent teams wake up inside a system
nobody chose to build: no individual decision was absurd.

The practical consequence is that the moment to pay is earlier than intuition
suggests. Not because cleanliness is virtuous, but because the price rises on
its own while you do not pay.

## What actually changed in my practice

**Debt without a date is debt forgotten.** A `TODO` with no trigger condition is
never done. A `TODO` with one — "when there is more than one terminal" — is
fired by reality rather than by guilt.

**Not all debt should be paid.** Code in a stable module nobody has touched in a
year carries interest close to zero, however ugly it is. Refactoring there is
spend without return. The debt that matters is the debt standing in the way of
what you are going to build next quarter.

**The inventory is worth more than the fix.** Knowing where the debt is, and
why, gives a team the power to choose. Without that map, every refactoring
discussion becomes aesthetic preference — and aesthetic preference loses to
deadlines, always, and rightly.
