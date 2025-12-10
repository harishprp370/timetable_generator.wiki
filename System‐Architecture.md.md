# 🏗 System Architecture

┌──────────────┐ POST/GET ┌──────────────┐
│ React (UI) │ ⇄ REST API ⇄ │ Django API │
│ Vite+TS │ │ CSP Engine │
└───────┬──────┘ └──────┬──────┘
│ │
▼ ▼
Browser Local PostgreSQL DB


---

### Tech Stack Overview

| Layer | Technology |
|------|------------|
| Frontend | React, TypeScript, Vite, Tailwind |
| Backend | Django + Django REST Framework |
| Algorithm Engine | Constraint Satisfaction (python-constraint) |
| Database | PostgreSQL |
| Auth | JWT Tokens |
| Deployment | Render (Backend + DB + Frontend) |

---

### Major Components
- **Interactive Setup Wizard**
- **Token Authentication**
- **Optimized Room & Faculty Allocation**
- **Reusable Infrastructure Data**
