# 🎓 Portfolio de Stage — InnovQube (2025-2026)

> **Tiegni Gamo Bernard Joël** · Bachelier en Informatique de Gestion  
> Institut Provincial Supérieur Henri La Fontaine · 3e année  
> Encadrante académique : Mme Passelecq Dominique  
> Stack : **Laravel · Filament · Livewire · PHPUnit · Blade · Carbon · MySQL**

---

## Contexte

Second stage réalisé chez **InnovQube** sur la plateforme SaaS **InnovRental** — un système de gestion locative immobilière multi-langues organisé en trois codebases Laravel :

| Codebase | Rôle |
|---|---|
| **MVP1** | Back-office (Filament + Livewire) |
| **InnovGuide** | Front-office orienté voyageurs (Blade) |
| **API Layer** | Couche d'échange entre les deux |

**Maître de stage** : Arnaud Pignard (Directeur InnovQube)  
**Lead technique** : Ilainiriko Tambaza (encadrement quotidien, code reviews)  
**Outils d'équipe** : GitLab (self-hosted) · OpenProject · Mailtrap · PHPUnit · Claude Code

---

## Tâches réalisées

| # | Tâche | Technos principales | MR | Statut |
|---|---|---|---|---|
| [#3153](tasks/3153-message-automatique.md) | Envoi notifications propriétaire + voyageur | Filament, Notification, Migration, Mailtrap | — | ✅ Mergée |
| [#3159](tasks/3159-notifications-i18n.md) | Traduction des notifications (6 langues) | Laravel Mail, `HasLocalePreference`, PHPUnit | !378 | ✅ Mergée |
| [#3225](tasks/3225-language-switcher.md) | Sélecteur de langue — page Hospitable | Filament Render Hook, Routes, 7 langues | — | ✅ Mergée |
| [#3234](tasks/3234-welcome-greeting.md) | Salutation dynamique page d'accueil invité | Blade, Carbon, Timezones, i18n | — | ✅ Mergée |
| [#3237](tasks/3237-timezone-audit.md) | Audit et correction des fuseaux horaires (MVP1) | Carbon, UTC, Filament, PHPUnit | !383 | ✅ Mergée |
| [#3242](tasks/3242-dashboard-analytique.md) | Analyse et refonte du dashboard analytique | Filament Widgets, Alpine.js, ChartWidget | !394 | ✅ Mergée |
| [#3259](tasks/3259-houserules-seeder.md) | HouseRulesSeeder + barre de recherche (44 règles) | DatabaseSeeder, PHPUnit, SVG, i18n | !397 + !231 | ✅ Mergée |

---

## Compétences développées

- **Laravel avancé** : Mailables, Notifications, Seeders, Migrations, Carbon, Observers
- **Tests PHPUnit** : séparation par classe, mocks, assertions Filament/Livewire, `actingAsGuest()`
- **Internationalisation (i18n)** : 7 langues, `HasLocalePreference`, `trans_choice()`, spatie/laravel-translatable
- **Filament/Livewire** : Render Hooks, ChartWidget, StatsOverview, ToggleButtons, Table Actions
- **Alpine.js** : composants interactifs (collapse, expand) sans JavaScript vanilla
- **Git** : branches feature/fix, merge requests documentées, review itérative, résolution de conflits
- **Débogage** : 500 errors Blade, bugs de données (Tinker), doublons de méthodes, fuseaux horaires

---

## Chiffres clés du stage

| Indicateur | Valeur |
|---|---|
| Tâches complétées | 7 |
| Merge Requests mergées | 7 |
| Tests PHPUnit écrits | 88+ (MR !378) · 50 (MR !394) · 14 (MR !397) |
| Langues supportées | 7 (fr, en, de, es, it, pt, ru) |
| Codebases touchées | 3 (MVP1, InnovGuide, API) |
