# Communication Brief-UAS

Brief-UAS : outil web de préparation de mission drone (France), pour télépilotes pros solo et entreprises. En ligne depuis le 27/11/2026. Canaux : LinkedIn + Facebook, 3 posts/semaine. Facebook programmé via Metricool (à valider) ; LinkedIn programmé par Théo en natif.

Ce dépôt est PUBLIC (il héberge les images des posts) : n'y écrire aucune information confidentielle.

## Délégation

| Tâche | Qui | Modèle |
|---|---|---|
| Veille (questions télépilotes, actus DGAC/EASA, concurrents) | sous-agent `veille-telepilotes` → `veille/AAAA-MM-JJ.md` | Haiku |
| Stats de la semaine | sous-agent `stats-metricool` → `/mnt/project-files/stats/AAAA-MM-JJ.csv` (privé, hors dépôt) | Haiku |
| Déclinaison LinkedIn/Facebook d'un post validé | sous-agent `declinaison-posts` : `posts/valides/` → `posts/declines/` | Sonnet |
| Ligne éditoriale, calendrier, textes principaux, script vidéo pub, tout contenu réglementaire (catégories A1/A2/A3, STS, zones) | agent principal | Opus |

Circuit d'un post : `posts/brouillons/` (Opus) → validation Théo → `posts/valides/` → `posts/declines/` (Sonnet) → relecture Opus → Metricool.

### Règles
- Opus vérifie un échantillon des données des sous-agents avant de les utiliser (au moins 2 liens de veille ouverts, 2 lignes de stats recoupées avec Metricool). Une donnée non vérifiable n'est pas utilisée.
- Aucun contenu réglementaire publié sans relecture de Théo.
- Ne jamais évoquer publiquement les intégrations en discussion ni les fonctionnalités non annoncées. La liste nominative est tenue hors de ce dépôt (mémoire du projet), car le dépôt est public.
- Rien n'est programmé dans Metricool sans validation explicite de Théo. Aucun sous-agent n'a d'accès en écriture à Metricool.
- Ne jamais citer FlyBy. Sources officielles uniquement pour le réglementaire.
