your design system's components, tokens, variables and components.
# Frontend Guidelines

Ce fichier guide les contributions front-end.

## Principes generaux

- Respecter l'architecture existante (routes, pages par role, composants partages).
- Preferer des composants reutilisables avant d'ajouter de nouveaux patterns.
- Limiter la logique metier dans les composants UI.

## Structure a suivre

- Pages: src/app/pages/<role>/*
- Layouts: src/app/components/DashboardLayout.tsx
- UI partages: src/app/components
- API: src/app/utils/httpApi.ts, profileApi.ts
- Styles: src/styles (theme.css, index.css, tailwind.css)

## API et securite

- Utiliser apiRequest pour toutes les requetes backend.
- Recuperer le token CSRF via GET /api/csrf-token avant POST/PUT/DELETE.
- L'auth passe par cookies httpOnly, eviter de stocker des tokens cote client.

## UI/UX

- Dashboards: reutiliser DashboardPanel, KpiCard, StatusBadge.
- Charts: Recharts uniquement, garder les couleurs et labels coherents.
- Cartographie: Leaflet + react-leaflet.
- Forms: react-hook-form pour la validation.

## Donnees et dates

- Utiliser date-fns pour les calculs de dates.
- Centraliser les types dans src/app/types et les mappers dans src/app/utils/backendMappers.ts.

## Export PDF

- Utiliser html2canvas + jsPDF sur le conteneur principal.
- Eviter les elements masques dans la zone capture.