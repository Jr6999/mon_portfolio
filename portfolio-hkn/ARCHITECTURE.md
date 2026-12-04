# PLAN D'ARCHITECTURE TECHNIQUE — PORTFOLIO HKN
## Version 1.1.5 — Document de référence Phase 2B
**Statut :** En attente de validation humaine — non validée
**Date :** 4 décembre 2026
**Propriétaire :** Jérémie HOUANKAN — HKN
**Dépôt :** https://github.com/Jr6999/mon_portfolio

---

## 1. DÉCISIONS TECHNIQUES CONFIRMÉES

| Décision | Valeur | Statut |
|----------|--------|--------|
| Framework | Next.js 16.5.0 — App Router | Confirmé |
| Langage | TypeScript 5.9.3 strict | Confirmé |
| Styles | Tailwind CSS 4.3.3 | Confirmé |
| Rendu | Server Components par défaut | Confirmé |
| Thème | next-themes + class strategy | Confirmé |
| Formulaire | React Hook Form + Zod + Formspree | Confirmé |
| Carte | Leaflet + React-Leaflet + OpenStreetMap | Confirmé |
| Coordonnées carte | Lat. 6.37, Lon. 2.42 — Cotonou, Bénin | Autorisé |
| Hébergement | Vercel | Confirmé |
| Blog | Page "À venir" — MDX reporté Phase 3 | Confirmé |
| PWA | Reportée Phase 3 | Confirmé |
| Redux / Zustand | Non justifié — exclus | Confirmé |
| Langue | Français — décision définitive | Confirmé |

---

## 2. ARBORESCENCE CIBLE

```
portfolio-hkn/
├── src/
│   ├── app/
│   │   ├── layout.tsx                   # Layout racine (lang="fr", ThemeProvider)
│   │   ├── page.tsx                     # /
│   │   ├── a-propos/page.tsx            # /a-propos
│   │   ├── projets/
│   │   │   ├── page.tsx                 # /projets
│   │   │   └── [slug]/page.tsx          # /projets/[slug]
│   │   ├── services/page.tsx            # /services
│   │   ├── blog/page.tsx                # /blog — "En préparation"
│   │   ├── contact/page.tsx             # /contact
│   │   ├── confidentialite/page.tsx     # /confidentialite
│   │   ├── not-found.tsx
│   │   ├── error.tsx                    # 'use client' — boundary de segment
│   │   ├── global-error.tsx             # 'use client' — boundary root layout
│   │   ├── sitemap.ts
│   │   ├── robots.ts
│   │   ├── favicon.ico
│   │   └── globals.css
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.tsx               # Server Component
│   │   │   ├── MobileMenuToggle.tsx     # 'use client'
│   │   │   ├── Footer.tsx               # Server Component
│   │   │   └── ThemeToggle.tsx          # 'use client'
│   │   ├── sections/
│   │   │   ├── HeroSection.tsx
│   │   │   ├── ProjectsSection.tsx
│   │   │   ├── SkillsSection.tsx
│   │   │   ├── ServicesSection.tsx
│   │   │   ├── AchievementsSection.tsx
│   │   │   └── ContactSection.tsx
│   │   └── ui/
│   │       ├── ProjectCard.tsx
│   │       ├── SkillTag.tsx
│   │       ├── SectionTitle.tsx
│   │       ├── ContactButton.tsx
│   │       ├── BlogCard.tsx
│   │       ├── StatusBadge.tsx
│   │       ├── ContactForm.tsx          # 'use client'
│   │       ├── MapLoader.tsx            # 'use client'
│   │       └── MapInner.tsx             # 'use client'
│   ├── data/
│   │   ├── projects.ts
│   │   ├── skills.ts
│   │   ├── services.ts
│   │   ├── achievements.ts
│   │   ├── education.ts
│   │   └── navigation.ts
│   ├── lib/
│   │   ├── metadata.ts
│   │   └── utils.ts
│   └── types/
│       ├── project.ts
│       ├── skill.ts
│       ├── service.ts
│       ├── achievement.ts
│       ├── education.ts
│       └── blog.ts
├── public/
│   ├── cv/CV_Houankan.pdf
│   ├── images/
│   │   ├── projects/
│   │   ├── profile/
│   │   └── og-default.webp
│   └── icons/
├── content/blog/
├── postcss.config.mjs                   # Requis par Tailwind CSS 4
├── .env.example
├── .env.local                           # Non commitée
├── AGENTS.md
├── ARCHITECTURE.md                      # Ce fichier
├── README.md
├── next.config.ts
├── tsconfig.json
├── eslint.config.mjs
├── package.json
└── .gitignore
```

