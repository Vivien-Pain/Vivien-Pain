<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=wave&color=6e162b&height=165&section=header&text=Vivien%20Pain&fontSize=52&fontAlignY=38&desc=D%C3%A9veloppeur%20Full-Stack%20%E2%80%A2%20Orl%C3%A9ans,%20France&descSize=16&descAlignY=62&animation=fadeIn&fontColor=f7f4f0&descColor=e8b4bc" alt="Header Vivien Pain" width="100%" />
</div>

<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=19&pause=1000&color=c94a64&center=true&vCenter=true&width=680&lines=D%C3%A9veloppeur+Full-Stack+%E2%80%A2+Web,+SaaS+%26+Data;BUT+MMI+%E2%80%94+IUT+du+Limousin;Symfony+%E2%80%A2+React+%E2%80%A2+Next.js+%E2%80%A2+TypeScript+%E2%80%A2+Node.js;En+recherche+d'alternance+%E2%80%A2+Objectif+Master+MIAGE" alt="Typing SVG" />
  </a>
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/BUT%20MMI-IUT%20du%20Limousin-6e162b?style=for-the-badge" alt="BUT MMI" />
  <img src="https://img.shields.io/badge/Objectif-Master%20MIAGE-1a1615?style=for-the-badge" alt="Master MIAGE" />
  <img src="https://img.shields.io/badge/Localisation-Orl%C3%A9ans%20%7C%20Bourges-6e162b?style=for-the-badge" alt="Localisation" />
  <img src="https://img.shields.io/badge/Disponibilit%C3%A9-Alternance%20%26%20Projets-1a1615?style=for-the-badge" alt="Disponibilité" />
</div>

<br />

<div align="center">
  <a href="https://github.com/Vivien-Pain"><img src="https://img.shields.io/badge/Portfolio-Visiter-6e162b?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/vivien-pain"><img src="https://img.shields.io/badge/LinkedIn-Se_connecter-6e162b?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:vivienpain@gmail.com"><img src="https://img.shields.io/badge/Email-Me_contacter-6e162b?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/Vivien-Pain"><img src="https://img.shields.io/badge/GitHub-Suivre-1a1615?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</div>

<br />

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Vivien-Pain&style=flat-square&color=6e162b&label=VUES+DU+PROFIL" alt="Vues du profil" />
  <img src="https://img.shields.io/github/followers/Vivien-Pain?style=flat-square&color=6e162b&label=ABONN%C3%89S" alt="Abonnés" />
  <img src="https://img.shields.io/github/stars/Vivien-Pain?style=flat-square&color=6e162b&label=FAVORIS" alt="Favoris" />
</div>

---

## À propos

Je développe des **applications web complètes**, de la base de données à l'interface, avec une attention particulière portée à leur **utilité** et à la **qualité du résultat**.

- **Profil :** Étudiant en **BUT MMI** (parcours développement web et dispositifs interactifs) à l'IUT du Limousin, avec un objectif **Master MIAGE** à Orléans.
- **Focus technique :** Architecture full-stack (**Symfony**, **Next.js**, **React**, **TypeScript**, **Node.js**), modélisation SQL/NoSQL, déploiement **Docker / CI-CD** et intégration d'IA (RAG, automatisation).
- **Projets en cours :** Développement des plateformes SaaS **DrivPilot** (auto-écoles) et **SaaSBat** (artisans du bâtiment).
- **Opportunités :** Ouvert à un **projet ambitieux**, une **problématique data** ou une **alternance** (Full-Stack, Back-end, Front-end ou Data).

---

## Projets phares

<details open>
<summary><b>Feyt'Asso — Portail Vie Associative (Ville de Feytiat)</b> · <code>LAURÉAT</code></summary>
<br />

> **Projet lauréat** retenu par la **Ville de Feytiat** face à deux autres équipes en compétition (SAÉ 501 · Sept. – déc. 2026 · Équipe de 4).

Plateforme full-stack dématérialisant l'ensemble des démarches associatives municipales : réservations de salles et matériel, campagnes annuelles, subventions, coffre-fort numérique et portail citoyen avec assistant IA.

