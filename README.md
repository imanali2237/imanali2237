## Hi, I'm Iman 👋

**Backend engineer** building reliable systems with **Node.js, NestJS and TypeScript**. I like the hard parts of backends: queues, retries, idempotency, and making sure a message is sent exactly once.

Right now I'm building **[NotifyHub](https://github.com/imanali2237/notifyhub)**, an open-source notification service.

---

### 🔔 NotifyHub: self-hosted email + in-app notifications

Your backend makes **one API call**. NotifyHub sends the email, rings the notification bell in your app live over WebSockets, retries what fails, and keeps a history of every message. All on your own server.

- **Reliable delivery:** BullMQ queues, retries with exponential backoff, a dead-letter queue, email provider failover, idempotency keys
- **Live in-app inbox:** Socket.IO with a Redis adapter, plus a drop-in `<Bell />` for React
- **Typed SDKs on npm:** [`@notifyhubjs/node`](https://www.npmjs.com/package/@notifyhubjs/node) and [`@notifyhubjs/react`](https://www.npmjs.com/package/@notifyhubjs/react)
- **One-command install:** multi-arch Docker images (distroless, non-root, SBOM), about 72 MB to download
- **Tested and automated:** unit and end-to-end tests, CI, CodeQL, Docker images published on every release

[![Website](https://img.shields.io/badge/Live_demo-notifyhub--website.vercel.app-6366f1?style=flat-square)](https://notifyhub-website.vercel.app)
[![npm](https://img.shields.io/npm/v/@notifyhubjs/node?style=flat-square&label=npm&color=cb3837)](https://www.npmjs.com/org/notifyhubjs)
[![Docker Hub](https://img.shields.io/docker/v/iman04/notifyhub?style=flat-square&label=docker&color=2496ed&sort=semver)](https://hub.docker.com/r/iman04/notifyhub)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/imanali2237/notifyhub/blob/main/LICENSE)

`TypeScript` `NestJS` `BullMQ` `Redis` `PostgreSQL` `MongoDB` `Socket.IO` `Docker` `GitHub Actions`

---

### 🛠️ Other projects

| Project | What it is | Stack |
|---|---|---|
| [Idempotent Payment Processing](https://github.com/imanali2237/Idempotent-Payment-Processing-System-Kafka-NestJS-) | A payment flow that never charges twice, with idempotency at the API, the database and the Kafka consumer | NestJS · Kafka · PostgreSQL |
| [Nikhaar](https://github.com/imanali2237/nikhaar-be) | Backend for a salon booking marketplace: salons manage staff and calendars, customers discover and book | NestJS · PostgreSQL · JWT |
| [CarFleet](https://github.com/imanali2237/CarFleet) | Production-ready request and error logging for Express, with log rotation and automatic redaction of secrets | Express · TypeScript · Winston |
| [redis-service](https://github.com/imanali2237/redis-service) | JWT authentication with Redis and Prisma | NestJS · Redis · Prisma |

---

### 🧰 Tech I work with

**Backend:** Node.js · NestJS · Express · TypeScript · REST · WebSockets  
**Data:** PostgreSQL · MongoDB · Redis · Prisma · Kafka · BullMQ  
**DevOps:** Docker · GitHub Actions · Linux · Vercel  
**Testing:** Jest · Vitest · end-to-end tests

---

### 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Iman_Ali-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iman-ali-1517692ab/)

[NotifyHub website](https://notifyhub-website.vercel.app) · [npm](https://www.npmjs.com/org/notifyhubjs) · [Docker Hub](https://hub.docker.com/u/iman04)

Feedback, ideas and contributions to NotifyHub are always welcome: [open an issue](https://github.com/imanali2237/notifyhub/issues) or a pull request.
