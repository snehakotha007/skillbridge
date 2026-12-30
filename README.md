# SkillBridge
### Bridge Your Skills. Build Your Future.

**HackNova 2026** — Personalised Learning & Career Guidance Platform built with React, Vite, Recharts, Lucide Icons, and a transparent, deterministic prerequisite-aware recommendation engine.

---

## 1. Project Overview

Students exploring technology careers face an overwhelming number of courses and tutorials, yet rarely know **which specific skills they already meet, which gaps matter most, and what order to learn them in**.

**SkillBridge** solves this through an end-to-end personalised workflow:

> **Student Profile → Career Selection → Skill Assessment → Skill Gap Analysis → Personalised Roadmap → Learning Resources → Progress Tracking**

Every chart, percentage, skipped topic, revision sprint, and recommended next step is computed live from the student's actual self-assessment—never hardcoded demo numbers.

---

## 2. Problem Statement

- Students do not have a clear, role-specific skill checklist for careers like Software Developer, Web Developer, Data Analyst, AI/ML Engineer, or Cybersecurity Analyst.
- Generic learning playlists force beginners and intermediate students down the exact same path, wasting hours on mastered concepts.
- Studying advanced topics before prerequisites leads to confusion and unfinished projects.

---

## 3. Proposed Solution & Key Features

- **Modern SaaS Experience**: Deep navy blue sidebar, clean white & light lavender workspace, blue-to-purple gradient accents, responsive mobile drawer, and print-ready PDF roadmap view.
- **Student Profile & Onboarding**: Captures name, college (optional), degree/branch, academic year, known languages, technical skills, overall proficiency, learning style, and target career. Fully editable and persisted in `localStorage`.
- **5 Distinct Career Tracks**:
  1. **Software Developer** (7 phases, 12 weighted skills)
  2. **Web Developer** (7 phases, 11 weighted skills)
  3. **Data Analyst** (7 phases, 10 weighted skills)
  4. **AI/ML Engineer** (7 phases, 10 weighted skills)
  5. **Cybersecurity Analyst** (7 phases, 10 weighted skills)
- **Interactive Skill Assessment**: Segmented 4-level rating (`Never Learned`, `Beginner`, `Intermediate`, `Advanced`) with search, category tabs, bulk helpers, prerequisite hints, and a live coverage preview bar.
- **Transparent Skill Gap Analysis**: Exact formula breakdown, Recharts comparison bar chart, category radar chart, Strong/Improve/Missing classification, and Priority Learning Queue showing how many downstream skills each gap unlocks.
- **Prerequisite-Aware Personalised Roadmap**: Interactive expandable 7-phase timeline built with **Kahn's topological sort**. Every topic displays all 9 required elements (name, why needed, what to learn, prerequisites, practical exercise, mini-project, resources, estimated hours, completion status).
- **Curated Trusted Resources**: Canonical links to official documentation, MDN Web Docs, freeCodeCamp, W3Schools, GeeksforGeeks, OWASP, PortSwigger, NIST, and CISA—filterable by platform and gap status.
- **Progress Tracker & Export**: Completed/pending counters, phase-wise bar chart, progress history trend chart, unlockable milestones, assessment editing, roadmap regeneration, reset confirmation modal, **Print/PDF**, and **Markdown export**.
- **Built-In Demo Personas**: Switch instantly between Scenario A (Beginner), Scenario B (Intermediate), and Scenario C (Advanced) via the topbar **Demo Profiles** menu during live judging.

---

## 4. Technology Stack

- **Frontend**: React 18, JavaScript (ES Modules), HTML5, Modern CSS (custom properties, CSS Grid/Flexbox, `@media print`)
- **Build Tool**: Vite 6
- **Data Visualizations**: Recharts (Donut, Radar, Horizontal Bar, Phase Bar, Progress History Area)
- **Icons**: Lucide React
- **Persistence**: Versioned browser `localStorage` (`skillbridge_state_v1`)
- **Testing**: Automated Node.js verification script (`tests/verifyEngine.mjs`)

---

## 5. System Architecture

