# Brewmora

**A self-service support site that lets a hardware company's customers fix device problems themselves, step by step, before they call support.**

> Brewmora is a fictional coffee-equipment brand. The products, guides, logo and artwork are demo content.

## Problem, solution, my role

**Problem.** Support teams answer the same questions every day. Customers describe a fault in their own words, often in colloquial Persian that ordinary search does not match, and long manuals do not tell them what to try next. Publishing advice without review is also risky when a wrong step could be unsafe.

**Solution.**
- Guided troubleshooters ask one question at a time and end in a fix, or in a hand-off to support with a summary of what was already tried.
- Search understands Persian spelling variants, loanwords and verb forms, so «قهوه نیامد» and «قهوه نمی‌آید» find the same guide.
- Authors write in a Persian panel. Every guide passes technical review and safety approval before it is published, and reports show what customers searched for but did not find.

**My role.** Solo project. I defined the requirements and the content model, made the product, UX and architecture decisions, directed the implementation, and tested and reviewed the result.

## Screenshots

| | |
|---|---|
| ![Home page in English](screenshots/home-en.png)<br>**Home page.** Describe the problem or pick the device by its picture. | ![Home page in Persian](screenshots/home-fa.png)<br>**Right-to-left view.** The whole layout mirrors, not just the text. |
| ![Troubleshooter](screenshots/troubleshooter-en.png)<br>**Guided troubleshooter.** One question per step; “I don't know” is always a valid answer. | ![Search palette](screenshots/search-fa.png)<br>**Persian search.** The past-tense query finds a guide written in the present tense. |
| ![Flow map in the editorial panel](screenshots/admin-flow.png)<br>**Editorial panel.** A live map shows where every answer leads and flags broken paths. | ![Mobile screens](screenshots/mobile.png)<br>**Mobile.** Home page and troubleshooter on a phone. |

## How it works

```mermaid
flowchart LR
    A[Author] -->|writes a guide| T[Technical review]
    T --> S[Safety approval]
    S -->|publishes| K[(Knowledge base)]
    K --> W[Website]
    C[Customer] -->|searches or answers questions| W
    W -->|solved| D[Problem fixed]
    W -->|not solved| E[Support expert]
    W -.->|searches with no result,<br/>unhelpful votes| R[Reports]
    R -.->|what to write next| A
```

## Built with

| Layer | Technology |
|---|---|
| Content management | Wagtail 7.4 LTS, Django 5.2 LTS, Python 3.14 |
| Database | PostgreSQL 18 |
| Front end | Server-rendered templates, htmx, plain CSS with design tokens; everything self-hosted |
| Deployment | Docker Compose: app, PostgreSQL, Caddy (HTTPS), nightly backup, monitoring with email alerts |
| CI | GitHub Actions: tests, lint, security and dependency checks, production image build |

**Decisions worth a look**
- **Framework-free core.** The troubleshooting graph, safety rules and Persian text processing do not depend on Django, so a chat or voice client could reuse them.
- **Safety as code.** Customer-facing text containing electrical instructions or passwords is rejected on save, including drafts and translations.
- **Stateless troubleshooters.** The path lives in the URL, so the back button, sharing and language switching all work.
- **Strict browser security.** The public site sends a nonce-based Content-Security-Policy.

**Quality.** 126 automated tests and 20 browser checks pass.

---

This repository is a project showcase; the source code is not included. A live walkthrough is available on request.
