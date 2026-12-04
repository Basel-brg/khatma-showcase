<p align="center">
  <img src="assets/logo.svg" width="84" alt="Khatma logo" />
</p>

<h1 align="center">Khatma · ختمة</h1>

<p align="center">
  Complete the Quran together. Create a khatma, share one link, and let family and friends reserve and read the 30 juz' in real time. No sign-up needed.
</p>

<p align="center">
  <a href="https://khatma.space"><b>🔗 Live — khatma.space</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#security-model">Security</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Firebase-Firestore%20·%20Auth%20·%20Hosting-FFCA28?logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind v4" />
  <img src="https://img.shields.io/badge/source-private-555" alt="Source private" />
</p>

![Khatma — collaborative Quran completion](assets/cover.jpg)

> **This is a showcase repository.** The source code is private. Try the full product live at **[khatma.space](https://khatma.space)**.

---

## The problem

Families, mosques and friend groups often split the Quran into 30 parts and complete it together, especially in Ramadan or for the soul of a loved one. Today this happens in messy WhatsApp threads: people claim the same juz' twice, forget what they reserved, and nobody can see real progress.

## The solution

Khatma turns that tradition into **one shareable link**. The organizer creates a khatma with a title, an intention (*niyyah*) and a target date. Everyone who opens the link sees a live grid of the 30 juz'. They can reserve a juz' in two taps and read it right away in a built-in Mushaf with audio recitation. Progress updates instantly for the whole group.

## Screenshots

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/mobile-grid.jpg" alt="Live juz' grid" /><br /><sub>Live grid of the 30 juz'</sub></td>
    <td align="center" width="33%"><img src="assets/mobile-reader.jpg" alt="Uthmani Mushaf reader" /><br /><sub>Uthmani Mushaf reader with audio</sub></td>
    <td align="center" width="33%"><img src="assets/desktop-create.jpg" alt="Create a khatma" /><br /><sub>Create a khatma in seconds</sub></td>
  </tr>
</table>

## Features

- **Create and share:** a title, an intention and a target date (Gregorian with the Hijri date shown alongside), plus ready-made templates such as Ramadan, *sadaqah jariyah* or for one's parents. Share one link on WhatsApp or Telegram.
- **Live juz' grid:** each juz' shows whether it is available, reserved or completed, alongside overall progress, and updates in real time for everyone.
- **Two-tap reservation:** reserve under your name, or anonymously as *فاعل خير*.
- **Fair ownership:** only the person who reserved a juz' can open and complete it. The organizer can release a juz' someone reserved and abandoned.
- **Built-in Mushaf reader:** Uthmani script with adjustable font size, night mode, bookmarks and verse-by-verse audio from several reciters, with synced ayah timings.
- **Khatm du'a** appears automatically once all 30 juz' are complete.
- **No accounts:** anonymous authentication means there are no passwords and no friction.
- **Arabic-first:** fully right-to-left, designed mobile-first, with light and dark themes.

## Architecture

```mermaid
flowchart LR
  subgraph Browser["Browser (static Next.js export)"]
    UI["Khatma UI<br/>Grid · Reserve · Share"]
    RD["Mushaf Reader<br/>Uthmani text · audio"]
  end

  AUTH["Firebase<br/>Anonymous Auth"]
  FS[("Cloud Firestore<br/>one doc per khatma")]
  RULES{{"firestore.rules<br/>transition validator"}}
  CDN["Firebase Hosting<br/>+ strict CSP"]
  QDATA["Bundled Quran data<br/>30 juz' JSON + timings"]
  AUDIO["Recitation audio<br/>EveryAyah · MP3Quran"]

  CDN --> UI
  UI -- "sign in" --> AUTH
  UI -- "single-juz' transition" --> RULES --> FS
  FS -- "realtime onSnapshot" --> UI
  RD --> QDATA
  RD --> AUDIO
```

- **Static frontend:** a Next.js 15 static export served from Firebase Hosting, so there is no server to scale or pay for.
- **One document per khatma:** the whole state of a khatma (30 juz' plus counters) lives in a single Firestore document, which keeps realtime sync cheap and consistent.
- **Layered codebase:** the code is split into `backend/` (core services, validation, khatma transitions) and `frontend/` (feature modules for khatma, reader, audio and user).

## Security model

The app has no backend server, so **the Firestore security rules act as the backend**:

- Every write must be exactly **one juz' transition**: reserve, complete or release. The rules check that the counters, the `lastAction` marker and the holder's `uid` all stay consistent.
- A juz' can only be completed or released by its holder. The organizer (`creatorUid`) may also release a juz' that is stuck. Completed juz' are final.
- Documents can be read by ID only. They can't be listed, so no one can browse other people's khatmas, and they can never be deleted.
- A strict **Content-Security-Policy** is enforced at the hosting layer, and the app supports **Firebase App Check** (reCAPTCHA v3).
- The rules themselves are covered by automated tests using `@firebase/rules-unit-testing` against the emulator.

## Quality

| Layer | Tooling |
|---|---|
| Unit and component tests | Vitest · Testing Library (reserve sheet, reader modal, share, release flow, transitions…) |
| Security rules | `@firebase/rules-unit-testing` on the Firestore emulator |
| End-to-end | Playwright, running in an isolated local mode with every Firebase request blocked |
| Types | TypeScript strict mode |
| Product analytics | PostHog |

## Tech stack

| Area | Tech |
|---|---|
| Framework | Next.js 15 (static export) · React 19 · TypeScript |
| Styling | Tailwind CSS v4 · Lucide icons |
| Data and auth | Cloud Firestore · Firebase Anonymous Auth · App Check |
| Hosting | Firebase Hosting → [khatma.space](https://khatma.space) |
| Testing | Vitest · Testing Library · Playwright · Firestore rules tests |

## Data and credits

- Quran text comes from **[Tanzil.net](https://tanzil.net)** (Uthmani), used verbatim under Tanzil's terms.
- Recitation audio is streamed from **EveryAyah** and **MP3Quran**.

## Source code

The application source is kept **private**. This repository only showcases the product, its design and its architecture.

If you're a recruiter or collaborator and want a code walkthrough, contact me through my [GitHub profile](https://github.com/Basel-brg).

---

<p align="center"><sub>© 2026 Basel Badrieh (BRG). All rights reserved.</sub></p>
