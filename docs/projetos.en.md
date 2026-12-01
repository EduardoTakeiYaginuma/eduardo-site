---
title: Projects
---

# Projects

<p class="lede">Professional work first, then the engineering and research that left open code behind. For each one: the problem, the decision that mattered, and where the code lives when it is public.</p>

## Professional work

<div class="cards" markdown>

<div markdown>
### SaaS ERP — Hunt Unique Treasures
Founding software engineer. I designed and built the product from scratch:
system architecture, database modelling, backend, frontend and AWS
infrastructure — the whole stack, with nobody to hand the problem to.

The decisions that carried the rest came early: tenant isolation treated as an
architectural layer rather than a column in a `WHERE` clause, and entities
modelled around what happens when the world changes — a product is
discontinued, a price moves, an old sale must not rewrite itself.

<p class="stack">Architecture · Data modelling · Backend · Frontend · AWS</p>

Closed source.
</div>

<div markdown>
### Camada
Current position. Backend and platform engineering: Python services,
integrations between systems, operational data and the infrastructure that
holds it all up.

This is where the least visible part of the craft weighs most — contracts
between services, what happens when an external integration fails halfway
through, and the real cost of every architectural choice.

<p class="stack">Python · PostgreSQL · AWS · Kubernetes</p>

Closed source.
</div>

</div>

## Engineering and research

<div class="cards" markdown>

<div markdown>
### Microservice platform
Auth, Account, Order, Product, Exchange and a Gateway in front — each service
in its own repository, in Spring Boot. A serious exercise in system
boundaries: where each piece of data lives, who is allowed to ask what, and
what happens when a service does not answer.

<p class="stack">Java · Spring Boot · Kafka · Docker</p>

[View the repository](https://github.com/EduardoTakeiYaginuma/Platform-Project)
</div>

<div markdown>
### Melanoma screening from images
Binary classification of dermatoscopic images — melanoma against
non-melanoma — starting from a 7-class dataset. Lesion-centric preprocessing
guided by segmentation masks; offline augmentation kept as a separate export
step, so that the with-and-without experiment is genuinely comparable.

With Gabriel Fernando Missaka Mendes, for the Artificial Intelligence in
Medicine and Healthcare course.

<p class="stack">Python · PyTorch · scikit-learn · Jupyter</p>

[View the repository](https://github.com/EduardoTakeiYaginuma/skin-cancer-images-segmentation)
</div>

<div markdown>
### Neural networks, from perceptron to VAE
Four activities from the Artificial Neural Networks and Deep Learning course,
published as a site. The perceptron is hand-written on NumPy, without
scikit-learn. Every report quotes results produced by a versioned script — no
number is typed into the prose by hand.

<p class="stack">PyTorch · NumPy · MkDocs Material</p>

[Published site](https://eduardotakeiyaginuma.github.io/neural-networks/) ·
[Repository](https://github.com/EduardoTakeiYaginuma/neural-networks)
</div>

<div markdown>
### MLOps: the model is not the deliverable
Training is the easy part; what you ship is the pipeline that retrains,
evaluates and publishes without anyone intervening. Three repositories on that
same idea, from pipeline to deploy.

<p class="stack">Python · CI/CD · Docker</p>

[Pipeline](https://github.com/EduardoTakeiYaginuma/ml-ops) ·
[Deploy](https://github.com/EduardoTakeiYaginuma/ml-ops-deploy)
</div>

</div>

## Off the main track

<div class="cards" markdown>

<div markdown>
### Cantina
A prepaid-balance canteen system for events — camps and seasons. Customers
with balances, products and stock, one-off sales, per-event reports and an
audit trail: 164 endpoints, with the notion of an *active event* at the centre
of the model.

It is here less for its complexity than for its documentation: installation,
concepts, API reference and architecture as separate pages, rather than a
README that grows forever.

<p class="stack">FastAPI · SQLAlchemy · SQLite · React · TypeScript</p>

[Backend](https://github.com/EduardoTakeiYaginuma/cantina-backend) ·
[Interface](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

</div>
