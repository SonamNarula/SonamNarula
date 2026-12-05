<div align="center">

[![SONAM NARULA](./name-banner.svg)](https://sonam-narula-portfolio.vercel.app/)

[![GitHub](https://img.shields.io/badge/GITHUB-050816?style=for-the-badge&logo=github&logoColor=FFFFFF)](https://github.com/SonamNarula)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-071A35?style=for-the-badge&logo=linkedin&logoColor=7DD3FC)](https://in.linkedin.com/in/sonamnarula)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-050816?style=for-the-badge&logo=vercel&logoColor=FFFFFF&labelColor=0E3A5D&color=EC4899)](https://sonam-narula-portfolio.vercel.app/)
[![LeetCode](https://img.shields.io/badge/LEETCODE-0E3A5D?style=for-the-badge&logo=leetcode&logoColor=EC4899)](https://leetcode.com/u/sonamnarula2005/)
[![Email](https://img.shields.io/badge/EMAIL-EC4899?style=for-the-badge&logo=gmail&logoColor=FFFFFF)](mailto:sonamnarula2108@gmail.com)

**[About](#-about) · [Flagship](#-flagship) · [ML & GenAI](#-ml--genai-lab) · [Projects](#-more-projects) · [Proof](#-proof-of-work) · [Stack](#%EF%B8%8F-stack) · [Route](#-route-to-deutschland)**

</div>

## 👋 About

I'm a final-year CS student at JECRC University, Jaipur (class of 2027). I started with C and C++, fell properly into DSA and competitive programming, and then got curious about what sits *behind* an AI app: how information is represented, retrieved and grounded, and what happens when the model or the provider misbehaves.

I learn by building. A tutorial tells me what something does; a project makes me understand why it works; debugging shows me where it breaks.

> **I don't want to just use technology. I want to understand enough to build with it.**

```
question → learn → build → break → debug → understand → build better
```

🇩🇪 *Nicht nur benutzen. Verstehen.*

[![ICPC rank 386 of 1,063, 5 of 6 solved, 1,450+ problems, 400+ members led](./stats.svg)](#-proof-of-work)

[![Journey: C/C++, DSA and CP, building, Python and RAG, ML next, Deutschland](./journey.svg)](#-route-to-deutschland)

## ⭐ Flagship

[![HireLens architecture: React, Express, Gemini, MongoDB, Puppeteer](./hirelens-flagship.svg)](https://github.com/SonamNarula/hirelens-nexus)

### [HireLens](https://github.com/SonamNarula/hirelens-nexus) · resume-aware AI interview prep

Upload a PDF resume, add a target role, and get a structured preparation report: a bounded match score, skill gaps by severity, technical and behavioral questions (with the *intent* behind each), and a day-wise plan. It can also render an ATS-oriented resume PDF.

**What I'm proudest of is the engineering around the AI, not the AI call itself:**

- **Auth done properly.** bcrypt hashing, JWT in an HTTP-only cookie, protected routes.
- **Authorization in the query.** Every report lookup filters by report id *and* owner id, so changing an id in the URL gets you a 404.
- **The model is untrusted input.** Schema-shaped JSON, parsed and validated, score clamped to 0..100. Invalid output becomes an error, never a fake success.
- **Honest docs.** The README has a feature matrix that marks what is *not* built (DOCX, deterministic ATS scoring, streaming, a job queue) and a production plan for each.

The hardest bug wasn't one bug but five: a missing env var, stale processes, duplicate servers, a deprecated model and a temporary provider `503`, all hiding behind one generic "Internal server error". Isolating each boundary taught me more than the feature did.

`React 19` `Vite` `Node.js` `Express 5` `MongoDB` `Gemini` `Puppeteer`

[**Source and full architecture write-up**](https://github.com/SonamNarula/hirelens-nexus)

## 🧠 ML & GenAI lab

My way into ML went through two doors: classic ML on tabular data and images, and retrieval with LLMs. The first two are learning projects, and I describe them exactly as they are.

[![CardioSense and Chromatica: two ML learning projects](./ml-projects.svg)](https://github.com/SonamNarula/CardioSense)

### Classic ML and computer vision

| Project | What it is | Stack | Links |
| --- | --- | --- | --- |
| **🫀 CardioSense** | Heart disease prediction on a 302-record dataset. Preprocessing (scaling, encoding), three models compared with stratified 5-fold cross-validation, a held-out test set, a saved pipeline and a small Flask UI. Random Forest won with CV ROC-AUC 0.8995; on the held-out split: accuracy 0.787, recall 0.879, ROC-AUC 0.898. | `Python` `scikit-learn` `Pandas` `Flask` | [Source](https://github.com/SonamNarula/CardioSense) |
| **🎨 Chromatica** | Image colorization in CIE LAB. It keeps the full-resolution lightness channel, runs a **pretrained** Caffe network through OpenCV's `cv2.dnn` to predict the `a` and `b` channels, and merges them back. Based on Zhang, Isola and Efros (ECCV 2016), with code structure adapted from an open-source reference. | `Python` `OpenCV DNN` `NumPy` | [Source](https://github.com/SonamNarula/chromatica-image-colorization) |

**Straight talk:** CardioSense's numbers come from one split of a small dataset, so they say nothing about clinical performance (the repo says so too). In Chromatica the model weights belong to their original authors; what I built and can explain is the pipeline around them: colour-space decomposition, tensor preparation, inference and reconstruction.

### Retrieval and LLMs

[![RAG pipeline, and the split between what the model does and what code does](./ml-pipeline.svg)](https://github.com/SonamNarula/neural-folklore)

| Where | What I built or learned |
| --- | --- |
| [**neural-folklore**](https://github.com/SonamNarula/neural-folklore) | The messy learning lab: embeddings, vector search, LLM experiments, wrong assumptions included. |
| [**AcornFolio**](https://github.com/SonamNarula/AcornFolio) | A RAG pipeline on LanceDB for mutual-fund reasoning. Finance maths stays deterministic in code. |
| [**HireLens**](https://github.com/SonamNarula/hirelens-nexus) | Structured LLM output with a validation layer, plus a documented plan for evaluation and a hybrid ATS score. |
| [**CodeFusion**](https://github.com/SonamNarula/CodeFusion-a-collaborative-real-time-code-editor) | An in-room AI pair-programmer inside a real-time collaborative editor. |

**Lessons that stuck**

1. **Don't ask the LLM to do the maths.** Numbers belong in code you can test.
2. **A schema guarantees shape, not truth.** Valid JSON can still be wrong, so validate and evaluate.
3. **Providers fail.** Models get deprecated and quotas change. Make the model configurable and the failure explicit.
4. **Treat user text as data.** Resumes and job descriptions can contain instructions; they are evidence, not commands.
5. **Compare models, don't trust one.** CardioSense taught me cross-validation and to read recall next to accuracy.
6. **Say what is pretrained and what is yours.** Chromatica taught me to credit the weights and own the pipeline.

### Up next in ML

[![ML projects up next: difficulty predictor, RAG eval harness, skill extractor, neural net from scratch](./ml-roadmap.svg)](#-ml--genai-lab)

## 🚀 More projects

| Project | What it is | Stack | Links |
| --- | --- | --- | --- |
| **⚡ CodeFusion** | Real-time collaborative code editor. Yjs CRDTs, so two people can type on the same line and neither loses a keystroke. Works offline, merges on reconnect. Shared execution, AI pair-programmer, session replay, interview mode. | `React` `Node.js` `Yjs` `Monaco` `Docker` | [Live](https://codefusion-collaborative-editor.vercel.app/) · [Source](https://github.com/SonamNarula/CodeFusion-a-collaborative-real-time-code-editor) |
| **🌰 AcornFolio** | AI mutual-fund co-pilot: Direct vs Regular plans, SIP/SWP/STP, XIRR, tax and exit load. | `Next.js` `TypeScript` `Prisma` `LanceDB` `RAG` | [Source](https://github.com/SonamNarula/AcornFolio) |
| **📊 Trackify** | Student productivity dashboard for DSA progress, study hours and deadlines. A college minor project I kept using. | `React` `TypeScript` `Vite` `Chart.js` | [Live](https://trackify.wasmer.app) · [Source](https://github.com/SonamNarula/Trackify-college-minor-project) |
| **📰 NeuroNews** | Category-based news reader, built for short breaks between DSA sessions. | `React` | [Source](https://github.com/SonamNarula/Neuro-News) |
| **🧮 DSA** | My C++ problem-solving archive. | `C++` | [Source](https://github.com/SonamNarula/DSA) |

**The pattern across all of them:** put the model where it's strong, put deterministic code where it must be right, and be upfront about the gap.

```
AcornFolio  →  keep the maths out of the LLM
HireLens    →  keep the score honest, never fake a success
CodeFusion  →  keep the state mergeable, never lose a keystroke
```

## 🏆 Proof of work

| Platform | Highlight |
| --- | --- |
| **ICPC Algo Queen 2026** | Global rank **#386 of 1,063**, 5/6 solved. International, ICPC Foundation-endorsed. |
| **LeetCode** | Knight tier, top 0.5% worldwide. 500-day badge. |
| **LeetCode Biweekly** | All-Kill, every problem cleared. ~Rank 155 of 36,465. |
| **AtCoder** | Debut rank 92 / 10,763 (7/7 solved). Rank 1 among Indian participants in ABC465. 791 rating (Brown). |

If I could show only one contest it would be ICPC Algo Queen: one clock, no retries, months of prep squeezed into a single sitting.

![Contribution snake](./dist/snake.svg)

The snake is generated by a GitHub Action and refreshes daily.

## 🛠️ Stack

| Area | Tools |
| --- | --- |
| **Languages** | ![C](https://img.shields.io/badge/C-050816?style=flat-square&logo=c&logoColor=7DD3FC&labelColor=071A35) ![C++](https://img.shields.io/badge/C++-050816?style=flat-square&logo=cplusplus&logoColor=7DD3FC&labelColor=071A35) ![Python](https://img.shields.io/badge/Python-050816?style=flat-square&logo=python&logoColor=7DD3FC&labelColor=071A35) ![JavaScript](https://img.shields.io/badge/JavaScript-050816?style=flat-square&logo=javascript&logoColor=7DD3FC&labelColor=071A35) ![TypeScript](https://img.shields.io/badge/TypeScript-050816?style=flat-square&logo=typescript&logoColor=7DD3FC&labelColor=071A35) |
| **Frontend** | ![React](https://img.shields.io/badge/React-050816?style=flat-square&logo=react&logoColor=7DD3FC&labelColor=071A35) ![Next.js](https://img.shields.io/badge/Next.js-050816?style=flat-square&logo=nextdotjs&logoColor=7DD3FC&labelColor=071A35) ![Vite](https://img.shields.io/badge/Vite-050816?style=flat-square&logo=vite&logoColor=7DD3FC&labelColor=071A35) ![Tailwind](https://img.shields.io/badge/Tailwind-050816?style=flat-square&logo=tailwindcss&logoColor=7DD3FC&labelColor=071A35) |
| **Backend and data** | ![Node.js](https://img.shields.io/badge/Node.js-050816?style=flat-square&logo=nodedotjs&logoColor=7DD3FC&labelColor=071A35) ![Express](https://img.shields.io/badge/Express-050816?style=flat-square&logo=express&logoColor=7DD3FC&labelColor=071A35) ![MongoDB](https://img.shields.io/badge/MongoDB-050816?style=flat-square&logo=mongodb&logoColor=7DD3FC&labelColor=071A35) ![Prisma](https://img.shields.io/badge/Prisma-050816?style=flat-square&logo=prisma&logoColor=7DD3FC&labelColor=071A35) ![SQLite](https://img.shields.io/badge/SQLite-050816?style=flat-square&logo=sqlite&logoColor=7DD3FC&labelColor=071A35) ![Flask](https://img.shields.io/badge/Flask-050816?style=flat-square&logo=flask&logoColor=7DD3FC&labelColor=071A35) |
| **ML & GenAI** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-050816?style=flat-square&logo=scikitlearn&logoColor=EC4899&labelColor=0E3A5D) ![OpenCV](https://img.shields.io/badge/OpenCV-050816?style=flat-square&logo=opencv&logoColor=EC4899&labelColor=0E3A5D) ![Pandas](https://img.shields.io/badge/Pandas-050816?style=flat-square&logo=pandas&logoColor=EC4899&labelColor=0E3A5D) ![NumPy](https://img.shields.io/badge/NumPy-050816?style=flat-square&logo=numpy&logoColor=EC4899&labelColor=0E3A5D) ![Gemini](https://img.shields.io/badge/Gemini-050816?style=flat-square&logo=googlegemini&logoColor=EC4899&labelColor=0E3A5D) ![RAG](https://img.shields.io/badge/RAG-050816?style=flat-square&labelColor=0E3A5D&color=EC4899) ![Embeddings](https://img.shields.io/badge/Embeddings-050816?style=flat-square&labelColor=0E3A5D&color=EC4899) ![LanceDB](https://img.shields.io/badge/LanceDB-050816?style=flat-square&labelColor=0E3A5D&color=7DD3FC) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-050816?style=flat-square&logo=git&logoColor=7DD3FC&labelColor=071A35) ![GitHub](https://img.shields.io/badge/GitHub-050816?style=flat-square&logo=github&logoColor=7DD3FC&labelColor=071A35) ![Docker](https://img.shields.io/badge/Docker-050816?style=flat-square&logo=docker&logoColor=7DD3FC&labelColor=071A35) ![Vercel](https://img.shields.io/badge/Vercel-050816?style=flat-square&logo=vercel&logoColor=7DD3FC&labelColor=071A35) |

**Primary:** C++  ·  **Building:** full-stack AI apps  ·  **Exploring:** evals, reliability, queue-based backends

## 🔭 Next

- Make AI features *testable*: fixtures, mocked providers, a small eval set.
- Move synchronous AI work behind a job queue.
- Deterministic scoring layers, so the LLM explains results instead of being the source of truth.
- More contests. The clock is the best teacher I've found.

## 🇩🇪 Route to Deutschland

[![Route to Deutschland: fundamentals, building, AI, experience, Deutsch, Deutschland](./germany-route.svg)](#-route-to-deutschland)

Germany is a direction I'm working toward on purpose, not a wish. Learning German runs alongside everything else, built the same way as the rest: small repetitions, then patterns, then fluency.

**Schritt für Schritt.** One step at a time.

## 🤝 Beyond the code

![DSA Captain at Devcrest JU, 400+ members](https://img.shields.io/badge/DEVCREST_JU-DSA_CAPTAIN_·_400+_MEMBERS-050816?style=for-the-badge&labelColor=0E3A5D&color=EC4899)
![Campus Ambassador at takeUforward](https://img.shields.io/badge/TAKEUFORWARD-CAMPUS_AMBASSADOR-050816?style=for-the-badge&labelColor=071A35&color=7DD3FC)
![Smart India Hackathon national finalist](https://img.shields.io/badge/SMART_INDIA_HACKATHON-NATIONAL_FINALIST-050816?style=for-the-badge&labelColor=0E3A5D&color=EC4899)
![Google STEP round 1](https://img.shields.io/badge/GOOGLE_STEP-ROUND_1-050816?style=for-the-badge&labelColor=071A35&color=7DD3FC)
![DD News tech and media intern](https://img.shields.io/badge/DD_NEWS-TECH/MEDIA_INTERN-050816?style=for-the-badge&labelColor=0E3A5D&color=EC4899)

---

<div align="center">

### If you're building something interesting, let's talk.

[![Email me](https://img.shields.io/badge/SAY_HELLO-EC4899?style=for-the-badge&logo=gmail&logoColor=FFFFFF&labelColor=050816)](mailto:sonamnarula2108@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-7DD3FC?style=for-the-badge&logo=linkedin&logoColor=050816&labelColor=050816)](https://in.linkedin.com/in/sonamnarula)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-EC4899?style=for-the-badge&logo=vercel&logoColor=FFFFFF&labelColor=050816)](https://sonam-narula-portfolio.vercel.app/)

</div>