---

## 3. COMPOSANTS — RÈGLE 'use client'

| Composant | Type | Raison |
|-----------|------|--------|
| Navbar.tsx | Server | Markup statique |
| MobileMenuToggle.tsx | Client | useState |
| Footer.tsx | Server | Markup statique |
| ThemeToggle.tsx | Client | useTheme() + état mounted |
| ContactForm.tsx | Client | react-hook-form + fetch Formspree |
| MapLoader.tsx | Client | Import dynamique ssr: false |
| MapInner.tsx | Client | Leaflet nécessite le DOM |
| error.tsx | Client | Convention Next.js — boundary de segment |
| global-error.tsx | Client | Convention Next.js — boundary root layout |
| Toutes les *Section.tsx | Server | Contenu statique |
| Tous les composants UI | Server | Affichage pur |

---

## 4. TYPES TYPESCRIPT

### src/types/project.ts
```typescript
export type ProjectType = 'personnel' | 'organisation' | 'formation' | 'concept'
export type ProjectStatus = 'en-cours' | 'ui-seulement' | 'concept'

export interface ProjectStack {
  name: string
  category: 'mobile' | 'frontend' | 'backend' | 'infra' | 'outil'
}

export interface Project {
  slug: string
  title: string
  type: ProjectType
  status: ProjectStatus
  shortDescription: string
  fullDescription: string
  stack: ProjectStack[]
  features: string[]
  githubUrl?: string
  demoUrl?: string
  imageUrl?: string
  featured: boolean
  order: number
  aiNote?: string
  trainingNote?: string
}
```

### src/types/skill.ts
```typescript
export type SkillCategory = 'mobile' | 'web-frontend' | 'backend' | 'infra' | 'outil'
export type SkillLevel = 'actif' | 'familier' | 'exploration'

export interface Skill {
  name: string
  category: SkillCategory
  level: SkillLevel
}
```

### src/types/education.ts
```typescript
export type EducationStatus = 'en-cours' | 'terminé'

export interface Education {
  institution: string
  description: string
  period: string
  status: EducationStatus
  progression?: string
  skills: string[]
  note?: string
}
```

### src/types/achievement.ts
```typescript
export interface Achievement {
  id: string
  title: string
  description: string
  evidenceType: 'code' | 'formation' | 'projet'
  evidenceUrl?: string
  year?: number
}
```

### src/types/service.ts
```typescript
export interface Service {
  id: string
  title: string
  description: string
  evidenceProject: string
  scope: string
  isPlanned?: boolean
}
```

---

## 5. DONNÉES PROJETS — STATUTS CONFIRMÉS

| Projet | type | status | GitHub | Démo |
|--------|------|--------|--------|------|
| Paroisse Platform | organisation | en-cours | Public confirmé | À confirmer |
| COMCHILL | personnel | en-cours | À confirmer | — |
| MediCare UI | formation | ui-seulement | À confirmer | — |
| HKN Shop | concept | concept | — | — |

**Paroisse Platform :** 19 routes, 14 modules API, CI/CD, Docker, PWA — vérifiés. Déploiement public non confirmé.
**COMCHILL :** onglet IA = interface uniquement. Intégration API IA non développée — vision future.
**HKN Shop :** concept non développé.

---

## 6. DONNÉES FORMATION — STATUTS CONFIRMÉS

| Institution | Statut | Progression | Note |
|-------------|--------|-------------|------|
| IMEN Bénin | en-cours | ~70 % | Formation en cours — aucun diplôme obtenu ni en attente |
| UTC-Service | terminé | — | Formation HTML/CSS achevée — pas une expérience professionnelle |

---

## 7. STRATÉGIE DE THÈME DARK/LIGHT

Package : next-themes (côté client uniquement).

