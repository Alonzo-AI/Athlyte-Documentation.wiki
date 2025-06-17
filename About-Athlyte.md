# Documentation Board

Dump all docx ideas here

- add a video sample of each project to project docx.
- add vid sample of all pipelines
- all the documentation till date is needed to be updated in a website

## 🧾 SECTION 1: Company Overview

### 1. **About Athlytic (Landing Page)**

Include:

- A brief history and mission statement of Athlytic.
- The core value proposition of the company.
- Key achievements or milestones.
- Links to key sections (like projects, stakeholders, contact).
- A visual or infographic if available.

---

### 2. **AIMS & Goals**

Include:

- Long-term vision and short-term goals.
- Strategic objectives (e.g., “Enable NCAA data transparency”).
- Key metrics for success (e.g., data accuracy %, user engagement).
- Target audience (teams, athletes, colleges, scouts, etc.).

---

### 3. **Intro to AM Sports**

Split by sport:

- 🏈 **Football**: Explain how Athlytic handles football data (types of data, collection methods, usage).
- 🏀 **Basketball**: Same for basketball. Mention any unique metrics or analytics specific to the sport.

Also include:

- What is AM Sports? (Assuming "Athlytic Metrics" or similar)
- Scope of each sport (college level, pro level, etc.)

---

### 4. **Stakeholders & Ecosystem**

Include an ecosystem diagram and describe roles:

- **Athlyte**: The athlete using or contributing to the platform.
- **Alonzo**: Your company.
- **NCAA**: Governing body of collegiate sports.
- **College**: Partner institutions.
- **MMR, SIDs**: Data roles (e.g., statisticians, media relations).
- **NIL**: Name, Image, Likeness deals.
- **Fans, Players, Coaches**: End users and contributors.

---

## 🗺️ SECTION 2: Projects

### 1. **Projects Map with Barry Intro (Projects Overview)**

Include:

- Visual map or table of all ongoing/completed projects.
- Short intro from Barry (maybe a quote or paragraph if available).
- Objectives of each project.
- Tech stacks used.

---

### 2. **Data**

Include:

- Overview of data pipeline and architecture.
- Breakdown into:
    - **Raw Data**: Describe sources (e.g., stat crew feeds, third-party APIs).
    - **Rebuild**: ETL processes, cleaning, normalization.
    - **Post Game**: How data is updated after games (e.g., verification, enrichments).
- Data storage and query mechanisms (PostgreSQL, Mongo, etc.).
- Tools used (e.g., Label Studio, Airflow).

---

### 3. **Scan**

Include:

- Scanning processes: Are these integrity checks? Video-to-data scanning? OCR?
- Tools and algorithms involved.
- Example workflows or before/after scans.

---

### 4. **Retest**

Include:

- Retesting policies.
- QA pipelines for verifying fixes.
- Who performs retests and when (CI/CD or post-release?).

---

## ✅ Bonus: Suggestions for Excellent Project Docs on GitHub

Here are some standout examples of well-documented GitHub projects:

| Project | Why It’s Great | Link |
| --- | --- | --- |
| **DVC (Data Version Control)** | Excellent mix of technical and user-level docs. Clean separation of concepts, guides, and API references. | [https://github.com/iterative/dvc](https://github.com/iterative/dvc) |
| **Supabase** | Has a clear structure: "Getting Started", "Architecture", "Examples", etc. Great diagrams and live examples. | [https://github.com/supabase/supabase](https://github.com/supabase/supabase) |
| **Airbyte** | Their `docs/` folder has tutorials, architecture, and dev guides in markdown, all organized by audience. | [https://github.com/airbytehq/airbyte](https://github.com/airbytehq/airbyte) |
| **Posthog** | Combines product, engineering, and deployment documentation well. Uses open-source-friendly formatting. | [https://github.com/PostHog/posthog](https://github.com/PostHog/posthog) |
| **MLflow** | Contains in-depth deployment and usage instructions; very clear function-level explanation for technical users. | [https://github.com/mlflow/mlflow](https://github.com/mlflow/mlflow) |