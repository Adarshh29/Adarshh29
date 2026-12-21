# Hi, I'm Adarsh 👋

**You bring the idea, I make it come to life.**

I'm a software developer at Oracle, and I just really love building things. I started with websites, making them move, respond and feel alive. Then I wanted to build what sits behind them too, so now I make apps, backends and whole products.

The latest one is **[Cairn](https://cairn-web-nine.vercel.app/)**: you bring your own AI, and it runs your website for you.

If it starts as "what if there was a thing that...", I'm probably already sketching it. Two cats supervise.

[Portfolio](https://adarshsingh.net) · [LinkedIn](https://www.linkedin.com/in/adarsh-singh-498a6b201) · [Email](mailto:singhadarsh.tech@gmail.com)

---

## Building now: Cairn

**Your AI runs your website.** Bring Claude, ChatGPT or Cursor, and Cairn gives it real tools to ship pages, run A/B tests, read the analytics and fix SEO. You approve what goes live, and the server enforces that.

- **46 tools** over MCP, REST and playbooks, all behind one permission gate and an audit log
- **0 ways** for an agent token to publish or roll back a site
- **16 race conditions** found and closed, with race tests on SQLite, PGlite and Postgres 16
- **14 findings** from an AI-run security review of my own product. Every critical and high one is fixed and guarded by an exploit test in CI
- Immutable deploys with instant rollback, sticky server-side A/B tests, cookieless analytics, OAuth 2.1 for agents

`TypeScript` `Node.js` `Hono` `MCP` `PostgreSQL` `Astro` `Docker` `Cloudflare Workers (staging)`

Live beta, being tested with partner clients. The code is private, the story isn't: **[see it live](https://cairn-web-nine.vercel.app/)** · **[how it's built](https://github.com/Adarshh29/cairn-showcase)** · **[the case study, including what broke](https://adarshsingh.net/engineering/cairn/)**

---

## Also shipped

### [EHR Ingestion Platform](https://github.com/Adarshh29/ehr-ingestion-platform)
A backend I kept killing until it stopped losing data. Two Spring Boot services, two databases and a message broker, processing synthetic patient records.

- Recovered from **11 out of 11** injected failures, including killed workers and a broker outage
- **32 simultaneous retries** resolve to exactly 1 job
- **200/200 jobs, 0 errors**, p95 of 1.16 s end to end
- 79 unit and integration tests, plus the full recovery suite, on every push

`Java 21` `Spring Boot` `PostgreSQL` `RabbitMQ` `Testcontainers` `Docker` · [Case study](https://adarshsingh.net/engineering/ehr-ingestion-platform/)

### [Inkshift](https://github.com/Adarshh29/inkshift)
Open-source paraphraser for students. Upload a whole document, review every change side by side, download a clean .docx. Runs on free LLMs with automatic failover, or fully offline with Ollama.

`Next.js` `TypeScript` `Groq` `Gemini` `Ollama`

### PDF tables to Excel
A Java MCP server that lets ChatGPT pull the tables out of a PDF and hand back a real spreadsheet, with numbers you can actually `SUM()`. 66 automated tests. Private for now.

`Java` `MCP` `PDFBox` `Apache POI`

---

## The day job

**Oracle, Staff Consultant (IC2)**, promoted from Associate Consultant. 2.5+ years on FLEXCUBE, a core-banking platform, for a program across 4 countries.

- Built 5+ Java APIs end to end: fund transfers, overdraft limits, customer updates
- Cut a 2-hour manual task to about 10 minutes with shell scripts
- Main point of contact on client calls, from requirement to release

## The websites

10+ production sites for international clients, and every client came back with more work: [Frankly](https://franklyinsure.com/en) · [Uniqkey](https://www.uniqkey.eu) · [Chosenly](https://chosenly.com) · [Basenine](https://www.basenine.co)

---

B.Tech, Symbiosis Institute of Technology, Pune, 2024. Got an idea that should exist? [Let's talk](https://cal.com/adarshsingh-net/intro-chat).
