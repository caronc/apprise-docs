---
title: "Notifications ServerChan"
description: "Envoyer des notifications via ServerChan avec votre sendkey. Les clés Turbo, ServerChan3 et Max sont acceptées, et Apprise choisit le bon serveur."
sidebar:
  label: "ServerChan"

source: https://sct.ftqq.com/

schemas:
  - schan

sample_urls:
  - schan://{sendkey}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

Creez votre compte sur le [site officiel de ServerChan](https://sct.ftqq.com/). Une fois votre canal de notification configure, vous recevrez le `sendkey`, ou jeton, utilise pour les notifications.

Apprise accepte la `sendkey` de chaque édition de ServerChan et choisit le bon serveur selon le début de la clé :

- **ServerChan Turbo** ([sct.ftqq.com](https://sct.ftqq.com/)) : les clés commencent généralement par `SCT`.
- **ServerChan3** ([sc3.ft07.com](https://sc3.ft07.com/)) : les clés commencent par `sctp`.
- **ServerChan Max** ([max.ft07.com](https://max.ft07.com/)) : les clés commencent par `scx-` et sont sensibles à la casse. Copiez-les telles quelles.

## Syntaxe

La syntaxe valide est la suivante :

- `schan://{sendkey}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                            |
| -------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| sendkey  | Oui         | Jeton fourni par votre compte ServerChan. Les clés Turbo (`SCT...`), ServerChan3 (`sctp...`) et Max (`scx-...`) sont toutes acceptées. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification ServerChan :

```bash
# Supposons que :
#  - notre {sendkey} soit ABC123
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   schan://ABC123
```

Envoyer une notification ServerChan Max :

```bash
# Supposons que :
#  - notre {sendkey} soit scx-12345-AbCdEf
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   schan://scx-12345-AbCdEf
```
