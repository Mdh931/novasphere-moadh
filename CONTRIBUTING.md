# Règles de contribution

## Branches et pull requests

- On ne pousse jamais directement sur `main` : elle est protégée.
- Une branche par sujet, au nom explicite (`scan-checkov`, `module-v1.4.0`, `livrables`).
- On travaille par branches dans ce dépôt, jamais par fork : un workflow lancé depuis un fork ne reçoit pas les secrets.
- Chaque pull request est relue et approuvée par un autre membre avant le merge. On lit le plan posté en commentaire avant d'approuver.
- Une PR dont un check échoue (fmt, validate, checkov, plan) n'est pas mergée.

## Avant de pousser

```bash
terraform fmt -recursive
cd envs/dev && terraform init -backend=false && terraform validate
```

## Commits

- Messages courts, en français, qui disent ce que fait le commit (« Sortie des instances limitée à HTTPS »).
- Un commit par changement cohérent.
- Chacun commite sous son propre nom (`git config user.name`, `git config user.email`).

## Faire évoluer le module

1. Pull request sur le dépôt du module ; les tests du module doivent passer.
2. Après le merge, nouveau tag `vX.Y.Z`. Un tag publié n'est jamais modifié : une correction donne une nouvelle version.
3. Pull request sur ce dépôt pour passer `envs/dev` **et** `envs/prod` au nouveau tag, dans le même commit.

## Secrets

- Aucun secret dans le code, les tfvars versionnés, le script de démarrage ou les messages de commit.
- `terraform.tfvars` n'est jamais versionné ; on part de `terraform.tfvars.example`.
- Le secret applicatif passe par `TF_VAR_app_secret`, jamais par un fichier.
- Pour changer un secret : mettre à jour le secret GitHub, puis incrémenter `app_secret_version` dans une PR.
- Dans les workflows : permissions minimales, jamais de `pull_request_target`.

## Sessions de travail

- Au début : Start Lab, puis `./scripts/ci-secrets.sh` par le référent AWS.
- À la fin : destruction de dev et de prod. Rien ne tourne entre deux sessions.
