# Architecture

## Vue d'ensemble

```
Bague (Bluetooth HID / BLE)
   │  touches ou événements BLE
   ▼
Téléphone Android ── App Kotlin « pont »
   │  1. écoute la bague en arrière-plan
   │  2. reconnaît les gestes (ex. triple tapotement)
   │  3. déclenche l'action voulue
   ▼
App officielle RayNeo AI (déjà appairée aux lunettes)
   │  Bluetooth
   ▼
Lunettes RayNeo iO : affichage vert 2-3 lignes, micros
```

## Pourquoi un téléphone au milieu ?

- Les lunettes ne se connectent qu'à leur app compagnon : impossible d'y appairer une bague directement.
- Le téléphone est déjà là, déjà connecté, et il sait lire une bague Bluetooth.
- Toute la logique (gestes, widgets, données) vit dans une seule app que je contrôle.

## Les briques de l'app Android

| Brique | Rôle | Pistes techniques |
|---|---|---|
| Écoute de la bague | Recevoir les appuis même quand l'app est fermée | `AccessibilityService.onKeyEvent` pour une bague HID ; `BluetoothGatt` pour une bague BLE |
| Reconnaissance des gestes | Simple, double, triple tapotement | Fenêtre glissante d'environ 700 ms, voir [triple-tap.md](triple-tap.md) |
| Actions | Lancer l'enregistrement, changer de widget… | Intent ou raccourci de RayNeo AI s'il existe ; sinon automatisation de l'interface (Accessibility) |
| Affichage | Envoyer un texte court au verre | SDK RayNeo si disponible ; sinon notification silencieuse (`NotificationCompat`, `setOnlyAlertOnce(true)`) |
| Données | Muscu, RER, hydratation | La Grotte pour la muscu, une API de transport pour le RER |

## Plan B sans coder (prototype rapide)

**Key Mapper** + **MacroDroid** : Key Mapper capte la touche de la bague, MacroDroid lance l'action. Ça permet de valider l'idée avant d'écrire l'app Kotlin.

## Contraintes d'affichage

- Écran monochrome vert
- 2 ou 3 lignes, 60 à 80 caractères en tout
- Messages courts : `REC ON`, `Série 3/4 · 90 s`, `RER D · 8 min`
