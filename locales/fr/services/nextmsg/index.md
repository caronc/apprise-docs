---
title: "Notifications NextMsg"
description: "Envoyez des notifications push sur votre iPhone ou téléphone Android avec l'app NextMsg, classées par canaux, avec Markdown et sans compte à créer."
sidebar:
  label: "NextMsg"

source: https://nextmsg.app

schemas:
  - nextmsg

has_image: false

body_formats:
  - markdown

sample_urls:
  - nextmsg://{key}
  - nextmsg://{key}/{channel}
  - nextmsg://{key}/{channel1}/{channel2}/{channelN}

limits:
  max_chars: 640
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

NextMsg est une application de notifications push à sens unique pour iPhone et Android. Aucun compte n'est à créer.

1. Installez NextMsg depuis l'[App Store](https://apps.apple.com/app/nextmsg-push-notifications/id6831546010) ou [Google Play](https://play.google.com/store/apps/details?id=app.nextmsg).
1. Ouvrez **Settings** -> **Send keys** dans l'application et copiez une clé d'envoi. Chaque clé commence par `nextmsg_live_`.

Pour donner à Apprise sa propre clé, que vous pouvez révoquer dans l'application sans rien changer d'autre, touchez **Add send key** -> **Copy a key** sur le même écran. L'offre gratuite inclut 2 clés d'envoi, l'offre Pro jusqu'à 20.

## Syntaxe

La syntaxe valide est la suivante :

- `nextmsg://{key}`
- `nextmsg://{key}/{channel}`
- `nextmsg://{key}/{channel1}/{channel2}/{channelN}`

Vous pouvez aussi coller directement dans Apprise l'URL de l'exemple `curl` affiché dans l'application :

- `https://api.nextmsg.app/p/{key}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                                                                                                                   |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| key      | Oui         | Votre clé d'envoi (`nextmsg_live_...`).                                                                                                                                                                                                                       |
| channel  | Non         | Le canal dans lequel le message est classé ; chaque canal a son propre onglet dans l'application. Indiquez-en plusieurs pour envoyer le message à chacun d'eux. Utilisez de 1 à 32 caractères : `a-z`, `0-9`, `-` et `_`. La valeur par défaut est `general`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

Le titre s'affiche en gras sur la première ligne du message. Les messages peuvent utiliser `**gras**`, `*italique*`, `~~barré~~` et `` `code` ``, et comptent au plus 640 caractères, titre compris. L'offre gratuite inclut 100 messages par mois.

## Exemples

Envoyer une notification NextMsg :

```bash
# Supposons que notre {key} soit nextmsg_live_0123456789abcdef0123456789abcdef0123456789abcdef
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   nextmsg://nextmsg_live_0123456789abcdef0123456789abcdef0123456789abcdef
```

Envoyer vers le canal `backups` :

```bash
apprise -vv -t "Échec de la Sauvegarde" -b "La sauvegarde de la nuit ne s'est pas terminée" \
   nextmsg://nextmsg_live_0123456789abcdef0123456789abcdef0123456789abcdef/backups
```

Envoyer vers les canaux `backups` et `servers` :

```bash
apprise -vv -t "Échec de la Sauvegarde" -b "La sauvegarde de la nuit ne s'est pas terminée" \
   nextmsg://nextmsg_live_0123456789abcdef0123456789abcdef0123456789abcdef/backups/servers
```
