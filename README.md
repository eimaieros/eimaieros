## Rodrigo Figueiredo

Fullstack web developer, open to relocation. Most of my production work is JavaScript and PHP; I also build in TypeScript, React and Python (FastAPI, Django).

This year I was Tech Manager and Fullstack Developer at **Rock in Rio Lisboa**. I rebuilt and ran the festival's official site, a custom JavaScript/PHP platform that served 1.9M users and 18M tracked events through the 2026 edition without going down. Since 2020 I've also freelanced; the main client is NH Concierge Services, for whom I build nhcs.pt and the Digital Concierge app in React Native.

### What's here

**[cadence](https://github.com/eimaieros/cadence)** is a practice interviewer that answers back. FastAPI, PostgreSQL with pgvector, Next.js. Questions stream in token by token over SSE, the model can only call tools bound to the session on the server, and retrieval over the job description is measured with recall@k and MRR in CI. 239 tests, and the backend ones run on a real PostgreSQL.

**[cadence-mcp](https://github.com/eimaieros/cadence-mcp)** lets an AI assistant run a cadence interview over MCP, and asks a person before anything costly or irreversible. It speaks the stateless 2026-07-28 protocol and the older one from the same code. 73 tests.

**[boxoffice](https://github.com/eimaieros/boxoffice)** is a ticketing backend in Django that can't oversell: basket holds that expire on their own (`FOR UPDATE SKIP LOCKED`), checkout with an `Idempotency-Key`, signed payment webhooks, and a `CHECK` constraint as the last line of defence. With 64 simulated buyers at once it went from 122 to 553 holds a second, after measuring what gave out first, and CI replaces every pod in the middle of a sale without a buyer seeing an error. 96 tests, races included, on real threads.

**[showreport](https://github.com/eimaieros/showreport)** is a flight recorder for stage-lighting networks. It listens to sACN and Art-Net all night, keeps every level of every channel, and writes down what went wrong, and when, in plain words. TypeScript on both sides, and the [demo](https://rodrigofigueiredo.dev/showreport/) is the recorder itself running in your browser. 77 tests; one of them kills it in the middle of a show.

**[framebudget](https://github.com/eimaieros/framebudget)** measures frame timing on a live page and turns the animation down before the stutter shows. It works in percentiles, not averages, and tells a 30 Hz display from a page that can't keep up. 70 tests, 14.2 KB, no dependencies.

**[glaze](https://github.com/eimaieros/glaze)** puts WebGPU effects over the DOM you already have, and every failure path leaves the page as it was. 94 tests, 17.5 KB, no dependencies.

**[portfolio](https://github.com/eimaieros/portfolio)** is the source of [rodrigofigueiredo.dev](https://rodrigofigueiredo.dev): Astro and TypeScript, a WebGL2 terrain that framebudget turns down on slow devices, and live demos of the projects above.

**Tamagotchi** and **Personal-Finance-Tracking-App** are from February 2025 and stay up on purpose. The August 2026 commits on both show what I'd now do differently.

### Elsewhere

[rodrigofigueiredo.dev](https://rodrigofigueiredo.dev) · [LinkedIn](https://www.linkedin.com/in/rodrigomvfigueiredo) · eimaieros@gmail.com

EU citizen, free to work anywhere in the EU.
