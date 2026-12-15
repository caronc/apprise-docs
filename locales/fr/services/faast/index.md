---
title: "Notifications Faast"
description: "Page historique de Faast, un service de notification qu'Apprise ne prend plus en charge. Montre l'ancien format d'URL avec jeton d'autorisation."
sidebar:
  label: "Faast"

source: http://www.faast.io/
schemas:
  - faast

has_image: true
sample_urls:
  - faast://{authorizationtoken}

ended: 2022
---

:::note

## Raison de Fin du Service

Inconnue

💡 Ce service a ete retire d'Apprise dans [apprise/1022](https://github.com/caronc/apprise/issues/1222)
:::

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

La configuration des notifications Faast est tres simple. Le message est essentiellement transmis a votre compte Faast en ligne, puis relaye vers les appareils que vous y avez configures.

## Syntaxe

La syntaxe valide est la suivante :

- `faast://{authorizationtoken}`

## Détail des Paramètres

| Variable           | Obligatoire | Description                                                        |
| ------------------ | ----------- | ------------------------------------------------------------------ |
| authorizationtoken | Oui         | Jeton d'autorisation associe a votre compte Faast.                 |
| image              | Non         | Associe une image au message. Cette option est activee par defaut. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Faast :

```bash
# Supposons que notre {authorizationtoken} soit abcdefghijklmnop-abcdefg
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   faast://abcdefghijklmnop-abcdefg
```
