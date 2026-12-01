---
title: Documentation as a product
---

# Documentation as a product

<p class="lede">At some point my projects stopped having a README and started having documentation. The change was not one of volume — it was one of structure, and it changes what a project is able to become.</p>

## READMEs do not scale, and the symptom is visible

A README starts as installation instructions. Then it gains the environment
variable list. Then the explanation of the concepts. Then the endpoint
reference. At some point it becomes a document nobody reads end to end and
nobody can find anything in — because it was not written to be searched, it was
written to be appended to.

The symptom is the person who asks in chat about something that is documented.
It is almost never carelessness: the information exists, in a paragraph in the
middle of a six-hundred-line file.

In the canteen backend the fix was to split by **question**, not by topic:

- *How do I run this?* → installation and execution
- *What does "active event" mean?* → authentication and concepts
- *What is the route for X?* → API reference, all 164 endpoints
- *Why is it like this?* → architecture

The README became what it should have been all along: an index page that fits on
one screen.

## The reader is not you a week ago

The temptation is to write documentation for yourself, in the state you are in:
with all the context loaded. The result is a text that only works for people who
do not need it.

Two cheap corrections handle most of this. The first is to write the **why**
next to the **how** — a command without a reason is obeyed without being
understood, and at the first deviation the reader is stuck. The second is to
document surprising behaviour explicitly, including when it is ugly:

> The API address is set at runtime by `public/config.js`. Since that file
> always sets the address, the `VITE_API_BASE_URL` variable in `.env` has no
> effect in practice.

That second sentence is an admitted discomfort. It exists because somebody —
probably me — is going to edit `.env`, see nothing happen, and lose forty
minutes. Honest documentation about what does not work is worth more than
elegant documentation about what does.

## Documentation can impose structure on code

The case that surprised me most was the neural networks site. The course had
four activities, and the site needed one section per activity. The solution was
to make the folder name a **contract**: each activity has a slug — `data`,
`perceptron`, `mlp`, `vae` — and that same slug appears in four layers of the
repository: the report, the runnable code, the notebook and the results.

The side effect was the interesting part. Because the site's structure demanded
that consistency, the code became consistent too — not out of discipline, but
because anything inconsistent simply was not publishable. The rule for adding
the next activity collapsed into one sentence: create the folder with the slug
in all four places.

Hence the conclusion in the title. Documentation treated as a product — with a
defined audience, a considered structure and planned maintenance — is not a cost
paid after delivery. It pushes the project into a better shape while it is still
being built.

## The three rules that stuck

**Document the decision, not just the state.** "We use SQLite" ages badly.
"We use SQLite because it runs offline at the event site" stays useful — and
tells you when it stops being true.

**One place per question.** If the same information is in two files, one copy is
already wrong and you do not yet know which.

**If you cannot run it from the document, the document is incomplete.** The test
is literal: take a clean machine and follow the text. The first point where you
have to guess is the point that still needs writing.
