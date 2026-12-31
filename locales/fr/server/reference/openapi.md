---
title: Spécification OpenAPI
description: "Consultez la spécification OpenAPI 3.2 d’Apprise Server en local avec Swagger UI."
sidebar:
  order: 3
---

La [spécification OpenAPI 3.2](https://github.com/caronc/apprise-api/blob/master/openapi.yaml) décrit les requêtes et les réponses d’Apprise Server. Le champ `openapi` indique la version du format et `info.version` celle du serveur.

## Consulter l’API en local

Exécutez cette commande à la racine du dépôt du serveur.

```bash
docker compose -f docker-compose.openapi.yml up -d
```

Ouvrez [Swagger UI](http://127.0.0.1:8001/). Cette commande lance uniquement l’interface de documentation. Après **Try it out**, le bouton **Execute** envoie une requête réelle au serveur sélectionné. Utilisez des identifiants et des données de test.

Pour arrêter l’interface, exécutez `docker compose -f docker-compose.openapi.yml down`.
