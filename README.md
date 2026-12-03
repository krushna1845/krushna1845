<div align="center">

# Krushna Malode

**Java Backend Developer**

Spring Boot &nbsp;·&nbsp; Microservices &nbsp;·&nbsp; Redis &nbsp;·&nbsp; Kafka &nbsp;·&nbsp; Docker &nbsp;·&nbsp; Kubernetes &nbsp;·&nbsp; AWS

Mumbai, India &nbsp;·&nbsp; B.E. Information Technology, VCET (2028)

<br/>

[**Portfolio**](https://krushna-malode-portfolio.vercel.app/) &nbsp;&nbsp;|&nbsp;&nbsp; [**LinkedIn**](https://www.linkedin.com/in/krushna-malode-614471374/) &nbsp;&nbsp;|&nbsp;&nbsp; [**LeetCode**](https://leetcode.com/u/krushna_1835/) &nbsp;&nbsp;|&nbsp;&nbsp; [**Email**](mailto:krushnamalode1000@gmail.com)

<br/>

*Open to Backend Developer internships and entry-level Java Backend roles.*

</div>

<br/>

## About

I'm an Information Technology student who enjoys building the parts of software that users never see: REST APIs, authentication, database design, and the infrastructure that keeps services running. I work mainly in Java and Spring Boot, and I like taking a project all the way from schema design to a deployed server.

My most recent work is **VibeCheck**, a distributed booking platform built from eight microservices, where I focused on correctness under concurrent load. I'm now going deeper into system design, data structures and algorithms, and cloud deployment.

<br/>

<div align="center">

| **100+** | **8** | **0** | **3** |
|:-:|:-:|:-:|:-:|
| LeetCode problems solved | Microservices in VibeCheck | Double bookings in a 100-request seat-race test | Hackathon builds |

</div>

<br/>

## Featured Projects

### [VibeCheck](https://github.com/krushna1845/VibeCheck) &nbsp;·&nbsp; Distributed movie booking platform

A high-concurrency ticket booking backend, split into eight Spring Boot services behind an API gateway, designed so that two people can never book the same seat.

- **Redis seat locking** with TTL leases and owner-verified Lua release. In a local test of 100 concurrent requests for one seat, exactly one booking succeeded.
- **Transactional Outbox + Kafka** with dead-letter topics, and HMAC-verified, idempotent payment webhooks.
- **Gateway** with JWT validation, Redis rate limiting and circuit breakers. Runs on Docker Compose or Kubernetes/Helm, with Prometheus, Grafana and GitHub Actions CI.

`Java 21` `Spring Boot` `Redis` `Kafka` `MySQL` `Docker` `Kubernetes` `Prometheus`

<br/>

### [CommerceCore](https://github.com/krushna1845/commercecore) &nbsp;·&nbsp; Multi-vendor e-commerce platform &nbsp;·&nbsp; [Live demo](http://16.16.79.193/)

A full-stack marketplace with role-based access for customers, sellers and admins, built with clean controller, service and repository layers.

- REST APIs for authentication, catalog, cart and orders on a normalized MySQL schema.
- JWT authentication with role-secured endpoints through Spring Security.
- Deployed on AWS EC2 behind an Nginx reverse proxy.

`Java 17` `Spring Boot` `Spring Security` `JWT` `React` `MySQL` `AWS EC2` `Nginx`

<br/>

### [ParkEase](https://github.com/krushna1845/parkease) &nbsp;·&nbsp; Smart parking reservation platform &nbsp;·&nbsp; *College team project*

Drivers find parking on a map, book a slot, pay, and get a QR ticket for the gate. Admins manage facilities and verify tickets.

- Conflict-free booking engine that rejects overlapping reservations, even under concurrent requests.
- Live slot availability over Socket.IO, with Razorpay test-mode payments.
- JWT authentication, role-based access and an admin dashboard with revenue reports.

`React` `Node.js` `Express` `MongoDB` `Socket.IO` `Docker` `Nginx`

<br/>

### More work

| Project | Description |
|:--|:--|
| [**FaceDetection**](https://github.com/krushna1845/FaceDetection) | Real-time face detection from images and a live webcam feed using Java, OpenCV and Haar Cascade. |
| [**SnakeGamePro**](https://github.com/krushna1845/SnakeGamePro) | Java Swing Snake game with difficulty modes, sound effects and persistent high scores. |
| [**SkillBridge AI**](https://github.com/krushna1845/algorithmx) | Hackathon team project: AI career prediction, roadmaps and mock interviews. I worked on backend and API integration. |
| [**OpsPulse**](https://github.com/krushna1845/RunTimeErrors_webdev_horizon26) | Hackathon team project: a business-health SaaS concept built around a weighted stress score. I worked on backend modules. |
| [**Market Buddy**](https://github.com/krushna1845/FairPrice_tracker) | Hackathon team project: FastAPI backend with JWT auth, watchlist and market-data endpoints. |

<br/>

## Tech Stack

| | |
|:--|:--|
| **Languages** | `Java` `SQL` `JavaScript` `Python` |
| **Backend** | `Spring Boot` `Spring Security` `Spring Data JPA` `Hibernate` `Spring Cloud` `REST APIs` `JWT` |
| **Data & messaging** | `MySQL` `PostgreSQL` `MongoDB` `Redis` `Apache Kafka` `RabbitMQ` |
| **DevOps & cloud** | `Docker` `Kubernetes` `Helm` `AWS EC2` `Nginx` `GitHub Actions` `Prometheus` `Grafana` `Linux` |
| **Testing & tools** | `JUnit` `Mockito` `Postman` `Swagger` `Git` `Maven` `IntelliJ IDEA` |
| **Frontend** | `React` `HTML` `CSS` `Tailwind CSS` |

<br/>

## Currently Focused On

System design and distributed systems &nbsp;·&nbsp; Data structures and algorithms &nbsp;·&nbsp; Kubernetes, CI/CD and AWS

<br/>

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=krushna1845&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00C9A7&icon_color=00C9A7">
  <img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=krushna1845&show_icons=true&theme=default&hide_border=true&title_color=0A8F7A&icon_color=0A8F7A">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=krushna1845&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00C9A7">
  <img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=krushna1845&layout=compact&theme=default&hide_border=true&title_color=0A8F7A">
</picture>

</div>

<br/>

## Get in Touch

I'm happy to walk through the architecture of any project above. The fastest way to reach me is email at **krushnamalode1000@gmail.com**, or you can find me on [LinkedIn](https://www.linkedin.com/in/krushna-malode-614471374/). More details are on my [portfolio](https://krushna-malode-portfolio.vercel.app/).
