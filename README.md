<div align="center">

<img src="https://rubric-gym-mrjayvirtual.vercel.app/icons/icon-512.png" width="128" alt="Rubric Gym logo" />

# 🏋️ Rubric Gym

### Train Smarter. Evaluate Better. Master AI Quality.

[![Live app](https://img.shields.io/badge/Live_app-Open-5b8cff?style=for-the-badge)](https://rubric-gym-mrjayvirtual.vercel.app/)
[![Installable PWA](https://img.shields.io/badge/PWA-Installable-37e6c4?style=for-the-badge)](https://rubric-gym-mrjayvirtual.vercel.app/)

![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-ff0055?logo=framer&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

**Rubric Gym** is an interactive training and evaluation platform designed to help people develop practical skills in AI evaluation, rubric-based scoring, critical reasoning, and quality assurance.

As AI-generated content becomes more capable and widespread, the ability to assess accuracy, relevance, instruction-following, reasoning, and overall response quality is increasingly valuable. Rubric Gym gives learners a structured environment to practise these skills, understand evaluation standards, and improve through deliberate repetition.

> **Train. Evaluate. Improve. Repeat.**

---

## ✨ Core Vision

Make professional-grade AI evaluation skills more accessible through practical, structured, and engaging learning experiences.

## 🎯 Platform Objectives

- Develop practical rubric-based evaluation skills.
- Strengthen critical thinking and analytical judgement.
- Practise structured AI response assessment.
- Improve consistency and accuracy in quality assurance.
- Build confidence for real-world AI evaluation opportunities.

## 🧠 What Rubric Gym Is About

Rubric Gym is built around the idea that good evaluation is a skill that can be learned and strengthened. It encourages users to move beyond intuition and make clearer, more consistent judgements using defined criteria and structured reasoning.

## 🎮 Practice Modes

| Mode | What you do |
|---|---|
| **Text drill** | Compare two AI answers, name the deciding criterion and write your reasoning. Questions are generated, so they rarely repeat |
| **Writing and summaries** | Judge summaries for faithfulness to a source, tone and style, and fact-check claims |
| **Photo match** | Compare two real photos pulled live from Wikimedia Commons against a prompt, with author and licence credits |
| **Clip match** | Compare two animated clips against a prompt |
| **Audio match** | Listen to two sounds and judge which fits the description |
| **Diagram match** | Check counts, colours and positions |
| **Mixed challenge** | A random mix of every drill type, unlocked after 10 drills |
| **Mock exam** | Five mixed questions with a pass mark of 70 |
| **Academy** | A 13-session guided path with reading, videos, practice and a final assessment, plus quick courses |

Every result shows the key points scored, a model answer, a step-by-step walk-through and a retry. Progress includes XP, levels, streaks, skill mastery, badges and a practice completion certificate.

## 🤖 AI Trainer

An optional AI trainer can coach your reasoning or write an expert-level verdict for the exact task you just attempted. It runs on the server through a provider chain (Gemini, then Groq, then OpenAI). Without a provider key, the built-in model answers still work.

## 📲 Install It Like an App

- **Android and desktop Chrome or Edge:** use the Install button inside the app.
- **iPhone and iPad:** tap Share, then Add to Home Screen.

## 🏗️ Architecture

```mermaid
flowchart LR
  U[Browser: React and Framer Motion] --> S[(Browser storage: progress)]
  U --> C[Task generators in the browser]
  U --> W[Wikimedia Commons photos]
  U --> API1[api/judge]
  API1 --> P{AI provider chain}
  P --> G[Gemini]
  P --> Q[Groq]
  P --> O[OpenAI]
```

## ⚖️ Honest Notes

- Scoring is rule-based and runs in the browser. It is a practice aid, not a live AI grader.
- Progress is stored in the browser only. Clearing site data resets it.
- Photo pairs come from search results and can occasionally be ambiguous. Use Skip.
- The certificate is a practice completion certificate, not an accredited qualification.
- Rubric Gym Pro (courses, mentorship and a custom software-building pathway) is announced in the app as the next evolution. It is not yet a delivered programme.

## 🚀 Live Platform

[Open Rubric Gym](https://rubric-gym-mrjayvirtual.vercel.app/)

## 🛠️ Run Locally

~~~bash
npm install
npm run dev
~~~

Optional AI keys are listed in `.env.example`. Never commit real keys.

| Name | Purpose |
|---|---|
| `GEMINI_API_KEY` | Primary AI provider |
| `GROQ_API_KEY` | Optional free backup provider |
| `OPENAI_API_KEY` | Optional second backup provider |

## 📁 Project Structure

```
api/        serverless functions (judge, status)
public/     web app manifest, service worker, icons
src/        React app (App, generators, academy path, install prompt, announcement)
```

## 🏷️ GitHub Topics

`ai-evaluation` · `rubric-scoring` · `llm-evaluation` · `quality-assurance` · `ai-training` · `critical-thinking` · `evaluation-platform` · `machine-learning` · `skill-development` · `mrjayvirtual`

## 🧩 Project Identity

- **Creator:** MrJayVirtual (Joshua Ikpendu)
- **Studio identity:** JayVirtual | MRJAYVIRTUAL Technologies
- **Philosophy:** Creativity Meets Technology.
- **Community motto:** Learn. Build. Innovate. Collaborate. Grow.

---

<div align="center">

*Rubric Gym — Where evaluation becomes a skill, and practice becomes expertise.*

**Crafted by MrJayVirtual | JayVirtual — Creativity Meets Technology.**

[LinkedIn](https://www.linkedin.com/in/joshua-ikpendu/)

</div>
