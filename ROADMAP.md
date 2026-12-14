# Feuille de route

## Étape 0 — Cadrage ✅
- [x] Poser la problématique
- [x] Lister les contraintes (pas d'appairage direct, écran 2-3 lignes)
- [x] Choisir l'architecture « téléphone pont » (ADR 0001)
- [x] Choisir les widgets et les maquetter

## Étape 1 — Vérifications
- [ ] Le SDK RayNeo est-il disponible pour les iO ?
- [ ] L'app RayNeo AI propose-t-elle un raccourci ou un Intent pour l'enregistrement ?
- [ ] Les notifications Android s'affichent-elles sur le verre ?

## Étape 2 — Prototype sans code
- [ ] Acheter une bague HID de test
- [ ] Key Mapper + MacroDroid : 3 appuis → lancer l'enregistrement
- [ ] Noter ce qui marche et ce qui coince

## Étape 3 — App Android (Kotlin)
- [ ] Écran de test : quel code de touche envoie la bague ?
- [ ] Service d'accessibilité : capter la bague en arrière-plan
- [ ] Détection du triple tapotement (voir docs/triple-tap.md)
- [ ] Lancer l'enregistrement sur les lunettes
- [ ] Afficher `REC ON` sur le verre

## Étape 4 — Widgets
- [ ] Muscu, relié à La Grotte
- [ ] Prochain RER automatique
- [ ] Cardio, hydratation, bilan du soir

## Étape 5 — Bague BLE (si l'idée est validée)
- [ ] Tester une Colmi R02 / R06 ou un ESP32-C3
