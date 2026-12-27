---
title: "Notifications Beepo"
description: "Envoyer des notifications dans un chat Beepo et recevoir un push sur iPhone, Android ou ordinateur, avec priorités, couleurs, liens à ouvrir, regroupement et pièces jointes."
sidebar:
  label: "Beepo"

source: https://beepo.dev

schemas:
  - beepo

body_formats:
  - text

has_attachments: true
has_chat: true

sample_urls:
  - beepo://{key}

limits:
  - name: "Titre"
    max_chars: 120
  - name: "Corps"
    max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[Beepo](https://beepo.dev) affiche les alertes de vos scripts, serveurs et applications sous forme de cartes dans un chat, avec un push sur votre téléphone ou votre ordinateur.

1. Connectez-vous sur [app.beepo.dev](https://app.beepo.dev) ou dans l'application Beepo pour iPhone ou Android. Une offre gratuite est disponible.
1. Choisissez **+**, puis **Add a source**, puis **A script or server**, et donnez un nom au chat.
1. Copiez l'URL affichée par Beepo. Elle ressemble à `https://in.beepo.dev/h/{label}/{key}`. Traitez-la comme un mot de passe.

La dernière partie de cette URL est votre `{key}`. Le `{label}` sert uniquement à rendre l'URL plus facile à reconnaître.

## Syntaxe

La syntaxe valide est la suivante :

- `beepo://{key}`

Vous pouvez aussi coller directement dans Apprise l'URL fournie par Beepo :

- `https://in.beepo.dev/h/{label}/{key}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                        |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------ |
| key      | Oui         | La dernière partie de l'URL affichée par Beepo pour un chat de script. Peut aussi être fournie avec `?key=`.       |
| priority | Non         | `low` arrive sans son, `high` passe outre les heures calmes. La valeur par défaut est `normal`.                    |
| click    | Non         | Un lien `https://` ouvert par la carte.                                                                            |
| group    | Non         | Les cartes d'un même groupe sont réunies en une seule carte.                                                       |
| topic    | Non         | Affiche aussi la carte dans les chats qui suivent ce sujet (topic). Utilisez un nom en minuscules comme `servers`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Types de Notification

Le type de notification Apprise détermine la couleur de la carte :

| Type      | Carte                                                                   |
| --------- | ----------------------------------------------------------------------- |
| `info`    | Aucune couleur, ou rouge lorsque la priorité est `high`                 |
| `success` | Verte. Elle arrive sans son, sauf si vous réglez la priorité sur `high` |
| `warning` | Orange                                                                  |
| `failure` | Rouge                                                                   |

## Pièces Jointes

Beepo affiche une image sur la carte, et tout autre fichier sous forme de téléchargement.

- Le premier fichier est placé sur la même carte que votre message. Un message de plus d'une ligne est envoyé sur sa propre carte, suivie du fichier.
- Chaque autre fichier devient une carte séparée, qui arrive sans son.
- La taille maximale d'un fichier est de 5 Mo avec l'offre gratuite et de 25 Mo avec les offres payantes.
- Si Beepo refuse un fichier, Apprise signale l'échec de la notification. Un message d'une seule ligne envoyé avec ce fichier peut aussi ne pas arriver.

## Exemples

Envoyer une notification Beepo :

```bash
# Supposons que notre {key} soit k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Sauvegarde Terminée" -b "nas01, 4 minutes" \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```

Envoyer une carte rouge qui passe outre les heures calmes, avec un lien à ouvrir :

```bash
# Supposons que notre {key} soit k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Échec de la Sauvegarde" -b "Disque plein sur nas01" -n failure \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa?priority=high&click=https://example.com"
```

Envoyer une photo prise par une caméra :

```bash
# Supposons que notre {key} soit k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Mouvement" -b "Porte d'entrée" --attach snapshot.jpg \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```
