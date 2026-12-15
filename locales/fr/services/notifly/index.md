---
title: "Notifications Notifly"
description: "Déclenchez les workflows que vous créez dans Notifly pour un ou plusieurs abonnés, en leur transmettant le titre, le corps, le type et vos propres valeurs."
sidebar:
  label: "Notifly"

source: https://notifly.io/

schemas:
  - notifly

body_formats:
  - text

sample_urls:
  - notifly://{apikey}/{workflow}/{subscriber}
  - notifly://{apikey}/{workflow}/{subscriber1}/{subscriber2}/{subscriber3}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[Notifly](https://notifly.io/) est un service de notification hébergé. Vous créez un workflow dans le tableau de bord, et ce workflow décide comment chaque abonné est notifié (e-mail, SMS, push, chat ou dans l'application). La création d'un compte est gratuite, et l'offre gratuite inclut 10 000 événements par mois.

1. Créez une **clé API** dans la section **API Keys** de votre tableau de bord. Les clés appartiennent à un environnement (Development ou Production).
2. Créez un **Workflow** et notez son identifiant de déclenchement. C'est le `{workflow}` de l'URL.
3. Créez un **Subscriber** (abonné) et notez son identifiant d'abonné. C'est le `{subscriber}` de l'URL.

Apprise envoie le titre, le corps et le type de notification au workflow sous forme de valeurs `payload`, donc les modèles de votre workflow doivent les utiliser. Ajoutez-les à vos étapes de modèle :

- `{{payload.title}}` : le titre de la notification
- `{{payload.body}}` : le corps de la notification
- `{{payload.type}}` : l'une des valeurs `info`, `success`, `warning` ou `failure`

Un workflow qui n'utilise pas ces valeurs s'exécute quand même, mais le message qu'il envoie ne contiendra pas ce que vous avez transmis à Apprise.

## Syntaxe

La syntaxe valide est la suivante :

- `notifly://{apikey}/{workflow}/{subscriber}`
- `notifly://{apikey}/{workflow}/{subscriber1}/{subscriber2}/{subscriber3}`

Chaque `{subscriber}` déclenche le workflow avec sa propre requête.

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                                                   |
| ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Oui         | La **clé API** que vous avez créée dans votre tableau de bord Notifly.                                                                                        |
| workflow   | Oui         | L'identifiant de déclenchement du workflow à exécuter.                                                                                                        |
| subscriber | Oui         | L'identifiant de l'abonné à notifier. Plusieurs peuvent être indiqués dans le chemin de l'URL.                                                                |
| to         | Non         | Des identifiants d'abonnés supplémentaires. Plusieurs valeurs peuvent être séparées par des espaces et/ou des virgules.                                       |
| :key       | Non         | Ajoute `key` au `payload` envoyé à votre workflow. Par exemple, `?:order=1234` ajoute `"order": "1234"`. Utilisez-en autant que nécessaire, un par paramètre. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Notifly à un abonné :

```bash
# Supposons que notre {apikey} soit abc123
# Supposons que notre {workflow} soit apprise-alert
# Supposons que notre {subscriber} soit user-42
apprise -vv -t "Titre de Test" -b "Corps du Message de Test" \
   notifly://abc123/apprise-alert/user-42
```

Envoyer à deux abonnés et transmettre une valeur supplémentaire au workflow :

```bash
apprise -vv -t "Échec de la sauvegarde" \
   -b "La sauvegarde de cette nuit ne s'est pas terminée." \
   "notifly://abc123/apprise-alert/user-42/user-43?:server=db1"
```
