<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Isha Talwaria, backend-focused software developer. Events flow from an API through an outbox, Kafka and RabbitMQ to workers; failed ones are retried.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/isha-talwaria-59015b256/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:ishatalwaria2020@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://leetcode.com/u/isha2004/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>
  <a href="https://www.instagram.com/backendunboxed/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://www.youtube.com/channel/UCW6he-3wzKd_xtvlms-jHHA/shorts"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

I'm a backend-focused software developer. I build reliable backends with **Django, Kafka, RabbitMQ and PostgreSQL**. I graduated in 2026 (B.Tech CSE), interned at **Bombay Shaving Company** and **Aarohin Technologies**, and can join immediately. **Open to SDE and backend roles.**

<p align="center">
  <img src="assets/stats.svg" width="100%" alt="1,000+ DSA problems solved, LeetCode rating 1751, 15,000+ events per minute in EventFlow, B.Tech CSE CGPA 8.69">
</p>

## 🚀 Featured projects

<p align="center">
  <a href="https://github.com/Ishatalwaria/eventflow-ai"><img src="assets/project-eventflow.svg" width="100%" alt="EventFlow AI, event-driven workflow platform: 15,000+ events per minute with zero loss, 2.3× throughput, 8× faster auth"></a>
</p>

### ⚡ [EventFlow AI](https://github.com/Ishatalwaria/eventflow-ai): event-driven workflow platform

- **No lost events:** each event and its outbox message are saved in one PostgreSQL transaction, then relayed to Kafka
- **Failures are handled:** RabbitMQ saga workers retry with backoff and move permanent failures to a dead-letter queue
- **AI incident assistant:** Gemini explains why a workflow failed

**How an event flows through it**

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0e1735','primaryTextColor':'#eaf1ff','primaryBorderColor':'#3fdcff','lineColor':'#4a8fd8','edgeLabelBackground':'#16234a','textColor':'#eaf1ff','fontSize':'16px'}}}%%
flowchart LR
    A[API · Django] -->|single txn| B[(PostgreSQL<br/>+ Outbox)]
    B -->|SKIP LOCKED relay| C[[Kafka]]
    C --> D[[RabbitMQ]]
    D --> E[Saga Workers]
    E -->|retry / DLQ| D
    E --> F[(ClickHouse<br/>analytics)]
    E -.failed.-> G[Gemini<br/>incident assistant]
    classDef hot fill:#3a2a0a,stroke:#ffb547,color:#ffffff,stroke-width:2px
    classDef ai fill:#10352b,stroke:#2fe6a0,color:#ffffff,stroke-width:2px
    class C,D hot
    class G ai
```

<a href="https://github.com/Ishatalwaria/eventflow-ai"><img src="https://img.shields.io/badge/View_code-0E1735?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View code"></a>

<br>

<p align="center">
  <a href="https://prepbuddy-blond.vercel.app/"><img src="assets/project-prepbuddy.svg" width="100%" alt="PrepBuddy, AI mock interviews: 95% agreement with human scores, 100% of prompt-injection cases passed, 20 hand-labelled answers in the eval"></a>
</p>

### 🎤 [PrepBuddy](https://github.com/Ishatalwaria/Prepbuddy): AI mock interview platform

- **RAG pipeline from scratch:** chunking, Gemini embeddings, MongoDB vector search with per-user filtering
- **Durable job queue on MongoDB:** questions and grading run in the background, with atomic claims, retries with backoff and idempotent jobs
- **Measured grader:** checked against 20 hand-labelled answers, including prompt-injection attempts

**How an answer gets graded**

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0e1735','primaryTextColor':'#eaf1ff','primaryBorderColor':'#3fdcff','lineColor':'#4a8fd8','edgeLabelBackground':'#16234a','textColor':'#eaf1ff','fontSize':'16px'}}}%%
flowchart LR
    U[React client] -->|setup / answer · 202| A[Express API]
    A --> Q[(MongoDB<br/>job queue)]
    Q --> W[Workers]
    W -->|RAG context| R[(Knowledge base<br/>+ resume vectors)]
    W --> G[Gemini]
    W -->|scores + report| D[(MongoDB)]
    classDef hot fill:#3a2a0a,stroke:#ffb547,color:#ffffff,stroke-width:2px
    classDef ai fill:#10352b,stroke:#2fe6a0,color:#ffffff,stroke-width:2px
    class Q,W hot
    class G ai
```

