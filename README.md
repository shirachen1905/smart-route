# SmartRoute

SmartRoute is a web and mobile management system for contract transport companies that carry children to special-education and welfare programs, and employees to factories. It brings the fleet, staff, passengers, lines, daily operation and route planning into one place, and uses optimization and machine learning to plan assignments and routes and to predict delays.

Final degree project. Supervisor: Igor Rochlin.

**Status:** specification stage (December 2026). Implementation starts after the specification is approved.

## Team

Shira Chen, Rotem Diamond, Roni Yakobi, Noa Yakobson, Daniel Ossi

## Users and parts of the system

| Part | Users | Technology |
| --- | --- | --- |
| Manager website | Managers and dispatchers | React, TypeScript, Leaflet |
| Driver and escort app | Drivers and escorts | Progressive web app (PWA) |
| Parent page | Parents, no login (personal link from an SMS) | React |
| Application server | All clients | NestJS, REST, JWT, Socket.IO |
| Database | Server | PostgreSQL with PostGIS |
| AI service | Server | Python, FastAPI, OR-Tools, scikit-learn, XGBoost or LightGBM, OSRM |

## Repository structure

```
smartroute/
├── docs/               Specification, presentation, mockups, design system
├── client-web/         Manager website
├── client-app/         Driver, escort and parent pages (PWA)
├── server/             Application server (NestJS)
├── ai-service/         Optimization and prediction (Python, FastAPI)
├── data/               Synthetic data generator and scenarios
├── infra/              Docker files and deployment settings
└── .github/workflows/  CI pipelines
```

The folders other than `docs/` are created when implementation starts.

## Documents

- Specification document: see `docs/`
- Mockups and design system: see `docs/`

## Getting started

Setup instructions will be added when implementation starts.

## Working agreement

- The `main` branch is protected. Work happens in feature branches.
- Every change goes through a pull request, reviewed by another team member.
- Automatic tests run on every commit.
- Tasks, owners and status are kept on the team task board.
