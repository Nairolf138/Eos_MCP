---
name: eos-patch-checklist
description: Checklist de patch ETC Eos pour régisseur lumière : vérifier un patch DMX avant spectacle, repérer les conflits d'adresses, les univers surchargés et les projecteurs non patchés, puis produire un rapport clair avant l'ouverture des portes. À utiliser après avoir patché ou modifié un show Eos, avant une répétition ou une représentation, ou quand un projecteur ne répond pas et qu'on veut vérifier le patch avant de toucher au plateau.
---

# Checklist de patch ETC Eos

Vérifier un patch DMX avant spectacle via EOS MCP, puis produire un rapport clair avant l'ouverture des portes.

## Étapes

1. Lire le patch actuel via EOS MCP (canaux, types de projecteurs, adresses, univers).
2. Vérifier les conflits : deux canaux sur la même adresse DMX dans le même univers.
3. Vérifier les dépassements : adresse de départ + nombre de paramètres au-delà de 512.
4. Vérifier les trous suspects : canaux patchés sans type, types sans adresse, adresses en double partiel.
5. Vérifier la cohérence des univers : répartition, univers presque pleins, projecteurs multi-paramètres à cheval.
6. Produire un rapport en trois sections : bloquant, à vérifier, propre. Aucune modification du show sans confirmation explicite de l'utilisateur.
7. Proposer les corrections une par une, jamais en bloc, et attendre validation avant chaque écriture.

## Règles de sécurité

- Lecture seule par défaut.
- Aucune écriture dans le show sans confirmation explicite, canal par canal.
- Ne jamais repatcher pendant un spectacle en cours sans demande explicite.
- Signaler toute adresse en conflit avant de proposer un déplacement.

## Exemple de rapport

Bloquant : canal 45 et canal 112 partagent l'adresse 2/101.
À vérifier : univers 3 rempli à 96 %, canal 78 patché sans type.
Propre : aucun dépassement au-delà de 512, 214 canaux vérifiés.

## Limites

- Ne remplace pas un contrôle physique sur le plateau.
- Ne connaît pas le câblage réel : un patch propre peut quand même avoir un câble débranché.

## Test des projecteurs, canal par canal

Après le rapport de patch, et uniquement sur demande explicite, tester les projecteurs un par un :

1. Pour chaque canal, identifier le type de machine et ses paramètres réels avant tout envoi : intensité, pan, tilt, couleur, gobo, zoom, focus, shutter, strobe, effets.
2. Tester dans un ordre sûr : intensité basse d'abord, puis couleur, puis gobo, puis pan/tilt en petits déplacements lents, jamais de course complète d'un coup.
3. Adapter le test au type : un projecteur traditionnel ne reçoit que l'intensité ; une lyre reçoit pan/tilt limités ; un changeur de couleur ne reçoit pas de gobo ; aucun paramètre absent du type n'est envoyé.
4. Garde-fous anti-dommage :
   - Jamais de valeurs extrêmes ou hors plage constructeur.
   - Jamais de strobe rapide prolongé, jamais de shutter fermé avec lampe à pleine puissance prolongée.
   - Pan/tilt : déplacements progressifs, pas de butée forcée, pas de retournement brutal.
   - Pas de test de lampe strike/reset sans demande explicite séparée.
   - Intensité de test plafonnée par défaut, montée progressive.
5. Un seul projecteur à la fois, retour à zéro ou à l'état précédent après chaque test, sauf demande contraire.
6. Arrêt immédiat du test sur demande, et rapport final : canal, type, paramètres testés, résultat, anomalies.
7. Aucun test pendant un spectacle ou en présence de public sans demande explicite.