**Tailwind CSS 4 — directive obligatoire dans globals.css :**
```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

Sans @custom-variant dark, les classes dark: n'ont aucun effet en Tailwind CSS 4.

**postcss.config.mjs requis :**
```javascript
const config = {
  plugins: { "@tailwindcss/postcss": {} },
};
export default config;
```

**layout.tsx cible :**
```tsx
<html lang="fr" suppressHydrationWarning>
  <body>
    <ThemeProvider attribute="class" defaultTheme="system" enableSystem disableTransitionOnChange>
      {children}
    </ThemeProvider>
  </body>
</html>
```

---

## 8. STRATÉGIE SEO

### URL de base par environnement
```typescript
function getBaseUrl(): string {
  if (process.env.NEXT_PUBLIC_BASE_URL) return process.env.NEXT_PUBLIC_BASE_URL
  if (process.env.VERCEL_ENV === 'production' && process.env.VERCEL_PROJECT_PRODUCTION_URL)
    return `https://${process.env.VERCEL_PROJECT_PRODUCTION_URL}`
  if (process.env.VERCEL_ENV === 'preview' && process.env.VERCEL_PROJECT_PRODUCTION_URL)
    return `https://${process.env.VERCEL_PROJECT_PRODUCTION_URL}`
  if (process.env.NODE_ENV === 'development') return 'http://localhost:3000'
  throw new Error('URL de production introuvable. Définir NEXT_PUBLIC_BASE_URL.')
}
```

### Règles canoniques
| Environnement | Canonical | robots |
|---------------|-----------|--------|
| Development | http://localhost:3000/{path} | Non indexable |
| Preview | URL de production stable | noindex, nofollow |
| Production | URL de production | index, follow |

### Variables d'environnement Vercel
Activer dans Project Settings → Environment Variables → "Enable access to System Environment Variables".

| Variable | Type | Usage |
|----------|------|-------|
| NEXT_PUBLIC_BASE_URL | Manuelle | URL publique du site |
| NEXT_PUBLIC_FORMSPREE_ID | Manuelle | ID formulaire Formspree |
| VERCEL_ENV | Système | production / preview / development |
| VERCEL_PROJECT_PRODUCTION_URL | Système | URL stable du projet |

---

## 9. CARTE OPENSTREETMAP

**Coordonnées autorisées :** Lat. 6.37, Lon. 2.42 — Cotonou, Bénin
**Libellé :** "Jérémie HOUANKAN — Cotonou, Bénin"

**Architecture :**
- app/contact/page.tsx (Server Component) — lien de secours rendu côté serveur
- MapLoader.tsx (Client Component) — import dynamique ssr: false
- MapInner.tsx (Client Component) — composant Leaflet réel

**Points techniques :**
- Hauteur explicite obligatoire sur le conteneur (h-64)
- Correctif icône marqueur Leaflet requis (L.Icon.Default)
- Attribution OSM obligatoire : © OpenStreetMap contributors
- Referrer-Policy: strict-origin-when-cross-origin (ne pas utiliser no-referrer)
- Source tuiles : https://tile.openstreetmap.org/{z}/{x}/{y}.png

---

## 10. FORMULAIRE DE CONTACT

```typescript
export const contactSchema = z.object({
  firstName: z.string().min(2).max(50),
  lastName:  z.string().min(2).max(50),
  email:     z.string().email('Adresse e-mail invalide'),
  subject:   z.string().min(3).max(100),
  message:   z.string().min(10).max(2000),
})