| Volet | Détails |
| :--- | :--- |
| **Rôle & Statut** | Full-stack & responsable front · Terminé |
| **Stack principale** | `Next.js 16` `TypeScript` `Tailwind CSS` `Symfony 8.1` `API Platform` `MySQL 8.4` `Docker` `FrankenPHP` |
| **Infra & CI/CD** | Front statique + API derrière reverse proxy **Caddy**, workers **Messenger** & scheduler (e-mails, tâches planifiées), pipeline **GitHub Actions** avec tests E2E **Playwright** |
| **Réservations & Inventaire** | Salles géolocalisées (**API Adresse**), détection SQL anti-chevauchement, stock dynamique matériel, génération serveur de **bons d'emploi PDF** et plannings |
| **Campagnes & Subventions** | Vœux annuels, dossiers avec brouillons persistants, équilibre budgétaire, piste d'audit et coffre-fort numérique (statuts, RIB, assurances) |
| **Sécurité & IA** | Cookies `HttpOnly` / **JWT**, `X-CSRF-Token`, **Voters Symfony**, scan antivirus des uploads, portail citoyen public et **chatbot RAG** (Groq LLM guidé par FAQ + contexte compte) |

[**Voir le dépôt GitHub ↗**](https://github.com/Vivien-Pain)
</details>

<details>
<summary><b>DrivPilot — Plateforme SaaS Auto-École</b> · <code>PERSONNEL</code></summary>
<br />

SaaS full-stack dédié à la gestion complète d'une auto-école : centralisation des plannings et suivi pédagogique via livret numérique pour faire gagner du temps aux moniteurs.

| Volet | Détails |
| :--- | :--- |
| **Catégorie** | Full-Stack & SaaS |
| **Stack visible** | `React` `TypeScript` `Vite` *(+ 5 technologies)* |
| **Objectif** | Digitaliser l'organisation quotidienne et le suivi élèves des auto-écoles |

[**Voir le dépôt GitHub ↗**](https://github.com/Vivien-Pain)
</details>

<details>
<summary><b>SaaSBat — Gestion pour Artisans du Bâtiment</b> · <code>PERSONNEL</code></summary>
<br />

Application web full-stack destinée aux artisans du bâtiment pour centraliser la gestion quotidienne de l'entreprise et de leurs clients.

| Volet | Détails |
| :--- | :--- |
| **Catégorie** | Full-Stack & SaaS |
| **Stack visible** | `PHP 8.3` `Symfony 8.1` `Doctrine ORM` *(+ 5 technologies)* |
| **Objectif** | Centraliser le pilotage administratif et commercial des artisans |

[**Voir le dépôt GitHub ↗**](https://github.com/Vivien-Pain)
</details>

<details>
<summary><b>TotalEnergies — 24h du Mans</b> · <code>STAGE BOREAL BUSINESS</code></summary>
<br />

Développement complet (**software & hardware**) d'une animation interactive pour TotalEnergies aux **24 heures du Mans** : simulateur de recharge avec tablette en réalité augmentée, pilotage de rubans LED et classement journalier en temps réel.

| Volet | Détails |
| :--- | :--- |
| **Catégorie** | Full-Stack, Temps Réel & IoT |
| **Stack** | `Vue.js` `Node.js` `Express.js` `WebSockets` `MariaDB` `Raspberry Pi` `GPIO / ADS1115` |
| **Contexte** | Stage développeur web (2e année) — Boreal Business, Bourges |

[**Voir le dépôt GitHub ↗**](https://github.com/Vivien-Pain)
</details>

---

## Autres réalisations

| Catégorie | Projet | Description | Stack principale |
| :--- | :--- | :--- | :--- |
| **Full-Stack & SaaS** | **Gestion Absence** | Gestion des présences, absences et retards pour enseignants et administration d'IUT (BUT). | `PHP` `SQL` `JavaScript` |
| **Full-Stack & SaaS** | **Aurado** *(SAÉ 401)* | Application de micro-blogging full-stack réalisée en 1 mois (mars–avril 2025) en méthodologie Agile. | `React` `TypeScript` `Symfony` |
| **Full-Stack & SaaS** | **E-commerce Hermès** *(SAÉ 301)* | Site marchand Click & Collect inspiré de la maison Hermès, développé en 2 semaines. | `HTML5` `Tailwind CSS` `JavaScript` |
| **Full-Stack & SaaS** | **PrimoFlix** *(SAÉ 203)* | Plateforme de streaming de films développée en 2 semaines et demi en démarche itérative. | `HTML5` `CSS3` `JavaScript` |
| **3D & Interaction** | **Tower Defense Unity** | Jeu de Tower Defense 3D sous Unity sur le thème des jouets d'une chambre d'enfant. | `Unity` `C#` `Three.js` |
| **3D & Interaction** | **MakeBurger_VR** | Jeu de cuisine en réalité mixte : recettes aléatoires, scanner d'assiette et 9 ingrédients. | `A-Frame` `Three.js` `JavaScript` |
| **3D & Interaction** | **Tower_Defense_VR** | Tower Defense en réalité mixte (WebXR) avec détection de surface et placement au pointeur laser. | `A-Frame` `Three.js` `JavaScript` |
| **3D & Interaction** | **Map_Lycée** *(SAÉ 303)* | Carte interactive permettant de visualiser et analyser la provenance géographique des candidats. | `JavaScript` `Leaflet` `HTML5` |
| **UI & Web** | **Feature-CSS** | Guide pratique interactif illustrant 10 fonctionnalités CSS modernes. | `HTML5` `CSS3` `JavaScript` |
| **UI & Web** | **TeoSkill** | Arbre de compétences interactif (design circuit imprimé) dédié aux étudiants en BUT MMI. | `HTML5` `CSS3` `JavaScript` |

---

## Architecture & compétences

### 01 · Backend & Data
<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,symfony,python,nodejs,express,mysql,mongodb,nginx&theme=dark" alt="Backend Stack" />
</p>
<p>
  <img src="https://img.shields.io/badge/SQL-1a1615?style=flat-square" alt="SQL" />
  <img src="https://img.shields.io/badge/MariaDB-6e162b?style=flat-square" alt="MariaDB" />
  <img src="https://img.shields.io/badge/Pandas-1a1615?style=flat-square" alt="Pandas" />
  <img src="https://img.shields.io/badge/Apache-6e162b?style=flat-square" alt="Apache" />
  <img src="https://img.shields.io/badge/Excel-1a1615?style=flat-square" alt="Excel" />
  <img src="https://img.shields.io/badge/API%20Platform-6e162b?style=flat-square" alt="API Platform" />
  <img src="https://img.shields.io/badge/FrankenPHP-1a1615?style=flat-square" alt="FrankenPHP" />
</p>

### 02 · Frontend & UI
<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vue,ts,js,tailwind,sass,threejs,unity,cs,vite&theme=dark" alt="Frontend Stack" />
</p>
<p>
  <img src="https://img.shields.io/badge/GSAP-6e162b?style=flat-square" alt="GSAP" />
  <img src="https://img.shields.io/badge/Motion-1a1615?style=flat-square" alt="Motion" />
  <img src="https://img.shields.io/badge/A--Frame%20%2F%20WebXR-6e162b?style=flat-square" alt="A-Frame WebXR" />
  <img src="https://img.shields.io/badge/Leaflet-1a1615?style=flat-square" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Accessibilit%C3%A9-6e162b?style=flat-square" alt="Accessibilité" />
</p>

### 03 · DevOps & Testing
<p>
  <img src="https://skillicons.dev/icons?i=docker,git,githubactions,postman,cypress&theme=dark" alt="DevOps Stack" />
</p>
<p>
  <img src="https://img.shields.io/badge/Playwright-6e162b?style=flat-square" alt="Playwright" />
  <img src="https://img.shields.io/badge/PHPUnit-1a1615?style=flat-square" alt="PHPUnit" />
  <img src="https://img.shields.io/badge/WebSockets-6e162b?style=flat-square" alt="WebSockets" />
  <img src="https://img.shields.io/badge/Caddy-1a1615?style=flat-square" alt="Caddy" />
</p>

### 04 · Méthodes & Design
<p>
  <img src="https://skillicons.dev/icons?i=figma,ps,ai,ae&theme=dark" alt="Design Tools" />
</p>
<p>
  <img src="https://img.shields.io/badge/Agile%20%2F%20Scrum-6e162b?style=flat-square" alt="Agile Scrum" />
  <img src="https://img.shields.io/badge/Audit%20SEO-1a1615?style=flat-square" alt="Audit SEO" />
  <img src="https://img.shields.io/badge/Design%20System-6e162b?style=flat-square" alt="Design System" />
  <img src="https://img.shields.io/badge/Trello-1a1615?style=flat-square" alt="Trello" />
</p>

### 05 · IA & Automatisation
<p>
  <img src="https://img.shields.io/badge/GitHub%20Copilot-1a1615?style=flat-square" alt="GitHub Copilot" />
  <img src="https://img.shields.io/badge/Claude-6e162b?style=flat-square" alt="Claude" />
  <img src="https://img.shields.io/badge/Gemini-1a1615?style=flat-square" alt="Gemini" />
  <img src="https://img.shields.io/badge/API%20OpenAI-6e162b?style=flat-square" alt="API OpenAI" />
  <img src="https://img.shields.io/badge/Prompt%20Engineering-1a1615?style=flat-square" alt="Prompt Engineering" />
  <img src="https://img.shields.io/badge/Agents%20IA-6e162b?style=flat-square" alt="Agents IA" />
  <img src="https://img.shields.io/badge/Automatisation-1a1615?style=flat-square" alt="Automatisation" />
  <img src="https://img.shields.io/badge/n8n-6e162b?style=flat-square" alt="n8n" />
</p>

---

## Parcours & expériences

| Période | Poste / Formation | Structure | Missions clés |
| :--- | :--- | :--- | :--- |
| **Fév. – Mai 2026** *(16 sem.)* | **Stage Développeur Web** | **COGEP** · Bourges | Immersion longue consolidant l'expertise full-stack et contribution à des produits en conditions réelles. |
| **Avr. – Fin mai 2025** | **Stage Développeur Web (2e année)** | **Boreal Business** · Bourges | Animation interactive **TotalEnergies** (24h du Mans) software & hardware : tablette AR, rubans LED, classement temps réel (`Vue.js`, `Node.js`, `WebSockets`, `MariaDB`, `Raspberry Pi`, `GPIO / ADS1115`). |
| **Avr. – Fin juin 2024** | **Stage Développeur Web (1re année)** | **Boreal Business** · Bourges | WebSockets et visuels temps réel pour simulateur **Assetto Corsa** retransmis aux 24h du Mans 2025 (**24h Race**) ; visuels promo **Planet Monoculture** ; refonte UX parcours client **Moviko**. |
| **2023 – Aujourd'hui** | **BUT Métiers du Multimédia et de l'Internet** | **IUT du Limousin** | Parcours développement web & dispositifs interactifs : full-stack, bases de données, API REST, UX/UI, 3D/WebXR et gestion de projet (SAÉ). |
| **2023** | **Baccalauréat STI2D** | — | Mention Assez Bien. |

---

## Statistiques & activité GitHub

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Vivien-Pain&show_icons=true&hide_border=true&bg_color=0D1117&title_color=e06c84&icon_color=c94a64&text_color=f3f4f6" width="49%" alt="Statistiques GitHub" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Vivien-Pain&hide_border=true&background=0D1117&ring=c94a64&fire=e06c84&currStreakLabel=e06c84&sideLabels=f3f4f6&currStreakNum=f7f4f0&sideNums=f7f4f0&dates=9ca3af" width="49%" alt="Streak GitHub" />
</div>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vivien-Pain&layout=compact&hide_border=true&bg_color=0D1117&title_color=e06c84&text_color=f3f4f6" alt="Langages principaux" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Vivien-Pain&hide_border=true&bg_color=0D1117&color=f3d5dc&line=e06c84&point=f7f4f0&area=true&area_color=6e162b" width="100%" alt="Graphe d'activité GitHub" />
</div>

---

## Contact

**Discutons d'un projet ou d'une alternance.** Un projet ambitieux, une problématique data ou une opportunité ? Échangeons directement :

- **Email :** [vivienpain@gmail.com](mailto:vivienpain@gmail.com)
- **LinkedIn :** [linkedin.com/in/vivien-pain](https://linkedin.com/in/vivien-pain)
- **GitHub :** [github.com/Vivien-Pain](https://github.com/Vivien-Pain)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=wave&color=6e162b&height=90&section=footer" alt="Footer" width="100%" />
</div>
