# Doceria — Quote Generator for Home-Based Confectioners

A mobile-first PWA that lets home-based confectioners turn a WhatsApp order into a professional, branded budget/quote PDF in under 30 seconds — no laptop, no Canva, no breaking the WhatsApp-native workflow their clients already expect.

> **Note:** This repository documents the architecture and engineering patterns of a production system. The application source is kept in a separate private repository.

---

## Why this exists

Most independent confectioners quote clients by hand-editing a template in Canva on their phone — 10–15 minutes per order, easy to make mistakes in, and disconnected from where the conversation with the client actually happens (WhatsApp). Doceria replaces that with a guided, autocomplete-driven flow that produces a client-ready PDF or image in under a minute, shareable straight into the same WhatsApp conversation.

---

## Core flow

1. **Create a quote** — pick or create a client, add line items from a recurring-product autocomplete (description + suggested price), with delivery term and payment method pre-filled from the last quote used
2. **Generate** — a PDF (and PNG alternative) matching the confectioner's own visual identity
3. **Share** — straight to WhatsApp via the native Web Share API, no export/attach step
4. **Duplicate** — clone a previous quote for a repeat order, adjust only what changed
5. **Track** — mark a quote sent/accepted/declined/expired for a simple conversion-rate view

---

## Product design notes

- Single primary persona: a home-based confectioner who takes orders over WhatsApp on an Android phone, has no laptop, and already has her own visual brand (logo, colors, an existing Canva template) — the app matches that identity rather than imposing a generic one
- The success bar for the MVP: she can receive a WhatsApp order, open the app, build the quote, and send it back — in under a minute, without help
- Deliberately single-tenant for the MVP; multi-tenant (many confectioners, self-serve branding/onboarding) is a scoped-out future phase, not a v1 concern

---

## Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI · PostgreSQL · Alembic |
| Frontend | Next.js (PWA) — installable, offline-capable with background sync |
| Sharing | Web Share API (native OS share sheet → WhatsApp) |
| Deploy | Docker, container orchestration · CI/CD on push to main |

---

## Status

MVP validated with a single real user. Multi-tenant support and self-serve branding are a planned next phase, not yet built.

## License

Proprietary — All rights reserved.
