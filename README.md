# NovaSphere : infrastructure web multi-environnements

Infrastructure web sur AWS en deux environnements, `dev` et `prod`, décrite en Terraform et livrée par GitHub Actions. Chaque environnement sert une page via un Application Load Balancer, devant un groupe d'auto-scaling de deux instances qui lisent leur secret dans Parameter Store au démarrage.

- Module de la pile web : [terraform-aws-webstack-moadh](https://github.com/Mdh931/terraform-aws-webstack-moadh), appelé par tag
- Architecture et décisions : [ARCHITECTURE.md](ARCHITECTURE.md)
- Sécurité, secrets et scan : [SECURITE.md](SECURITE.md)
- Règles d'équipe : [CONTRIBUTING.md](CONTRIBUTING.md)

## Prérequis

| Outil | Version | Rôle |
|---|---|---|
| Terraform | 1.11 ou plus (1.17.2 dans la CI) | `use_lockfile`, variables `ephemeral` et `value_wo` |
| AWS CLI | v2 | Création du bucket de state, vérifications |
| GitHub CLI (`gh`) | récente | Secrets du dépôt, suivi des runs |
| Git | récente | |

Comptes : un **AWS Academy Learner Lab** (région `us-east-1`) et un compte **GitHub** avec une clé SSH.

## 1. Identifiants du lab

À chaque **Start Lab**, les identifiants de session changent (validité : 4 heures).

1. Dans le lab : **AWS Details → AWS CLI : Show**.
2. Copier le bloc dans `~/.aws/credentials`.
3. Vérifier :

```bash
aws configure set region us-east-1
aws sts get-caller-identity
```

## 2. Bucket de state (une seule fois)

Le lab interdit la ressource Terraform `aws_s3_bucket` : le bucket se crée à la CLI. Son nom doit être unique, d'où l'identifiant du compte.

```bash
BUCKET=novasphere-moadh-tfstate-$(aws sts get-caller-identity --query Account --output text)
aws s3api create-bucket --bucket $BUCKET --region us-east-1
aws s3api put-bucket-versioning --bucket $BUCKET --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket $BUCKET --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-public-access-block --bucket $BUCKET --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Si le nom diffère de celui de `envs/*/backend.tf`, mettre à jour le champ `bucket` dans les deux fichiers.

## 3. Préparer le dépôt GitHub (une seule fois)

Secrets du dépôt : les trois identifiants du lab, et un secret applicatif par environnement.

```bash
gh auth login
./scripts/ci-secrets.sh <compte>/<depot>
openssl rand -hex 16 | gh secret set APP_SECRET_DEV --repo <compte>/<depot>
openssl rand -hex 16 | gh secret set APP_SECRET_PROD --repo <compte>/<depot>
```

Dans **Settings** du dépôt :
- **Environments** : créer `dev`, et `prod` avec des relecteurs requis (*Required reviewers*) ;
- **Branches** : protéger `main` (pull request obligatoire avec une approbation, approbations annulées par un nouveau push, pas de force-push, règle appliquée aux administrateurs) ;
- **Collaborators** : inviter chaque membre avec le droit d'écriture.

## 4. Déployer

Tout déploiement passe par la chaîne d'intégration, jamais à la main :

1. Créer une branche, faire la modification, ouvrir une **pull request**.
2. La CI lance `fmt`, `validate`, le scan **checkov** et le **plan** de dev et de prod, posté en commentaire de la PR.
3. Après relecture, **merger** : la CI applique dev à partir du fichier de plan.
4. Le job de prod attend l'**approbation** d'un relecteur (onglet **Actions → Review deployments**), puis applique prod.

Pour redéployer sans modification (par exemple après une destruction), relancer le dernier apply :

```bash
gh run rerun $(gh run list --workflow terraform-apply.yml --event push --limit 1 --json databaseId --jq '.[0].databaseId')
```

## 5. Vérifier

```bash
for env in dev prod; do
  DNS=$(aws elbv2 describe-load-balancers --names novasphere-$env-alb --query 'LoadBalancers[0].DNSName' --output text)
  curl -s http://$DNS | grep -E 'h1|Environnement|Secret'
done
```

Chaque page affiche son environnement et « Secret chargé : oui » avec une empreinte tronquée, jamais la valeur du secret.

Détection de dérive (compare l'infrastructure réelle au code, échoue si elle diffère) :

```bash
gh workflow run terraform-apply.yml
```

## 6. Travailler en local

Les membres sans identifiants AWS lancent seulement `fmt` et `validate` :

```bash
terraform fmt -check -recursive
cd envs/dev && terraform init -backend=false && terraform validate
```

Avec les identifiants du lab, pour lire un plan :

```bash
cd envs/dev
cp terraform.tfvars.example terraform.tfvars   # à adapter, jamais versionné
export TF_VAR_app_secret=$(openssl rand -hex 16)
terraform init
terraform plan
```

## 7. Détruire

Les ressources facturées à l'heure sont détruites à la fin de chaque session de travail. Le bucket de state est conservé.

```bash
export TF_VAR_app_secret=x
cd envs/prod && terraform init && terraform destroy
cd ../dev && terraform init && terraform destroy
```

## Arborescence

```
.github/workflows/
  terraform-pr.yml        fmt, validate, checkov, plan en commentaire de PR
  terraform-apply.yml     apply dev au merge, apply prod approuvé, dérive à la demande
envs/
  dev/                    backend, réseau, secret, appel du module
  prod/                   mêmes fichiers ; seuls backend.tf et les variables diffèrent
scripts/ci-secrets.sh     identifiants du lab vers les secrets du dépôt
```

## Reprendre une session

1. **Start Lab**, puis mettre à jour `~/.aws/credentials`.
2. `./scripts/ci-secrets.sh` pour mettre à jour les secrets du dépôt.
3. Redéployer (section 4) et vérifier (section 5).
