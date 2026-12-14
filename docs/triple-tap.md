# Conception : détecter un triple tapotement

## Besoin

3 tapotements rapides sur la bague → une action (ex. lancer l'enregistrement).
Un tapotement isolé ou un double ne doivent **rien** déclencher par erreur.

## Règles

- Les 3 appuis doivent tenir dans une **fenêtre d'environ 700 ms** (valeur à régler en test).
- Le compteur repart à zéro si la fenêtre est dépassée.
- L'appui est **consommé** par l'app : il ne doit pas changer le volume ni mettre la musique en pause.
- Un retour visuel court confirme l'action sur le verre (`REC ON`).

## Logique (pseudo-code)

```
taps = []
sur appui de la bague :
    maintenant = horloge()
    garder dans taps seulement les appuis des 700 dernières ms
    ajouter maintenant à taps
    si taps contient 3 appuis :
        vider taps
        lancer l'action
    consommer l'appui (ne pas le transmettre au système)
```

## Côté Android (piste)

- Bague HID : un `AccessibilityService` avec `FLAG_REQUEST_FILTER_KEY_EVENTS` reçoit `onKeyEvent()` même en arrière-plan. Retourner `true` consomme la touche.
- Repérer d'abord **quel code de touche** envoie la bague (volume, page suivante, lecture…) avec un petit écran de test.

## Tests prévus

- 1, 2, 3 et 4 appuis rapides : seul le 3 déclenche
- 3 appuis lents (plus d'1 s) : rien ne se passe
- Écran éteint, app fermée : ça marche quand même
- Le volume du téléphone ne bouge pas
