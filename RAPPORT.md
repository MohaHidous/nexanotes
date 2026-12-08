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

- Nombre de CVE HIGH/CRITICAL avant / après (trivy fs, trivy image) :
- Exceptions déclarées (.trivyignore) et justification :
- Contrôles Checkov en échec avant / après, suppressions justifiées :

## Jour 3 · DAST, SBOM et pipeline complet

- Alertes ZAP avant / après :
- SBOM : nombre de composants, dont transitifs ; composant le plus surprenant :
- Branche piège : quel job a arrêté chaque faille ?
- Mini-audit : non-conformités trouvées et corrections proposées :