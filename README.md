# Smart Fibre TT

Plateforme full-stack de gestion d'incidents fibre optique avec 4 roles metier:
SUPER_ADMIN, ADMIN, TECHNICIEN, CLIENT.

## Documentation du projet

- README general: ce fichier
- Frontend: [frontend/README.md](frontend/README.md)
- Backend API: [backend/README.md](backend/README.md)
- Module IA: [backend/ai/README.md](backend/ai/README.md)
- Matrice des permissions: [backend/docs/matrice-permissions.md](backend/docs/matrice-permissions.md)

## Architecture

Le projet est separe en deux applications et un module IA:

```
.
├── backend/   # API REST Express + MongoDB (+ module IA Python)
└── frontend/  # Application React (Vite)
```

## Roles et actions principales

- SUPER_ADMIN: gestion des admins/utilisateurs, supervision globale, dashboards.
- ADMIN: gestion des techniciens, assignation des tickets, suivi performance, export PDF.
- TECHNICIEN: traitement des tickets assignes, historique SN.
- CLIENT: creation et suivi des tickets, profil.

## Fonctionnalites principales

- Authentification JWT via cookies httpOnly + refresh
- Verification CSRF (double submit cookie)
- Gestion complete du cycle de ticket: OUVERT -> EN_COURS -> CLOTURE
- Attribution automatique d'un admin selon la zone geographique
- Gestion des techniciens (presence, categorie UGS/ULS, capacite)
- IA: prediction du temps de reponse, score et priorite
- Dashboards admin/superadmin (KPI, charts, tables performance)
- Export PDF complet des dashboards
- Profil utilisateur et photo
- Notifications email (verification compte, reset mot de passe, cloture ticket)

## Stack technique

### Backend

- Node.js + Express 5
- MongoDB + Mongoose
- Python 3 (module IA)
- JWT + bcryptjs
- Helmet, CORS, CSRF, Rate limit, mongo sanitize
- Nodemailer

### Frontend

- React + Vite + TypeScript
- React Router (multi-roles)
- Recharts, Leaflet
- Radix UI, MUI, Tailwind CSS
- html2canvas + jsPDF (export PDF)

## Demarrage rapide

Option A - Lancement simultane backend + frontend

```bash
npm install
npm run dev
```

Cette commande se lance a la racine du projet et demarre les deux services via concurrently.

Option B - Lancement separe

1. Lancer le backend

```bash
cd backend
npm install
npm run dev
```

2. Lancer le frontend

```bash
cd frontend
npm install
npm run dev
```

3. Verifier l'API

- Test backend: GET http://localhost:5000/api/test
- Frontend Vite: http://localhost:5173

## Scripts workspace

- npm run dev : lance backend + frontend
- npm run dev:backend : lance uniquement le backend
- npm run dev:frontend : lance uniquement le frontend

## Variables d'environnement

- Backend: voir [backend/README.md](backend/README.md)
- Frontend: voir [frontend/README.md](frontend/README.md)

## Notes

- Le frontend utilise des URLs relatives vers /api par defaut.
- Une URL backend explicite peut etre configuree via VITE_API_BASE_URL cote frontend.











