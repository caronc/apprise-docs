---
title: "Notifications CallMeMCP"
description: "Envoyez un message ou faites sonner votre propre téléphone avec l'application /call-me pour iPhone et Android."
sidebar:
  label: "CallMeMCP"

source: https://callmemcp.com

schemas:
  - callmemcp

body_formats:
  - text

keywords: "call-me, appel téléphonique"

sample_urls:
  - callmemcp://{number}
  - callmemcp://{number}?mode=call

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[CallMeMCP](https://callmemcp.com) (l'application /call-me pour iPhone et Android) envoie vos notifications sur votre propre téléphone. Une notification arrive sous forme de message dans l'application, ou le téléphone sonne et le message est lu à voix haute.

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

## Message ou Appel

Par défaut, la notification est envoyée sous forme de message. Ajoutez `?mode=call` pour faire sonner le téléphone.

- Un **message** réussit lorsque le téléphone a été notifié.
- Un **appel** réussit lorsque quelqu'un décroche. Un appel refusé ou sans réponse compte comme une notification échouée.

Un appel fait attendre le programme qui envoie jusqu'à ce que le téléphone soit décroché ou que la sonnerie s'arrête, ce qui peut prendre quelques minutes. Apprise raccroche une fois le message délivré, et ne lit ni ne journalise ce qui est répondu.

Par défaut, Apprise abandonne un service au bout de 60 secondes et signale un dépassement de délai, même si l'appel est décroché plus tard. Pour laisser le temps à un appel, augmentez cette limite, par exemple avec `--service-limit 330` en ligne de commande ou `AppriseAsset(service_timeout=330)` en Python.

Réservez les appels aux notifications qui ne peuvent pas attendre, et utilisez les messages pour le reste.

## Longueur des Messages

Un message peut contenir jusqu'à 2 000 caractères. Un message plus long est refusé. Ajoutez `?overflow=truncate` pour conserver les 2 000 premiers caractères. Avec `?overflow=split`, un long message est envoyé en plusieurs fois ; en mode appel, chaque partie ferait de nouveau sonner le téléphone, préférez donc `truncate` pour les appels.

CallMeMCP limite la fréquence des envois. Lorsque la limite est atteinte, Apprise signale l'erreur `429`.

## Syntaxe

La syntaxe valide est la suivante :

- `callmemcp://{number}`
- `callmemcp://{number}?mode=call`
- `callmemcp://?to={number}`

## Paramètres

| Variable | Requis | Description                                                                                                |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------- |
| number   | Oui    | Le numéro à 10 chiffres affiché sous **My Number** dans l'application. Peut aussi être fourni avec `?to=`. |
| mode     | Non    | `text` (par défaut) envoie un message. `call` fait sonner le téléphone et lit le message.                  |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message sur votre téléphone :

```bash
# Remplacez 5550001234 par le numéro affiché sous My Number
apprise -vv -t "Sauvegarde" -b "La sauvegarde nocturne est terminée." \
    callmemcp://5550001234
```

Faire sonner votre téléphone et lire le message à voix haute :

```bash
apprise -vv -b "Le site de production est hors service." \
    "callmemcp://5550001234?mode=call"
```

Limiter une longue notification à un seul appel :

```bash
apprise -vv -b "$(cat rapport.txt)" \
    "callmemcp://5550001234?mode=call&overflow=truncate"
```

Utiliser un fichier de configuration YAML, avec un message pour la routine et un appel pour les urgences :

```yaml
urls:
  - callmemcp://5550001234:
      tag: routine
  - callmemcp://5550001234?mode=call:
      tag: urgent
```

:::tip
Le numéro `5550001234` est la ligne de démonstration de CallMeMCP. Elle répond toute seule et ne joint aucun vrai téléphone, vous pouvez donc l'utiliser pour essayer la syntaxe.
:::
