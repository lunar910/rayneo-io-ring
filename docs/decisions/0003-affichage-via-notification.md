# ADR 0003 — Afficher sur le verre via le SDK, sinon via une notification

**Statut :** proposé (à vérifier en test)

## Contexte
L'app doit afficher des messages très courts sur l'écran vert des lunettes.

## Options
1. **SDK officiel RayNeo** : la voie propre, si elle est ouverte aux iO.
2. **Notification Android silencieuse** relayée par l'app RayNeo AI : marche sans SDK, mais la mise en forme dépend de l'app.

## Décision
Utiliser le SDK s'il est disponible pour les iO. En attendant, une notification silencieuse (`NotificationCompat`, `setOnlyAlertOnce(true)`) mise à jour en place.

## À vérifier
- Les notifications sont-elles bien affichées sur le verre ?
- Combien de caractères passent, et comment le texte est-il coupé ?
