<p align="center">
  <img src="./assets/hero-dark.svg" alt="Maruthi Sreeram — Java backend developer" width="100%">
  <img src="./assets/marquee-dark.svg" alt="Distributed systems · Microservices · System design · Secure APIs · AI with guardrails" width="100%">
</p>

<br>

<p align="center"><img src="./assets/h-01-dark.svg" alt="01 About" width="100%"></p>

<p align="center">
  <b>BUILDING THE SYSTEMS BEHIND THE SCREEN.</b><br>
  Java and Spring Boot backend developer · B.Tech Computer Science, class of 2027<br>
  Focused on reliable services, secure APIs, and understanding how systems fail.
</p>

<p align="center"><img src="./assets/about-dark.svg" alt="Profile highlights, engineering principles, and development loop" width="100%"></p>

<br>

<p align="center"><img src="./assets/h-02-dark.svg" alt="02 Tech stack" width="100%"></p>

<p align="center"><img src="./assets/stack-dark.svg" alt="Java, Python, JavaScript, TypeScript, Spring Boot, Spring Security, Hibernate, FastAPI, JWT, MySQL, PostgreSQL, MongoDB, Redis, Kafka, RabbitMQ, Docker, Git, Linux, React, and Vite" width="100%"></p>

<br>

<p align="center"><img src="./assets/h-03-dark.svg" alt="03 Projects" width="100%"></p>

<p align="center"><img src="./assets/proj-1-dark.svg" alt="CareerFlux — job listings are collected and cleaned, resumes are processed with optional AI and human review, then jobs are ranked with clear strengths and gaps" width="100%"></p>

<p align="center">
  <a href="https://github.com/maruthi-sreeram-p/careerFlux"><b>Source code</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/maruthi-sreeram-p/careerFlux/blob/main/docs/architecture.md">Architecture</a>
</p>

<details>
<summary><b>Run CareerFlux</b> · Java 21 · Maven 3.9 · Node 20</summary>

```bash
export CAREERFLUX_JWT_SECRET="$(openssl rand -base64 48)"
cd backend && mvn spring-boot:run -Dspring-boot.run.profiles=dev,demo
```

In another terminal:

```bash
cd frontend && npm install && npm run dev
```

Run backend tests with `cd backend && mvn test`.

</details>

<br>

<p align="center"><img src="./assets/proj-2-dark.svg" alt="Nexus AI — a role-aware care app with a React frontend, Spring Boot API, JWT security, and explain-only AI guardrails" width="100%"></p>

<p align="center"><a href="https://github.com/maruthi-sreeram-p/medcare-nexus-ai"><b>Source code</b></a></p>

<details>
<summary><b>Run Nexus AI</b> · Java 21 · Node 20</summary>

```bash
cd backend && mvn spring-boot:run
```

In another terminal:

```bash
cd frontend && npm install && npm run dev
```

API: `localhost:8088` · Swagger UI: `/swagger-ui.html`

</details>

<br>

<p align="center"><img src="./assets/proj-3-dark.svg" alt="MediCare Tracker — medication tracking with React, Spring Boot, MySQL, and a separate FastAPI AI service" width="100%"></p>

<p align="center"><a href="https://github.com/maruthi-sreeram-p/online-medication-and-prescription-tracker"><b>Source code</b></a></p>

<details>
<summary><b>Run MediCare Tracker</b> · MySQL required</summary>

Start each service in its own terminal:

```bash
mvn spring-boot:run
```

```bash
uvicorn main:app --reload --port 8000
```

```bash
npm install && npm start
```

</details>

<br>

<p align="center"><img src="./assets/proj-4-dark.svg" alt="Distributed key-value store using Raft: a leader replicates writes, a majority confirms them, and followers elect a new leader after a crash" width="100%"></p>

<br>

<p align="center"><img src="./assets/h-04-dark.svg" alt="04 Activity" width="100%"></p>

<p align="center"><img src="./assets/activity-dark.svg" alt="GitHub contribution activity over the last 26 weeks, with streak and contribution summaries" width="100%"></p>

<p align="center"><sub>Contribution activity refreshed automatically by GitHub Actions.</sub></p>

<br>

<p align="center"><img src="./assets/h-05-dark.svg" alt="05 Debugging labs" width="100%"></p>

<p align="center"><img src="./assets/labs-dark.svg" alt="Debugging labs with planted defects in Java and Spring Boot projects; reproduce, investigate, and verify the fix" width="100%"></p>

<p align="center">
  <a href="https://github.com/maruthi-sreeram-p/java-debugging-playground"><b>Java Debugging Playground</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/maruthi-sreeram-p/spring-boot-debugging-laboratory"><b>Spring Boot Debugging Laboratory</b></a>
</p>

<br>

<p align="center"><img src="./assets/h-06-dark.svg" alt="06 Contact" width="100%"></p>

<p align="center">
  <a href="https://maruthi-sreeram.vercel.app/"><img src="./assets/pill-portfolio-dark.svg" alt="Portfolio" width="156"></a>
  <a href="https://www.linkedin.com/in/maruthi-sreeram-b57680331/"><img src="./assets/pill-linkedin-dark.svg" alt="LinkedIn" width="156"></a>
  <a href="https://leetcode.com/u/PMaruthisreeram/"><img src="./assets/pill-leetcode-dark.svg" alt="LeetCode" width="156"></a>
  <a href="https://github.com/maruthi-sreeram-p"><img src="./assets/pill-github-dark.svg" alt="GitHub" width="156"></a>
  <a href="mailto:maruthisreeram864@gmail.com"><img src="./assets/pill-email-dark.svg" alt="Email" width="156"></a>
</p>

<p align="center"><img src="./assets/footer-dark.svg" alt="Understand the system. Build it. Break it. Improve it." width="100%"></p>
