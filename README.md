# 🍽️ Meal Planner Bot

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![MIT License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square) ![Gemma 4](https://img.shields.io/badge/Gemma_4-Google-4285F4?style=flat-square&logo=google&logoColor=white) ![Privacy-First](https://img.shields.io/badge/Privacy--First-100%25_Local-8b5cf6?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-Powered-000000?style=flat-square&logo=ollama&logoColor=white)

**AI-powered meal planning assistant that generates personalized meal plans, detailed recipes, and consolidated shopping lists — all running 100 % locally on your machine.**

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│                 Meal Planner Bot                  │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │   CLI    │  │  Web UI  │  │  REST API    │   │
│  │  (Click) │  │(Streamlit)│  │  (FastAPI)   │   │
│  └────┬─────┘  └────┬─────┘  └──────┬───────┘   │
│       └──────────────┼───────────────┘           │
│              ┌───────┴───────┐                   │
│              │  Core Engine  │                   │
│              │  meal_plan()  │                   │
│              │  recipe()     │                   │
│              │  shop_list()  │                   │
│              └───────┬───────┘                   │
│              ┌───────┴───────┐                   │
│              │  Ollama LLM   │                   │
│              │   (Gemma 4)   │                   │
│              └───────────────┘                   │
│  ┌───────────────────────────────────────────┐   │
│  │  Storage: recipes.json | shopping_list    │   │
│  └───────────────────────────────────────────┘   │
└──────────────────────────────────────────────────┘
```

---

## ✨ Key Features

- **10 Dietary Preferences** — omnivore, vegetarian, vegan, keto, paleo, mediterranean, gluten-free, dairy-free, pescatarian, and low-carb
- **Flexible Meal Plans** — generate 1- to 14-day plans with breakfast, lunch, dinner, and snacks
- **Allergy-Aware** — specify comma-separated allergens to automatically exclude unsafe ingredients
- **Calorie Targeting** — set a daily calorie goal and the LLM plans portions accordingly
- **Detailed Recipes** — request full recipes with ingredients, steps, prep/cook time, and nutrition info
- **Smart Shopping Lists** — auto-generated consolidated lists grouped by category (produce, proteins, dairy, etc.)
- **Calorie Extraction** — regex-based calorie parser that summarizes estimated totals from generated plans
- **Recipe Saving** — persist favorite recipes to JSON for future reference
- **Streamlit Web UI** — interactive browser interface for plan generation and recipe browsing
- **100 % Local & Private** — your dietary data never leaves your machine

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Python      | 3.11+   |
| Ollama      | latest  |
| Gemma 4 model | pulled via Ollama |

### Installation

```bash
git clone https://github.com/kennedyraju55/meal-planner-bot.git
cd meal-planner-bot
pip install -r requirements.txt
ollama pull gemma4
```

### Run

```bash
# CLI — generate a 7-day vegan meal plan
python -m src.meal_planner.cli --diet vegan --days 7 --calories 2000

# CLI — with allergy exclusions
python -m src.meal_planner.cli --diet keto --allergies "peanuts,shellfish"

# Web UI
streamlit run src/meal_planner/web_ui.py

# REST API
uvicorn src.meal_planner.api:app --host 0.0.0.0 --port 8002

# Docker
docker compose up
```

---

## 🛠️ Tech Stack

| Component        | Technology             |
|------------------|------------------------|
| Language         | Python 3.11+           |
| LLM              | Gemma 4 via Ollama     |
| CLI Framework    | Click + Rich           |
| Web UI           | Streamlit              |
| REST API         | FastAPI + Uvicorn      |
| Data Storage     | JSON files             |
| Configuration    | YAML (config.yaml)     |
| Containerization | Docker + Docker Compose|
| Testing          | pytest                 |

---

## 📁 Project Structure

```
meal-planner-bot/
├── src/meal_planner/
│   ├── core.py        # Meal plan, recipe, and shopping list generation
│   ├── cli.py         # Click CLI with interactive recipe REPL
│   ├── web_ui.py      # Streamlit web interface
│   ├── api.py         # FastAPI REST endpoints
│   ├── utils.py       # Shopping list, calorie parsing, recipe saving
│   └── config.py      # YAML config loader
├── common/            # Shared LLM client
├── tests/             # pytest test suite
├── config.yaml        # Default configuration
├── requirements.txt   # Python dependencies
├── Dockerfile         # Container build
└── docker-compose.yml # Multi-service orchestration
```

---

## 👤 Author

**Nrk Raju Guthikonda**

- GitHub: [kennedyraju55](https://github.com/kennedyraju55)
- Dev.to: [https://dev.to/kennedyraju55](https://dev.to/kennedyraju55)
- LinkedIn: [https://www.linkedin.com/in/nrk-raju-guthikonda-504066a8/](https://www.linkedin.com/in/nrk-raju-guthikonda-504066a8/)

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
