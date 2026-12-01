---
title: Projects
---

# Projects

<p class="lede">Eight projects that represent what I do. For each one: the problem, the technical decision that mattered, and where the code lives.</p>

## In production

<div class="cards" markdown>

<div markdown>
### Cantina
A prepaid-balance canteen system for events — camps and seasons. Customers with
balances, products and stock, one-off sales, per-event reports and an audit
trail. 164 endpoints under `/api/v1`, with idle session expiry and the notion of
an *active event* at the centre of the model.

The documentation is not in the README: it lives in a wiki with installation,
concepts, API reference and architecture as separate pages.

<p class="stack">FastAPI · SQLAlchemy · SQLite · Python 3.11 · Docker</p>

[Backend](https://github.com/EduardoTakeiYaginuma/cantina-backend) ·
[Interface](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

<div markdown>
### Cantina — interface
The other side of the same system. A sidebar that expands on hover on desktop,
a bottom bar with a "More" menu on phones: two real navigations, not one
shrunken down.

The unusual decision is that the API address is resolved at runtime from a
`public/config.js` generated when the container boots — which makes it possible
to open the system from a phone, over the local network IP, with no rebuild.

<p class="stack">React · TypeScript · Vite · shadcn/ui · Tailwind</p>

[View the repository](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

<div markdown>
### denós
A mobile-first application that runs in the browser. The engineering detail is
the demo mode: with it on, an empty field does not block the flow, so you can
walk through sign-in → sign-up → creation during a live presentation — while
anything actually typed is still validated, and the validation can be shown on
the spot.

<p class="stack">React · TypeScript · Vite · Tailwind 4</p>

[View the repository](https://github.com/EduardoTakeiYaginuma/denos)
</div>

</div>

## Engineering and architecture

<div class="cards" markdown>

<div markdown>
### Microservice platform
Auth, Account, Order, Product, Exchange and a Gateway in front — each service in
its own repository, in Spring Boot. A serious exercise in system boundaries:
where each piece of data lives, who is allowed to ask what, and what happens
when a service does not answer.

<p class="stack">Java · Spring Boot · Kafka · Docker</p>

[View the repository](https://github.com/EduardoTakeiYaginuma/Platform-Project)
</div>

<div markdown>
### TMDB — movie search and rating
A full-stack application over the public TMDB API. React frontend with Zustand
for state and React Router; Flask backend with caching, Marshmallow
serialisation and SQLite persisted in a Docker volume. The whole thing comes up
with one `docker compose up`.

<p class="stack">React · TypeScript · Zustand · Flask · SQLite · Docker Compose</p>

[Case](https://github.com/EduardoTakeiYaginuma/TMDB-case) ·
[API](https://github.com/EduardoTakeiYaginuma/TMDB-api) ·
[UI](https://github.com/EduardoTakeiYaginuma/TMDB-ui)
</div>

<div markdown>
### AWS cost dashboard
Separate frontend and backend for visualising cloud spend. Infrastructure
looking at itself: the AWS bill becomes data, and the data becomes an
architecture decision.

<p class="stack">TypeScript · AWS</p>

[Frontend](https://github.com/EduardoTakeiYaginuma/aws-dashboard-front) ·
[Backend](https://github.com/EduardoTakeiYaginuma/aws-dashboard-backend)
</div>

</div>

## Machine learning and research

<div class="cards" markdown>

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
numbers typed into the prose by hand.

<p class="stack">PyTorch · NumPy · MkDocs Material</p>

[Published site](https://eduardotakeiyaginuma.github.io/neural-networks/) ·
[Repository](https://github.com/EduardoTakeiYaginuma/neural-networks)
</div>

<div markdown>
### MLOps: the model is not the deliverable
Three repositories on the same idea — `ml-ops`, `ml-ops-deploy` and
`ml-ops-CICD-class`. Training is the easy part; what you ship is the pipeline
that retrains, evaluates and publishes without anyone intervening.

<p class="stack">Python · CI/CD · Docker</p>

[Pipeline](https://github.com/EduardoTakeiYaginuma/ml-ops) ·
[Deploy](https://github.com/EduardoTakeiYaginuma/ml-ops-deploy)
</div>

</div>

!!! note "Work that is not public"
    Part of what I build lives in private repositories and does not appear here.
    If it is relevant to a particular conversation, ask.
