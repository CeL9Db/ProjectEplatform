# Lanzz Store – plateforme de vente de jeux vidéo

Application web full-stack en **Java / Spring Boot** : un catalogue de jeux vidéo, une fiche détaillée par jeu, la création de compte, la connexion et un panier.

## Fonctionnalités

| Fonctionnalité | Détail |
| --- | --- |
| Catalogue | Page d'accueil avec tous les jeux de la base et un jeu mis en avant |
| Fiche jeu | Images, vidéo, éditeur, prix, restriction d'âge, date de sortie |
| Inscription | Vérification que l'e-mail n'existe pas déjà, mot de passe chiffré avec **BCrypt** |
| Connexion | Vérification du mot de passe chiffré, utilisateur gardé dans la `HttpSession` |
| Panier | Ajout d'un jeu en AJAX (réponse JSON), suppression, contenu gardé dans la session |
| Interface | Pages JSP/JSTL, thème sombre, animations CSS, notifications JavaScript |

## Technologies

- **Backend** : Java 17, Spring Boot 3.5 (Spring MVC, Spring Data JPA, Spring Security), Hibernate
- **Base de données** : PostgreSQL
- **Frontend** : JSP / JSTL, CSS, JavaScript
- **Outils** : Maven, Docker, Docker Compose
- **Tests** : JUnit 5, Mockito, MockMvc

## Architecture

Le projet suit le modèle **MVC** :

```
src/main/java/com/lanzzStore/
├── LanzzPlatform.java      # point d'entrée Spring Boot
├── config/Securitycfg.java # configuration Spring Security + encodeur BCrypt
├── controller/controller.java  # toutes les routes (pages, inscription, connexion, panier)
├── interfaces/             # repositories Spring Data JPA (JeuInterface, ClientInterface)
└── model/                  # entités JPA (Jeu, Client, Fournisseur, Createur, Visuel...)
src/main/webapp/
├── WEB-INF/*.jsp           # vues
├── style/                  # CSS (composants + mise en page responsive)
└── JS/anim.js              # animations et interactions
init.sql                    # dump de la base PostgreSQL (structure des tables)
```

Une requête passe par le **contrôleur**, qui récupère les données via un **repository JPA**, les ajoute au `Model`, puis renvoie le nom d'une **vue JSP**.

## Lancer le projet

### Avec Docker (le plus simple)

```bash
git clone https://github.com/CeL9Db/ProjectEplatform.git
cd ProjectEplatform
docker-compose up --build
```

Puis ouvrir http://localhost:8080. Les détails sont dans [DOCKER_README.md](DOCKER_README.md).

### Sans Docker

Prérequis : JDK 17, Maven, PostgreSQL avec une base `register`.

```bash
# importer la structure de la base
psql -U postgres -d register -f init.sql

# lancer l'application
mvn spring-boot:run
```

Les identifiants de la base se changent avec les variables d'environnement `DB_HOST`, `DB_PORT`, `DB_USER` et `DB_PASSWORD` (voir `src/main/resources/application.properties`).

### Lancer les tests

```bash
mvn test
```

Les tests n'ont pas besoin de base de données : les repositories sont simulés avec Mockito.

## Routes principales

| Méthode | Route | Rôle |
| --- | --- | --- |
| GET | `/` | Catalogue |
| GET | `/selectedJeu?id=` | Fiche d'un jeu |
| GET / POST | `/registerPage`, `/register` | Inscription |
| GET / POST | `/loginPage`, `/login` | Connexion |
| GET | `/personalPage` | Espace client |
| POST | `/addToFav` | Ajout au panier (JSON) |
| GET | `/supprimer_article?id_produit=` | Retire l'article à cette position du panier |
| GET | `/favorPage` | Panier |

## Prochaines étapes

- Protéger les pages de l'espace client avec Spring Security (aujourd'hui toutes les routes sont accessibles) et réactiver la protection CSRF
- Déconnexion
- Paiement (PayPal en mode sandbox) et envoi automatique de la clé du jeu par e-mail
- Recherche avancée (filtres par genre, plateforme, prix)
- Commentaires sur les jeux
