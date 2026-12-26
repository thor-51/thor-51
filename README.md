# Hi, I'm Aryan Vatsal

![Profile Views](https://komarev.com/ghpvc/?username=thor-51&color=blueviolet&style=for-the-badge&label=PROFILE+VIEWS)

I build **systems, networking and backend software** in **C++, Java and Python**, and I test how it behaves when things break.

- Incoming intern at **Palo Alto Networks** (January 2027)
- Co-author of [AEGIS](https://github.com/thor-51/aegis), a study of whether safety gates help AI agents repair microservices
- [LinkedIn](https://www.linkedin.com/in/aryanvatsal) · [Medium](https://medium.com/@aryanvatsal15)

## Featured work

### [edge-telemetry-gateway](https://github.com/thor-51/edge-telemetry-gateway)
**C++17 · TLS 1.3 · epoll/kqueue · MQTT · Prometheus**

Streams sensor data from edge devices to a collector over links that drop, stall and get attacked.

- **No data loss:** with connections aborted every ~200 ms, 100,000 of 100,000 readings arrive exactly once
- **Scale:** 5,000 devices at 100k readings/s on 10–15% of one core
- **Security:** mutual TLS with a certificate per device, replay-protected UDP and a written threat model
- **Testing:** 165 tests, plus fuzzing, ASan, TSan, valgrind and native ARM64 in CI

### [FlowPay](https://github.com/thor-51/FlowPay)
**Java 21 · Spring Boot 3 · Kafka · PostgreSQL · Redis**

An event-driven payment service that accepts transfers over REST and settles them asynchronously.

- **Correctness:** Redis-backed idempotency keys, deadlock-safe account locking, retries with backoff and dead-lettering
- **Load test:** accepted 577 transfer requests/s with no errors, p99 140.6 ms, with the whole stack on one laptop
- **Testing:** 40 tests across unit, slice and Testcontainers integration suites

### [AEGIS](https://github.com/thor-51/aegis) · research
**Python · reinforcement learning · Kubernetes · Chaos Mesh** · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25079862.svg)](https://doi.org/10.5281/zenodo.25079862)

Do runtime gates make AI-driven repair of microservices safer? Mostly no. Across 30 training seeds and 7 fault regimes, a random gate limited to the same actions did as well as a trained detector. Joint work with Josithaa Joseph and Dr. Sayan Sikder.

## More projects

| Project | What it does | Built with |
|---|---|---|
| [FileCrypt](https://github.com/thor-51/FileCrypt) | Encrypted file storage and sharing with role-based access and audit logs. 1,063 requests/s at p99 154 ms with 500 concurrent users | Node.js, PostgreSQL, Redis, S3 |
| [Pulsar](https://github.com/thor-51/Pulsar) | Metrics, logs and alerts for Node.js apps from one `docker compose up` | Grafana, Prometheus, Loki |
| [MacGuard](https://github.com/thor-51/macguard) | Read-only, plain-English security checkup for macOS | Python |

## Tools I use

**Languages:** C++, Java, Python, JavaScript  
**Backend and data:** Spring Boot, Node.js, Kafka, PostgreSQL, Redis, MongoDB  
**Infrastructure:** Linux, Docker, Kubernetes, GitHub Actions, AWS, Prometheus, Grafana
