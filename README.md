### Yerkebulan Akbay — AI / LLM & backend engineer, Astana (UTC+5)

3+ years in AI, ML and backend (Python, Go). I build backends that put LLMs in front of real users, and I measure them before I trust them.

**Now**
- **TenderTap** — used by about 10 companies; matches Kazakhstan public tenders to what a supplier can actually deliver: structured extraction, e5 + pgvector, an LLM judge, self-hosted Qwen 27B on SGLang. Hand-labelled benchmark of 3,000 tenders. (private)
- **State candidate-assessment platform** — one of three backend devs; I own the interview stage, the master's/PhD ranking engine, 1C and state-registry integrations, and wrote the Go WebSocket gateway on Redis Streams. (private)
- **Barma** — the whole backend of a construction marketplace; under k6 load cut database time per run from 2,410 s to 81 s. (private)
- **Dashcam violations** — Kazakhstan licence-plate OCR fine-tuned from 18% to 53% exact matches on a frozen test set. (private for now: the data has real plates)

**Here on GitHub**
- [jobwatch](https://github.com/mrqwer/jobwatch) — my own job radar: LLM triage across many free model slots, failover on 429, recheck with a stronger model.
- [gateway-mesh](https://github.com/mrqwer/gateway-mesh) — fintech-style Go platform: gateway + 6 services on gRPC, Kafka with idempotent consumers, saga, OTel; ~2.7k req/s in k6 on one machine.
- [cairn](https://github.com/mrqwer/cairn) — crash-only dev workspace for Linux: ~50K lines of Go, 1,400+ tests, its own MCP server.
- [confluence-mcp](https://github.com/mrqwer/confluence-mcp) — lets Claude/Codex work with an on-prem Confluence.

**How I work:** daily with Claude Code and Codex. I write the spec, keep architecture and review, and check behaviour on real data. cairn was built that way, with coding agents; gateway-mesh I wrote by hand.

Python · FastAPI · Django · PostgreSQL · Redis · RabbitMQ · Go · pgvector · SGLang · Docker · Prometheus/Grafana


📫 ye3b3nn@gmail.com · [LinkedIn](https://linkedin.com/in/mrqwerr) · [LeetCode](https://www.leetcode.com/mrqwerr) · [Codeforces](https://codeforces.com/profile/mrqwerr) · [Kaggle](https://kaggle.com/akbayyerkebulan)
