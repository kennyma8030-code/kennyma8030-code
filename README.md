# Hey there! I'm Kenny Ma

<div align="center">
  <img src="https://readme-typing-svg.demolab.com/?lines=Computer+Science;Math;Software+Engineer;BostonHacks+2026+Winner&font=Fira%20Code&center=true&width=440&height=45&color=f75c7e&vCenter=true&size=22" alt="Computer Science, Math, Software Engineer, BostonHacks 2026 Winner">
</div>

## About Me

I'm a student at **Rutgers University–New Brunswick**, class of 2028, studying computer science and math. I build backends and AI products.

- Software Engineer Intern at **Atlantic Spine Center**, building an AI document pipeline
- Building **[forktheory](https://forktheory.up.railway.app/)**, a restaurant rating platform
- Software Engineer at **[Sapling](https://saplinglearn.com/)**, an AI study app
- Connect with me on [LinkedIn](https://www.linkedin.com/in/kenny-s-ma)

## Current Focus

- Building AI tools at Atlantic Spine Center
- Working on **[forktheory](https://forktheory.up.railway.app/)**
- Working on **[Sapling](https://saplinglearn.com/)**, now in beta
- Interested in backend and AI engineering

## Featured Projects

### forktheory
A restaurant rating platform built from 12+ years of Reddit comments across 7 cities' food subreddits.

**Scale:** 2.8M+ comments · 61k+ restaurants · 2,300+ new comments a day

**Key Features:**
- LLM extraction of restaurant opinions at 95% recall and 95% precision on a 300-comment test set
- Ingestion pipeline that recovers from failures on its own
- Scoring algorithm where every score traces back to its source comments
- pgvector search that finds comments by meaning

**Tech Stack:** `Python` `FastAPI` `PostgreSQL` `pgvector` `Claude API` `TypeScript` `React` `MapLibre`

**Live:** [forktheory.up.railway.app](https://forktheory.up.railway.app/) | **GitHub:** [View Project](https://github.com/kennyma8030-code/forktheory)

### In This Town | **BostonHacks 2026 Winner, Spark! Hack Our Space Track**
An app that pairs MBTA riders on the same train by car distance and shared interests, then has them meet at a kiosk and play short two-player games. Runs on phones, Meta Ray-Ban Display glasses, and a Raspberry Pi kiosk.

**Scale:** 124 stations · 32 REST routes · 14 database tables · 30+ minigames · 400+ tests

**Key Features:**
- Live matching by train, car distance, and shared interests
- Phones, glasses, and kiosks kept in sync over WebSockets with Cloudflare Durable Objects
- 30+ two-player minigames, playable on a phone or on the glasses
- Kiosk with an NFC tag and LEDs that light up in each pair's color
- Passport map that collects a stamp for each completed match

**Tech Stack:** `TypeScript` `React` `Cloudflare Workers` `Durable Objects` `D1` `Hono` `Python` `Raspberry Pi` `Claude API`

**Live:** [husshusshuss.boston](https://husshusshuss.boston) | **GitHub:** [View Project](https://github.com/cjxsez/this-town)

### Sapling
An AI study app that turns course materials into tutoring, quizzes, and a knowledge graph. I work on the backend as part of a 4-person engineering team.

**Scale:** 280+ API routes · 83-table Postgres schema · 20+ AI agents

**Key Features:**
- Moved the AI agents from Gemini to Claude and matched each task to a model, cutting LLM cost 49% on the test set
- Raised source-backed tutor answers from 5 to 13 of 16
- Tests where an LLM uses the live app in a browser and Python checks the results
- CI check on 80 recorded AI responses that blocks pull requests when quality drops

**Tech Stack:** `Python` `FastAPI` `PostgreSQL` `Supabase` `Claude API` `TypeScript` `Next.js`

**Live:** [saplinglearn.com](https://saplinglearn.com) | **GitHub:** [View Project](https://github.com/SaplingLearn/Sapling)

### discord-rag
A retrieval layer over a Discord group chat's history. It gathers cited context for an LLM to reason over, for questions that span many messages.

**Key Features:**
- Planner that splits a question into sub-questions, with parallel workers retrieving evidence for each
- Every fact cites the original messages
- Vector search over LLM-written summaries of conversation clusters
- Fixed retrieval budget, and an explicit "not enough evidence" result

**Tech Stack:** `Python` `PostgreSQL` `pgvector` `Google Gemini` `discord.py`

**GitHub:** [View Project](https://github.com/kennyma8030-code/RAG-bot)

### Also worth a look
- **[Rutgers Course Schedule Generator](https://github.com/kennyma8030-code/scheduler)**: ranks conflict-free schedules from plain-English preferences, using branch-and-bound search and cross-campus travel rules. `Python` `FastAPI` `React` `Google Gemini`
- **[STT](https://github.com/kennyma8030-code/STT)**: push-to-talk transcription that runs Whisper locally and posts to Discord. `Python` `FastAPI` `Vite`
- **[Scale Tracker](https://github.com/kennyma8030-code/scale-project)**: scores recordings of musical scales on intonation, evenness, and tempo, and tracks progress over time. `Python` `FastAPI` `librosa` `JavaScript`

## Technologies & Tools

<div align="center">

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=java&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)

![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Cloudflare](https://img.shields.io/badge/-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Railway](https://img.shields.io/badge/-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

![Claude](https://img.shields.io/badge/-Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/-OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/-Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

</div>

Also working with: Model Context Protocol (MCP), RAG + pgvector, LLM evals, AWS Bedrock, Textract, Lean 4.

## Achievements

- **Winner, Spark! Hack Our Space Track** | BostonHacks 2026 | In This Town
- Dean's List, Rutgers University

## Let's Connect!

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kenny-s-ma)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kennyma8030-code)

</div>

---
