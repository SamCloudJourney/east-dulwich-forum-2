# East Dulwich Forum 2.0

This is a monorepo for the **East Dulwich Forum 2.0** application. The goal of this project is to build a modern, hyper‑local community forum for the East Dulwich and Peckham areas (SE22/SE15). The stack comprises a FastAPI backend and a Next.js (App Router) frontend with Tailwind CSS and shadcn/ui.

## Structure

```txt
.
├── backend       # FastAPI service with SQLModel and JWT auth
├── frontend      # Next.js 14 App Router frontend
├── .github
│   └── workflows # Continuous integration pipelines
└── docker-compose.yml
```

*The code in this repository is an MVP skeleton to get you started. Feel free to extend the models and endpoints as needed.*
