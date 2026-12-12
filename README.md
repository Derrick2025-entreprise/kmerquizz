# KmerQuiz

API REST de quiz développée avec **Spring Boot**, sécurisée par **JWT** et gestion fine des rôles et permissions.

## Stack technique

- Java 17, Spring Boot 3 (Web, Data JPA, Security, Validation, Actuator)
- MariaDB / MySQL
- JWT (access token + refresh token)
- Logback (logs par profil, journal d'audit)
- Maven Wrapper, Checkstyle, JaCoCo
- GitHub Actions (CI)

## Fonctionnalités

- Inscription, connexion et rafraîchissement du token (`/api/auth/**`)
- Gestion des utilisateurs, catégories, difficultés, questions et quiz
- Contrôle d'accès par rôle (`ADMIN`, `PLAYER`) et par permission (`quiz:read`, `question:create`, …)
- Compte administrateur créé au démarrage
- Endpoints de supervision via Spring Boot Actuator

## Lancer le projet en local

### Prérequis

- JDK 17
- Une base MariaDB ou MySQL accessible sur `localhost:3306`

### Configuration

Les valeurs sensibles sont lues depuis des variables d'environnement ou depuis un fichier `secrets.properties` à la racine (ignoré par Git) :

```properties
app.jwt.secret=une-cle-secrete-longue-et-aleatoire
spring.datasource.password=mot-de-passe-de-la-base
```

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `DB_URL` | URL JDBC de la base | `jdbc:mariadb://localhost:3306/kmr_quiz` |
| `DB_USERNAME` / `DB_PASSWORD` | Identifiants de la base | `root` / vide |
| `JWT_SECRET` | Clé de signature des JWT | **obligatoire** |
| `ADMIN_PSEUDO` / `ADMIN_PASSWORD` / `ADMIN_EMAIL` | Compte admin créé au démarrage | `admin` / `admin` / `admin@gmail.com` |
| `CORS_ALLOWED_ORIGINS` | Origines front autorisées | `http://localhost:5173,…` |

### Démarrage

```bash
./mvnw spring-boot:run
```

L'API écoute sur http://localhost:8080 (profil `dev` par défaut).

## Utilisation de l'API

1. Créer un compte : `POST /api/auth/register`
2. Se connecter : `POST /api/auth/login` → renvoie un JWT
3. Appeler les ressources protégées avec le header `Authorization: Bearer <token>`

| Ressource | Endpoint |
|---|---|
| Catégories | `/api/categories` |
| Difficultés | `/api/difficulties` |
| Questions | `/api/questions` |
| Quiz | `/api/quizzes` |
| Utilisateurs | `/api/users` |
| Santé | `/actuator/health` |

## Qualité et tests

```bash
./mvnw checkstyle:check   # lint
./mvnw verify             # build, tests unitaires et d'intégration, couverture JaCoCo
```

## Intégration continue

Le workflow [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml) lance à chaque push le lint Checkstyle, le build, les tests et la couverture. Il publie les rapports de tests et le JAR en artefacts.
