<p align="center">
  <img src="banner.svg" alt="Matrix Terminal Banner" width="100%">
</p>

<p align="center">
  <a href="https://linkedin.com/in/avaneeshjoshi18"><img src="https://img.shields.io/badge/LinkedIn-00FFFF?style=for-the-badge&logo=linkedin&logoColor=black"/></a>
  <a href="mailto:avaneeshjoshi18@gmail.com"><img src="https://img.shields.io/badge/Email-00FFFF?style=for-the-badge&logo=gmail&logoColor=black"/></a>
  <a href="https://avaneeshportfolio.netlify.app"><img src="https://img.shields.io/badge/Portfolio-00FFFF?style=for-the-badge&logo=netlify&logoColor=black"/></a>
  <a href="https://github.com/Avaneesh635"><img src="https://img.shields.io/badge/GitHub-00FFFF?style=for-the-badge&logo=github&logoColor=black"/></a>
</p>

---

### `whoami` // About Me
```python
#!/usr/bin/env python3
class AvaneeshJoshi:
    def __init__(self):
        self.role = "Backend Software Engineer | Python, Distributed Systems & Data Infrastructure"
        self.focus = ["Backend APIs", "Distributed Systems", "Data Infrastructure", "Deterministic Testing"]
        self.track_record = "Independently scoped, architected, and shipped 3+ production backend & automation services."
        self.open_source = "22 merged PRs as Collaborator & Core Contributor on E2E-Self-Heal."
        self.status = "Open to Full-Time Roles & Relocation"
```

---

### `~/projects` // Featured Builds
| Project | Architecture & Impact | Stack |
| :--- | :--- | :--- |
| 🔗 **URL Shortener** *(Click Analytics Backend)* | Modular FastAPI service with Redis cache-aside `307` redirects (300s TTL, Postgres fallback, invalidation on delete) and per-hit click logging; paginated `LEFT JOIN` analytics over B-Tree-indexed tables and pooled `psycopg` connections. Secured with `bcrypt` + JWT (live DB role lookup), RBAC with per-owner isolation, Pydantic `HttpUrl` validation against non-HTTP schemes, and Redis `INCR`/`EXPIRE` rate limiting (`429`). <br><br>**[🚀 Live Demo](https://url-shortener-7io6.onrender.com/)** · [💻 Repo](https://github.com/Avaneesh635/Url_Shortener) <br>Admin login: `Sam` / `Killbill@1162` | `Python` `FastAPI` `PostgreSQL` `Redis` `pytest` |
| 🎫 **Support Ticket System** *(RBAC Backend API)* | Relational schema (users, tickets, threaded comments) with foreign keys, cascade deletes, and explicit B-Tree indexes; paginated, status-filtered listing via JOINs and a customer/agent RBAC model with ownership checks. Redis cache-aside stats (60s TTL, invalidated on every write), rate limiting on login and ticket creation, and live role verification so promotions apply immediately. <br><br>**[🚀 Live Demo](https://support-ticket-system-7m84.onrender.com/)** · [💻 Repo](https://github.com/Avaneesh635/Support-Ticket-System) <br>Admin login: `Sam` / `Killbill@1162` | `Python` `FastAPI` `PostgreSQL` `Redis` `pytest` |
| 🧠 **DocOps** *(Stateful Retrieval & Semantic Caching API)* | Fault-tolerant FastAPI backend with a stateful execution graph (`retrieve → reason → verify`) that dynamically alters query strategies on validation failure, fronted by a Redis semantic cache over PostgreSQL (`pgvector` HNSW index) with strict I/O and prompt-injection guardrails. | `Python` `FastAPI` `PostgreSQL` `pgvector` `Redis` |

---

### `sudo ./open_source.sh` // Contributions
**E2E-Self-Heal** *(Python, Playwright, Pydantic, structlog, pytest)*
*Collaborator & Core Contributor — 22 Merged PRs*
- **State Persistence (`SnapshotStore`):** Built persistent `SnapshotStore` with strict Pydantic schemas, `structlog` logging, and a custom exception hierarchy for deterministic runtime state (rated **"Core Feature"** by maintainer).
- **Sync/Async Network Interception (`MatchScorer`):** Engineered Playwright Mock Injector supporting sync/async runtimes via route interception, paired with a deterministic `MatchScorer` for network-mock replay (rated **"Core Feature"**).
- **Verification Gateways (`run_shadow()`):** Architected end-to-end replay orchestration (`run_shadow()`) and an offline verification gate executing deterministic state validation before patches hit live tests.
- **Automated Testing:** Authored 70+ unit and integration tests in `pytest` across CLI commands, selector verification, and sandboxed execution modules.
- [🔗 Repository: Lee-Dongwook/E2E-Self-Heal](https://github.com/Lee-Dongwook/E2E-Self-Heal)

---

### `nmap -sV skills.local` // Tech Stack
```bash
PORT        STATE    SERVICE
Languages   open     Python, TypeScript, SQL
Backend     open     FastAPI, Pydantic, AsyncIO, REST APIs, JWT/bcrypt Auth, RBAC, TCP/RESP Networking
Databases   open     PostgreSQL, pgvector (HNSW Indexing), Redis
Testing/Ops open     pytest, structlog, Git, GitHub Actions
```

---

### `cat ./certifications.txt` // Credentials
`🏅 AWS Certified Cloud Practitioner` • `🏅 Google Cloud Professional ML Engineer` • `🏅 Cisco Endpoint Security` • `🏅 Oracle Agentic AI`

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Avaneesh635&label=Profile+Views&color=4D9FFF&style=flat-square" alt="Avaneesh635" />
</div>
