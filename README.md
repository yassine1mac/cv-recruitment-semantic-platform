# Semantic Recruitment Platform

Candidate search built on an **OWL ontology** instead of keyword matching. CVs, skills, degrees, experience and job profiles are modelled as RDF; the API answers filtered searches and raw **SPARQL** queries over that graph, and a React interface lets a recruiter explore candidates, run queries and look at aggregate statistics.

*Team project for the Semantic Web course, BDIA3 (Big Data & AI), ENSA Tétouan, 2025/2026.*


## What it does

- **Ontology-driven search**: filter candidates by profile, skills, minimum degree and years of experience; filters map to graph patterns, not string matching.
- **Interactive SPARQL editor**: ten ready-made example queries plus free-form queries, executed live against the ontology, with JSON export of the results.
- **Statistics & charts**: candidates per skill, profile breakdown, experience ranges and degree levels (Recharts).
- **Sample data**: the bundled ontology contains 15 *fictional* candidates, 14 job profiles and 51 skills (technical and soft).


## Architecture

```mermaid
flowchart LR
    UI["React + Vite UI<br/>search · SPARQL editor · charts"] -->|REST / JSON| API["FastAPI<br/>/api/*"]
    API --> SVC["RDF service<br/>(RDFLib)"]
    SVC --> ONTO[("cv_ontology.ttl<br/>OWL / Turtle")]
    P["Protégé"] -. edits .-> ONTO
```

| Layer | Stack |
|---|---|
| Ontology | OWL in Turtle, authored with Protégé |
| Backend | Python, FastAPI, RDFLib, Pydantic |
| Frontend | React 19, Vite, Tailwind CSS, Recharts, Axios |

### Ontology at a glance

| Classes | Object properties |
|---|---|
| `Person`, `Skill` (`TechnicalSkill`, `SoftSkill`), `Degree`, `Experience`, `Profile` and its sub-profiles | `hasSkill`, `hasDegree`, `hasExperience`, `hasProfile` |

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/candidates` | All candidates |
| POST | `/api/candidates/search` | Filtered search (profile, skills, degree, experience) |
| GET | `/api/candidates/{id}` | One candidate |
| GET | `/api/skills` | Skills, grouped by type |
| GET | `/api/profiles` | Job profiles |
| GET | `/api/stats` | Aggregate statistics |
| POST | `/api/sparql/execute` | Run a SPARQL query |
| GET | `/api/sparql/examples` | Example queries |

Interactive docs are served at `http://localhost:8000/docs`.

## Getting started

Requirements: **Python 3.11 – 3.13** and **Node.js 18+**.

```bash
git clone https://github.com/yassine1mac/cv-recruitment-semantic-platform.git
cd cv-recruitment-semantic-platform
```

**Backend** (terminal 1)

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload       # http://localhost:8000
```

**Frontend** (terminal 2)

```bash
cd frontend
npm install
npm run dev                         # http://localhost:5173
```

The ontology path and namespace can be overridden with `ONTOLOGY_FILE` and `CV_NAMESPACE` (see `backend/app/config.py`).

## Project structure

```
backend/
  app/
    main.py               FastAPI app and CORS
    config.py             ontology path and namespace
    routes/candidates.py  REST and SPARQL endpoints
    services/rdf_service.py  RDFLib graph loading and queries
    models/schemas.py     Pydantic models
  cv_ontology.ttl         the OWL ontology (sample data included)
frontend/
  src/App.jsx             search, filters, candidate cards
  src/SPARQLEditor.jsx    SPARQL editor
  src/Visualizations.jsx  charts
```

## Limitations

- The data set is small and fictional; it demonstrates the modelling, not ranking quality at scale.
- Matching uses explicit rules and SPARQL patterns; there is no learned ranking or OWL reasoner in the loop.
- CORS is open (`*`) and the SPARQL endpoint accepts arbitrary read queries: fine for a local demo, not for a public deployment.

## Authors

Built as a team project at ENSA Tétouan, including [Yassine Chmirrou](https://github.com/yassine1mac).