```text
skillBadge/
├── index.html
├── package.json
├── vite.config.js
├── README.md
├── DEMO_GUIDE.md
├── tests/
│   └── verifyEngine.mjs              # Automated tests for Scenarios A/B/C & all 5 careers
└── src/
    ├── main.jsx
    ├── App.jsx                       # Central state, persistence & routing shell
    ├── styles/
    │   ├── tokens.css                # Brand palette, gradients, shadows, spacing
    │   ├── global.css                # Buttons, badges, cards, forms, modals, toasts
    │   ├── layout.css                # Navy sidebar, topbar, responsive drawer, print CSS
    │   ├── landing.css               # Marketing landing page styles
    │   └── pages.css                 # Assessment, roadmap timeline, dashboard styles
    ├── data/
    │   ├── resources.js              # Curated canonical resource catalog
    │   ├── careers.js                # Career index & onboarding option lists
    │   ├── demoProfiles.js           # Scenarios A, B, C test personas
    │   └── careers/
    │       ├── softwareDeveloper.js
    │       ├── webDeveloper.js
    │       ├── dataAnalyst.js
    │       ├── aiMlEngineer.js
    │       └── cybersecurityAnalyst.js
    ├── engine/
    │   ├── skillGapEngine.js         # Weighted coverage, gap classification & priority score
    │   ├── roadmapEngine.js          # Topological sort, skipping, revision & milestone logic
    │   └── aiEnhancer.js             # Transparent rule-based summary + optional AI proxy hook
    ├── utils/
    │   ├── storage.js                # Safe localStorage wrapper & history snapshots
    │   ├── validation.js             # Onboarding & assessment validation
    │   └── exportRoadmap.js          # Markdown export & print helper
    ├── components/
    │   ├── BrandLogo.jsx
    │   ├── CareerIcon.jsx
    │   ├── Charts.jsx
    │   ├── EmptyState.jsx
    │   ├── Modal.jsx
    │   ├── Sidebar.jsx
    │   ├── SkillBadge.jsx
    │   ├── StatCard.jsx
    │   └── Topbar.jsx
    └── pages/
        ├── LandingPage.jsx
        ├── OnboardingPage.jsx
        ├── AssessmentPage.jsx
        ├── DashboardPage.jsx
        ├── SkillGapPage.jsx
        ├── RoadmapPage.jsx
        ├── ResourcesPage.jsx
        └── ProgressPage.jsx
```

---

## 6. Skill-Gap Algorithm (Transparent & Deterministic)

Each career defines weighted skills (`weight` from `1` to `5`) and a recommended `targetLevel` (`2 = Intermediate`, `3 = Advanced`). Students rate each skill from `0` to `3`:

- `0` = Never Learned
- `1` = Beginner
- `2` = Intermediate
- `3` = Advanced

For every required skill $i$:

$$
\text{ratio}_i = \min\left(\frac{\text{currentLevel}_i}{\text{targetLevel}_i},\; 1\right)
$$

$$
\text{Coverage \%} = \text{round}\left(\frac{\sum_i \text{weight}_i \times \text{ratio}_i}{\sum_i \text{weight}_i} \times 100\right), \quad \text{Gap \%} = 100 - \text{Coverage \%}
$$

**Classification:**
- **Strong Skill**: `currentLevel >= targetLevel`
- **Skill to Improve**: `0 < currentLevel < targetLevel`
- **Missing Skill**: `currentLevel === 0`

**Priority Score** orders what to learn first by gap weight, downstream skills unlocked (`unlockCount`), and foundation bonus.

---

## 7. Roadmap Generation Logic

1. **Topological Ordering**: Applies Kahn's algorithm over `prerequisiteTopicIds` with phase order as a tie-breaker so advanced topics **never** appear before prerequisites.
2. **Adaptive Topic Modes**:
   - **Mastered (`currentLevel >= targetLevel`)**: Skipped from remaining effort, `adjustedHours = 0`, counted in `savedHours`.
   - **Revision (`0 < currentLevel < targetLevel`)**: Injected with a targeted `revisionTask` and `adjustedHours = round(baseHours * 0.5)`.
   - **Learn (`currentLevel === 0`)**: Full learning checklist, practical exercise, mini-project, and estimated hours.
3. **Learning Style Adaptation**: Sorts curated resources inside each topic to prioritize the student's chosen style (`Hands-on Projects`, `Visual`, `Reading & Docs`, or `Mixed`).

---

## 8. Recommendation Mechanism Transparency (Rule-Based vs Optional AI)

SkillBridge operates **100% locally with zero paid API dependency** using a deterministic, rule-based recommendation engine. We intentionally **do not** misrepresent rule-based recommendations as a trained LLM.

The modular `src/engine/aiEnhancer.js` file provides a clean hook: if you deploy a secure backend proxy endpoint via `VITE_AI_ENHANCE_ENDPOINT`, narrative coaching summaries can be enhanced server-side **without ever exposing API keys in frontend code**.

---

## 9. How to Run & Test

```bash
# 1. Install dependencies
npm install

# 2. Run automated engine & scenario verification tests
npm run test:engine

# 3. Start local development server
npm run dev

# 4. Build production bundle
npm run build
```

---

## 10. Future Enhancements

- Optional backend authentication & cloud sync (PostgreSQL / Supabase) for cross-device history.
- Quiz-based diagnostic checks to validate self-rated skill proficiency automatically.
- Institution-configured server-side AI proxy for natural-language mock interview feedback and custom mini-project prompts.
- Shareable read-only portfolio roadmap links for college mentors and placement cells.
