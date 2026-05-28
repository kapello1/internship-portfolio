# Tâche #3225 — Language switcher (Hospitable Marketplace)

**Codebase** : MVP1  
**Stack** : Filament · Render Hooks · Routes · Blade · i18n (7 langues)

---

## Contexte

La page d'inscription Hospitable Marketplace (hors panneau Filament) n'avait pas de sélecteur de langue. Les utilisateurs étaient bloqués dans la langue par défaut de l'application. L'objectif était d'ajouter un **switcher de langue** accessible depuis cette page publique.

---

## Approche technique

### 1. Filament Render Hook

Comme la page est rendue via Filament mais hors panel, la solution correcte était d'utiliser un **Render Hook** pour injecter le composant de langue sans toucher au layout global :

```php
// app/Providers/AppServiceProvider.php

use Filament\Facades\Filament;
use Filament\View\PanelsRenderHook;

Filament::registerRenderHook(
    PanelsRenderHook::BODY_START,
    fn (): string => view('components.language-switcher')->render(),
    scopes: [HospitableMarketplaceRegistrationPage::class],
);
```

> **Leçon clé** : les Render Hooks scopés à une Page spécifique évitent de polluer toutes les vues du panel.

### 2. Route nommée (`outsidePanelRoutes`)

La route du switcher devait être déclarée dans `outsidePanelRoutes` pour être accessible sans authentification Filament :

```php
// app/Providers/Filament/AdminPanelProvider.php

->outsidePanelRoutes(function () {
    Route::get('/set-locale/{locale}', SetLocaleController::class)
        ->name('set-locale');
})
```

### 3. Fichiers de traduction

7 langues créées : `en`, `fr`, `de`, `it`, `pt`, `ru`, `nl`  
La clé `back` a été déplacée dans `common.php` suite à la review (mauvaise organisation initiale dans un fichier spécifique à la page).

---

## Difficultés rencontrées

**Corruption de l'indentation par Claude Code** : l'outil a modifié les fichiers `common.php` en cassant l'indentation PHP. Résolution :

```bash
git checkout origin/development -- lang/fr/common.php
git checkout origin/development -- lang/de/common.php
# etc. pour chaque langue
```

> **Bonne pratique acquise** : toujours vérifier `git diff` après une modification automatisée par un outil IA avant de committer.

---

## Ce que j'ai appris

- L'architecture des Render Hooks Filament et leur système de scoping par Page
- La distinction entre routes panel et `outsidePanelRoutes` dans Filament
- L'importance de l'organisation des clés de traduction (common vs page-specific)
- Vigilance sur les outils de génération de code qui peuvent corrompre le formatage

---

## Captures d'écran

**Page Hospitable en russe — sélecteur de langue activé :**
![Hospitable russe](../screenshots/3225-hospitable-russe.png)

**Page Hospitable en allemand :**
![Hospitable allemand](../screenshots/3225-hospitable-allemand.png)

**Page Hospitable en italien :**
![Hospitable italien](../screenshots/3225-hospitable-italien.png)
