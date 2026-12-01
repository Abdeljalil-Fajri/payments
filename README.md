# Service Payments

Microservice de paiements de la Digital Banking Platform : bénéficiaires, virements internes, SEPA et instantanés, suivi des statuts.

## Accès via le Gateway

Toutes les routes passent par le Gateway (JWT obligatoire) sous `/api/payments/...`.
Le Gateway retire `/api` : le service reçoit `/payments/...`.
Adresse interne : `payments:8080` (réseau `banking-network-local`).
Côté Gateway : `PAYMENT_SERVICE_URL=http://payments:8080`.

Identité : le service lit l'en-tête `X-User-Id`, posé par le Gateway à partir du claim `userId` du JWT.
Il ne doit être joignable que par le Gateway (ne pas publier le port 8085 en production).

## Endpoints

| Méthode | Chemin | Rôle |
|---|---|---|
| POST | `/api/payments/beneficiaries` | Ajouter un bénéficiaire (`name`, `iban`, `bic` optionnel) |
| GET | `/api/payments/beneficiaries` | Lister ses bénéficiaires |
| POST | `/api/payments/transfers/internal` | Virement interne (`sourceIban`, `destinationIban`, `amount`, `reference`) |
| POST | `/api/payments/transfers/sepa` | Virement SEPA vers un bénéficiaire (`sourceIban`, `beneficiaryId`, `amount`, `reference`), max 10 000 € |
| POST | `/api/payments/transfers/instant` | Paiement instantané (mêmes champs), max 5 000 € |
| GET | `/api/payments/transfers` | 50 derniers virements |
| GET | `/api/payments/transfers/{id}` | Statut d'un virement |

Les trois POST de virement exigent l'en-tête `Idempotency-Key` (8 à 128 caractères : lettres, chiffres, `. _ : -`).
Rejouer la même clé renvoie le même résultat sans refaire le virement.

## Statuts et erreurs

Statuts : `PENDING`, `COMPLETED`, `FAILED` (avec `failureReason`).
Un virement SEPA est créé `PENDING` puis réglé par une tâche planifiée. En cas de rejet, le montant est remboursé.

| Code | Signification |
|---|---|
| 201 / 200 | Succès |
| 400 | Données invalides (IBAN, clé d'idempotence, devise) |
| 404 | Compte, bénéficiaire ou virement introuvable (ou appartenant à un autre client) |
| 409 | Bénéficiaire déjà existant |
| 422 | Solde insuffisant ou plafond dépassé |

## Configuration

| Variable | Rôle |
|---|---|
| `DB_URL` | URL JDBC PostgreSQL (ex. RDS, avec `?sslmode=require`) |
| `DB_USER` | Utilisateur de la base |
| `DB_PASSWORD` | Mot de passe (ne jamais le committer) |
| `SPRING_PROFILES_ACTIVE` | `prod` par défaut dans l'image : Swagger désactivé |

## Lancer en local

```
echo DB_PASSWORD=change_me_locally > .env
docker network create banking-network-local
docker compose up -d --build
curl http://localhost:8085/actuator/health
```

Flyway crée les tables au démarrage. Le Swagger est actif avec `SPRING_PROFILES_ACTIVE=dev`.

## Limites connues

- Les comptes sont dans la base de ce service ; le Gateway laisse penser que Core Banking devrait les porter.
- Les codes d'erreur (ex. 422 pour solde insuffisant) restent à aligner avec le contrat commun de l'équipe.
- Pas encore de test de concurrence (verrouillage des comptes non prouvé par un test).
- Le pipeline Jenkins (Gitleaks, Semgrep, Trivy) a été exécuté à la main, pas sur un serveur Jenkins.
