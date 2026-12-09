# RAPPORT DevSecOps · NexaNotes

Nom(s) : Hidous Mohamed
Dépôt GitHub : <https://github.com/MohaHidous/nexanotes>

## Jour 1 · Pipeline CI, SAST et secrets

- Lien de la première exécution verte : <https://github.com/MohaHidous/nexanotes/actions/runs/47847208360>
- Durée du job build-test : 45 secondes
- Capture de la protection de branche : ![Capture de la branche](screen/capture-branch.png)
- Capture de la preuve du refus de push direct : ![Push direct refusé](screen/push-direct.png)

### Questions

- Règles maison (rules/) :
  - sqli-string-concat : détecte les requêtes SQL construites par concaténation ou f-string dans un execute(), risque d'injection SQL.
  - unsafe-yaml-load : détecte yaml.load() avec un Loader non sûr, qui permet d'instancier des objets Python arbitraires.
- Pourquoi fetch-depth: 0 : checkout ne récupère que le dernier commit par défaut, donc un secret supprimé d'un ancien commit passerait inaperçu. Avec 0, tout l'historique est scanné.
- Pourquoi --redact : les logs de la CI sont lisibles par tous, et sans cette option Gitleaks afficherait le secret en clair.

- Findings Semgrep (règle, fichier:ligne, décision, justification) :

| Règle | Fichier:ligne | Gravité | Décision | Justification |
|---|---|---|--- |--- |
| rules.sqli-string-concat | app/routes.py:52 | ERROR | Corrigé | Requête SQL construite par concaténation avec q (injection SQL), remplacée par une requête paramétrée (placeholder ?). Test ajouté avec la charge x' OR '1'='1 |
| python.flask.security.injection.tainted-sql-string | app/routes.py:53 | ERROR | Corrigé | Même faille que la règle maison, détectée par le registre p/python : donnée utilisateur concaténée dans une requête SQL. Corrigée par le même changement |
| rules.unsafe-yaml-load | app/routes.py:61 | ERROR | Corrigé | yaml.load avec yaml.Loader permet d'instancier des objets Python arbitraires, remplacé par yaml.safe_load, erreur 400 si le YAML est invalide |
| python.lang.security.deserialization.avoid-pyyaml-load.avoid-pyyaml-load | app/routes.py:61 | ERROR | Corrigé | Même faille que la règle maison, détectée par le registre p/python (désérialisation dangereuse avec yaml.load). Corrigée par le même changement |

Les 4 findings correspondent à 2 failles réelles (injection SQL et désérialisation YAML), chacune détectée à la fois par une règle maison et par une règle du registre p/python. Aucun faux positif.

- Findings Gitleaks (règle, fichier, décision, justification) :

| Règle | Fichier:ligne | Décision | Justification |
|---|---|---|---|
| generic-api-key | app/config.py:8 | Exception justifiée | Clé PAPERVAULT_API_KEY traitée comme réelle. 1. Révoquée chez le fournisseur (étape simulée). 2. Le code lit maintenant la clé depuis la variable d'environnement PAPERVAULT_API_KEY. 3. La clé reste dans l'historique (commit 645ccb2), donc Gitleaks échoue toujours : l'empreinte est déclarée dans .gitleaksignore avec un commentaire |

