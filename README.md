<h1 align="center">Chahid Chirchi</h1>

<p align="center">
  <b>Senior Full Stack Engineer · Java / Spring Boot Microservices · Angular & React · AWS</b><br/>
  6 years building backend systems for insurance, cybersecurity and AI SaaS
</p>

<p align="center">
  <a href="mailto:chahid.chirchi@gmail.com"><img src="https://img.shields.io/badge/Email-chahid.chirchi%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Based%20in-Tunis%2C%20Tunisia-0A66C2?style=flat-square" alt="Location"/>
  <img src="https://img.shields.io/badge/Open%20to-Remote%20%26%20Relocation-2EA44F?style=flat-square" alt="Open to remote and relocation"/>
</p>

---

### About me

I design and ship Java microservices that stay fast under real load.
I care about correct data, clean APIs, good tests and measurable performance.
I have owned features end to end: requirements, design, code, tests, deployment and production support.
I lead a small team, review code and mentor junior developers and new hires.

### Impact in numbers

| Result | Where | Details |
|---|---|---|
| **95% lower API response time** by fixing PostgreSQL and Elasticsearch bottlenecks | ZINKI AI | [Case study →](https://github.com/chahid404/chahid404/blob/main/case-studies.md#2-cutting-document-search-latency-by-95) |
| **8 → 1,000 concurrent processes** with a parallel-processing engine I designed | Venari Security | [Case study →](https://github.com/chahid404/chahid404/blob/main/case-studies.md#1-scaling-a-domain-scanning-platform-from-8-to-1000-parallel-scans) |
| **SQL time cut from 12 s to 1.8 s** (85% faster) | Venari Security | [Case study →](https://github.com/chahid404/chahid404/blob/main/case-studies.md#3-cutting-dashboard-sql-time-from-12-s-to-18-s) |
| **Frontend bundle cut from 22 MB to under 2 MB** | ZINKI AI | [Case study →](https://github.com/chahid404/chahid404/blob/main/case-studies.md#4-shrinking-a-dspace-angular-bundle-from-22-mb-to-under-2-mb) |
| **90% test coverage, zero production defects** on delivered scope | Be-sofilys | — |

<sub>How I got these results: <a href="https://github.com/chahid404/chahid404/blob/main/case-studies.md"><b>read the case studies →</b></a></sub>

### Projects

**[wallet-core](https://github.com/chahid404/wallet-core)** — the core of an embedded-finance wallet platform. A side project I built to learn the payments domain.<br/>
Double-entry ledger, wallets, idempotent APIs, card-style holds, payouts to a mock bank, and a transactional outbox to Kafka.
Java 21, Spring Boot, PostgreSQL, Kafka, Testcontainers and jqwik.

- 200 parallel debits on a wallet funded for 120: exactly 120 succeed and the balance ends at 0.
- The outbox relay fails after a real Kafka send, sends again, and the consumer counts the amount once.
- Every invariant in the README names the test that proves it.

### Tech stack

**Backend**<br/>
<img src="https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/>
<img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/OAuth2%20%2F%20JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white"/>

**Messaging & integration**<br/>
<img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white"/>
<img src="https://img.shields.io/badge/Apache%20Camel-E0234E?style=flat-square&logo=apache&logoColor=white"/>
<img src="https://img.shields.io/badge/Camunda%20BPMN-FC5D0D?style=flat-square&logo=camunda&logoColor=white"/>
<img src="https://img.shields.io/badge/REST%20%2F%20SOAP%20%2F%20GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white"/>

**Data**<br/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white"/>

**Frontend**<br/>
<img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>

**Cloud & DevOps**<br/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
<img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white"/>

**Quality**<br/>
<img src="https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white"/>
<img src="https://img.shields.io/badge/Mockito-78A641?style=flat-square"/>
<img src="https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square"/>
<img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white"/>
<img src="https://img.shields.io/badge/TDD-555555?style=flat-square"/>

### Experience

**Full Stack Developer · ZINKI AI** — *Feb 2025 – Present*<br/>
Java / Spring Boot microservices for an Arabic-first AI document-processing SaaS.
LLM integration through AWS Bedrock for document classification and semantic search.
Docker, Kubernetes and Helm on AWS.
Tech lead of a team of two developers: I plan and split the work, review the code and own the architecture decisions.
I estimate and report on delivery, run the releases and interview candidates.
I mentor junior developers and onboard new hires.

**Full Stack Developer · Venari Security** — *Jan 2023 – Jan 2025*<br/>
Built an enterprise encrypted-traffic analysis platform with Java, Kotlin, Spring Boot, Kafka, PostgreSQL and React.
Designed the parallel-processing engine for high-throughput security workloads.

**Full Stack Developer · Be-sofilys Tunisie** — *Jan 2021 – Jan 2023*<br/>
Spring Boot microservices for an insurance platform (policies and claims), with Kafka, Camunda BPMN and Angular.
Deployed on OpenShift with GitLab CI/CD.
Onboarded new hires on both the technical and the business side, so they became productive in a short time.
Mentored two interns through their end-of-studies projects.

### What I focus on

- **Microservices and integration** — clear service boundaries, REST and event-driven APIs, Kafka
- **Performance** — SQL tuning, query plans, caching and concurrency
- **Correctness** — idempotent APIs, transactional consistency, strong automated tests
- **Security** — OAuth 2.0, JWT, Keycloak and Spring Security
- **AI in production** — LLM features on AWS Bedrock inside real business workflows

### Education & languages

- B.Sc. Software Engineering — University of Tunisia (2018 – 2021)
- Diploma in Electronic Engineering — ISET Tunisia (2015 – 2018)
- Arabic (native) · English (advanced) · French (intermediate)

---

<p align="center">
  <b>Open to senior backend / full stack roles — remote or relocation.</b><br/>
  <a href="mailto:chahid.chirchi@gmail.com">Get in touch by email</a>
</p>
