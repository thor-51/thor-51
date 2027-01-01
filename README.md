# Hi, I'm Aryan Vatsal

![Profile Views](https://komarev.com/ghpvc/?username=thor-51&color=blueviolet&style=for-the-badge&label=PROFILE+VIEWS)

**I build systems that survive failure, and test whether AI can be trusted to fix them.**

- Incoming intern at **Palo Alto Networks** (January 2027)
- [LinkedIn](https://www.linkedin.com/in/aryanvatsal) · [Medium](https://medium.com/@aryanvatsal15)

## Systems that survive failures

### [edge-telemetry-gateway](https://github.com/thor-51/edge-telemetry-gateway)
*What if the network keeps dropping?* · C++17, TLS 1.3, epoll/kqueue, MQTT

Streams sensor data from edge devices to a collector. With connections aborted every ~200 ms, 100,000 of 100,000 readings still arrive exactly once. One collector handles 5,000 devices on 10–15% of a CPU core.

### [Pulsar](https://github.com/thor-51/Pulsar)
*What if the alerts don't fire?* · Node.js, OpenTelemetry, Prometheus, Loki, Tempo

An observability stack that injects seven failures into itself in CI. Each time, it checks that the right alerts fire, that no false ones do, and that the right service gets the blame.

### [FlowPay](https://github.com/thor-51/FlowPay)
*What if a payment is sent twice?* · Java 21, Spring Boot, Kafka, PostgreSQL, Redis

An event-driven payment service with idempotency keys, deadlock-safe locking, retries and dead-lettering. Accepted 577 transfer requests/s without errors on one laptop.

## Can AI be trusted to fix them?

### [AEGIS](https://github.com/thor-51/aegis)
*Do safety gates help an AI repair microservices?* · Python, reinforcement learning, Kubernetes · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25079862.svg)](https://doi.org/10.5281/zenodo.25079862)

Mostly no. Across 30 training seeds and 7 fault regimes, a random gate limited to the same actions did as well as a trained detector. Joint work with Josithaa Joseph and Dr. Sayan Sikder.

### outage-replay · in progress
*Do AI agents make outages worse?* · Python, Kubernetes

Breaks a Kubernetes app, lets an AI agent try to fix it, and measures whether it helped or did more harm.
