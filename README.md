<h1 align="center">Hi, I'm Simran Singh 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&multiline=false&width=680&lines=CS+Student+%7C+Full-Stack+%26+AI+Builder;600%2B+DSA+Problems+%7C+LeetCode+1800%2B+%7C+CodeChef+2%E2%98%85;Open+Source+Contributor+%40+Meshery+%26+Sugar+Labs" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/simran9262"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:simran.singh.nita@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://leetcode.com/u/Simran_9262/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black"/></a>
  <a href="https://codeforces.com/profile/Simran_9262"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=flat&logo=codeforces&logoColor=white"/></a>
</p>

---

## 💫 About Me

I'm a Computer Science student at IIIT Agartala (CGPA 9.06) who cares about what happens under the hood once real users start clicking: data integrity, row-level access rules, predictable APIs, and turning unstructured data into reliable software.

- 🛠️ Building full-stack apps, backend services, and AI-assisted pipelines in TypeScript, Python, SQL, and PostgreSQL
- 🧠 Competitive programmer: 600+ problems solved across LeetCode (1800+) and CodeForces, plus CodeChef 2★, using C++
- 🌱 Contributing to open source: 15 merged PRs across **Meshery**, **Sugar Labs (`musicblocks`)**, and **SemSav-2.0**, with a [live PR tracker](https://github.com/simransingh7396-dev/open-source-contributions)
- 🎓 ML & web background from Amazon ML Summer School (top 3,000 of 134,421 registrants) and She Can Foundation

---

## 🚀 Featured Projects

### 📚 SemSav 2.0 — Academic companion & notes PWA
Students shouldn't have to dig through chaotic group chats for attendance math, verified study material, or offline access on patchy campus networks.

- Full-stack Progressive Web App built with React 19, TypeScript, Vite, and Tailwind CSS, backed by Supabase (PostgreSQL, Auth, Storage, Realtime, Edge Functions)
- Subject-wise attendance tracking with real-time percentage alerts and a peer-reviewed notes flow gated by a dynamic 5% upvote/downvote verification rule
- Email/OTP, Google OAuth, and PKCE authentication paired with Row Level Security (RLS) on tables and a custom service worker for offline-first use

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

Status: 🟢 Deployed live ([sem-sav-2-0.vercel.app](https://sem-sav-2-0.vercel.app)) with active university users; continuing iterations on offline sync and performance.

### 📰 News Navigator — AI-powered intelligence feed
Raw news streams are noisy and unstructured; extracting clean entities and sentiment signals takes strict output formatting instead of hoping prompts behave.

- Decoupled pipeline in Python (Flask) and Google Gemini 2.5 Flash for automated entity extraction and market sentiment analysis
- Real-time ingestion from NewsAPI with defensive parsing, validation, and JSON-mode instructions for zero-crash reliability
- Responsive JavaScript frontend with a browser-based `localStorage` memory manager to adapt feeds to user engagement signals

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Gemini API](https://img.shields.io/badge/Gemini_2.5_Flash-8E75B2?style=flat&logo=googlegemini&logoColor=white)

Status: 🟡 Core ingestion, sentiment/entity pipeline, and interactive feed working; expanding evaluation and deployment polish.

### 🔧 Job Portal Backend — REST API & data layer
Core backend building blocks for job listings, candidate workflows, and authenticated endpoints.

- Structured RESTful endpoints and database schemas managing listings, users, and application states

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

Status: 🟡 Core REST API and database models implemented; refining edge-case validation and tests.

---

## 🌱 Open Source Contributions

Tracked automatically in [`open-source-contributions`](https://github.com/simransingh7396-dev/open-source-contributions) — **15 merged PRs** across upstream and collaborative repositories:

- **Meshery (`meshery.io` & `mesheryctl-axi`)**: Fixed trailing-slash 404s on legacy blog URLs ([#3176](https://github.com/meshery/meshery.io/pull/3176)), resolved duplicate announcement category archives ([#3148](https://github.com/meshery/meshery.io/pull/3148)), and formatted CLI error help arrays as indented blocks ([#26](https://github.com/meshery-extensions/mesheryctl-axi/pull/26))
- **Sugar Labs (`musicblocks`)**: Fixed URL audio sample loading ([#10320](https://github.com/sugarlabs/musicblocks/pull/10320)), corrected drum/noise icon fallback paths ([#10150](https://github.com/sugarlabs/musicblocks/pull/10150)), and repaired broken image paths in docs ([#10014](https://github.com/sugarlabs/musicblocks/pull/10014))
- **SemSav-2.0 (`personal-HUB-NIIT/SemSav-2.0`)**: Shipped 9 merged PRs across authentication flows, database/Supabase setup, attendance tracking, dark mode, and content reporting

---

## 🧭 How I Build

| Principle | In practice |
| :--- | :--- |
| **Enforce rules close to the data** | Use relational schemas, constraints, and Row Level Security so bad states are caught at the source |
| **Constrain model outputs** | Keep LLMs behind JSON-mode / schema validation and defensive fallbacks rather than trusting raw text |
| **Build for patchy connections** | Combine caching, local state, and offline-first service workers so core flows stay responsive |
| **Ship & verify in public** | Learn through live deployments, hackathons (ET GenAI Semi-Finalist, Flipkart GRiD R2), and open-source PRs |

---

## 💻 Tech Stack

**Languages**  
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**Frontend & Backend**  
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

**Data, AI & Infra**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)

Currently deepening: `Computer Networks` · `Operating Systems` · `DBMS` · `Redis & Backend Architecture`

---

## 🏆 Competitive Programming & Open Source

| Track | Highlight |
| :--- | :--- |
| **LeetCode** | 1800+ rating · 600+ problems across LeetCode & CodeForces |
| **CodeChef** | 2★ coder |
| **Open Source** | [15 merged PRs](https://github.com/simransingh7396-dev/open-source-contributions) across Meshery, Sugar Labs & SemSav-2.0 |

Open to Summer 2027 internships in Software Engineering, AI Engineering, and Data Analytics, as well as open-source collaboration.
