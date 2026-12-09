# Politique de sécurité NexaNotes

## 1. Ce qui bloque la fusion

Une pull request ne peut pas être fusionnée dans `main` si l'un de ces contrôles échoue :

| Contrôle | Ce qu'il vérifie | Quand il bloque |
|---|---|---|
| `build-test` | Tests et construction de l'image | Un test échoue |
| `sast` | Failles dans le code (Semgrep) | Une alerte de gravité ERROR |
| `secrets` | Secrets dans l'historique (Gitleaks) | Un secret est détecté |
| `sca` | Bibliothèques Python vulnérables (Trivy) | Une CVE CRITICAL ou HIGH avec correctif disponible |
| `image-scan` | Image Docker (Trivy) : CVE, configuration, secrets | Une CVE CRITICAL ou HIGH avec correctif disponible, ou une mauvaise configuration CRITICAL ou HIGH |

Les CVE sans correctif disponible ne bloquent pas (`ignore-unfixed: true`), mais elles sont suivies et revues à chaque mise à jour.
Les gravités MEDIUM et LOW ne bloquent pas, elles sont corrigées selon les délais ci-dessous.

## 2. Délais de correction

Le délai commence le jour où la vulnérabilité est détectée.

| Gravité | Délai maximum |
|---|---|
| CRITICAL | 48 heures |
| HIGH | 7 jours |
| MEDIUM | 30 jours |
| LOW | Prochaine mise à jour planifiée |

Comme CRITICAL et HIGH bloquent la fusion, ils doivent être corrigés avant de pouvoir fusionner, ou faire l'objet d'une exception (voir ci-dessous).

## 3. Exceptions

Une exception est un accord temporaire pour ne pas corriger une vulnérabilité tout de suite. Elle est écrite dans `.trivyignore`.

Chaque exception doit contenir :

- l'identifiant de la CVE
- la justification : pourquoi la correction est impossible ou pourquoi le risque est acceptable
- le responsable : une personne nommée
- le ticket de suivi
- une date d'expiration `exp:AAAA-MM-JJ`

Exemple :

```
# Justification : migration vers Flask 3 impossible avant la livraison, fonction concernée non utilisée en production
# Responsable : Hidous Mohamed
# Ticket : SEC-123
CVE-2024-34069 exp:2027-02-28
```

Règles de validation :

- Toute exception passe par une pull request, relue et approuvée par une personne autre que son auteur.
- Durée maximale : 90 jours. Au-delà, il faut la renouveler avec une nouvelle justification.
- À l'expiration, le contrôle bloque de nouveau : l'exception n'est jamais permanente.

## 4. Ce qui est interdit

- Mettre une exception sans date d'expiration, sans responsable ou sans ticket
- Ignorer un dossier ou un fichier entier à la place d'une CVE précise
- Désactiver un job, le rendre non obligatoire, ou mettre `exit-code: "0"` pour qu'il ne bloque plus
- Baisser la gravité d'un contrôle pour faire passer une pull request
- Pousser directement sur `main` ou forcer un push
- Écrire un mot de passe, une clé ou un jeton dans le code ou dans l'historique Git
- Utiliser l'étiquette `latest` pour une image Docker
- Faire tourner l'application avec l'utilisateur root dans le conteneur
- Utiliser une action GitHub par tag à la place de son SHA complet

## 5. Révision

Cette politique est relue à chaque changement de pipeline. Elle doit toujours correspondre aux options des jobs de `.github/workflows/ci.yml`.
