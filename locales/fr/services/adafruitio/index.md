---
title: "Notifications Adafruit IO"
description: "Écrire le texte ou la gravité d'une notification dans des feeds Adafruit IO pour vos tableaux de bord et appareils."
sidebar:
  label: "Adafruit IO"

source: https://io.adafruit.com/

schemas:
  - adafruitio

body_formats:
  - text

sample_urls:
  - adafruitio://{username}:{io_key}@{feed_key}
  - adafruitio://{username}:{io_key}@{feed_key1}/{feed_key2}/{feed_keyN}
  - adafruitio://{username}:{io_key}@{feed_key}?mode=severity

limits:
  max_chars: 1024
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

1. Connectez-vous à [Adafruit IO](https://io.adafruit.com/) et créez un feed (flux) privé pour vos notifications.
2. Copiez la **clé du feed** depuis ses détails. Lorsque le feed fait partie d'un groupe, placez la clé du groupe devant, comme `lab.alerts`.
3. Cliquez sur l'icône de clé pour trouver votre nom d'utilisateur (**Username**) et votre clé active (**Active Key**). Traitez cette clé comme un mot de passe.

:::note
Chaque notification ajoute une valeur au feed. Vérifiez si des automatisations réagissent aux nouvelles données avant de faire un test.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `adafruitio://{username}:{io_key}@{feed_key}`
- `adafruitio://{username}:{io_key}@{feed_key1}/{feed_key2}/{feed_keyN}`
- `adafruitio://{username}:{io_key}@{feed_key}?mode={mode}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                                                                                         |
| -------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| username | Oui         | Votre nom d'utilisateur Adafruit IO.                                                                                                                                                                                                |
| io_key   | Oui         | Votre clé active (Active Key) Adafruit IO.                                                                                                                                                                                          |
| feed_key | Oui         | La clé d'un feed dans lequel écrire. Indiquez-en autant que vous le souhaitez. Utilisez `group_key.feed_key` pour un feed placé dans un groupe.                                                                                     |
| to       | Non         | Un alias de `feed_key`. Séparez plusieurs clés par une virgule.                                                                                                                                                                     |
| mode     | Non         | `text` écrit le titre et le corps, comme `Serveur: En ligne`. `severity` écrit uniquement le type de notification (`info`, `success`, `warning` ou `failure`), ce qui convient à un voyant d'état. La valeur par défaut est `text`. |
| paid     | Non         | Indiquez `yes` si vous avez un compte payant (IO+), afin qu'Apprise attende 1 seconde entre chaque valeur au lieu de 2. La valeur par défaut est `no`.                                                                              |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Limites

- Un feed accepte 1 Ko par valeur lorsque son historique est activé, et 512 Ko lorsqu'il est désactivé. La limite est comptée en octets, donc les lettres accentuées et les emojis prennent plus de place.
- Un compte gratuit peut écrire 30 valeurs par minute, et un compte payant (IO+) peut en écrire 60. Chaque feed indiqué compte pour une valeur.

## Exemples

Écrire un message dans un feed :

```bash
# Supposons que notre {username} soit demo
# Supposons que notre {io_key} soit aio_DemoKey123
# Supposons que notre {feed_key} soit home-it
apprise -vv -t "Serveur" -b "En ligne" \
   "adafruitio://demo:aio_DemoKey123@home-it"
```

Écrire uniquement la gravité dans un feed :

```bash
apprise -vv -n success -b "En ligne" \
   "adafruitio://demo:aio_DemoKey123@home-it?mode=severity"
```

Écrire dans un feed et dans un autre placé dans un groupe :

```bash
apprise -vv -t "Serveur" -b "En ligne" \
   "adafruitio://demo:aio_DemoKey123@home-it/lab.alerts"
```

Écrire dans plusieurs feeds avec un compte payant (IO+) :

```bash
apprise -vv -t "Serveur" -b "En ligne" \
   "adafruitio://demo:aio_DemoKey123@home-it/lab.alerts?paid=yes"
```

Écrire un long message en plusieurs valeurs :

```bash
apprise -vv -b "$(cat rapport.txt)" \
   "adafruitio://demo:aio_DemoKey123@home-it?overflow=split"
```
