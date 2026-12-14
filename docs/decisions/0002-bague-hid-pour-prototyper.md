# ADR 0002 — Commencer avec une bague HID

**Statut :** accepté

## Contexte
Il faut une bague pour tester les gestes. Plusieurs types existent.

## Options
| Option | Pour | Contre |
|---|---|---|
| Bague HID (télécommande / tourne-page) | Pas chère, reconnue comme un clavier, rien à programmer côté bague | Peu de boutons, envoie des touches que le système peut aussi intercepter (volume…) |
| Bague BLE (Colmi R02 / R06) | Capteurs, plus discrète | Protocole à décoder, plus de travail |
| Bague maison (ESP32-C3) | Totalement personnalisable | Électronique et boîtier à faire |

## Décision
Prototyper avec une **bague HID**, puis passer au BLE si l'idée est validée.

## Conséquences
- ➕ Premier test rapide et peu coûteux.
- ➖ Il faudra filtrer les touches pour ne pas changer le volume par erreur.
