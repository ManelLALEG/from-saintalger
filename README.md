# SaintAlger

*From Alger to the Alps.* Un site pour décider d'un voyage au ski en groupe.

Site : https://manellaleg.github.io/from-saintalger/

## Rôles

- **Organisateur** : règle les stations, périodes, logements, budgets et l'équipe, compte les votes, clôt le vote.
- **Invité** : vote, et propose une autre station ou une autre date en commentaire.

## Fonctionnement

- Une seule page HTML, CSS et JavaScript, sans serveur. Les données restent dans le navigateur (`localStorage`).
- Tout circule par liens : `#s=` les réglages et résultats, `#b=` un vote, `#a=` la sauvegarde de l'organisateur (à garder pour soi).
- Les rôles protègent l'interface. Il n'y a pas de comptes ni d'authentification : l'exemplaire de l'organisateur fait foi.
