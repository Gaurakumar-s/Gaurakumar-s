<h1>Hi, I'm Gaurav 👋</h1>

**CS student in Bengaluru · Backend (Java/Spring) · DevOps · AI/ML**

I build backends that stay correct under load, ship them through real CI/CD pipelines, and add ML where it earns its place. Right now I'm contributing to open source at **OpenWISP**, **FOSSology** and **platformdirs**.

<a href="https://www.linkedin.com/in/gaurav-kumar-singh-64677a384"><img src="https://img.shields.io/badge/LinkedIn-Gaurav%20Kumar-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:gaurav.krs.dev@gmail.com"><img src="https://img.shields.io/badge/Email-gaurav.krs.dev%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>

---

### 🚀 Featured projects

**[RetailRank](https://github.com/Gaurakumar-s/retailrank)**: personalized product recommendations from 2.76M e-commerce events
Two-stage recommender: ALS, similarity and popularity candidates, re-ranked with LightGBM LambdaMART. Offline HR@10 of **11.3% vs 7.2%** for ALS, scored on chronological test queries.
`Python` `FastAPI` `LightGBM` `implicit ALS` `Docker` `GitHub Actions` · [Live demo](https://retailrank.onrender.com) (may take ~1 min to wake)

**[SeatLock Campus](https://github.com/Gaurakumar-s/seatlock-campus)**: multi-college event registration that never overbooks
Email verification, college-domain events, FIFO waitlists with auto-promotion and QR check-in. Row-level locking: in a local 100-user race for one seat, exactly 1 was confirmed and 99 were waitlisted.
`Java 17` `Spring Boot` `React` `TypeScript` `PostgreSQL` `Docker` · [Live demo](https://seatlock-campus.onrender.com) (may take ~1 min to wake)

**[StockPilot: DevSecOps on AWS](https://github.com/Gaurakumar-s/invenpilot-devsecops)**: an inventory app taken all the way to Kubernetes
CI with tests, lint and Trivy image scanning → GHCR → Terraform-provisioned AWS VPC + EKS → Helm → ArgoCD GitOps, monitored with Prometheus and Grafana.
`FastAPI` `React` `Terraform` `EKS` `Helm` `ArgoCD` `Trivy` `Prometheus` · [Demo video & docs](https://gaurakumar-s.github.io/invenpilot-devsecops/)

**[TypeAhead](https://github.com/Gaurakumar-s/HLD_TypeAhead)**: search suggestions at scale, measured
Prefix suggestions with recency-decayed trending, a Redis cache sharded by consistent hashing, and batched writes. Turned 500K searches into 669 DB writes (**~747× fewer**) and achieved ~1 ms p95 on cache hits.
`Node.js` `Redis` `PostgreSQL` `Nginx` `Docker Compose`

**[Equinex](https://github.com/Gaurakumar-s/equinex)**: expense splitting in ₹ with settle-up suggestions and email reminders
`Next.js` `Convex` `Clerk` `Inngest` `Gemini` · [Live](https://equinex-two.vercel.app)

<sub>Also: low-level design in Java ([Rate Limiter](https://github.com/Gaurakumar-s/Rate-Limiter-Design) · [Distributed Cache](https://github.com/Gaurakumar-s/Distributed-Cache-Design) · [BookMyShow](https://github.com/Gaurakumar-s/BOOKMYSHOW)), a [JWT ride-sharing API](https://github.com/Gaurakumar-s/rideshare-backend), an [AI agent CLI](https://github.com/Gaurakumar-s/CLI), and a [multi-threaded HTTP server from raw sockets](https://github.com/Gaurakumar-s/CN-proj).</sub>

---

### 🌍 Open source

| Project | Pull request |
|---|---|
| OpenWISP · netjsongraph.js | [Fit initial network graphs to their container](https://github.com/openwisp/netjsongraph.js/pull/662) |
| OpenWISP · docker-openwisp | [Added unattended installation options](https://github.com/openwisp/docker-openwisp/pull/777) |
| OpenWISP · ansible-openwisp2 | [Replaced Raven with Sentry SDK](https://github.com/openwisp/ansible-openwisp2/pull/671) |
| OpenWISP · ansible-ow-influxdb | [Avoided redundant InfluxDB restarts](https://github.com/openwisp/ansible-ow-influxdb/pull/47) |
| FOSSology | [Filter the License Browser by multiple licenses](https://github.com/fossology/fossology/pull/4064) |
| FOSSology | [Honor full paths in copyright export exclusions](https://github.com/fossology/fossology/pull/4066) |
| FOSSology | [Correct one-shot API response schemas](https://github.com/fossology/fossology/pull/4063) |
| tox-dev · platformdirs | [Handle inaccessible macOS runtime directories](https://github.com/tox-dev/platformdirs/pull/756) |

---

### 🛠️ Tech I work with

**Languages:** Java · Python · JavaScript · TypeScript · SQL · Kotlin · Shell
**Backend:** Spring Boot · FastAPI · Node/Express · Next.js · Flask
**Data:** PostgreSQL · Redis · MongoDB · MySQL · Qdrant
**AI/ML:** LightGBM · scikit-learn · recommender systems · RAG · LLM APIs (Gemini, OpenAI, Claude) · prompt engineering
**DevOps & cloud:** Docker · GitHub Actions · Terraform · AWS (EKS, VPC) · Kubernetes · Helm · ArgoCD · Trivy · Prometheus · Grafana
**Design:** LLD patterns · caching · consistent hashing · rate limiting · concurrency control
