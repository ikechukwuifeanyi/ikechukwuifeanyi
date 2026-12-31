![I build backend systems and AI agents businesses can rely on](images/header.png)

# Ifeanyi Ikechukwu

**Senior Backend & AI Systems Engineer in Lagos, Nigeria (GMT+1).** I build the systems behind payments, health records and AI agents, and I decide where a person has to approve before anything changes.

I've been paid to write software since 2018. I work in TypeScript, Python and Go. I'm the founder of [IEXO Technology](https://iexotech.com) and technical co-founder of [Hannu](https://www.linkedin.com/company/hannuafrica), a platform where AI agents hire verified people for real-world tasks.

**Open to:** senior backend, platform and applied AI roles, remote or with relocation.

[LinkedIn](https://www.linkedin.com/in/ifeanyi-ikechukwu-877249259/) · [X](https://x.com/ikeanuel) · [ifeanyi.ikechukwu@iexotech.com](mailto:ifeanyi.ikechukwu@iexotech.com)

## Harmattan

[![Harmattan marks the line where a vaccine dose is dated before the child was born, says why, and gives the fix](images/harmattan-showcase.png)](https://github.com/harmattan-fhir/harmattan)

[Harmattan](https://github.com/harmattan-fhir/harmattan) tests health software for Nigeria. It checks records against the FHIR R4 standard and 42 Nigerian rules, and tests how a system copes with power cuts, repeated uploads and late offline edits. Fixed rules decide, never an AI model.

**Go, FHIR R4, MCP, Docker**

## Really Paid

[![Really Paid on a computer and a phone: money that is confirmed, money still to come, and a short list of what needs an answer](images/really-paid.png)](https://github.com/reallypaid/really-paid)

[Really Paid](https://github.com/reallypaid/really-paid) shows a shop which customer orders are really paid. It joins bank statements, POS and payment companies, counts the same money once, and asks a person when a match isn't clear. It can never move money.

**TypeScript, Next.js, PostgreSQL, Docker**

## agent-guard-evals

[![The guard denies a hidden recursive delete, asks about an unknown folder and allows a harmless commit. It missed 4 of 46 unsafe calls against 28 for a blocklist, and interrupted 7 of 24 safe calls against 5](images/agent-guard-evals.png)](https://github.com/ikechukwuifeanyi/agent-guard-evals)

[agent-guard-evals](https://github.com/ikechukwuifeanyi/agent-guard-evals) is a guard for Claude Code that checks what a coding agent is about to do, with 164 labelled cases that measure how often the guard is wrong. The misses are published too.

**Python, Claude Code hooks, evaluation**

## Kovault demo

[![Kovault on a computer and a phone: the payout partner's reply is lost twice, the same request is sent again, and the supplier is paid once](images/kovault-demo.png)](https://kovault-demo.pages.dev)

[Kovault](https://kovault-demo.pages.dev) is a live demo of paying suppliers in China from Nigeria. Run its tests to lose a partner's reply, refuse a payout or try to steal money, and watch the ledger still balance. It runs in the browser, and all its data is made up.

**TypeScript, React, double-entry ledger, fraud rules**

## Merged in other projects

- [OpenTelemetry Python GenAI](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1405): the LangChain tracing split a single stop word into separate letters
- [Blnk](https://github.com/blnkfinance/blnk/pull/534), a payment ledger: very large amounts were rounded in the messages it sends. A [second fix](https://github.com/blnkfinance/blnk/pull/548) gives a refund its own date, so past balances stay right
- [mcp-go](https://github.com/mark3labs/mcp-go/pull/1628): a client waited out the full 30-second timeout when a server closed the stream early
- [pg-boss](https://github.com/timgit/pg-boss/pull/1095): a job that had failed for good kept a retry's delay, so retrying it by hand still had to wait

## What I work with

- **Languages:** TypeScript, JavaScript, Python, Go, SQL
- **Backend:** Node.js, Express, FastAPI, REST APIs, webhooks, queues, authentication and permissions
- **Data:** PostgreSQL, MongoDB, Redis
- **AI:** AI agents, retrieval (RAG), Model Context Protocol (MCP), tool permissions, human approval, evaluation, Anthropic and OpenAI APIs, Claude Code
- **Front end:** React, Next.js, React Native
- **Delivery:** Docker, GitHub Actions, AWS

I'm comfortable building with AI coding agents such as Claude Code, and I know where their work needs checking.
