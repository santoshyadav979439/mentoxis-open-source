<p align="center">
  <strong>Mentoxis Open Source</strong><br/>
  <em>Tools, guides & AI workflows from the team behind <a href="https://mentoxis.com">mentoxis.com</a></em>
</p>

<p align="center">
  <a href="https://mentoxis.com"><img src="https://img.shields.io/badge/Website-mentoxis.com-6366f1?style=for-the-badge" alt="Website"/></a>
  <a href="https://github.com/santoshyadav979439/mentoxis-open-source"><img src="https://img.shields.io/badge/Open%20Source-Contributions%20welcome-22c55e?style=for-the-badge" alt="Open Source"/></a>
  <a href="https://mentoxis.com/fe-questions"><img src="https://img.shields.io/badge/Practice-Front%E2%80%91End%20Questions-f97316?style=for-the-badge" alt="Front-End Questions"/></a>
</p>

---

## What is Mentoxis?

**[Mentoxis](https://mentoxis.com)** is a mentorship and interview-prep platform built for engineers targeting **FAANG and top product companies**.

Get **1:1 guidance** from experienced engineers who have shipped at **Uber, Google, Microsoft, Meta, Amazon, and PayPal** — and cracked interviews at the same caliber of companies.

### What you can do on Mentoxis

| | |
|---|---|
| 🎯 **Mock interviews** | Frontend, system design, and full-stack — real interview pressure, real feedback |
| 🧑‍🏫 **Long-term mentorship** | Personalized roadmaps, weekly check-ins, resume & LinkedIn reviews |
| 💻 **Front-end question bank** | 100+ JavaScript & React questions with a **LeetCode-style in-browser editor** |
| 🚀 **Premium prep library** | Machine coding, web fundamentals, and system design — with detailed solutions |
| 📞 **Discovery calls** | Low-cost 15-minute intro calls to find the right mentor |

> **Live now:** [mentoxis.com](https://mentoxis.com) · [Browse mentors](https://mentoxis.com/mentors) · [Practice questions](https://mentoxis.com/fe-questions) · [Get Premium](https://mentoxis.com/premium)

---

## What's in this repo

Open-source artifacts from the Mentoxis engineering team — shared so others can learn from our stack and workflows.

```
mentoxis-open-source/
├── AI/                          # Cursor Agent Skills (deploy runbooks, etc.)
│   ├── README.md
│   └── skills/
│       ├── deploy-be-staging/
│       └── deploy-be-production/
└── frontend/
    └── ssr-web-vitals.pdf       # SSR & Web Vitals notes
```

### 🤖 AI Skills

Production-tested **[Cursor Agent Skills](https://docs.cursor.com/context/skills)** for Firebase Cloud Functions deployment — staging and production runbooks with pre-deploy gates, env-param checks, and smoke tests.

→ See **[AI/README.md](./AI/README.md)** for setup and placeholder reference.

Copy a skill into your project, replace the `<YOUR_*>` placeholders, and invoke with `/deploy-be-staging` or `/deploy-be-production`.

### 📄 Frontend resources

Notes and guides on frontend performance and architecture live under `frontend/`.

---

## Related repositories

| Repo | Description |
|---|---|
| [bookyourtime](https://github.com/santoshyadav979439/bookyourtime) | Mentoxis frontend (Next.js) |
| [mentoxis-be](https://github.com/santoshyadav979439/mentoxis-be) | Mentoxis backend (Firebase Cloud Functions) |
| [Mentoxis-frontend-interview-prep](https://github.com/santoshyadav979439/Mentoxis-frontend-interview-prep) | Front-end interview prep resources |

---

## Tech stack (Mentoxis platform)

| Layer | Stack |
|---|---|
| **Frontend** | Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Vercel |
| **Backend** | Firebase Cloud Functions v2 · Firestore · Cloud Tasks |
| **Auth** | Firebase Authentication |
| **Payments** | Razorpay (INR + USD) |
| **Testing** | Vitest · Playwright · node:test |

---

## Contributing

Contributions are welcome! If you have improvements to the AI skills, frontend guides, or documentation:

1. Fork this repo
2. Create a feature branch from `develop`
3. Open a pull request with a clear description

---

## Links

| | URL |
|---|---|
| 🌐 **Website** | [mentoxis.com](https://mentoxis.com) |
| 👥 **Mentors** | [mentoxis.com/mentors](https://mentoxis.com/mentors) |
| 📝 **Front-end questions** | [mentoxis.com/fe-questions](https://mentoxis.com/fe-questions) |
| ⭐ **Premium** | [mentoxis.com/premium](https://mentoxis.com/premium) |
| 🐙 **GitHub** | [santoshyadav979439](https://github.com/santoshyadav979439) |

---

<p align="center">
  <sub>Built with ❤️ by the Mentoxis team · Helping engineers crack interviews at top product companies</sub>
</p>
