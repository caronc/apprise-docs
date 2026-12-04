---
title: "Notifications Opush"
description: "Envoyer des notifications push vers votre téléphone ou vers tout un canal d'équipe avec Opush."
sidebar:
  label: "Opush"

source: https://opu.sh

schemas:
  - opush

has_image: true

body_formats:
  - text: default
  - markdown

sample_urls:
  - opush://{push_key}
  - opush://{push_key1}/{push_key2}/#{channel_key}
  - opush://{push_key}?level=timeSensitive&group=backups
  - https://opu.sh/{push_key}
  - https://opu.sh/c/{channel_key}

limits:
  - name: "Titre"
    max_chars: 250
  - name: "Corps"
    max_chars: 3500
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[Opush](https://opu.sh) envoie des notifications push vers ses applications pour téléphone, montre et ordinateur. Il peut aussi les transmettre à Slack, Discord et Telegram.

1. Installez l'application Opush, ou connectez-vous sur [app.opu.sh](https://app.opu.sh).
2. Copiez votre URL push. Elle ressemble à `https://opu.sh/{push_key}`. La dernière partie est votre **Push Key** (22 lettres et chiffres).
3. Pour joindre toute une équipe, créez un canal d'équipe. Son URL ressemble à `https://opu.sh/c/{channel_key}`. Utilisez sa **Channel Key** précédée d'un `#`.

:::caution
Votre Push Key et votre Channel Key sont secrètes. Toute personne qui en possède une peut y envoyer des notifications.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `opush://{push_key}`
- `opush://{push_key1}/{push_key2}/{push_keyN}`
- `opush://#{channel_key}`
- `opush://{push_key}/#{channel_key}`
- `https://opu.sh/{push_key}`
- `https://opu.sh/c/{channel_key}`

Écrivez le `#` devant une Channel Key sous la forme `%23` lorsque l'URL est saisie en ligne de commande ou dans un navigateur.

## Détail des Paramètres

| Variable    | Obligatoire | Description                                                                                                                                                          |
| ----------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| push_key    | Oui\*       | La Push Key d'un appareil. Plusieurs peuvent être indiquées.                                                                                                         |
| channel_key | Oui\*       | La clé d'un canal d'équipe, précédée d'un `#` (`%23` dans une URL). Plusieurs peuvent être indiquées.                                                                |
| level       | Non         | Le degré d'attention que demande la notification : `active`, `timeSensitive`, `passive` ou `critical`. Opush utilise `active` lorsque ce paramètre n'est pas défini. |
| group       | Non         | Les notifications portant le même nom de groupe sont affichées ensemble sur l'appareil.                                                                              |
| sound       | Non         | Le nom du son à jouer, par exemple `chime` ou `alarm`.                                                                                                               |
| click       | Non         | Une adresse web à ouvrir lorsque l'on touche la notification.                                                                                                        |
| image       | Non         | Envoie une icône correspondant au type de notification. Réglez-le sur `no` pour la désactiver. La valeur par défaut est `yes`.                                       |

\* Au moins une Push Key ou une Channel Key est obligatoire.

Opush affiche le Markdown dans son application et une version en texte brut sur l'écran de verrouillage.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification simple :

```bash
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   opush://AbCdEfGhIjKlMnOpQrStUv
```

Envoyer une notification urgente (time sensitive) vers deux appareils et un canal d'équipe :

```bash
apprise -vv -t "Backup Failed" -b "The nightly backup did not finish" \
   "opush://AbCdEfGhIjKlMnOpQrStUv/ZyXwVuTsRqPoNmLkJiHgFe/%23CcCcCcCcCcCcCcCcCcCc42?level=timeSensitive&group=backups"
```

L'URL push copiée depuis Opush fonctionne aussi comme URL Apprise :

```bash
apprise -vv -b "The nightly backup did not finish" \
   https://opu.sh/AbCdEfGhIjKlMnOpQrStUv
```
