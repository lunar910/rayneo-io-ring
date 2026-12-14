# ADR 0001 — Le téléphone Android sert de pont

**Statut :** accepté

## Contexte
Les RayNeo iO ne permettent pas d'appairer un appareil Bluetooth tiers sur la monture. Elles communiquent avec l'application officielle RayNeo AI sur le téléphone.

## Options
1. Bague → lunettes directement : **impossible** (pas d'appairage tiers).
2. Bague → téléphone → app RayNeo AI → lunettes.
3. Attendre un éventuel support natif du constructeur.

## Décision
Option 2 : une app Android fait le lien entre la bague et l'app RayNeo AI.

## Conséquences
- ➕ Possible tout de suite, avec du matériel standard.
- ➕ Toute la logique est dans une seule app que je contrôle.
- ➖ Le téléphone doit rester allumé et à portée.
- ➖ Dépend de ce que l'app RayNeo AI laisse piloter (à vérifier).
