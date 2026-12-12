<div align="center">

# Shayan Ebrahimi

### Software Engineer · Python / C++ / TypeScript

**I build tools that answer *"what actually happens under the hood?"* — then write about how they work.**

[![GitHub](https://img.shields.io/badge/GitHub-3punch-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/3punch)
[![Followers](https://img.shields.io/github/followers/3punch?color=blueviolet&style=for-the-badge&label=Followers)](https://github.com/3punch?tab=followers)
[![Stars](https://img.shields.io/github/stars/3punch?color=gold&style=for-the-badge&label=Total%20Stars)](https://github.com/3punch?tab=repositories)

</div>

---

## 🧠 About

I like problems that have a clean mathematical core hiding inside them. Most of my
projects begin with a question like *"what actually happens under the hood here?"* —
and end up as a tool, a library, or a full application.

- 🔢 **Algorithms & complexity** — building tools that reason *symbolically* about algorithms rather than just timing them
- 📊 **Quantitative finance tooling** — data-quality gates for market data: corporate-action reconstruction, adjustment-factor auditing, backtest integrity
- 🐍 **Backend engineering** — Django & FastAPI applications, databases, API design, and production-shaped architecture
- 🤖 **Applied ML & AI** — machine-learning fundamentals and practical LLM/bot tooling
- ⚙️ **Systems & security** — peer-to-peer networking, cryptography, database design

---

## 🎯 Currently

- 🔨 Building **[`adjlint`](https://github.com/3punch/adjlint)** — a zero-dependency linter for OHLCV price data that reconstructs corporate actions and catches impossible returns before they poison a backtest
- 📦 Maintaining **[`algocomp`](https://github.com/3punch/algocomp)** — published on PyPI as [`algo-compare`](https://pypi.org/project/algo-compare/), 200 algorithms across 15 families
- 📚 Deepening **full-stack architecture** — layered backends, migrations, CI, and governed actions (see [`NexusAI`](https://github.com/3punch/NexusAI))
- 🧪 Exploring **formal methods** — Lean 4 and proof-oriented reasoning about programs

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logoColor=white)
![Lean 4](https://img.shields.io/badge/Lean%204-0D0D0D?style=for-the-badge&logo=lean&logoColor=white)

**Backend & Data**

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Frontend & Tooling**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## 🚀 Featured Projects

### 📊 [`adjlint`](https://github.com/3punch/adjlint) — Linter for OHLCV Price Data

> *A bad adjusted-price series doesn't fail loudly. It quietly reruns your backtest into a different strategy.*

Reconstructs what each corporate action *should* have done to the price, checks whether your feed actually did it, and flags every move that no booked event explains.

[![CI](https://img.shields.io/github/actions/workflow/status/3punch/adjlint/ci.yml?style=flat-square&label=CI)](https://github.com/3punch/adjlint/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/3punch/adjlint/blob/main/pyproject.toml)
[![Dependencies](https://img.shields.io/badge/runtime%20dependencies-zero-success?style=flat-square)](https://github.com/3punch/adjlint/blob/main/pyproject.toml)
[![License](https://img.shields.io/github/license/3punch/adjlint?style=flat-square)](https://github.com/3punch/adjlint/blob/main/LICENSE)

- **Zero runtime dependencies** — pure standard library; a quality gate that drags in a dependency tree is a gate nobody keeps in CI
- **`Decimal` end to end** — adjustment factors compound across years of history; float drift has no business in that product
- **Never imputes** — events with no derivable reference price are reported for a human, not silently filled
- **CI-native** — `--format json` / `--format github`, exit code `1` on findings, `--fail-on` to choose what blocks a merge

`Python` · `CLI` · `Quantitative Finance` · `Data Quality`

---

### 🔢 [`algocomp`](https://github.com/3punch/algocomp) — Theoretical Complexity Comparison

> *Give it two algorithms. It tells you who wins — from declared Big-O profiles, with no benchmark noise.*

A symbolic comparison framework that reports who wins asymptotically, by how much, from which input size the advantage actually matters, and the trade-offs (memory, stability, worst case) — with a catalogue of 200 algorithms spanning DP, number theory, crypto, linear algebra, ML, optimisation, and geometry.

[![PyPI](https://img.shields.io/pypi/v/algo-compare?style=flat-square&label=PyPI&color=blue)](https://pypi.org/project/algo-compare/)
[![CI](https://img.shields.io/github/actions/workflow/status/3punch/algocomp/tests.yml?style=flat-square&label=CI)](https://github.com/3punch/algocomp/actions/workflows/tests.yml)
[![Dependencies](https://img.shields.io/badge/runtime%20dependencies-zero-success?style=flat-square)](https://github.com/3punch/algocomp/blob/main/pyproject.toml)
[![License](https://img.shields.io/github/license/3punch/algocomp?style=flat-square)](https://github.com/3punch/algocomp/blob/main/LICENSE)

```bash
pip install algo-compare
algo-compare compare merge_sort quick_sort
```

`Python` · `Algorithms` · `Complexity Analysis` · `Published on PyPI`

---

### 🏢 [`NexusAI`](https://github.com/3punch/NexusAI) — AI-Powered Team Hub

> *A deliberately small but production-shaped full-stack application.*

Workspaces, tasks, an AI assistant grounded in your project data, and governed actions that require a second person's approval before anything destructive happens.

[![CI](https://img.shields.io/github/actions/workflow/status/3punch/NexusAI/ci.yml?style=flat-square&label=CI)](https://github.com/3punch/NexusAI/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/3punch/NexusAI?style=flat-square)](https://github.com/3punch/NexusAI/blob/main/LICENSE)

- **React + TypeScript** frontend · **FastAPI + SQLAlchemy 2 + Alembic** backend (router → service → repository)
- Real authentication, database migrations, and GitHub Actions CI from day one
- SQLite in dev, PostgreSQL-ready in prod — one `DATABASE_URL` change
- Full documentation: architecture map, request-flow traces, team workflow, and a worked PR-review walkthrough

`TypeScript` · `React` · `FastAPI` · `PostgreSQL` · `Docker`

---

### 🛒 [`django-marketplace`](https://github.com/3punch/django-marketplace) — Full E-Commerce Platform

> *A production-ready marketplace built from scratch with Django.*

Trie-based product search, persistent carts, coupon validation, and order management behind a responsive storefront — a showcase of backend architecture and clean, scalable Django.

`Django` · `Python` · `PostgreSQL` · `Trie Search`

---

### 🤖 [`Amoozesh-Bot`](https://github.com/3punch/Amoozesh-Bot) — AI Telegram Assistant for Course Selection ⭐

> *Parses the curriculum, applies prerequisite and credit constraints, and surfaces professor reviews.*

LLM-backed Telegram bot for university course selection — retrieval over course catalogues and professor data, quota handling, and constraint-aware scheduling. Dockerized for one-command deployment.

`Python` · `LLM` · `Telegram API` · `Docker`

---

## 📚 More Projects

| Project | What it is | Stack |
| :-- | :-- | :-- |
| **[`ML-Training`](https://github.com/3punch/ML-Training)** | Beginner-friendly ML notebook collection: linear & polynomial regression, gradient descent, decision trees, ridge/lasso/elastic-net, and hyperparameter tuning. | `Jupyter` · `Scikit-learn` |
| **[`combinatorics`](https://github.com/3punch/combinatorics)** | Combinatorics book — study material and exercises. | `TypeScript` |
| **[`ArticleGen`](https://github.com/3punch/ArticleGen)** | Article generation tooling. | `Python` |
| **[`encrypted-chat-app`](https://github.com/3punch/encrypted-chat-app)** | Peer-to-peer chat application with encrypted transport. | `Python` |
| **[`erdos-gyarfas`](https://github.com/3punch/erdos-gyarfas)** | Exploration of the Erdős–Gyárfás problem. | `Python` |
| **[`Postal-Tracking-System-Database-Design-and-Implementation`](https://github.com/3punch/Postal-Tracking-System-Database-Design-and-Implementation)** | Relational schema design and implementation for a postal tracking domain. | `SQL` |
| **[`IRCbot`](https://github.com/3punch/IRCbot)** | IRC bot implementation. | `Python` |

---

## 📈 GitHub Stats

<div align="center">

![3punch's GitHub stats](https://github-readme-stats.vercel.app/api?username=3punch&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=3punch&layout=compact&theme=tokyonight&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=3punch&theme=tokyonight&hide_border=true)

![Activity Graph](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=3punch&theme=tokyo-night&hide_border=true)

</div>

---

## 🧭 Principles

- **Understand before you abstract.** I read the mechanism first, then build the smallest tool that exposes it.
- **Zero dependencies is a feature.** Fewer moving parts means fewer silent failures — especially in CI and data pipelines.
- **Never silently fix data.** Report the gap, label it, and let a human decide. Guessing is how backtests lie.
- **Symbolic over empirical where it matters.** A Big-O proof doesn't flake; a benchmark does.
- **Production-shaped from day one.** Migrations, tests, CI, and docs aren't "later" — they're the first commit.

---

## 💬 Let's Connect

Open to discussing algorithms, backend architecture, quantitative-finance tooling, or anything that looks like a puzzle worth taking apart.

[![GitHub](https://img.shields.io/badge/GitHub-3punch-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/3punch)

---

<div align="center">

*Thanks for stopping by.* ⭐

![Profile views](https://komarev.com/ghpvc/?username=3punch&color=blueviolet&style=flat-square)

</div>
