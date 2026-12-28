---
title: "Notifications DingTalk"
description: "Envoyez des messages vers DingTalk avec votre clé API, avec signature des messages en option, numéros de téléphone ciblés et format texte brut ou Markdown."
sidebar:
  label: "DingTalk"

source: https://www.dingtalk.com/

schemas:
  - dingtalk

has_chat: true

body_formats:
  - text: default
  - markdown

sample_urls:
  - dingtalk://{ApiKey}/{ToPhoneNo}
  - dingtalk://{ApiKey}/{ToPhoneNo1}/{ToPhoneNo2}/{ToPhoneNoN}
  - dingtalk://{Secret}@{ApiKey}/{ToPhoneNo}
  - dingtalk://{Secret}@{ApiKey}/{ToPhoneNo1}/{ToPhoneNo2}/{ToPhoneNoN}

limits:
  max_chars: 19985
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Pour utiliser DingTalk, vous devez récupérer votre _API Key_.

## Syntaxe

La syntaxe valide est la suivante :

- `dingtalk://{ApiKey}/{ToPhoneNo}`
- `dingtalk://{ApiKey}/{ToPhoneNo1}/{ToPhoneNo2}/{ToPhoneNoN}`
- `dingtalk://{Secret}@{ApiKey}/{ToPhoneNo}`
- `dingtalk://{Secret}@{ApiKey}/{ToPhoneNo1}/{ToPhoneNo2}/{ToPhoneNoN}`

## Détail des Paramètres

| Variable  | Obligatoire | Description                                                                                                                          |
| --------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| ApiKey    | Oui         | _API Key_ associée à votre compte DingTalk. Elle est disponible dans le tableau de bord DingTalk.                                    |
| ToPhoneNo | Non         | Numéro de téléphone d'un membre du groupe à mentionner. Le message est toujours publié dans le groupe auquel appartient votre robot. |
| Secret    | Non         | Clé secrète facultative associée à la signature du message.                                                                          |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Formats de Message

DingTalk peut afficher votre message en texte brut ou en Markdown, et Apprise
choisit le bon format pour vous :

- Le texte brut est utilisé par défaut.
- Si vous envoyez un message Markdown, DingTalk le reçoit en Markdown.
- Vous pouvez forcer l'un ou l'autre avec `?format=text` ou `?format=markdown`.

:::note
Un message Markdown sur DingTalk doit comporter un titre. Apprise utilise votre titre comme aperçu dans la liste des conversations et le place aussi comme titre de section au début du message. Si vous ne fournissez pas de titre, l'aperçu affiche le nom de votre application et aucun titre de section n'est ajouté.
:::

## Exemples

Envoyer un SMS via DingTalk :

```bash
# Supposons que notre {APIKey} soit gank339l7jk3cjaE
# Supposons que notre {ToPhoneNo}
#  - se trouve aux États-Unis, donc avec l'indicatif +1
#  - corresponde à 1-123-555-1223
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   dingtalk://gank339l7jk3cjaE/11235551223

# L'exemple suivant aurait également fonctionné : les espaces,
# parenthèses et tirets sont acceptés dans un numéro.
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   dingtalk://gank339l7jk3cjaE/1-(123) 555-1223
```