<a href="https://prepbuddy-blond.vercel.app/"><img src="https://img.shields.io/badge/Try_it_live-FFB547?style=for-the-badge&amp;logo=vercel&amp;logoColor=black" alt="Try it live"></a> <a href="https://github.com/Ishatalwaria/Prepbuddy"><img src="https://img.shields.io/badge/View_code-0E1735?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View code"></a>

<br>

### More projects

<p align="center">
  <a href="https://github.com/Ishatalwaria/ecom-cart"><img src="assets/project-shopmate.svg" width="49%" alt="ShopMate: e-commerce store with JWT auth, cart, wishlist, orders and an admin dashboard"></a>
  <a href="https://github.com/Ishatalwaria/my-expense-tracker"><img src="assets/project-expense.svg" width="49%" alt="Expense Tracker: budgets with 80% and 100% alerts, charts, and CSV or PDF export"></a>
</p>

<p align="center">
  <b>ShopMate:</b> <a href="https://myshopmatecommerce.netlify.app/">Live</a> · <a href="https://github.com/Ishatalwaria/ecom-cart">Code</a> &nbsp;&nbsp;|&nbsp;&nbsp; <b>Expense Tracker:</b> <a href="https://my-expense-tracker-web.netlify.app/">Live</a> · <a href="https://github.com/Ishatalwaria/my-expense-tracker">Code</a>
</p>

## 💼 Experience

**Software Developer Intern, Bombay Shaving Company** · *Jun–Sep 2026*<br>
Automated ETL across 3 systems, handling 10K+ records a day (**−60%** manual prep), and fixed 15+ production defects (**−30%** incidents).

**Software Engineering Intern, Aarohin Technologies** · *Feb–May 2026*<br>
Improved response times by **20%** and cut duplicate code by **25%**.

## 🛠️ Tech stack

<table>
  <tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/Python-0E1735?style=for-the-badge&amp;logo=python&amp;logoColor=7EF0FF" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-0E1735?style=for-the-badge&amp;logo=typescript&amp;logoColor=7EF0FF" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-0E1735?style=for-the-badge&amp;logo=javascript&amp;logoColor=7EF0FF" alt="JavaScript"> <img src="https://img.shields.io/badge/C%2B%2B-0E1735?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=7EF0FF" alt="C++"> <img src="https://img.shields.io/badge/SQL-0E1735?style=for-the-badge&amp;logo=sqlite&amp;logoColor=7EF0FF" alt="SQL"></td></tr>
  <tr><td><b>Backend</b></td><td><img src="https://img.shields.io/badge/Django-0E1735?style=for-the-badge&amp;logo=django&amp;logoColor=7EF0FF" alt="Django"> <img src="https://img.shields.io/badge/Node.js-0E1735?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=7EF0FF" alt="Node.js"> <img src="https://img.shields.io/badge/Express-0E1735?style=for-the-badge&amp;logo=express&amp;logoColor=7EF0FF" alt="Express"></td></tr>
  <tr><td><b>Messaging</b></td><td><img src="https://img.shields.io/badge/Kafka-0E1735?style=for-the-badge&amp;logo=apachekafka&amp;logoColor=7EF0FF" alt="Kafka"> <img src="https://img.shields.io/badge/RabbitMQ-0E1735?style=for-the-badge&amp;logo=rabbitmq&amp;logoColor=7EF0FF" alt="RabbitMQ"></td></tr>
  <tr><td><b>Data</b></td><td><img src="https://img.shields.io/badge/PostgreSQL-0E1735?style=for-the-badge&amp;logo=postgresql&amp;logoColor=7EF0FF" alt="PostgreSQL"> <img src="https://img.shields.io/badge/MongoDB-0E1735?style=for-the-badge&amp;logo=mongodb&amp;logoColor=7EF0FF" alt="MongoDB"> <img src="https://img.shields.io/badge/Redis-0E1735?style=for-the-badge&amp;logo=redis&amp;logoColor=7EF0FF" alt="Redis"> <img src="https://img.shields.io/badge/ClickHouse-0E1735?style=for-the-badge&amp;logo=clickhouse&amp;logoColor=7EF0FF" alt="ClickHouse"> <img src="https://img.shields.io/badge/Firebase-0E1735?style=for-the-badge&amp;logo=firebase&amp;logoColor=7EF0FF" alt="Firebase"></td></tr>
  <tr><td><b>Frontend</b></td><td><img src="https://img.shields.io/badge/React-0E1735?style=for-the-badge&amp;logo=react&amp;logoColor=7EF0FF" alt="React"> <img src="https://img.shields.io/badge/Redux-0E1735?style=for-the-badge&amp;logo=redux&amp;logoColor=7EF0FF" alt="Redux"></td></tr>
  <tr><td><b>Cloud and tools</b></td><td><img src="https://img.shields.io/badge/Docker-0E1735?style=for-the-badge&amp;logo=docker&amp;logoColor=7EF0FF" alt="Docker"> <img src="https://img.shields.io/badge/Kubernetes-0E1735?style=for-the-badge&amp;logo=kubernetes&amp;logoColor=7EF0FF" alt="Kubernetes"> <img src="https://img.shields.io/badge/AWS-0E1735?style=for-the-badge&amp;logo=amazonwebservices&amp;logoColor=7EF0FF" alt="AWS"> <img src="https://img.shields.io/badge/Linux-0E1735?style=for-the-badge&amp;logo=linux&amp;logoColor=7EF0FF" alt="Linux"> <img src="https://img.shields.io/badge/Git-0E1735?style=for-the-badge&amp;logo=git&amp;logoColor=7EF0FF" alt="Git"></td></tr>
