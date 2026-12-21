<div align="center">

# Hey, I'm Aryan 👋

*Curious about the journey of a request - from a sensor or a click to servers across the world.*

![Profile Views](https://komarev.com/ghpvc/?username=thor-51&color=blueviolet&style=for-the-badge&label=PROFILE+VIEWS)

</div>

<br>

- 🎓 CS student @ **VIT Vellore** ('27)
- 🛡️ Incoming **Technical Support Intern @ Palo Alto Networks** (Jan 2027)
- 🛠️ I build **systems, networking and backend** software in **C++, Java and Python**, and I measure it before I call it done
- 🔬 Research on **safe reinforcement-learning self-healing** for microservices ([AEGIS](https://github.com/thor-51/aegis))
- 📝 Writing up what I learn: [dev.to](https://dev.to/YOUR-NAME/YOUR-ARTICLE)
- 💬 Ask me about networking, system design, or how to test that a system doesn't lose data

<br>

## 🔭 What I'm Building

### 📡 [edge-telemetry-gateway](https://github.com/thor-51/edge-telemetry-gateway) - Featured Project

A **C++17** gateway and collector for streaming sensor data from edge devices over links that drop, stall and get attacked. **v1.0 released.**

- 🔁 **Loses nothing when the network breaks:** cumulative ACKs, NACKs and a retransmit window. With connections aborted every ~200 ms, 100,000 of 100,000 readings arrive exactly once
- 🔐 **Secure by default:** mutual TLS 1.3 with a certificate per device, HMAC-signed UDP with replay protection, and a threat model where every defence cites the test that proves it
- ⚡ **Scales:** an epoll/kqueue event loop handles 5,000 devices at 100k readings/s with about 10% of one core (the `poll()` loop it replaced needed a whole core)
- 🧪 **165 tests** with ASan, TSan, valgrind, fuzzing and native ARM64 in CI; no heap allocation in steady state, enforced by a test

### 💸 [FlowPay](https://github.com/thor-51/FlowPay)

An event-driven payment transfer system built with **Java 21** and **Spring Boot 3**. Transfers hit a REST API, get published to **Kafka**, and are processed asynchronously, with **Redis-backed idempotency**, exponential-backoff retry, dead-lettering, and **Prometheus/Grafana** observability.

- ⚡ Load-tested at **577 TPS** with 0.00% error rate (p99 latency: 140.6 ms)
- 🔒 Deadlock-safe account locking, atomic idempotency via Redis `SETNX`
- 🧪 40 tests across unit, slice, and Testcontainers-backed integration suites

<br>

## 🔬 Research

**[AEGIS: Do runtime gates make RL remediation safer?](https://github.com/thor-51/aegis)** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25079862.svg)](https://doi.org/10.5281/zenodo.25079862)

Tests whether a runtime gate that overrides risky actions of a reinforcement-learning self-healing controller makes it safer, against a do-nothing agent and a random gate as controls. 30 training seeds, 7 fault regimes, and a live-cluster pilot (kind, Online Boutique, Chaos Mesh). The answer is mostly no, and the paper reports why. Submitted to the *Journal of Network and Systems Management*.

<br>

## 🧩 More Projects

<table>
<tr>
<td width="50%" valign="top">

**[🔐 FileCrypt](https://github.com/thor-51/FileCrypt)**
Encrypted S3-backed file storage and sharing with JWT auth, role-based access control, deduplication and audit logging. 1,063 RPS at p99 154 ms with 500 concurrent users.

</td>
<td width="50%" valign="top">

**[📊 Pulsar](https://github.com/thor-51/Pulsar)**
A monitoring, logging and alerting stack for Node.js apps: Grafana, Prometheus, Loki and Alertmanager, up with one `docker compose up`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[🍎 MacGuard](https://github.com/thor-51/MacGuard)**
A read-only, plain-English security checkup for your Mac: what's wrong, why it matters, and how to fix it. Offline, no sudo.

</td>
<td width="50%" valign="top">

**[🧪 AdaLoRA-Bench](https://github.com/thor-51/AdaLoRA-Bench)**
Benchmarking parameter-efficient fine-tuning methods for LLMs.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[🚗 Ride-Booking-Platform](https://github.com/thor-51/Ride-Booking-Platform)**
Full-stack, Uber-style ride booking app with real-time ride management.

</td>
<td width="50%" valign="top">

**[🔍 Grep](https://github.com/thor-51/Grep)**
A Python reimplementation of `grep`, extended with extra features.

</td>
</tr>
</table>

<br>

## 🧰 Tech Stack

**Languages**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Systems & Networking**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Backend**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logo=mockito&logoColor=white)

**Databases & Messaging**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-000000?style=for-the-badge&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

**DevOps, Cloud & Monitoring**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**AI & Machine Learning**

![LLM](https://img.shields.io/badge/LLM-FF6F00?style=for-the-badge)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

<br>

## 📈 GitHub Analytics

<div align="center">

<img src="https://streak-stats.demolab.com?user=thor-51&theme=tokyonight&include_all_commits=true&count_private=true&starting_year=2026" />

</div>

<br>

<div align="center">

**Find me on** [X](https://x.com/aryanvatsal15) · [LinkedIn](https://www.linkedin.com/in/aryanvatsal) · [Medium](https://medium.com/@aryanvatsal15)

*"First make it work.*
*Then make it scalable.*
*Then make it elegant."*

⭐️ If something here is useful to you, a star means a lot.

</div>
