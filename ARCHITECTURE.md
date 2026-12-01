
```
                         Internet
                            │ HTTP 80
          ┌─────────────────▼──────────────────┐
          │  Application Load Balancer          │  SG alb : 80 depuis Internet,
          │  listener 80 → target group         │  sortie 80 vers SG web seulement
          └────────┬───────────────────┬────────┘
                   │ health check ELB  │
        ┌──────────▼───┐         ┌─────▼────────┐
        │ Instance web │         │ Instance web │  SG web : 80 depuis SG alb,
        │ us-east-1a   │         │ us-east-1b   │  sortie 443, aucun SSH
        └──────┬───────┘         └──────┬───────┘
               │   Auto Scaling Group (2 à 4) │
               └──────────────┬───────────────┘
                              │ HTTPS, profil IAM de l'instance
                   ┌──────────▼───────────┐
                   │ Parameter Store      │  /novasphere/<env>/app_secret
                   │ SecureString         │  écrit par Terraform (value_wo)
                   └──────────────────────┘

VPC par environnement (dev 10.10.0.0/16, prod 10.20.0.0/16) : deux subnets
publics sur deux zones, Internet Gateway, sans NAT Gateway.

State : bucket S3 versionné et chiffré, verrou natif,
        une clé par environnement (novasphere/dev, novasphere/prod).
```

## Composants

| Élément | Où | Rôle |
|---|---|---|
| Module `terraform-aws-webstack-moadh` | Dépôt séparé, appelé par tag | Security Groups, Launch Template, ALB, target group, listener, ASG |
| Module VPC du registre | `terraform-aws-modules/vpc/aws` | Réseau sur deux zones, sans NAT |
| `envs/dev`, `envs/prod` | Ce dépôt | Backend, réseau, secret, appel du module ; seuls la clé du backend et les variables diffèrent |
| Script de démarrage | `bootstrap.sh` du module, via `templatefile` | Installe nginx, lit le secret de son environnement, écrit la page |
| GitHub Actions | `.github/workflows` | Plan en PR, apply au merge, prod approuvée, dérive à la demande |

## Historique du module

| Version | Changement |
|---|---|
| v1.0.0 | Première pile web complète |
| v1.1.0 | Remplacement de l'ASG à chaque version du Launch Template (instance refresh interdit dans le lab) |
| v1.2.0 / v1.2.1 | Security Group des instances en règles en ligne ; correctif de description |
| v1.3.0 | Corrections du scan checkov (descriptions, sortie limitée à HTTPS) |
| v1.4.0 | Tests du module (extension) |

## Décisions et alternatives écartées

| Décision | Alternative écartée | Raison |
|---|---|---|
| State S3 avec `use_lockfile = true` | Table DynamoDB pour le verrou | Verrou natif de S3 depuis Terraform 1.10, une ressource de moins |
| Deux répertoires `envs/dev` et `envs/prod` | Workspaces Terraform | Exigé par le cahier des charges ; backends et états clairement séparés, différences visibles dans les variables |
| Subnets publics sans NAT Gateway | Subnets privés avec NAT | Coût de la NAT dans le lab ; les instances restent fermées par leur Security Group |
| Script de démarrage court | AMI préconstruite (Packer) | Plus simple et reproductible pour une page ; Packer reste une extension possible |
| Secret en `value_wo` dans Parameter Store | `value` classique, ou Secrets Manager | `value_wo` n'écrit jamais la valeur dans le state ; Parameter Store SecureString suffit et ne coûte rien |
| Nom de l'ASG lié à la version du Launch Template, `create_before_destroy` | `instance_refresh` | `autoscaling:StartInstanceRefresh` est refusé par la politique de l'organisation du lab. Le nouvel ASG est créé, Terraform attend que ses instances soient saines (`wait_for_elb_capacity`), puis détruit l'ancien : pas de coupure |
| Règles en ligne dans le Security Group des instances | Ressources de règles séparées | Avec des règles séparées, une règle ajoutée à la main est invisible pour Terraform. En ligne, le Security Group est géré en entier et toute règle en trop apparaît comme une dérive. Le SG de l'ALB garde des règles séparées pour éviter une dépendance circulaire |
| Sortie des instances limitée au port 443 | Sortie totale | Seuls les dépôts de paquets et Parameter Store sont nécessaires ; vérifié en remplaçant une instance |
| Zones fixées (`us-east-1a`, `us-east-1b`) | Lecture dynamique des zones | Le résultat ne change pas si AWS ajoute une zone (alerte checkov CKV_AWS_394) |
| Apply à partir du fichier de plan | `terraform apply` direct | Ce qui est appliqué est exactement ce qui a été planifié |
| Identifiants du lab en secrets GitHub | Fédération OIDC | Le lab refuse la création d'un fournisseur OIDC ; l'équivalent est documenté dans `envs/dev/ci_oidc_compte_classique.tf.exemple` |

## Points appris en cours de route

- Passer des règles séparées aux règles en ligne a demandé **deux applies** : au premier, la suppression des anciennes règles et la mise à jour du Security Group se sont croisées (`InvalidPermission.NotFound`). Le second passage a terminé la transition.
- Les descriptions de règles de Security Group n'acceptent pas les apostrophes : correctif v1.2.1, sans modifier le tag v1.2.0 déjà publié.

## Extension : tests du module

Des tests `terraform test` vérifient le module avec un fournisseur AWS simulé (`mock_provider`) : aucune ressource créée, aucun identifiant nécessaire. Ils contrôlent IMDSv2, le chiffrement des disques, le Security Group des instances, le health check ELB, le minimum de deux instances, le contenu du script de démarrage et les trois validations de variables. Ils tournent dans la CI du module à chaque pull request : affaiblir le module fait échouer la PR

