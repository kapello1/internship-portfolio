# Tâche #3259 — Enrichissement HouseRulesSeeder + barre de recherche

**Codebase** : MVP1 + InnovGuide  
**MRs** : !397 (MVP1) · !231 (InnovGuide)  
**Stack** : DatabaseSeeder · spatie/laravel-translatable · PHPUnit · Heroicons · SVG custom · Livewire

---

## Contexte

La modale "Ajouter une règle existante" ne proposait que **10 règles** prédéfinies, insuffisant pour les besoins réels des propriétaires. L'objectif était de porter ce nombre à ~50 règles avec traductions et icônes.

---

## Analyse préalable

Avant d'écrire une seule ligne, audit de la structure existante :
- Table `house_rules` : champs `slug`, `name` (translatable JSON), `icon`, `is_active`, `is_shared`, `rule_type`
- Condition d'affichage dans la modale : `is_shared = true` ET `is_active = true`
- Valeurs valides pour `rule_type` : `mandatory`, `prohibited`, `allowed`
- Les icônes doivent exister dans la version Heroicons installée → vérification via `vendor/blade-ui-kit/blade-heroicons/resources/svg/`

---

## Résultat : 44 règles dans 14 catégories

| Catégorie | Exemples |
|---|---|
| Tabac | Fumez uniquement dans les zones désignées, Non-fumeur sur le balcon |
| Animaux | Haustiere erlaubt, Keine Haustiere |
| Bruit/Fêtes | Musique forte interdite, Respectez le calme la nuit |
| Sécurité | Fermez toutes les portes en partant, Pas d'accès aux zones restreintes |
| Environnement | Triez et recyclez les déchets, Économisez l'eau et l'énergie |
| Piscine/Jacuzzi | Respectez les règles d'utilisation de la piscine |
| ... | ... |

---

## Icônes SVG personnalisées

Pour 2 règles, les Heroicons ne proposaient pas d'icône appropriée → création de SVG custom :
- `phosphor-cigarette-slash-duotone.svg` → règle non-fumeur
- `fluentui-animal-rabbit-off-20-o.svg` → animaux interdits

---

## Barre de recherche dans la modale (Livewire)

Ajout demandé par Ilainiriko après avoir constaté que 44 règles sont difficiles à parcourir. Le composant `ToggleButtons` ne supporte pas nativement la recherche → solution personnalisée :

```php
// Propriété publique pour le filtrage
public string $houseRuleSearch = '';

// Champ de recherche avec mise à jour en temps réel
TextInput::make('house_rule_search')
    ->label(__('digital-guide.digital_guide.arrival.house_rules.search_label'))
    ->placeholder(__('digital-guide.digital_guide.arrival.house_rules.search_placeholder'))
    ->live()
    ->afterStateUpdated(fn ($state) => $this->houseRuleSearch = $state),

// Filtrage des options
ToggleButtons::make('house_rule_ids')
    ->options(
        fn () => HouseRule::where('is_active', true)
            ->where('is_shared', true)
            ->get()
            ->filter(fn ($rule) => !$this->houseRuleSearch ||
                str_contains(
                    strtolower($rule->getTranslation('name', app()->getLocale())),
                    strtolower($this->houseRuleSearch)
                )
            )
            ->mapWithKeys(...)
            ->toArray()
    )
```

Label et placeholder traduits dans les **7 langues** (fr, en, de, es, it, pt, ru).

---

## Correction d'un doublon visuel

InnovGuide affichait en double les règles `no-smoking`, `no-pets`, `pets-allowed`, `no-parties` car elles existaient à la fois comme booléens sur la propriété ET dans le seeder. Solution temporaire : commentaire des 4 règles redondantes en attendant une future migration des booléens vers `house_rules`.

---

## Tests PHPUnit — 14 tests

```php
public function test_seeder_creates_expected_rule_count(): void
{
    $this->seed(HouseRulesSeeder::class);
    $this->assertDatabaseCount('house_rules', 44);
}

public function test_search_filters_correctly(): void
{
    // ...
}
```

---

## Ce que j'ai appris

- Toujours vérifier les icônes disponibles AVANT de les référencer dans le seeder
- `spatie/laravel-translatable` + `getTranslation()` pour le filtrage multilingue en temps réel
- Le pattern `updateOrCreate` dans les seeders est indispensable pour l'idempotence en équipe
- Identifier les doublons entre données booléennes et table relationnelle est un vrai problème de migration de données

---

## Captures d'écran

**Modale avec 44 règles et barre de recherche :**
![Modale 44 règles](../screenshots/3259-modale-44-regles.png)

**Filtrage en temps réel — recherche "respe" :**
![Recherche filtre](../screenshots/3259-recherche-filtre.png)

**Merge Request !397 sur GitLab :**
![GitLab MR397](../screenshots/3259-gitlab-mr397.png)
