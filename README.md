<div align="center">

# ⚽ Footlysis AI — Next-Gen Football Analytics Platform
### *Real-Time European Football Intelligence • Interactive Glassmorphism Dashboard • Chat-to-Chart NLP Engine*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![HoloViz Panel](https://img.shields.io/badge/UI-Panel%20(HoloViz)-0A84FF?style=for-the-badge&logo=python&logoColor=white)](https://panel.holoviz.org/)
[![hvPlot & Bokeh](https://img.shields.io/badge/Visuals-hvPlot%20%26%20Bokeh-EC5B38?style=for-the-badge&logo=bokeh&logoColor=white)](https://hvplot.holoviz.org/)
[![Pandas](https://img.shields.io/badge/Data-Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![API-Football](https://img.shields.io/badge/Data%20Feed-API--Football-00C853?style=for-the-badge&logo=fastapi&logoColor=white)](https://www.api-football.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<br />

[Explore Features](#-key-features) • [Architecture](#-system-architecture) • [Getting Started](#-quick-start) • [Ask AI NLP](#-ask-ai-natural-language-query-engine) • [Tech Stack](#-technology-stack) • [Repository Structure](#-repository-structure)

<br />

---

</div>

## 📖 Overview

**Footlysis AI** is a cutting-edge football analytics intelligence hub engineered to deliver interactive player comparisons, real-time performance tracking, and natural language data exploration across Europe's top five football leagues (*Premier League, La Liga, Serie A, Bundesliga, Ligue 1*).

Built by marrying a sleek **translucent glassmorphic interface** with the reactive power of the **HoloViz ecosystem (Panel, hvPlot, Bokeh)**, Footlysis AI transforms complex statistical profiles into actionable visual insights with sub-second responsiveness.

```
                  ┌────────────────────────────────────────────────────────┐
                  │                 🌐 Glassmorphic UI                     │
                  │   Responsive Grid • Translucent Cards • Neon Accents   │
                  └───────────────▲────────────────────────▲───────────────┘
                                  │                        │
         ┌────────────────────────┴───────┐        ┌───────┴────────────────────────┐
         │     🤖 "Ask AI" NLP Engine     │        │    📊 HoloViz / Bokeh Engine   │
         │  Intent Classifier + Fuzzy NLP │        │  Interactive Plots & Tabulator │
         └────────────────▲───────────────┘        └───────▲────────────────────────┘
                          │                                │
                  ┌───────┴────────────────────────────────┴───────┐
                  │              ⚡ Hybrid Data Pipeline           │
                  │   2,600+ Player Baseline + Live API-Football   │
                  └────────────────────────────────────────────────┘
```

---

## ✨ Key Features

### 🎨 1. Translucent Glassmorphic Dark UI
- **Modern Dark Aesthetic:** Custom CSS Grid architecture with high-contrast typography, translucent blur layers (`backdrop-filter`), and neon accents.
- **Dynamic Layout:** Responsive grid adapting seamlessly from 4K ultrawides to compact tablet screens.
- **Native Accordion Controls:** Sleek collapsible filter widgets (`pn.Accordion`) for instant filtering across **Leagues**, **Clubs**, and **Positions**.

### 🤖 2. "Ask AI" Natural Language Query Engine
- **Chat-to-Chart Interface:** Ask conversational questions such as *"Compare Bukayo Saka and Phil Foden"* or *"Who is the top scorer?"*.
- **Fuzzy Entity Resolution:** Powered by `thefuzz` with Token Set Ratio scoring (threshold $\ge 85$), effortlessly resolving typos, aliases, and partial player names.
- **Automatic State Synchronization:** Resolving an entity automatically syncs all dashboard dropdowns, stat cards, and comparative plots simultaneously.

### 📊 3. High-Fidelity Reactive Visualizations
- **Head-to-Head Player Comparison:** Dual-color grouped bar visuals comparing goals, assists, and efficiency metrics head-to-head.
- **Leaderboard Explorer:** Dynamic top-scorer and playmaker ranks with interactive Bokeh toolbars (Box Zoom, Wheel Zoom, Pan, Reset, and Tooltips).
- **Player Profiles:** Detailed single-player statistical bar and distribution charts with emerald and sky-blue metric palettes.
- **Interactive Tabulator Grid:** Searchable, sortable data table with paginated player records, minutes played, and goal involvements.

### ⚡ 4. Hybrid Data Architecture & Smart Caching
- **Best of Both Worlds:** Combines an expansive offline dataset of **2,600+ European football players** with live updates from **API-Football V3**.
- **Rate-Limit Resilient:** Prevents API exhaustion by fetching live metrics for top performers and merging them into the baseline dataset.
- **24-Hour Disk Cache:** Automatically stores pre-computed payloads in `cached_api_data.csv` with TTL invalidation, ensuring instant dashboard startup.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Data Layer
        A[API-Football V3 REST API] -->|Top Scorers & Assists| B[Live Ingestion Worker]
        C[(Static Baseline Dataset<br/>2,600+ Players)] --> D[Hybrid Data Loader]
        B --> D
        D -->|Cache with 24h TTL| E[(cached_api_data.csv)]
    end

    subgraph Analytics & NLP Layer
        E --> F[Pandas DataFrame Engine]
        G[User Natural Language Query] --> H[Query Engine / Regex Intent]
        H --> I[thefuzz Entity Extraction]
        I -->|Matched Entities| F
    end

    subgraph UI & Presentation Layer
        F --> J[Panel Reactive Controller]
        J --> K[Player Stats Bar Chart]
        J --> L[H2H Comparison Chart]
        J --> M[Interactive Bokeh Leaderboard]
        J --> N[Tabulator Live Table]
        K & L & M & N --> O[Glassmorphic HTML5 / CSS Grid]
    end
```

---

## 💬 "Ask AI" Natural Language Query Engine

The built-in query engine translates natural questions directly into dashboard mutations:

| Query Example | Detected Intent | Dashboard Action |
| :--- | :--- | :--- |
| `"Compare Bukayo Saka and Phil Foden"` | `compare_players` | Populates Comparison selectors & renders side-by-side chart |
| `"Who is the top scorer in Premier League?"` | `top_players` | Highlights golden boot leader & filters leaderboard |
| `"Show stats for Vinicius Junior"` | `player_stats` | Selects player & renders performance breakdown |
| `"Haalnd performance"` *(with typo)* | `player_stats` | Fuzzy-matches to **Erling Haaland** via Levenshtein scoring |

---

## 🛠️ Technology Stack

| Category | Technologies | Description |
| :--- | :--- | :--- |
| **Frontend Framework** | [HoloViz Panel](https://panel.holoviz.org/) | Reactive dashboard application framework |
| **Styling & Theming** | HTML5, Jinja2, Custom CSS Grid | Glassmorphism, backdrop filters, responsive grid |
| **Visualization** | [hvPlot](https://hvplot.holoviz.org/), [Bokeh](https://bokeh.org/) | High-performance interactive charting with custom tools |
| **Data Engine** | [Pandas](https://pandas.pydata.org/), NumPy | In-memory aggregation, cleaning, and filtering |
| **NLP & Matching** | `thefuzz`, `python-Levenshtein` | Intent classification & string distance entity extraction |
| **Data Ingestion** | `requests`, [API-Football V3](https://www.api-football.com/) | Real-time league statistics and player metrics |

---

## 🚀 Quick Start

### 1. Prerequisites
- **Python 3.10+**
- Git

### 2. Clone the Repository
```bash
git clone https://github.com/DA-Shaurya/Sports-Analytics.git
cd Sports-Analytics/football
```

### 3. Create a Virtual Environment & Install Dependencies
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

# Install required packages
pip install panel pandas hvplot requests thefuzz
```

*(Optional: Install `python-Levenshtein` for 10x faster fuzzy string matching speed)*
```bash
pip install python-Levenshtein
```

### 4. Configure API Key *(Optional)*
The system comes ready with a pre-cached baseline dataset. To fetch live stats directly:
1. Obtain an API key from [API-Football (RapidAPI)](https://www.api-football.com/).
2. Open `data_loader.py` and replace `API_KEY`:
   ```python
   API_KEY = "your_api_key_here"
   ```

### 5. Launch the Dashboard
Run the dashboard using Python or the Panel CLI:
```bash
# Option A: Standard execution
python main.py

# Option B: Direct Panel server with live reload
panel serve dashboard.py --show --autoreload
```

Open your browser and navigate to **`http://localhost:5006/dashboard`** to explore!

---

## 📁 Repository Structure

```plaintext
Sports-Analytics/
├── README.md                              # Root repository documentation
└── football/                              # Flagship Football Analytics Module
    ├── main.py                            # Entry point starting the Panel server
    ├── dashboard.py                       # Core reactive dashboard layout & callbacks
    ├── dashboard.html                     # Custom Jinja2 Glassmorphic template
    ├── custom_style.css                   # Glassmorphism, neon styling & CSS grid rules
    ├── data_loader.py                     # Hybrid pipeline (static database + API sync)
    ├── query_engine.py                    # NLP entity extraction & intent classification
    ├── charts.py                          # Chart helpers and visual presets
    ├── requirements.txt                   # Dependency manifest
    ├── cached_api_data.csv                # Local high-speed 24h data cache
    ├── players_data-2025_2026.csv         # Comprehensive European player dataset
    └── matches_*.csv                      # Event and match-level analytics datasets
```

---

## 📊 Coverage & Supported Leagues

Footlysis AI tracks top tier leagues and international competitions:
- 🏴󠁧󠁢󠁥󠁮󠁧󠁿 **Premier League** *(England)*
- 🇪🇸 **La Liga** *(Spain)*
- 🇮🇹 **Serie A** *(Italy)*
- 🇩🇪 **Bundesliga** *(Germany)*
- 🇫🇷 **Ligue 1** *(France)*
- 🏆 **UEFA European Championship & FIFA World Cup** *(Historical records)*

---

## 🛣️ Roadmap

- [x] **Glassmorphism UI:** Translucent cards, neon accents, and responsive layout.
- [x] **"Ask AI" Chat-to-Chart Engine:** Fuzzy name matching and intent routing.
- [x] **Hybrid Live Data Caching:** Combining static player records with live API-Football feeds.
- [ ] **Shot Map & Heatmap Visualizations:** Pitch plots showing shot locations, xG, and defensive actions.
- [ ] **Multi-Sport Expansion:** Extending the warehouse and dashboard to Cricket and Basketball analytics.
- [ ] **Machine Learning Predictions:** Expected Goals (xG) and player match rating forecast models.

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the charts, add new leagues, or enhance the NLP engine:

1. **Fork** the repository.
2. **Create a Feature Branch:** `git checkout -b feature/NewFeature`
3. **Commit your changes:** `git commit -m "feat: Add pitch radar charts"`
4. **Push to the branch:** `git push origin feature/NewFeature`
5. **Open a Pull Request.**

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/DA-Shaurya">Shaurya</a> • Powered by Python & HoloViz</sub>
</div>
