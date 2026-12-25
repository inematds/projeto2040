# Project 2040

[![Project 2040](guia/assets/banner-en.jpg)](https://inematds.github.io/projeto2040/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A child born today will be 14 in 2040, in a world with fewer diplomas, fewer offices, and fewer retirements. Project 2040 is for parents of children ages 6 to 14 who want their kids to reach that year feeling excited about the future instead of afraid of it. It shows what a Tuesday in 2040 might look like through images and introduces the Builder’s Cycle, a method created by Nei from INEMA, with 7 challenges to do at home involving real-world tasks, AI, and robotics. Just print them out. The first 4 challenges are free.

## 📖 User guide

The complete guide illustrates what life in 2040 could look like. **https://inematds.github.io/projeto2040/guia/en/**

Printable challenges **https://inematds.github.io/projeto2040/desafios/imprimir/**

## To get started, paste this into your AI assistant

```
Read Project 2040 at https://github.com/inematds/projeto2040 (the README, the method in desafios/00-o-metodo.md, and the 7 challenges). My child is [age] years old and likes [what they like]. In plain language: 1) explain the Builder’s Cycle to me in 5 lines; 2) choose the first 3 challenges for my child, starting with the free ones, and tell me why you chose them; 3) make a schedule for the first month with 30-minute sessions, 3 times a week; 4) adapt the first challenge to my child’s interests. For every AI activity, I’ll sit beside my child and do the typing. Don’t make up numbers. Treat 2040 as a scenario, not a prediction.
```

## The method and the challenges

| File | Challenge | Age | Cost |
|---|---|---|---|
| [00-o-metodo.md](desafios/00-o-metodo.md) | The Builder’s Cycle (the method) | — | — |
| [01-isso-e-real.md](desafios/01-isso-e-real.md) | Is This Real? (play detective with videos and social media) | 8–14 | free |
| [02-o-robo-da-rotina.md](desafios/02-o-robo-da-rotina.md) | The Daily Routine Robot | 6–12 | free |
| [03-teste-antes-de-gostar.md](desafios/03-teste-antes-de-gostar.md) | Try It Before You Decide If You Like It | 6–14 | free |
| [04-placar-do-esforco.md](desafios/04-placar-do-esforco.md) | The Effort Scoreboard | 8–14 | free |
| [05-meu-primeiro-robo.md](desafios/05-meu-primeiro-robo.md) | My First Robot | 9–14 | R$ 20–40 (estimate) |
| [06-o-que-os-outros-querem.md](desafios/06-o-que-os-outros-querem.md) | What Do Other People Want? | 10–14 | up to R$ 30 |
| [07-projeto-de-6-semanas.md](desafios/07-projeto-de-6-semanas.md) | The 6-Week Project | 10–14 | up to R$ 50 |

## Where to download

The challenges are ready to print and require no installer. Use the full repository at https://github.com/inematds/projeto2040.

For families already using the [Vida 2040](https://inematds.github.io/vida2040/guia/) planning kit, Project 2040 is the hands-on part where children get to build things.

## Three views

- **Roadmap** · The [guide](https://inematds.github.io/projeto2040/guia/en/) shows the vision for 2040, the method, and the steps along the way.
- **Playbook** · Each challenge has its own step-by-step instructions. There’s no system to build.
- **Kit** · This repository includes the challenges in Markdown, the printable page, and the test suite.

## How much it costs

The guide and the kit are free, and the first 4 challenges cost nothing. For the robotics and project challenges, supplies run between R$20 and R$50 (estimate as of 12/17/2026, prices vary by store). The AI is the one in your own account, free or paid, and the kit doesn't charge for usage.

- **🧠 AI:** Puts together the plan for the first month and helps with the challenges by offering ideas, answering questions, and creating an image. You type in the chat, and that counts against your account's limit.
- **⚙️ Software, no AI:** The challenges open in your browser and are ready to print. If you change any text, an optional Python program rebuilds the page without using any AI.

## What’s in the kit

This kit helps you build the future with your child at home: a simple method and 7 challenges covering the real world, AI, and robotics, with a scoreboard to track progress. Here’s what you get:

**The method and the 7 challenges**

- **[The Builder Cycle (in Portuguese)](desafios/00-o-metodo.md)**: explains the method in 6 steps, the routine of 30 minutes, 3 times a week, and the three rules for the adult.
- **[Challenge 1: Is This Real? (in Portuguese)](desafios/01-isso-e-real.md)**: teaches kids to investigate 3 videos or posts with 4 detective questions and give a verdict (ages 8 to 14).
- **[Challenge 2: The Morning Robot (in Portuguese)](desafios/02-o-robo-da-rotina.md)**: turns the morning routine into instructions that the adult follows like a robot, so the child can fix them (ages 6 to 12).
- **[Challenge 3: Try It First (in Portuguese)](desafios/03-teste-antes-de-gostar.md)**: sets up 4 experiments over 4 weeks: create with AI, build, code, and film. At the end, the child picks one.
- **[Challenge 4: Effort Scoreboard (in Portuguese)](desafios/04-placar-do-esforco.md)**: tracks a small goal for 4 weeks, with 10 minutes a day and rules for practicing without burning out.
- **[Challenge 5: My First Robot (in Portuguese)](desafios/05-meu-primeiro-robo.md)**: walks you through building a cardboard car with a motor, the step before a robot. Materials cost R$ 20 to R$ 40 (estimate).
- **[Challenge 6: What Do Other People Want? (in Portuguese)](desafios/06-o-que-os-outros-querem.md)**: gets kids to interview 5 people they know, find a problem, and test a low-cost solution.
- **[Challenge 7: The 6-Week Project (in Portuguese)](desafios/07-projeto-de-6-semanas.md)**: brings all the steps together in a project for a real person, with a weekly plan, examples, and a final presentation.

**What else is included**

- **[Print-ready page (in Portuguese)](desafios/imprimir/index.html)**: gathers the method and the 7 challenges on a single page, with a print button and blank scoreboards to fill in by hand.
- **[List of sources (in Portuguese)](FONTES.md)**: shows where the project's data comes from, what is only an estimate, and which unsupported claims it doesn't repeat.
- **[Print page builder](tools/montar_impressao.py)**: rebuilds the print page when you change the text of a challenge. It's optional and requires Python 3 on your computer.
- **[Automatic check](tools/checar.py)**: checks that each challenge has ages, time, materials, a mission, and a scoreboard, and tells you what's missing. Requires Python 3.

---

## The process from start to finish

| # | Step | Command | Who does it |
|---|---|---|---|
| 1 | Write or revise a challenge in `desafios/NN-nome.md` (age, time, materials, question, mission, scoreboard, what to show, footer) | editor | 🧠 session with Nei |
| 2 | Generate the printable page | `python3 tools/montar_impressao.py` | ⚙️ script |
| 3 | Run all checks | `python3 tools/checar.py` → `OK n testes` | ⚙️ script |
| 4 | Build the guide in all 3 languages | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py projeto2040 --idiomas` | ⚙️ script + 🤖 translator |
| 5 | Check that the guide meets the required standard | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/projeto2040` → `PRONTO` | ⚙️ script |
| 6 | Publish | `git push` (GitHub Pages via Actions) | ⚙️ GitHub Actions |
| 7 | Produce the guide videos | `python3 ~/projetos/guia-videos/produzir.py um projeto2040` | 🤖 continua queue |

## Technical setup

- **Prerequisites** · Python 3 (standard library only).
- **Files** · `desafios/*.md` (content), `desafios/imprimir/index.html` (generated), `guia/` (the guide page), `tools/montar_impressao.py` (Markdown → HTML for A4), and `tools/checar.py` (the test suite).
- **Tests** · `python3 tools/checar.py` verifies that the method and all 7 challenges exist, that each challenge includes age, time, materials, a question, a mission, a scoreboard, a “what to show” section, and a footer linking to the guide, that there are no unsourced numbers or prohibited names, and that the printable page has one sheet per challenge.

MIT license. Free at [INEMA.CLUB](https://inema.club).