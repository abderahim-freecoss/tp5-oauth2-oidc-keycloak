# TP5 — OAuth 2.0 et OpenID Connect avec Keycloak

Ce TP montre comment connecter une interface Angular à Keycloak et protéger deux API Spring Boot avec des jetons JWT. Le service de commandes consulte le catalogue en transmettant le jeton de la requête.

## Démarrage

Prérequis : Docker et Docker Compose.

```sh
docker compose up --build -d
```

| Composant | Adresse locale |
| --- | --- |
| Interface Angular | http://localhost:4200 |
| Keycloak | http://localhost:8080 |
| API produits | http://localhost:8081/api/products |
| API commandes | http://localhost:8082/api/orders |

Keycloak importe le domaine `sdia` au démarrage. Les comptes de démonstration et les clients `angular-app` et `postman-client` sont définis dans [`keycloak/realm-demo.json`](keycloak/realm-demo.json).

## Tester les droits

1. Ouvrir l’interface et se connecter avec `alice` (`USER`) pour consulter les produits et commandes.
2. Se connecter avec `admin-sdia` (`USER` et `ADMIN`) pour tester la création. Les requêtes `POST /api/**` exigent le rôle `ADMIN`.
3. Pour tester les API directement, importer la [collection Postman](postman/SDIA-Keycloak.postman_collection.json).

Les [captures d’écran](docs/screenshots) illustrent la configuration Keycloak, la connexion et les écrans de produits et de commandes.

Pour arrêter les conteneurs, lancer `docker compose down`.