type FormState = 'idle' | 'loading' | 'success' | 'error'
```

**Environnements Formspree :**
- Development / Preview → formulaire de test
- Production → formulaire réel

---

## 11. GESTION DES ERREURS

### error.tsx — boundary de segment (facultatif, recommandé)
```typescript
'use client'
export default function Error({ error, retry }: { error: unknown; retry: () => void }) {
  return (
    <main>
      <h2>Une erreur est survenue</h2>
      <button onClick={() => retry()}>Réessayer</button>
    </main>
  )
}
```

### global-error.tsx — boundary root layout (doit définir html et body)
```typescript
'use client'
export default function GlobalError({ error, retry }: { error: unknown; retry: () => void }) {
  return (
    <html lang="fr">
      <body>
        <h2>Une erreur critique est survenue</h2>
        <button onClick={() => retry()}>Réessayer</button>
      </body>
    </html>
  )
}
```

**Notes :**
- retry() est la prop stable depuis Next.js 16.3
- error typé unknown — vérifier avec instanceof Error avant d'accéder à ses propriétés
- global-error.tsx ne peut pas utiliser les styles du layout racine

---

## 12. DÉPLOIEMENT VERCEL

### Configuration obligatoire avant le premier déploiement
1. Désactiver "Auto-assign Custom Production Domains" : Project Settings → Environments → Production → Branch Tracking
2. Activer les System Environment Variables
3. Définir NEXT_PUBLIC_BASE_URL et NEXT_PUBLIC_FORMSPREE_ID pour les trois environnements

### États de déploiement
| État | Description |
|------|-------------|
| Staged | Merge vers main effectué — pas encore servi au public |
| Promoted | Promu manuellement depuis Staged |
| Current | Actuellement servi aux visiteurs |

### Forfait Vercel — décision requise
Le forfait Hobby est réservé à un usage personnel non commercial.
Ce portfolio présentant des services freelance, le forfait Pro ($20/mois) est probablement requis.
Décision à prendre par Jérémie avant le premier déploiement en production.

---

## 13. POLITIQUE GIT

| Opération | Autorisation préalable |
|-----------|----------------------|
| Commit local | Non — après vérifications dans le périmètre défini |
| Push (toute branche) | Oui — explicite |
| Merge vers main | Oui — explicite, distincte du push |
| Promotion en production | Oui — explicite, distincte du merge |

---

## 14. PLAN DE DÉVELOPPEMENT

| Étape | Contenu | Statut |
|-------|---------|--------|
| 1 — Scaffolding | Initialisation Next.js, configuration de base | Terminé |
| 2 — Infrastructure | next-themes, globals.css, layout, Navbar, Footer, ThemeToggle | À démarrer |
| 3 — Types et données | src/types/, src/data/, src/lib/ | Planifié |
| 4 — Composants UI | ProjectCard, SkillTag, SectionTitle, etc. | Planifié |
| 5 — Pages | Toutes les pages (en français) | Planifié |
| 6 — Formulaire et carte | ContactForm, MapLoader, MapInner | Planifié |
| 7 — SEO | sitemap, robots, generateMetadata, en-têtes sécurité | Planifié |
| 8 — Validation | Tests, Lighthouse, accessibilité WCAG 2.2 | Planifié |
| 9 — Déploiement | Vercel, variables, staged, promote | Planifié |

---

## 15. ÉLÉMENTS MANQUANTS — À FOURNIR PAR JÉRÉMIE

| Élément | Impact |
|---------|--------|
| URL de production (domaine) | SEO, Open Graph, sitemap |
| Photo professionnelle | Crédibilité — fort impact |
| Image Open Graph (og-default.webp) | Partages sociaux |
| Favicon et icônes | Identification visuelle |
| Images des projets (WebP) | Cards visuelles |
| URL GitHub public COMCHILL | Bouton GitHub |
| URL démo Paroisse Platform | Bouton démo |
| ID Formspree (test + production) | Formulaire fonctionnel |
| Décision forfait Vercel | Conformité CGU |

---

## 16. RÉFÉRENCES OFFICIELLES

| Source | URL |
|--------|-----|
| Next.js 16 — error.js | https://nextjs.org/docs/app/api-reference/file-conventions/error |
| Tailwind CSS 4 + Next.js | https://tailwindcss.com/docs/installation/framework-guides/nextjs |
| Vercel — Promoting deployments | https://vercel.com/docs/deployments/promoting-a-deployment |
| Vercel — System env vars | https://vercel.com/docs/environment-variables/system-environment-variables |
| Vercel — Hobby plan | https://vercel.com/docs/plans/hobby |
| Vercel — Deployment Protection | https://vercel.com/docs/deployment-protection |
| React-Leaflet — Installation | https://react-leaflet.js.org/docs/start-installation/ |
| OpenStreetMap — Tile policy | https://operations.osmfoundation.org/policies/tiles/ |
| WCAG 2.2 | https://www.w3.org/WAI/standards-guidelines/wcag/ |
