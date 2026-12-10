# Hey, I'm Donald! 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&vCenter=true&width=500&lines=AI%2FML+Fellow+%40+Cornell+Tech;Security-minded+builder;Full-stack+developer)](https://git.io/typing-svg)

I'm a Computer Science and Information Security student at John Jay College of Criminal Justice. I love building things at the intersection of security, AI, and full-stack development — whether that's a cryptographic password manager, a real-time computer vision app, or an automated threat intelligence pipeline.

I was selected from 3,000+ applicants for the **Break Through Tech AI/ML Fellowship at Cornell Tech**, where I'm deepening my foundations in machine learning and working on industry projects. I'm also a **Google x BASTA Software Engineering Fellow**, working 1:1 with a Google SWE to sharpen my problem-solving and interview performance. Most recently, through my **AI Industry Immersion Experience at John Jay**, I've been building out a threat intelligence automation pipeline using n8n, Flowise, Groq, and HuggingFace BERT for real-time IoC extraction and threat triage.

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=bananadonn&show_icons=true&theme=transparent&hide_border=true" alt="Donald's GitHub stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=bananadonn&layout=compact&theme=transparent&hide_border=true" alt="Top languages" height="165" />
</div>

---


### 💼 Experience

**AI Engineering Intern** — Corgi, YC-backed AI insurance startup *(Fall 2026 – Present)*
- Sourced a $300K B2B deal by automating daily BDR call lists from ~7,000 pension fund records, ranking contacts and filtering do-not-call numbers in a TypeScript/Node.js pipeline on GCP
- Caught 6 high-severity bugs in an institutional investor database by building a parallel-agent Claude Code skill running 228 edge-case tests, then patched the worst, which could have let AI assistants add do-not-email contacts to outreach lists
- Built a task management MVP in 2 days by orchestrating parallel AI coding agents, with 383 automated tests and AI persona testing through Playwright MCP

**Machine Learning Intern** — witOmni *(Aug 2026 – Present)*
- Built a PyTorch multi-label neural network that predicts which of 27 NLP-generated product categories each customer will buy from next, outperforming a LightGBM baseline
- Cleaned and engineered customer-level features from 500K+ retail transactions to power targeted marketing campaigns for witOmni's clients
- Shipped a live customer-intelligence dashboard with a read-only MCP connector, working in a 6-person team over GitHub and Colab

**AI/ML Fellow** — Break Through Tech, Cornell Tech *(May 2026 – Present)*
- Selected from 3,000+ applicants for a year-long intensive on training and refining generative AI models
- Engineered features for a binary income-classification model (UCI Adult dataset), reaching 85.1% accuracy and 65.4% F1
- Built a multi-agent RAG pipeline for automated pitch coaching, grounded in a custom MCP server exposing the company playbook

**Software Engineering Fellow** — Google x BASTA Code2Career *(Fall 2026)*
- 1:1 mentorship with a Google Software Engineer: code reviews, debugging, and technical interview coaching
- Solved 100+ data structures and algorithms challenges, hitting top-10% runtime through iterative optimization

**Industry Immersion Experience – AI** — John Jay College *(Jan 2026 – May 2026)*
- Engineered a vulnerability alerting service that polls the NVD API and cross-references new CVEs against each user's tech stack
- Built a threat intelligence RAG pipeline using Flowise and Groq for IoC extraction and refinement
- Applied HuggingFace BERT NLP sentiment analysis to flag and prioritize critical threats

---

### ⭐ Featured Projects

#### 📓 Ponder — RAG-Powered Journaling App
**What I Did:** Built and launched a journaling app that turns your past entries into personal insights. Designed the full RAG pipeline: hybrid retrieval that combines structured filters with pgvector similarity search, HyDE to sharpen queries, and reciprocal rank fusion to rank results. Supports voice memos alongside written entries, with a Write/Reflect mode toggle in the UI.

**Tools:** `React` `Vite` `TypeScript` `Supabase` `pgvector` `HyDE` `RRF`

**Result:** A live app where every insight is grounded in your own past entries.