- Preuve des échecs puis du pipeline vert :
  - Pipeline en échec (sast et secrets rouges, PR #2) : <lien du run en échec> ![Échec sast et secrets](screen/echec-sast-secrets.png)
  - Pipeline vert après corrections (build-test, sast, secrets) : <https://github.com/MohaHidous/nexanotes/actions/runs/48037165220> ![Pipeline vert](screen/capture-vert.png)
- Status checks obligatoires sur main (build-test, sast, secrets) : ![Status checks obligatoires](screen/status-checks.png)

## Jour 2 · Dépendances, image et IaC

### TP 3 · Scan des dépendances et de l'image (Trivy)

Deux jobs ont été ajoutés au pipeline : `sca` (Trivy en mode `fs`, sur `requirements.txt`) et `image-scan` (Trivy sur l'image Docker construite dans la CI). Les deux bloquent sur les failles CRITICAL et HIGH qui ont un correctif (`ignore-unfixed: true`). L'action Trivy est épinglée par SHA de commit.

**Nombre de CVE HIGH/CRITICAL avant / après**

| Scan | Avant | Après |
|---|---|---|
| `trivy fs` (dépendances Python) | 5 HIGH | 0 |
| `trivy image` (image Docker) | 174 HIGH et 2 CRITICAL | 0 |

Captures « avant » : ![SCA avant](screen/jour2-sca-avant.png) ![Image avant](screen/jour2-image-avant.png) ![Checks avant](screen/jour2-avant-checks.png)

Capture « après » : ![Image après](screen/jour2-image-apres.png)

**Ce qui a été fait pour corriger**

- Dépendances : mise à jour dans `requirements.txt` (`flask>=3.0.3`, `werkzeug>=3.0.3`, `pyyaml>=6.0.2`, `requests>=2.32.3`, `urllib3>=2.8.0`, `gunicorn>=22.0.0`). Les 8 tests passent toujours.
- Image : Dockerfile durci.
  - Build en deux étapes : les outils de compilation ne se retrouvent pas dans l'image finale.
  - Image de base `python:3.12-slim` avec `apt-get upgrade` pour récupérer les correctifs système.
  - Utilisateur non root (`USER 10001`, `appuser`).
  - Fichier `.dockerignore` pour ne pas copier `.git`, `venv`, les tests et les captures dans l'image.
  - Démarrage avec `gunicorn` au lieu du serveur de développement Flask.

**Exceptions déclarées (.trivyignore) et justification**

| CVE | Pourquoi | Date limite |
|---|---|---|
| CVE-2024-34069 | Faille de werkzeug liée au débogueur. Le débogueur n'est jamais activé en production (l'image démarre avec gunicorn, pas avec `flask run --debug`), donc la faille n'est pas exploitable ici. | `exp:2027-03-08` |

L'exception est écrite avec une date d'expiration : après cette date, Trivy la ignore plus et le pipeline échoue de nouveau, ce qui oblige à revoir la décision. La règle est écrite dans `SECURITY-POLICY.md`.

**SECURITY-POLICY.md** : fichier ajouté à la racine. Il contient :

- ce qui bloque le pipeline (CRITICAL et HIGH avec correctif) ;
- les délais de correction : CRITICAL 48 h, HIGH 7 jours, MEDIUM 30 jours ;
- le format d'une exception (identifiant, raison, date limite, personne responsable) ;
- la liste de ce qui est interdit (désactiver un scan, mettre une exception sans date).

**Pourquoi épingler une action par SHA plutôt que par tag ?** Un tag (`@v0.35.0`) peut être déplacé par le propriétaire du dépôt, ou par un attaquant qui prend son compte, vers un autre code. Le pipeline exécuterait alors ce code sans que personne ne le voie, avec accès aux secrets du dépôt. Un SHA de commit ne peut pas être modifié : on exécute toujours exactement le code qu'on a relu. Le commentaire `# v0.35.0` à côté du SHA garde la version lisible pour les humains.

Pipeline vert à la fin du TP 3 : ![TP3 vert](screen/jour2-tp3-vert.png)

Status checks obligatoires sur `main` après le TP 3 (5 checks) : ![Status checks](screen/jour2-status-checks.png)

### TP 4 · Scan de l'infrastructure (Checkov)

Un job `iac` a été ajouté au pipeline. Il installe Checkov et scanne le dossier `infra/` (Terraform) puis le dossier `k8s/` (Kubernetes), en deux commandes séparées (avec deux `-d` dans la même commande, la version de Checkov utilisée ne scannait plus Kubernetes).

**Contrôles Checkov en échec avant / après**

| Dossier | Avant | Après | Contrôles réussis après |
|---|---|---|---|
| `infra/` (Terraform) | 12 échecs | 0 | 26 |
| `k8s/` (Kubernetes) | 19 échecs | 0 | 89 |

Avant : ![Checkov avant](screen/jour2-checkov-avant.png)

Pipeline rouge à cause du job `iac` : ![iac rouge](screen/jour2-iac-rouge.png)

Après : ![Terraform après](screen/jour2-checkov-terraform-apres.png) ![Checkov après](screen/jour2-checkov-apres.png)

**Corrections Terraform (`infra/main.tf`)**

- Bucket S3 `exports` : accès public bloqué (`public_access_block`), ACL publique supprimée (`BucketOwnerEnforced`), chiffrement avec une clé KMS (rotation activée), versioning, règle de cycle de vie (suppression après 90 jours), journal d'accès.
- Security group `admin` : SSH (port 22) ouvert seulement à une adresse donnée par la variable `admin_cidr` (une validation refuse `0.0.0.0/0`), sortie limitée au port 443, description sur chaque règle.

**Corrections Kubernetes (`k8s/deployment.yaml`)**

- `privileged: true` remplacé par `privileged: false`.
- `allowPrivilegeEscalation: false`, toutes les capacités Linux retirées (`drop: ALL`).
- Exécution en non root avec l'utilisateur 10001, comme dans le Dockerfile.
- Système de fichiers en lecture seule, avec un dossier `/tmp` séparé (`emptyDir`) pour gunicorn.
- Profil `seccomp` `RuntimeDefault`, token du compte de service non monté.
- Demandes et limites de CPU et de mémoire.
- Sondes `readinessProbe` et `livenessProbe`.
- Image `nexanotes:1.0.0` (plus de `latest`) et `imagePullPolicy: Always`.
- Nouveau fichier `k8s/networkpolicy.yaml` : entrée autorisée seulement sur le port 5000, sortie autorisée seulement pour le DNS (port 53).

**Suppressions justifiées (`.checkov.yaml`)**

| Contrôle | Ressource | Raison | Ticket |
|---|---|---|---|
| CKV2_AWS_62 | bucket S3 `exports` | Aucun service ne lit des notifications d'événements sur ce bucket. | SEC-201 |
| CKV_AWS_144 | bucket S3 `exports` | La réplication entre régions sert à la reprise après sinistre. Le bucket est temporaire (suppression après 90 jours) et la réplication coûte cher. | SEC-202 |
| CKV2_AWS_5 | security group `admin` | Pas d'instance EC2 dans ce projet pour l'instant, donc rien ne l'utilise. Il sera attaché à la machine d'administration plus tard. | SEC-203 |
| CKV_K8S_43 | Deployment `nexanotes` | L'image n'est pas publiée dans un registre, donc il n'y a pas de digest `sha256`. À corriger quand l'image sera poussée dans un registre. | SEC-204 |

Chaque suppression est commentée dans le fichier avec sa raison et son ticket.

**Protection de `main`** : le job `iac` a été ajouté aux status checks obligatoires, ce qui fait 6 checks : build-test, sast, secrets, sca, image-scan, iac.

PR avec `iac` vert : ![iac vert](screen/jour2-iac-vert.png)

Status checks obligatoires (6) : ![6 checks](screen/jour2-status-checks-6.png)

## Jour 3 · DAST, SBOM et pipeline complet

- Alertes ZAP avant / après :
- SBOM : nombre de composants, dont transitifs ; composant le plus surprenant :
- Branche piège : quel job a arrêté chaque faille ?
- Mini-audit : non-conformités trouvées et corrections proposées :
