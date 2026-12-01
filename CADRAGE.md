# Fiche de cadrage

## Équipe

| Rôle | Membre |
|---|---|
| Membre | Moadh Belhadri |
| Référent Git | Moadh Belhadri |
| Référent AWS (Learner Lab qui porte l'infrastructure) | Moadh Belhadri |
| Suppléant | Aucun (projet réalisé seul) |

## Contexte métier

NovaSphere est une jeune entreprise qui propose un portail d'information à ses clients. Elle veut une vitrine web toujours disponible, servie sur deux environnements : `dev` pour valider les changements, `prod` pour les clients. Toute modification doit passer par une revue et un déploiement automatisé, et aucun secret ne doit apparaître hors de son coffre. L'équipe doit pouvoir reconstruire l'ensemble à partir du code en quelques minutes.

## Ce que servent les instances

Une page HTML servie par nginx, qui affiche le titre de l'application, l'environnement, le nom de l'instance qui répond, et la preuve que le secret a été chargé (empreinte tronquée, jamais la valeur).

## Extension choisie

**Tests de module** : des tests `terraform test` sur le module de l'équipe, exécutés dans sa CI. Ils exigent seulement Terraform 1.7 ou plus pour les fournisseurs simulés ; aucune ressource AWS supplémentaire.

## Ce qui est écarté, et pourquoi

| Écarté | Raison |
|---|---|
| HTTPS | Pas de domaine dans le lab, certificat autosigné seulement |
| NAT Gateway, subnets privés | Coût ; non requis par le socle |
| Base de données | Hors besoin d'une page vitrine |
| Fédération OIDC appliquée | Refusée par le lab ; documentée en fichier `.exemple` |
