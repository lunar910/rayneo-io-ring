# RayNeo iO + bague connectée

> Piloter ses lunettes connectées d'un geste du doigt, sans toucher la monture ni sortir son téléphone.

**Statut : 🟡 conception** — architecture et fonctions définies, widgets maquettés.
La bague n'est pas encore achetée et l'application Android reste à développer. Ce dépôt sert de suivi : la réflexion d'abord, le code ensuite.

---

## 1. La problématique

J'utilise des lunettes **RayNeo iO** : 33 g, un petit écran vert dans le verre, des micros, pas de caméra, et une molette sur la branche droite pour naviguer.

Trois problèmes au quotidien :

1. **Piloter les lunettes n'est pas discret.** Il faut porter la main à la branche, ou sortir le téléphone. À la salle de sport, dans le RER ou en réunion, ce n'est pas pratique.
2. **Les fonctions sont celles du constructeur.** Je veux mes propres usages : suivre mes séances de muscu, voir mon prochain RER, lancer un enregistrement en un geste.
3. **Les lunettes n'acceptent pas d'autre appareil Bluetooth.** Une bague ou une télécommande ne peut pas se connecter directement à la monture.

**La question :** comment piloter discrètement des fonctions sur mesure sur les RayNeo iO, alors que les lunettes ne parlent qu'à leur application compagnon ?

## 2. L'idée

Un duo **lunettes + bague gestuelle**, sur le modèle de ce que propose Even Realities avec ses lunettes G2 et sa bague R1 : la bague sert de télécommande invisible, les lunettes affichent un retour très court.

Exemple de geste : **3 tapotements sur la bague → l'enregistrement audio démarre sur les lunettes, et `REC ON` s'affiche dans le verre.**

## 3. Comment on a réfléchi

| Étape | Question | Réponse retenue |
|---|---|---|
| Contrainte | La bague peut-elle se connecter aux lunettes ? | Non : la monture n'accepte pas d'appareil tiers. |
| Contournement | Qui peut faire le lien ? | Le **téléphone Android**, qui est déjà connecté aux lunettes par l'app officielle **RayNeo AI**. |
| Matériel | Quelle bague pour commencer ? | Une bague Bluetooth **HID** bon marché (télécommande / tourne-page) : elle envoie des touches que le téléphone sait lire. Une bague **BLE** (Colmi R02/R06) ou un **ESP32-C3** viendront ensuite. → [ADR 0002](docs/decisions/0002-bague-hid-pour-prototyper.md) |
| Geste | Comment éviter les déclenchements par erreur ? | Un **triple tapotement** dans une fenêtre d'environ 700 ms, et sans changer le volume du téléphone. → [conception](docs/triple-tap.md) |
| Écran | Que peut-on afficher ? | Un écran vert monochrome : **2 ou 3 lignes, 60 à 80 caractères maximum**. Tout est pensé pour ça. |
| Affichage | Comment envoyer un texte aux lunettes ? | Le **SDK officiel** s'il est ouvert aux iO ; sinon une **notification Android silencieuse** que l'app compagnon relaie. → [ADR 0003](docs/decisions/0003-affichage-via-notification.md) |

Toutes les décisions sont dans [`docs/decisions/`](docs/decisions/).

## 4. Architecture

```mermaid
flowchart LR
    B["Bague<br/>Bluetooth HID ou BLE"] -->|touche / événement| A["App Android<br/>(Kotlin)"]
    A -->|détecte le triple tapotement| A
    A -->|raccourci, Intent ou automatisation| R["App RayNeo AI"]
    A -->|notification silencieuse ou SDK| R
    R -->|Bluetooth| L["Lunettes RayNeo iO<br/>écran vert · micros"]
```

Détails dans [docs/architecture.md](docs/architecture.md).

## 5. Maquettes

| | |
|---|---|
| ![REC ON](docs/maquettes/7-bague-rec-on.png) | ![Repos](docs/maquettes/1-repos.png) |

Toutes les maquettes (muscu et bague) : [docs/maquettes](docs/maquettes/).

## 6. Fonctions visées

**Avec la bague**
- 3 tapotements → enregistrement audio sur les lunettes, confirmation `REC ON`
- Téléprompteur dont on fait défiler le texte à la bague
- Assistant vocal qui répond en 2 lignes sur le verre

**Widgets sur le verre**
- **Muscu** : séries restantes, temps de récup, série validée à la voix (poids et répétitions) et enregistrée dans mon app [La Grotte](https://github.com/lunar910/la-grotte)
- **Cardio** pour tous les sports
- **Prochain RER** : se lance tout seul quand je quitte la maison ou le travail, avec le temps de trajet, et pas le week-end
- Hydratation, bilan du soir, « quelle est cette musique ? »

## 7. Suivi

Feuille de route complète : [ROADMAP.md](ROADMAP.md).

- [x] Problème posé, contraintes listées
- [x] Architecture « téléphone pont » retenue
- [x] Widgets choisis et maquettés ([maquettes](docs/maquettes/))
- [ ] Acheter une bague HID de test
- [ ] App Android : détection du triple tapotement
- [ ] Pont vers RayNeo AI : lancer l'enregistrement
- [ ] Retour `REC ON` sur le verre
- [ ] Premier widget (muscu)

## 8. Points encore à vérifier

Les points ci-dessous ne sont **pas confirmés** : ils seront testés avant de coder dessus.

- Le SDK officiel RayNeo est-il ouvert aux iO, et que permet-il ?
- L'app RayNeo AI expose-t-elle un raccourci ou un Intent pour lancer l'enregistrement ?
- Les notifications Android sont-elles bien relayées sur le verre, et avec quelle mise en forme ?
- Une bague HID déclenche-t-elle des actions parasites (volume, lecture média) sur le téléphone ?

## À propos

Projet personnel de **Killian Moreau**, assistant coordinateur IT en alternance, en Mastère Management et Conseil en SI à l'ESGI.
Conception et code réalisés avec l'aide de l'IA (Claude).
Portfolio : https://killian-moreau.vercel.app
