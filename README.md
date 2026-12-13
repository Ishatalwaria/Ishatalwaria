# Hi, I'm Isha Talwaria 👋  

**Backend-focused Software Developer · Distributed systems · Full-stack**  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/isha-talwaria-59015b256/) 
[![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ishatalwaria2020@gmail.com) 
[![LeetCode](https://img.shields.io/badge/LeetCode-1751-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/isha2004/)  

🔍 **Open to SDE / Backend roles** · 2026 graduate · Immediate joiner  

---

## 👨‍💻 About Me  
- 🎓 B.Tech CSE graduate, **DCRUST Murthal** (2022–2026) · CGPA **8.69**  
- 💼 Interned at **Bombay Shaving Company** (ETL pipelines, 10K+ records/day) and **Aarohin Technologies**  
- ⚙️ I build reliable backends with **Django, Kafka, RabbitMQ and PostgreSQL**  
- ✅ **1,000+ DSA problems** solved · LeetCode rating **1751**  

---

## 🚀 Featured Projects  

### ⚡ [EventFlow AI](https://github.com/Ishatalwaria/eventflow-ai): Event-Driven Workflow Platform  
Ingests **15,000+ events/min with zero loss** using a transactional outbox, Kafka → RabbitMQ saga workflows, retries and dead-letter queues. A Gemini assistant explains failed workflows.  
**2.3× throughput** · **8× faster auth** (242 ms → 30 ms)  

```mermaid
flowchart LR
    A[API · Django] -->|single txn| B[(PostgreSQL<br/>+ Outbox)]
    B -->|SKIP LOCKED relay| C[[Kafka]]
    C --> D[[RabbitMQ]]
    D --> E[Saga Workers]
    E -->|retry / DLQ| D
    E --> F[(ClickHouse<br/>analytics)]
    E -.failed.-> G[Gemini<br/>incident assistant]
```

`Python` `Django` `Kafka` `RabbitMQ` `PostgreSQL` `ClickHouse` `Docker` `React`  

### 🎤 [PrepBuddy](https://github.com/Ishatalwaria/Prepbuddy): AI Mock Interview Platform · [Live](https://prepbuddy-blond.vercel.app/)  
Generates role-specific interview questions (tailored to your resume if you add one), then grades spoken or typed answers and builds a PDF report.  
- **RAG pipeline from scratch:** chunking, Gemini embeddings, MongoDB vector search with per-user filtering  
- **Durable job queue on MongoDB:** question generation and grading run in the background, with atomic claims, retries with backoff and idempotent jobs  
- **Measured grader:** 95% agreement with hand-labelled scores and 100% on prompt-injection cases in a 20-case eval  
- **Tested in CI:** 88 API tests, React tests, and Playwright end-to-end tests including the signed-in interview flow  

```mermaid
flowchart LR
    U[React client] -->|setup / answer · 202| A[Express API]
    A --> Q[(MongoDB<br/>job queue)]
    Q --> W[Workers]
    W -->|RAG context| R[(Knowledge base<br/>+ resume vectors)]
    W --> G[Gemini]
    W -->|scores + report| D[(MongoDB)]
```

`React` `Node.js` `Express` `MongoDB` `Gemini API` `RAG` `Firebase Auth` `Playwright`  

### 🛒 [ShopMate](https://github.com/Ishatalwaria/ecom-cart): E-Commerce Platform · [Live](https://myshopmatecommerce.netlify.app/)  
JWT auth, cart, wishlist, orders and an admin dashboard.  
`MERN` `Redux` `JWT` `Cloudinary`  

### 💰 [Expense Tracker](https://github.com/Ishatalwaria/my-expense-tracker) · [Live](https://my-expense-tracker-web.netlify.app/)  
Budgets with 80%/100% alerts, charts, and CSV/PDF export.  
`MERN` `JWT` `Recharts`  

---

## 💻 Tech Stack  

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)  
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)  
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)  

---

## 💼 Experience  
- **Software Developer Intern, Bombay Shaving Company** · *Jun–Sep 2026*: automated ETL across 3 systems (**−60%** manual prep), fixed 15+ production defects (**−30%** incidents)  
- **Software Engineering Intern, Aarohin Technologies** · *Feb–May 2026*: **+20%** response times, **−25%** duplicate code  

## 🏆 Achievements  
- LeetCode rating **1751** · **1,000+** problems solved  
- Career Essentials in Generative AI (Microsoft + LinkedIn) · Google Cloud Engineering pathway  
- Mentored **20+ underprivileged students** over 2 years  

## 🎓 Education  
- **DCRUST, Murthal**: B.Tech CSE · CGPA 8.69 · 2022–2026  
- **DAV Centenary Public School, Sirsa**: Class XII (PCM) · 94.8%  