</table>

## 📦 I also run Backend Unboxed

<p align="center">
  <a href="https://www.instagram.com/backendunboxed/">
  <img src="assets/channel-banner.png" width="100%" alt="Backend Unboxed: India ke apps andar se kaise chalte hain? Follow @backendunboxed on Instagram">
  </a>
</p>

Short reels that open up the apps India uses every day and explain the backend inside them, in simple Hinglish. **Tap a cover to watch:**

<p align="center">
  <a href="https://youtube.com/shorts/jsRErgOyVjc"><img src="assets/cover-whatsapp.jpg" width="19%" alt="WhatsApp: can it read your messages?"></a>
  <a href="https://youtube.com/shorts/ylzt0WVvryk"><img src="assets/cover-hotstar.jpg" width="19%" alt="Hotstar: why doesn't the match stop with crores watching live?"></a>
  <a href="https://youtube.com/shorts/WL2mj1SdLCc"><img src="assets/cover-soundbox.jpg" width="19%" alt="Soundbox: how does it know the payment arrived?"></a>
  <a href="https://youtube.com/shorts/EjBsNdf1phg"><img src="assets/cover-url-shortener.jpg" width="19%" alt="URL shortener: how does a 168-character link become 41?"></a>
  <a href="https://youtube.com/shorts/Vjlw7KjgCik"><img src="assets/cover-youtube.jpg" width="19%" alt="YouTube: why does the video keep playing on slow internet?"></a>
</p>

<p align="center">
  <a href="https://www.instagram.com/backendunboxed/"><b>Follow @backendunboxed on Instagram</b></a> &nbsp;·&nbsp; <a href="https://www.youtube.com/channel/UCW6he-3wzKd_xtvlms-jHHA/shorts"><b>Watch on YouTube</b></a>
</p>

## 🎓 Education and more

- **DCRUST, Murthal**: B.Tech CSE · CGPA 8.69 · 2022–2026
- **DAV Centenary Public School, Sirsa**: Class XII (PCM) · 94.8%
- Career Essentials in Generative AI (Microsoft + LinkedIn) · Google Cloud Engineering pathway
- Mentored **20+ underprivileged students** over 2 years
