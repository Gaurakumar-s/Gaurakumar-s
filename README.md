## Hi, I'm Gaurav

CS student in Bengaluru, building backends, cloud pipelines and ML systems.

[LinkedIn](https://www.linkedin.com/in/gaurav-kumar-singh-64677a384) · gaurav.krs.dev@gmail.com

### Projects

- [**RetailRank**](https://github.com/Gaurakumar-s/retailrank): product recommender on 2.76M real shopping events. A two-stage LightGBM ranker reaches 11.3% HR@10 vs 7.2% for ALS, edging a strong similarity baseline. *Python, FastAPI, LightGBM* · [Demo](https://retailrank.onrender.com)
- [**SeatLock Campus**](https://github.com/Gaurakumar-s/seatlock-campus): event registration with waitlists and QR check-in. In a local test, 100 users raced for one seat: 1 confirmed, 99 waitlisted, no overbooking. *Spring Boot, PostgreSQL, React* · [Demo](https://seatlock-campus.onrender.com)
- [**StockPilot**](https://github.com/Gaurakumar-s/invenpilot-devsecops): inventory app shipped end to end on AWS, with CI security scans, Terraform, Kubernetes, GitOps and monitoring. *Terraform, EKS, Helm, ArgoCD* · [Video](https://gaurakumar-s.github.io/invenpilot-devsecops/demo/)
- [**TypeAhead**](https://github.com/Gaurakumar-s/HLD_TypeAhead): search suggestions with a Redis cache sharded by consistent hashing. Batching cut 500K simulated searches to 669 database writes. *Node.js, Redis, PostgreSQL*
- [**Equinex**](https://github.com/Gaurakumar-s/equinex): split group expenses in ₹ with settle-up suggestions and reminders. *Next.js, Convex, Clerk* · [Live](https://equinex-two.vercel.app)

<sub>Demos on Render can take about a minute to wake up.</sub>

### How I build

- **Tested in CI:** pytest and JUnit run on every push; SeatLock's tests run against a real PostgreSQL.
- **Measured:** RetailRank, SeatLock and TypeAhead report results with their method and caveats.
- **Containerized:** Docker for the backends; StockPilot's pipeline blocks images with high or critical Trivy findings.
- **Low-level design:** [rate limiter](https://github.com/Gaurakumar-s/Rate-Limiter-Design), [distributed cache](https://github.com/Gaurakumar-s/Distributed-Cache-Design), [movie booking](https://github.com/Gaurakumar-s/BOOKMYSHOW) (Java).

### Tech

**Languages** · Java, Python, JavaScript, TypeScript, SQL<br>
**Backend** · Spring Boot, FastAPI, Node.js, Next.js<br>
**Data** · PostgreSQL, Redis<br>
**ML** · LightGBM, scikit-learn, recommender systems<br>
**DevOps** · Docker, GitHub Actions, Terraform, AWS, Kubernetes, Helm, ArgoCD, Prometheus
