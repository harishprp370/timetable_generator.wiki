# 🏗 System Architecture

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐
│   React Frontend│ ─────────────→  │  Django Backend │
│   (Port 5173)   │                 │   (Port 8000)   │
│                 │ ←─────────────── │                 │
├─────────────────┤                 ├─────────────────┤
│ • SetupWizard   │                 │ • Authentication│
│ • Dashboard     │                 │ • Views/APIs    │
│ • TimetableView │                 │ • Models        │
│ • TimetableList │                 │ • CSP Algorithm │
└─────────────────┘                 └─────────────────┘
                                             │
                                             │
                                    ┌─────────────────┐
                                    │  PostgreSQL DB  │
                                    │   (Port 5432)   │
                                    │                 │
                                    │ • User Data     │
                                    │ • Institution   │
                                    │ • Timetables    │
                                    └─────────────────┘
```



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
