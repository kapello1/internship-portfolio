# Tâche #3237 — Audit et correction de l'affichage des fuseaux horaires

**Codebase** : MVP1 + InnovGuide  
**MR** : !383 (branche `fix/timezone-display`)  
**Stack** : Carbon · UTC · Filament · PHPUnit

---

## Contexte

Un bug avait été identifié dans le back-office MVP1 : les réservations s'affichaient avec des heures en **UTC brut** au lieu d'être converties dans le fuseau horaire de la propriété. Exemple : une arrivée à **17h00 heure locale** apparaissait à **15h00** pour un bien en Europe/Rome (UTC+2).

---

## Résultats de l'audit

| Fichier | Diagnostic | Action |
|---|---|---|
| `BookingTransformer.php` (API) | ✅ Correct — normalise en UTC | Aucune |
| `config/app.php` + migrations | ✅ Correct — stockage en UTC | Aucune |
| `CalendarModal.php` | ✅ Correct — conversion appliquée | Aucune |
| `ListBookings.php` | ❌ Affichage UTC brut | **Correction requise** |
| `BookingsOverview.php` | ❌ Affichage UTC brut | **Correction requise** |

---

## Correction dans `ListBookings.php`

```php
// ❌ Avant
Column::make('check_in')->label('Check-in'),

// ✅ Après
Column::make('check_in')
    ->label('Check-in')
    ->formatStateUsing(fn ($state, $record) =>
        Carbon::parse($state)
            ->setTimezone($record->property->attribute->time_zone ?? 'UTC')
            ->format('d/m/Y H:i')
    ),
```

---

## Ajouts complémentaires

- **Champ sélecteur de fuseau horaire** ajouté dans `UserForms.php` (préférences utilisateur) — sauvegarde uniquement, n'affecte pas encore l'affichage global
- **Tests PHPUnit** spécifiques pour valider les conversions dans différents scénarios de timezone

---

## Ce que j'ai appris

- En Laravel, les `datetime` sont stockés en UTC — la conversion doit se faire **à l'affichage**, jamais à l'écriture
- `Carbon::parse($state)->setTimezone($tz)` est la méthode correcte dans un `formatStateUsing()` Filament
- Un audit structuré (fichier par fichier, conclusion + action) est indispensable avant de toucher au code
- Même un bug "simple" peut toucher 5 fichiers différents — ne jamais supposer, toujours vérifier

---

## Captures d'écran

**Avant correction — dates affichées en UTC (15:00 au lieu de 17:00) :**
![Avant UTC](../screenshots/3237-avant-utc.png)

**Après correction — dates converties dans le fuseau Europe/Rome (17:00) :**
![Après timezone](../screenshots/3237-apres-timezone.png)
