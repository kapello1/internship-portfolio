# Tâche #3234 — Salutation dynamique (page d'accueil invité)

**Codebase** : InnovGuide  
**Stack** : Blade · Carbon · Timezones · i18n · PHP

---

## Contexte

La page d'accueil de l'espace invité (InnovGuide) affichait une salutation statique. L'objectif était d'afficher une **salutation dynamique** selon :
- Le **prénom** du voyageur
- L'**heure locale** du bien loué (Bonjour / Bon après-midi / Bonsoir)
- La **langue préférée** du voyageur

---

## Approche technique

### 1. Récupération du nom du voyageur

Le nom du guest n'était pas directement disponible dans la session. Il fallait le récupérer via la relation booking → guest :

```php
// Contrôleur InnovGuide
$guest = $booking->primaryGuest();
$guestName = $guest?->first_name ?? __('guide.guest');
```

### 2. Calcul de l'heure selon le fuseau du bien

```php
use Carbon\Carbon;

$propertyTimezone = $booking->property->timezone ?? 'UTC';
$localHour = Carbon::now($propertyTimezone)->hour;

$greeting = match(true) {
    $localHour >= 5  && $localHour < 12 => __('guide.good_morning'),
    $localHour >= 12 && $localHour < 18 => __('guide.good_afternoon'),
    default                              => __('guide.good_evening'),
};
```

### 3. Registre formel dans les traductions

Ilainiriko a demandé que les traductions utilisent le **registre formel** (vouvoiement en français, "Sie" en allemand, etc.) pour correspondre au ton professionnel de la plateforme.

```php
// lang/fr/guide.php
'good_morning'   => 'Bonjour',
'good_afternoon' => 'Bon après-midi',
'good_evening'   => 'Bonsoir',
'welcome_back'   => 'Bienvenue, :name. Nous sommes ravis de vous accueillir.',
```

### 4. Correction d'une méthode dupliquée (bug 500)

Un bug 500 sur la page était causé par une **méthode définie deux fois** dans le même contrôleur Blade/Livewire. PHP chargeait la seconde définition et échouait silencieusement au runtime.

```php
// ❌ Problème : méthode définie deux fois
public function getGreeting() { ... } // ligne 45
// ...
public function getGreeting() { ... } // ligne 120 — CONFLIT

// ✅ Solution : supprimer le doublon, unifier la logique
```

---

## Ce que j'ai appris

- L'importance de toujours utiliser le fuseau horaire du bien (pas celui du serveur) pour les affichages côté invité
- Le pattern `Carbon::now($timezone)->hour` pour les salutations contextuelles
- PHP ne lève pas d'erreur immédiate sur les méthodes dupliquées dans certains contextes — toujours lire les stacktraces complètes
- Le registre de langue (formel/informel) est un choix éditorial à aligner avec le client dès le début

---

## Captures d'écran

**Message de bienvenue dynamique — salutation du matin avec prénom :**
![Bienvenue matin](../screenshots/3234-bienvenue-matin.png)

**Message de bienvenue dynamique — salutation du soir :**
![Bienvenue soir](../screenshots/3234-bienvenue-soir.png)
