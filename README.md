# StudyBuddy: An AI Tutor Chatbot for Quality Education

AI final project for **SDG 4: Quality Education**, built with Botpress.

**Author:** Lokesh Goregaonkar
S.Y. B.Sc. (AIML), MAEER's MIT Arts, Commerce & Science College, Alandi, Pune

**Live chatbot:** [(https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=21de5114-037d-46e1-8585-cf4f4eb9a77c)]

## Problem
Many students cannot afford private tutors, and teachers in crowded classrooms cannot give every student individual attention. Doubts pile up and the learning gap widens.

## Solution
StudyBuddy is an AI tutor chatbot that is free, available at any time, and explains topics in simple, step-by-step language.

## Features
- **Menu:** Ask a Doubt, Take a Quiz, Study Resources, Study Tips
- **AI Doubt Solver:** answers only from the uploaded study notes (Knowledge Base)
- **Interactive Quiz:** 5 multiple-choice questions, score tracking and feedback
- **Resource Recommendation:** suggests topics to revise after the quiz
- **Study Tips and Motivation**
- **Fallback Handling:** asks the student to rephrase or choose from the menu

## Tech Stack
| Component | Technology |
|---|---|
| Chatbot platform | Botpress (Botpress Viber builder, Vibe agent) |
| Generative AI | Botpress AI (LLM-based answers) |
| Knowledge source | Botpress Knowledge Base (PDF study notes) |
| Deployment | Botpress Webchat (shareable link) |
| Hosting of project files | GitHub |

## Repository Contents
- `knowledge-base/StudyBuddy_Knowledge_Base.pdf`: study notes uploaded to the Knowledge Base (Class 9-10 Physics: Force and Motion, Newton's Laws, Work, Energy and Power)
- `quiz.md`: quiz questions, answers and explanations
- `screenshots/`: proof of work screenshots

## How It Was Built
1. Created a new agent in Botpress Viber and described the StudyBuddy tutor to Vibe.
2. Uploaded the PDF to **Build > Knowledge**.
3. Reviewed and refined the agent's Instructions (role, scope, tone, menu, fallback).
4. Added the quiz and tested the agent in **Preview**.
5. Published and copied the Webchat link.

## How to Run or Try It
Open the live chatbot link above in any browser, then choose an option from the menu.
To recreate it: create a Botpress agent, upload the PDF in `knowledge-base/`, and give the agent the instructions and quiz from this repository.

## Future Scope
Multilingual support (Hindi, Marathi), personalised learning paths, WhatsApp/Telegram deployment, voice interaction, a teacher dashboard, offline mode, and more subjects.
