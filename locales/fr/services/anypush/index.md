---
title: "Notifications anypush"
description: "Envoyer des notifications push vers un téléphone Android via un canal anypush."
sidebar:
  label: "anypush"

source: https://anypush.app

schemas:
  - anypush

body_formats:
  - text

sample_urls:
  - anypush://{token}
  - anypush://{token}?priority=high&url=https://example.com
  - https://api.anypush.app/h/{token}

limits:
  - name: "Titre"
    max_chars: 256
  - name: "Corps"
    max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[anypush](https://anypush.app) est une application Android qui reçoit des notifications push sur des canaux. Chaque canal a sa propre adresse, et tout ce qui peut envoyer une requête web à cette adresse peut envoyer une notification sur votre téléphone.

1. Installez l'application anypush depuis Google Play.
2. Créez un canal dans l'application et copiez son adresse. Elle ressemble à `https://api.anypush.app/h/YOUR_CHANNEL_TOKEN`.
3. Utilisez le jeton à la fin de l'adresse dans votre URL Apprise, ou utilisez l'adresse complète telle quelle.

:::caution
L'adresse du canal est secrète. Toute personne qui la connaît peut envoyer des notifications sur votre téléphone.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `anypush://{token}`
- `anypush://{token}?priority={priority}&url={url}`
- `https://api.anypush.app/h/{token}`

Chaque URL Apprise envoie vers un seul canal. Pour atteindre plusieurs canaux, ajoutez une URL pour chacun.

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                                         |
| -------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Oui         | Le jeton à la fin de l'adresse de votre canal.                                                                                                                                      |
| priority | Non         | `low`, `normal` ou `high`. La valeur par défaut est `normal`. `min` est traité comme `low`, `default` et `moderate` comme `normal`, et `max`, `urgent` et `emergency` comme `high`. |
| url      | Non         | Une adresse web (`http` ou `https`) qui s'ouvre lorsque l'on touche la notification.                                                                                                |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification simple :

```bash
apprise -vv -t "nightly-backup" -b "Échec de la sauvegarde sur nas" \
   anypush://YOUR_CHANNEL_TOKEN
```

Envoyer une notification de priorité haute qui ouvre un journal lorsqu'on la touche :

```bash
apprise -vv -t "nightly-backup" -b "Échec de la sauvegarde sur nas" \
   "anypush://YOUR_CHANNEL_TOKEN?priority=high&url=https://example.com/logs/42"
```

L'adresse du canal copiée depuis l'application fonctionne aussi comme URL Apprise :

```bash
apprise -vv -b "Échec de la sauvegarde sur nas" \
   https://api.anypush.app/h/YOUR_CHANNEL_TOKEN
```
