---
title: "Notifications EchoNotify"
description: "Envoyer des alertes de supervision et des suivis de tâches vers un canal EchoNotify."
sidebar:
  label: "EchoNotify"

source: https://echo.dorimu.cn/
keywords: "Echo酱"

schemas:
  - echonotify

limits:
  max_chars: 4000

sample_urls:
  - echonotify://{push_id}/
  - echonotify://{push_id}/?secret={secret}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

1. Connectez-vous au [tableau de bord EchoNotify](https://echo.dorimu.cn/dashboard/user/) et ouvrez **Channel Management** (频道管理).
2. Sélectionnez un canal de notification standard. Vérifiez qu'il contient l'appareil que vous souhaitez notifier.
3. Copiez le **Push ID** (推送 ID) du canal.
4. Si vous avez activé la [signature des requêtes](https://echo.dorimu.cn/guide/signing/) pour ce canal, utilisez aussi la clé de signature de 64 caractères que vous avez conservée à ce moment-là. EchoNotify n'affiche chaque clé qu'une seule fois.

## Syntaxe

La syntaxe valide est la suivante :

- `echonotify://{push_id}/`
- `echonotify://{push_id}/?secret={secret}`

Utilisez la seconde forme lorsque la signature des requêtes est activée sur le canal. Gardez ces URL privées, car toute personne disposant de l'URL complète peut envoyer des messages à votre canal.

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                         |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| push_id  | Oui         | Le Push ID copié depuis Channel Management. Il est sensible à la casse.                                             |
| secret   | Non         | La clé de signature de 64 caractères du canal. Nécessaire uniquement lorsque la signature est activée sur le canal. |

<!-- TEMPLATE:SERVICE-PARAMS -->

Un titre peut compter jusqu'à 120 caractères et un message jusqu'à 4 000. Par défaut, un contenu plus long est envoyé tel quel et EchoNotify peut le refuser. Ajoutez `?overflow=truncate` à votre URL pour le couper à la bonne longueur. Lorsqu'aucun titre n'est fourni, `Apprise` est envoyé comme titre.

## Exemples

Envoyer une notification EchoNotify :

```bash
# Supposons que :
#  - notre {push_id} soit DemoChannel_AbC-123
apprise -vv -t "Test EchoNotify" -b "Message envoyé par Apprise." \
   echonotify://DemoChannel_AbC-123/
```

Envoyer une notification vers un canal dont la signature des requêtes est activée :

```bash
# Supposons que :
#  - notre {push_id} soit DemoChannel_AbC-123
#  - notre {secret} soit 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
apprise -vv -t "Test EchoNotify" -b "Message envoyé par Apprise." \
   "echonotify://DemoChannel_AbC-123/?secret=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

Si Apprise indique un succès mais que la notification n'apparaît pas, ouvrez **Message Center** (消息中心) dans le tableau de bord. Sélectionnez le message de test et vérifiez son état de distribution pour votre appareil.
