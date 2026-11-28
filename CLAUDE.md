# Communication Brief-UAS

Brief-UAS : outil web de préparation de mission drone (France), pour télépilotes pros solo et entreprises. En ligne depuis le 27/11/2026. Canaux : LinkedIn + Facebook, 3 posts/semaine. Facebook programmé via Metricool (à valider) ; LinkedIn programmé par Théo en natif.

Ce dépôt est PUBLIC : il sert à héberger les images des posts et la veille. Aucune information confidentielle, aucune statistique, aucun brouillon ici (textes et stats : dossier privé du projet).

## Délégation

| Tâche | Qui | Modèle |
|---|---|---|
| Veille (questions télépilotes, actus DGAC/EASA, concurrents) | sous-agent `veille-telepilotes` → `veille/AAAA-MM-JJ.md` | Haiku |
| Stats, ligne éditoriale, calendrier, textes LinkedIn/Facebook, script vidéo pub, tout contenu réglementaire (A1/A2/A3, STS, zones) | agent principal | Opus |

Stats et déclinaisons restent à l'agent principal : trop courtes pour qu'une délégation fasse gagner quelque chose.

### Règles
- Opus vérifie un échantillon de la veille avant usage (au moins 2 sujets recoupés avec la source ou la base réglementaire). Une donnée non vérifiable n'est pas utilisée.
- Les questions réelles de télépilotes (groupes, commentaires) fournies par Théo passent avant la veille web.
- Aucun contenu réglementaire publié sans relecture de Théo.
- Ne jamais évoquer publiquement les intégrations en discussion ni les fonctionnalités non annoncées. La liste nominative est tenue hors de ce dépôt (mémoire du projet).
- Rien n'est programmé dans Metricool sans validation explicite de Théo. Aucun sous-agent n'a d'accès à Metricool.
- Ne jamais citer FlyBy. Sources officielles uniquement pour le réglementaire.
