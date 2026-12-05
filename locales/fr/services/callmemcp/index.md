---
title: "Notifications CallMeMCP"
description: "Envoyez un message sur votre propre téléphone avec l'application /call-me pour iPhone et Android."
sidebar:
  label: "CallMeMCP"

source: https://callmemcp.com

schemas:
  - callmemcp

body_formats:
  - text

keywords: "call-me"

sample_urls:
  - callmemcp://{number}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[CallMeMCP](https://callmemcp.com) (l'application /call-me pour iPhone et Android) envoie vos notifications sur votre propre téléphone. Une notification arrive sous forme de message dans l'application.

:::note
L'application /call-me nécessite un abonnement payant, à activer dans l'application. Un numéro /call-me ne joint que le téléphone auquel il a été attribué. CallMeMCP n'a aucun lien avec [CallMeBot](../callmebot/).
:::

## Configuration du Compte

Il n'y a ni compte ni clé d'API.

1. Installez l'application /call-me depuis l'[App Store](https://apps.apple.com/app/id6789575165) ou [Google Play](https://play.google.com/store/apps/details?id=com.serdaroztetik.callmeai).
2. Activez un abonnement dans l'application et autorisez les notifications.
3. Ouvrez **My Number** et copiez le numéro à 10 chiffres affiché. C'est votre `{number}`.

:::caution
Toute personne qui connaît votre numéro peut envoyer des messages à votre téléphone et le faire sonner. Gardez-le privé, comme un jeton. Vous pouvez le remplacer dans l'application.
:::

Le `{number}` est un numéro /call-me, pas un numéro de téléphone. Une valeur commençant par `+` ou `0` est refusée. Les tirets, espaces, points et parenthèses sont ignorés.

## Remise

Un message réussit lorsque le téléphone a été notifié. Si les notifications de /call-me sont désactivées sur le téléphone, le message est tout de même enregistré dans l'application, mais Apprise signale la notification comme échouée.

## Longueur des Messages

Un message peut contenir jusqu'à 2 000 caractères. Un message plus long est refusé. Ajoutez `?overflow=truncate` pour conserver les 2 000 premiers caractères. Avec `?overflow=split`, un long message est envoyé en plusieurs fois.

CallMeMCP limite la fréquence des envois. Lorsque la limite est atteinte, Apprise signale l'erreur `429`.

## Syntaxe

La syntaxe valide est la suivante :

- `callmemcp://{number}`
- `callmemcp://?to={number}`

## Paramètres

| Variable | Requis | Description                                                                                                |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------- |
| number   | Oui    | Le numéro à 10 chiffres affiché sous **My Number** dans l'application. Peut aussi être fourni avec `?to=`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message sur votre téléphone :

```bash
# Remplacez 5550001234 par le numéro affiché sous My Number
apprise -vv -t "Sauvegarde" -b "La sauvegarde nocturne est terminée." \
    callmemcp://5550001234
```

Limiter une longue notification à un seul message :

```bash
apprise -vv -b "$(cat rapport.txt)" \
    "callmemcp://5550001234?overflow=truncate"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - callmemcp://5550001234:
      tag: alerts
```

:::tip
Le numéro `5550001234` est la ligne de démonstration de CallMeMCP. Elle ne joint aucun vrai téléphone, vous pouvez donc l'utiliser pour essayer la syntaxe.
:::
