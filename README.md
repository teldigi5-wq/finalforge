<div align="center">

# ⚒️ FinalForge

### Secure, responsive academic study platform

![JavaScript](https://img.shields.io/badge/JavaScript-App-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=111827)
![PWA](https://img.shields.io/badge/PWA-Responsive-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=for-the-badge&logo=vercel&logoColor=white)

**Student-focused revision, quizzes and mock exams with verified academic access, progress workflows and admin controls.**

[Architecture](#architecture) · [Getting started](#getting-started) · [Challenges](#engineering-challenges-and-how-we-solved-them) · [Roadmap](#roadmap) · [CI](https://github.com/teldigi5-wq/finalforge/actions)

</div>

---

## Product snapshot

FinalForge is a responsive academic study platform designed for students across phone, tablet and desktop. The current 2026 release focuses on Year 1 Semester 1 exam preparation while the product direction also covers future mid-semester assessments, revision, quizzes, resources and learning analytics.

| Area | Current capability |
|---|---|
| **Access** | Approved Student-ID allowlist + verified SLIIT mailbox |
| **Daily login** | Student ID + password |
| **Assessment** | Mock papers, quizzes and practice workflows |
| **Recovery** | Autosaved exam answers, options and timing state |
| **Progress** | Student progress and weakness analytics |
| **Administration** | Protected admin workflows and roster boundaries |
| **Experience** | Responsive/PWA interface across mobile, tablet and desktop |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Browser / PWA"]
        UI[index.html + assets<br/>quizzes · mock papers · analytics]
        SW[Service worker<br/>hash-verified bundle chunks]
        LS[(Local autosave<br/>answers · options · timer)]
    end

    subgraph Vercel
        API[/api/signup<br/>serverless, firebase-admin/]
    end

    subgraph Firebase
        AUTH[Firebase Auth<br/>email verification]
        FS[(Firestore<br/>allowlist · progress · admin)]
        RULES[Firestore security rules]
    end

    UI --> SW
    UI --> LS
    UI -->|Student ID + password| AUTH
    UI -->|sign-up request| API
    API -->|allowlist check → derive studentid@my.sliit.lk| AUTH
    API --> FS
    UI -->|progress sync| RULES --> FS
```

**Sign-up flow:** the server checks the Student ID against a private allowlist **first**, derives the matching SLIIT mailbox, creates the account and sends a verification email. Access stays blocked until the mailbox is verified.

## Getting started

```bash
npm install
npm run check:security     # syntax check for the signup API and auth client
npm run test:security      # signup security tests (node:test)
```

Serve the static site locally with any static server, for example `python3 -m http.server 8080`. To seed Firebase (private credentials required):

```bash
cd firebase && npm install
npm run seed:students      # private allowlist, never committed
npm run seed:admin
```

See [`AUTH_AND_DEPLOY_SETUP.md`](AUTH_AND_DEPLOY_SETUP.md) for Firebase and Vercel configuration.

## Current modules

- IE1030 Data Communication Networks
- IT1120 Introduction to Programming
- IT1130 Mathematics for Computing
- IT1140 Fundamentals of Computing

## Current account flow

Students sign up using an approved Student ID. FinalForge automatically derives the matching SLIIT mailbox (`studentid@my.sliit.lk`), sends a verification email, and blocks access until the mailbox is verified. Daily login is Student ID + password.

## Mock exam recovery

Active mock exams autosave answers, selected options and timing state in the browser. Signed-in student progress is included in the cloud-sync snapshot. Students can resume a saved mock or clear saved answers and restart.

## Core capabilities

- Student-ID allowlist
- SLIIT email verification
- Student ID + password login
- Mock papers and marking guides
- Quiz/practice center
- Referral-sheet tools
- Progress and weakness analytics
- Responsive/PWA experience
- Admin console

## Security

Private roster and admin provisioning material must never be placed in public browser assets. The public repository intentionally excludes `students.json`, Firebase service-account credentials, admin provisioning values and real `.env` files.

> **Security boundary:** public client code should never be treated as a secure place for private roster data, administrative secrets or backend credentials.

## Engineering challenges and how we solved them

| # | Challenge | How we solved it |
|---|---|---|
| 1 | **Anyone could sign up with any email** | **Allowlist-first** signup on the server, with a mandatory verified mapping from Student ID to SLIIT mailbox. |
| 2 | **Stored XSS through account metadata and admin views** | Admin student data, dashboard error messages and account-menu metadata are HTML-escaped before insertion. |
| 3 | **Over-broad Firestore access** | Stricter student-scoped Firestore rules, and the admin identifier was removed from the public Firebase config. |
| 4 | **Students losing mock-exam progress** to refreshes or a dropped connection | Answers, options and timer state are autosaved locally, with resume or clear, and progress is included in the cloud sync. |
| 5 | **A large single bundle failing on flaky mobile networks** | The core bundle is split into **hash-verified sub-chunks** and reconstructed and cached by the service worker. |
| 6 | **Supply-chain and deployment drift** | Actions pinned to reviewed SHAs, CodeQL, recurring `npm audit` gates, and a weekly audit of the actual Vercel production branch. |

## Branches and development workflow

| Prefix | Purpose |
|---|---|
| `main` | Production (Vercel) |
| `fix/*` | Fixes (the largest group of branches) |
| `security/*` | XSS, rules and CI hardening |
| `feature/*`, `design/*`, `test/*`, `docs/*` | Features, UI, tests and documentation |

## Roadmap

- [x] Year 1 Semester 1 modules with mock papers, quizzes and analytics
- [x] Verified academic access and admin console
- [x] Offline-capable PWA with verified bundle chunks
- [ ] Mid-semester assessment packs and additional semesters
- [ ] Server-side progress analytics and spaced-repetition recommendations
- [ ] Lecturer and content-contributor roles with a review workflow
- [ ] End-to-end browser tests for the sign-up and exam-recovery flows
