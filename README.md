<!-- Banner: CC0 photo of a giant leopard moth (iNaturalist obs. 83807898, user wildreturn) turned into an animated halftone -->

<div align="center">

<img src="assets/banner.gif" alt="Animated halftone giant leopard moth flapping its wings" width="780" />

<br/>

I build production web applications end to end — from the interface and APIs to the database and deployment.

[Portfolio](https://lucassgiordano.github.io/portfolio/) · [GitHub](https://github.com/lucassGiordano)

</div>

---

## What I do

- **Frontend:** React 19, Next.js (App Router), Vite, Tailwind CSS, Three.js
- **Backend:** Node.js, Express, REST APIs, Prisma, Supabase (Auth, RLS, Edge Functions)
- **Data & infrastructure:** PostgreSQL, MySQL, Docker / Docker Compose, Vercel, Cloudflare
- **AI integration (local & cloud):** Ollama, speech recognition / TTS pipelines
- **Background:** Java (Swing, OOP) and C

## Featured projects

### 🎓 Cuerpo Raíz — Online courses platform
**[Live](https://abigailvajdacuerporaiz.com.ar) · [Code](https://github.com/lucassGiordano/Landing-page-abi)**

Multipage site and course platform in production: catalog, Mercado Pago checkout (Checkout Pro) and a virtual classroom with lesson progress. Course access is granted **only after the backend confirms the payment was credited**, never through a browser redirect.

`React 19` `Vite` `Supabase (Auth, Postgres + RLS, Storage, Edge Functions)` `Mercado Pago`

### 🏗️ JGS Fulfillment — WMS & 3PL platform *(private)*
Multi-brand warehouse management system operated without scanners: 2D warehouse map, SKU search, inbound → orders → picking → packing → shipping. Atomic inventory ledger (`SELECT ... FOR UPDATE`), invariants enforced at the database level (CHECK constraints) and idempotent webhook handling.

`Next.js 16` `React 19` `TypeScript (strict)` `Prisma 7` `PostgreSQL 18` `Docker Compose`

### 🎙️ CAINE — Discord voice bot with local AI
**[Code](https://github.com/lucassGiordano/caine-discord-bot)**

Voice bot for Discord that talks in voice channels using a fully local AI pipeline: VoiceStudio for text-to-speech with a cloned voice profile and Ollama for the LLM — no cloud. Supports slash commands, speech recognition (`/escuchar`), trigger words, barge-in (interruptions), multiple personas and a benchmark suite measuring latency and response quality.

`TypeScript` `Bun` `discord.js` `@discordjs/voice` `Ollama` `VoiceStudio TTS` `Whisper STT` `ffmpeg`

### 🎫 SoporteIA — Support tickets & real-time chat platform *(in development)*
**[Code](https://github.com/lucassGiordano/SoporteIA)**

Help-desk platform where users sign in, create support tickets and chat in real time. JWT authentication for REST and Socket.IO, MySQL persistence and a full Docker Compose environment (database + API + frontend with hot reload). Next milestone: AI-powered first-line replies.

`React 19` `Vite` `Tailwind CSS 4` `Express 5` `Socket.IO` `MySQL 8` `JWT` `Docker Compose`

### 🌐 Logistics by JGS — Corporate website
**[Live](https://logisticsbyjgs.com.ar) · [Code](https://github.com/lucassGiordano/JGS-Landing)**

China-to-Argentina door-to-door imports landing page with interactive 3D scenes, multi-page content and Cloudflare deployment.

`JavaScript` `Three.js / WebGL` `Cloudflare`

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=lucassGiordano&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucassGiordano&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />
</p>

---

<p align="center"><i>Open to freelance projects and full-time opportunities.</i></p>
