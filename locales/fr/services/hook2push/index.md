---
title: "Notifications hook2push"
description: "Envoyer des notifications push vers l'application hook2push sur iPhone, iPad ou Mac, avec points de terminaison sécurisés, liens et alertes urgentes."
sidebar:
  label: "hook2push"

source: https://hook2push.com

schemas:
  - hook2push

body_formats:
  - text

sample_urls:
  - hook2push://{token}
  - hook2push://{secret}@{token}

limits:
  - name: "Title"
    max_chars: 120
  - name: "Body"
    max_chars: 1000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

1. Installez l'application [hook2push](https://hook2push.com) sur votre iPhone, iPad ou Mac et connectez-vous.
1. Créez un point de terminaison (endpoint) dans l'application ou sur [app.hook2push.com](https://app.hook2push.com) et copiez son URL. Elle ressemble à `https://hook2push.com/h/{token}`. Traitez-la comme un mot de passe.
1. Si vous avez passé le point de terminaison en mode **Secured**, copiez aussi son secret (il commence par `whsec_`).

## Syntaxe

La syntaxe valide est la suivante :

- `hook2push://{token}`
- `hook2push://{secret}@{token}`

Vous pouvez aussi coller directement dans Apprise l'URL du point de terminaison fournie par l'application hook2push :

- `https://hook2push.com/h/{token}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                    |
| -------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Oui         | Le token du point de terminaison, la dernière partie de son URL.                                                                               |
| secret   | Non         | Le secret du point de terminaison. Nécessaire uniquement pour un point de terminaison en mode Secured. Peut aussi être fourni avec `?secret=`. |
| click    | Non         | Un lien `https://` qui s'ouvre lorsque l'on touche la notification.                                                                            |
| urgent   | Non         | Envoie la notification comme urgente (Time Sensitive) afin qu'elle puisse passer outre les modes Concentration. La valeur par défaut est `no`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification hook2push :

```bash
# Supposons que notre {token} soit 0123456789abcdef0123456789abcdef
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   hook2push://0123456789abcdef0123456789abcdef
```

Envoyer une notification urgente à un point de terminaison en mode Secured, avec un lien à ouvrir :

```bash
# Supposons que notre {secret} soit whsec_abcdef123456
# Supposons que notre {token} soit 0123456789abcdef0123456789abcdef
apprise -vv -t "Échec de la Sauvegarde" -b "Disque plein sur nas01" \
   "hook2push://whsec_abcdef123456@0123456789abcdef0123456789abcdef?urgent=yes&click=https://example.com"
```
