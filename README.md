# Maruthi Sreeram

**Backend developer · Java and Spring Boot**

B.Tech Computer Science, class of 2027. I build backend systems with a focus on reliability, security, and clear design. I’m working toward a Software Development Engineer role.

## Focus

Java · Spring Boot · Spring Security · PostgreSQL · MySQL · Kafka · Redis · Docker

Currently learning distributed systems and system design.

## Selected work

### CareerFlux

A job discovery and matching platform. It gathers listings, processes resumes with optional AI assistance, and ranks opportunities with explainable strengths and gaps.

[Source](https://github.com/maruthi-sreeram-p/careerFlux) · [Architecture](https://github.com/maruthi-sreeram-p/careerFlux/blob/main/docs/architecture.md)

<details>
<summary>Run locally</summary>

Requires Java 21, Maven 3.9, and Node 20.

```bash
export CAREERFLUX_JWT_SECRET="$(openssl rand -base64 48)"
cd backend && mvn spring-boot:run -Dspring-boot.run.profiles=dev,demo
```

In a second terminal:

```bash
cd frontend && npm install && npm run dev
```

</details>

### Nexus AI

A role-based care management app with a Spring Boot API, JWT security, and an explain-only AI assistant.

[Source](https://github.com/maruthi-sreeram-p/medcare-nexus-ai)

### MediCare Tracker

A medication tracker with a React client, Spring Boot and MySQL backend, and a separate FastAPI AI service. Dose status is determined by the server clock.

[Source](https://github.com/maruthi-sreeram-p/online-medication-and-prescription-tracker)

### Debugging labs

Hands-on Java and Spring Boot exercises built around reproducing defects, testing a theory, and confirming the cause.

[Java Debugging Playground](https://github.com/maruthi-sreeram-p/java-debugging-playground) · [Spring Boot Debugging Laboratory](https://github.com/maruthi-sreeram-p/spring-boot-debugging-laboratory)

## Elsewhere

[Portfolio](https://maruthi-sreeram.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/maruthi-sreeram-b57680331/) · [LeetCode](https://leetcode.com/u/PMaruthisreeram/) · [Email](mailto:maruthisreeram864@gmail.com)
