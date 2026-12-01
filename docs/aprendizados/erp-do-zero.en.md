---
title: Building an ERP from scratch
---

# Building an ERP from scratch

<p class="lede">As a founding software engineer at Hunt Unique Treasures I designed and built an entire SaaS ERP: architecture, database modelling, backend, frontend and AWS infrastructure. What the full stack teaches is different from what each layer teaches alone.</p>

## The schema is the decision you do not undo

You can swap frontend frameworks over a weekend. You can rewrite an endpoint in
an afternoon. You cannot change the data model once customer data sits on top of
it — not without a migration that is itself a project, with its own risk.

That asymmetry ought to change where care is spent, and usually does not. The
pressure to hurry weighs the same on every task, but the cost of being wrong
does not. Modelling slowly and implementing quickly is almost always the right
order.

The question that paid off most while modelling was not "what fields does this
entity have?" but **"what happens to this record when the world changes?"**.
A product is discontinued — is it deleted or marked inactive? If it is deleted,
old sales point at nothing and last year's report quietly changes. In the
canteen system I built afterwards, the lesson was already baked in: a product
has an active/inactive state, and a sale stores what was sold rather than a
pointer to what the product is today.

## Multi-tenancy is an architectural choice, not a column

The difference between a system and a SaaS is that the SaaS serves several
customers who must not, under any circumstance, see each other's data.

That looks like a `tenant_id` column and a `WHERE` clause. But the column is not
the hard part: the hard part is that **one forgotten `WHERE` leaks data between
customers**, and that bug does not show up in development, where only one tenant
exists. The defence has to be structural — isolation must live in a layer that
an individual query cannot route around — and must not depend on the programmer
remembering. Every protection that depends on remembering fails on a tired
Tuesday.

## Doing all of it shows you where layers lie to each other

The rare advantage of building the whole stack alone is that there is nobody to
hand the problem to. When the frontend is slow, "the backend is returning too
much" is not the end of the conversation: you are the backend.

That is how I learned to recognise the class of problem that is born between
layers and belongs to neither. A screen needs a list with one field that lives
on another entity; the API returns the list and the frontend fetches the rest
item by item; nobody made a mistake, and the page still fires sixty requests.
It is not a backend bug or a frontend bug. It is a bug in the contract between
them — and only someone who sees both sides calls it that.

Infrastructure closes the loop. Choosing instance types, a managed database and
storage on AWS teaches price: every architectural choice has a monthly invoice,
and finding that out after writing the code is finding out late.

## What I would do differently

**Observability before features.** Structured logs and a way to see what the
system is doing are worth more, in month three, than two extra screens. A system
you cannot see is a system you debug by guessing.

**Migrations from day one.** Even alone, even with a single environment. The
moment the schema starts changing by script rather than by hand is the moment
the project stops being personal.

**Say no to configuration.** Every configurable field is one more path to test
and explain. In an ERP, where every customer has a quirk, the pressure to "just
make it a setting" is constant — and each surrender is paid for in complexity
forever.
