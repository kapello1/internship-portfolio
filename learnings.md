# Apprentissages du stage — InnovQube 2025-2026

## Compétences techniques acquises

### Laravel
- Architecture Mailable + `HasLocalePreference` pour les emails multi-langues
- `empty()` vs `??` — différence critique pour les champs pouvant être `""` ou `null`
- Render Hooks Filament scopés par Page (`PanelsRenderHook::AUTH_LOGIN_FORM_BEFORE`)
- `outsidePanelRoutes` pour les routes publiques hors panel Filament
- Pattern `Carbon::parse($state)->setTimezone($tz)` dans `formatStateUsing()`
- Seeders idempotents avec `updateOrCreate`
- `trans_choice()` pour la gestion des pluriels dans les traductions
- spatie/laravel-translatable + `getTranslation()` pour le filtrage multilingue

### Filament
- `ChartWidget` (bar chart avec données dynamiques et labels Carbon)
- `StatsOverviewWidget` enrichi avec couleur dynamique selon tendance
- `ToggleButtons` avec filtrage personnalisé via propriété Livewire
- Contexte tenant : les widgets `@livewire()` dans une blade n'ont pas `filament()->getTenant()` → fallback sur `ownedProperties()`

### PHPUnit
- Séparation des tests par classe (un fichier = une classe testée)
- Tests dashboard : 50 tests, 112 assertions, 0 risky
- Tests notifications : 88 tests, 145 assertions
- `$this->seed()`, `actingAsGuest()`, factories Laravel
- Pattern Arrange-Act-Assert avec isolation des données entre propriétaires

### Alpine.js
- Collapse/expand de commentaires longs avec `x-data`, `x-show`, `x-cloak`
- Intégration native dans Filament — pas besoin de JS custom

### Git / GitLab
- Workflow feature branch → MR → review itérative → corrections → merge
- Restauration de fichiers corrompus : `git checkout origin/development -- <fichier>`
- Suppression accidentelle de fichiers → restauration sans perte via `git checkout origin/development -- lang/`

### Débogage
- Bug `""` non intercepté par `??` dans `preferredLocale()`
- Doublons visuels causés par données booléennes + table relationnelle
- Contexte tenant absent dans les widgets `@livewire()`
- Identification d'icônes Heroicons inexistantes avant exécution

---

## Soft skills développés

- **Analyser avant coder** : Ilainiriko a rejeté plusieurs premières propositions non fondées sur une lecture réelle du code — c'est la leçon la plus durable du stage
- **Review itérative** : intégrer les corrections point par point, sans se décourager
- **Communication écrite** : rédiger des descriptions de MR claires avec contexte, changements, tests
- **Roadmap avant implémentation** : soumettre un plan structuré (quick wins + backlog) avant de toucher au code

---

## Stack maîtrisée en sortie de stage

```
Laravel 10/11 · Filament v3 · Livewire v3 · Alpine.js · Blade
PHPUnit · Carbon · Eloquent ORM · spatie/laravel-translatable
MySQL · Git · GitLab CI
PHP 8.2 · Composer · npm/Vite
Mailtrap · Heroicons · Claude Code
```