🔗 [Live Site](https://ponder-indol.vercel.app/)

---

#### 🛍️ witOmni — Customer Intelligence for Smarter Marketing
*Client project with witOmni through Break Through Tech AI Studio, 6-person team.*

**What I Did:** Built the category-propensity model, a PyTorch multi-label neural net that predicts which product categories each customer is likely to buy from next (categories grouped from product descriptions with NLP). It beat our LightGBM baseline. I also built the live dashboard on top of the team's models, with customer segments, campaign strategies, and an MCP connector so any AI app can query the data.

**Tools:** `Python` `PyTorch` `LightGBM` `sentence-transformers` `Pandas` `MCP`

**Result:** A working tool that tells marketers who's coming back, what they'll buy, and who to target.

🔗 [Live Demo](https://wit-omni-1-a-ai-powered-customer-in.vercel.app/)

---

#### 🛡️ ProxyMate — Security Proxy for LLM Apps
**What I Did:** Built a proxy that sits between a company's AI apps and Azure OpenAI and stops prompt injection, jailbreaks, and secret leaks before they reach the model. Fine-tuned DeBERTa-v3 as a multi-label threat classifier on ~20K examples, added regex leak rules for keys, cards and SSNs, and logged every decision to a security dashboard. Apps connect by changing two environment variables.

**Tools:** `Python` `FastAPI` `DeBERTa-v3` `Hugging Face` `Azure OpenAI` `Docker` `Azure Container Apps`

**Result:** 95.75% accuracy on held-out data, 89.8% on outside datasets, and 0.1% false alarms on 13,933 everyday prompts. Deployed live on Azure.

🔗 [View Project](https://github.com/bananadonn/ProxyMate)

---

#### 🤖 JumboVision — Real-Time Vision Assistant for the Visually Impaired
*Team hackathon project — built with collaborators.*

**What I Did:** Built the core backend pipeline for a hackathon accessibility tool that helps visually impaired users understand their surroundings in real time. I set up the WebSocket connection between the Next.js frontend and a FastAPI backend, integrated YOLOv8n for live object detection, and engineered the spatial reasoning logic that converts detections into natural-language descriptions (e.g., *"there's a chair on your left, close to you"*) relayed back to the user via text-to-speech.

**Tools:** `Python` `FastAPI` `YOLOv8n` `WebSockets` `Next.js` `TypeScript` `Web Speech API`

**Result:** Delivered a fully functional accessibility app over a single weekend with real-time object detection, spatial position awareness (left/center/right), depth estimation (close/medium/far), and a fully TTS-navigable frontend.

🔗 [View Project](https://github.com/DKAT-9/JumboVision)

---

#### 🔐 CipherVault — Local Encrypted Password Manager
**What I Did:** Built a command-line password manager from scratch that keeps all credentials stored locally with zero cloud dependency. Implemented AES-256-GCM authenticated encryption and a scrypt key derivation function to turn the master password into a secure encryption key. Added a canary value mechanism to verify the master password on login without exposing any real credentials.

**Tools:** `Python` `AES-256-GCM` `scrypt` `cryptography` library

**Result:** A fully functional, cryptographically sound password manager with add, retrieve, list, and delete operations — all behind a master password that is never stored anywhere.

🔗 [View Project](https://github.com/bananadonn/CipherVault)

---

### 🛠️ Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nextjs,expo,fastapi,django,nodejs,supabase,docker,git,github,tailwind&perline=14" alt="Tech stack" />
</div>

**Also in the toolbox:** YOLOv8, HuggingFace Transformers, BERT, RAG, Flowise, Groq, n8n, discord.js, NativeWind, AES-256-GCM, scrypt, MITRE ATT&CK, SIEM log analysis

---

### 📁 All Projects

| Project | Description | Stack |
|---|---|---|
| [Ponder](https://ponder-indol.vercel.app/) | RAG-powered journaling app with voice memos | React, TypeScript, Supabase, pgvector |
| [witOmni](https://wit-omni-1-a-ai-powered-customer-in.vercel.app/) | Customer intelligence dashboard and purchase prediction models | PyTorch, Python, MCP |
| [ProxyMate](https://github.com/bananadonn/ProxyMate) | Security proxy that blocks prompt attacks and data leaks for LLM apps | FastAPI, DeBERTa-v3, Azure |
| [JumboVision](https://github.com/DKAT-9/JumboVision) | Real-time object detection & TTS accessibility tool | Next.js, FastAPI, YOLOv8 |
| [CipherVault](https://github.com/bananadonn/CipherVault) | CLI password manager with AES-256-GCM encryption | Python |
| [Talking-Stick-Bot](https://github.com/bananadonn/Talking-Stick-Bot) | Discord bot for admin-moderated voice channel discussions | Node.js, discord.js |
| [SimpleLogger](https://github.com/bananadonn/SimpleLogger) | Mobile workout tracker with split management | React Native, Expo, Supabase |
| [IIE-John-Jay](https://github.com/bananadonn/IIE-John-Jay) | AI & cybersecurity capstone — RAG pipelines, automation, threat intelligence | Python, Flowise, n8n |
| [Echoes](https://github.com/bananadonn/Echoes_Hack_Brooklyn) | Location-based audio storytelling for NYC, built in 48 hours | JavaScript |
| [SleepCode](https://github.com/bananadonn/SleepCode) | Bedtime enforcer for Windows: solve the LeetCode daily to unlock your apps | Python |

---

### 📬 How to Reach Me

📧 reithdonald04@gmail.com

---

### ⚡ Fun Fact

I recently got into chess, and my go-to opening is the London System.

