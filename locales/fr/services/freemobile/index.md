---
title: "Notifications Free-Mobile"
description: "Envoyer des notifications par SMS via votre compte Free Mobile, avec seulement l'identifiant et le mot de passe du compte dans une seule URL Apprise."
sidebar:
  label: "Free-Mobile"

source: https://mobile.free.fr

schemas:
  - freemobile

has_sms: true

sample_urls:
  - freemobile://{user}@{password}

limits:
  max_chars: 160
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

Inscrivez-vous chez Free Mobile ([lien](https://mobile.free.fr/)) puis utilisez vos identifiants, `user` et `password`, pour envoyer une notification.

## Syntaxe

La syntaxe valide est la suivante :

- `freemobile://{user}@{password}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                 |
| -------- | ----------- | --------------------------------------------------------------------------- |
| user     | Oui         | Identifiant associe a votre [compte Free-Mobile](https://mobile.free.fr/).  |
| password | Oui         | Mot de passe associe a votre [compte Free-Mobile](https://mobile.free.fr/). |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Free-Mobile :

```bash
# Supposons que notre {user} soit abc123
# Supposons que notre {password} soit 98765
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   "freemobile://abc123@98765"
```
