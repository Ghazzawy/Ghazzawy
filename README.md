<div align="center">

# Mohammad Elghazzawy

### Senior C++ Systems Engineer

*Building software where failure has physical consequences*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohammad--elghazzawy-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](www.linkedin.com/in/mohammad-elghazzawy)
[![Email](https://img.shields.io/badge/Email-mohammad.elghazzawy%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:mohammad.elghazzawy@gmail.com)
![Location](https://img.shields.io/badge/Based_in-Bochum,_Germany-1B2A4A?style=flat-square)

</div>

---

## About

10 years building and modernizing C++ systems that control real hardware — battery test infrastructure, automotive ECUs, climate chambers, and power stages. My engineering discipline was formed in German automotive and instrumentation environments (Valeo → Volkswagen → Keysight), where correctness and determinism are non-negotiable constraints, not aspirational goals.

Currently deepening distributed systems architecture to complement my hardware-coupled systems background.

**Languages:** Arabic (native) · English (professional) · German (working)

---

## What I Build

- **Real-time backend systems** that coordinate networks of hardware devices under strict timing constraints — power stages, climate chambers, measurement instruments
- **Legacy C++ modernization** — migrating production codebases to C++20 with measurable reliability improvements and reduced complexity
- **Service-oriented components** — gRPC-based interface design with full ownership from API contract to test strategy
- **AUTOSAR integration** — full BSW stack bring-up from hardware abstraction (MCAL) to application layer across safety-grade automotive ECUs

---

## Currently Building

> Active portfolio work — repositories will be published as implementations reach production quality.

| Project | Description | Status |
|---|---|---|
| 🔒 **lock-free-cpp** | Lock-free SPSC & MPMC queues in C++20 using `std::atomic` with formally-justified memory ordering. Benchmarked against mutex equivalents with ThreadSanitizer validation. | 🚧 In Progress |
| 🗄️ **raft-kv-cpp** | Distributed key-value store implementing the Raft consensus algorithm in C++20. gRPC API, write-ahead log, snapshot/compaction, OTel instrumentation. | 📋 Planned |
| ⚡ **coro-executor** | Minimal async task executor built on C++20 coroutines — thread pool, work-stealing scheduler, and epoll/io_uring I/O integration. | 📋 Planned |

---

## Technical Stack

**Languages & Standards**

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Systems & Architecture**

![Linux](https://img.shields.io/badge/Linux-Systems-FCC624?style=flat-square&logo=linux&logoColor=black)
![gRPC](https://img.shields.io/badge/gRPC-Protocol_Buffers-244C5A?style=flat-square&logo=google&logoColor=white)
![AUTOSAR](https://img.shields.io/badge/AUTOSAR-Classic-1B2A4A?style=flat-square)
![Real-Time](https://img.shields.io/badge/Real--Time-Control_Systems-006C35?style=flat-square)

**Build & Test**

![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Conan](https://img.shields.io/badge/Conan-6699CB?style=flat-square)
![GoogleTest](https://img.shields.io/badge/GoogleTest_%2F_Mock-4285F4?style=flat-square&logo=google&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Observability (Learning)**

![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

## Domain Experience

```
Automotive Software          ████████████████████  10 yrs   AUTOSAR Classic · ECU integration · BSW stacks
Hardware-Coupled Backend     ████████████████░░░░   8 yrs   Real-time control · sensor systems · instrumentation
Service-Oriented Architecture █████████████░░░░░░░   5 yrs   gRPC · component ownership · fault tolerance
Distributed Systems          ████░░░░░░░░░░░░░░░░   Active   Raft consensus · Kafka · lock-free programming
```

---

## Writing

> Technical posts on C++ systems, distributed programming, and hardware-software integration.

<!-- Add links as posts are published -->
*First post coming soon — C++20 memory ordering in lock-free queues.*

---

## Engineering Philosophy

I treat software that controls physical systems differently from software that serves web requests. The failure modes are different. The debugging toolchain is different. The cost of a race condition in a battery test system is measured in lost test data, hardware damage, or safety incidents — not a 500 error that a user retries.

That framing shapes how I approach every design decision: what invariants must hold under concurrent access, what happens when a hardware device stops responding mid-operation, how to write tests that surface real failure modes rather than happy-path coverage.

---

<div align="center">

**Focused on real-time systems, distributed architecture, and 
hardware-coupled software engineering.**

*Arabic · English · German*

</div>
