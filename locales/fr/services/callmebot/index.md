---
title: "Notifications CallMeBot"
description: "Envoyer gratuitement des notifications à vous-même sur WhatsApp, Signal, Facebook Messenger ou Telegram, y compris des appels vocaux Telegram, avec CallMeBot."
sidebar:
  label: "CallMeBot"

source: https://www.callmebot.com

schemas:
  - callmebot

has_chat: true

sample_urls:
  - callmebot://{apikey}/{phone_no}
  - callmebot://{apikey}/{uuid}?mode=signal
  - callmebot://{apikey}
  - callmebot://@{user}
  - callmebot://@{user}?mode=call

limits:
  max_chars: 1000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
CallMeBot est un service gratuit pour un usage personnel. Il ne peut envoyer des messages qu'à vous, jamais à d'autres personnes, vous le configurez donc une fois depuis votre propre compte. Il n'envoie que du texte.
:::

## Configuration du compte

Choisissez l'application sur laquelle vous voulez être notifié et suivez sa configuration ci-dessous. Chaque application se configure séparément.

### WhatsApp

1. Suivez les étapes de la [page WhatsApp de CallMeBot](https://www.callmebot.com/blog/free-api-whatsapp-messages/) : ajoutez à vos contacts le numéro de téléphone CallMeBot qui y est indiqué.
2. Envoyez-lui le message `I allow callmebot to send me messages` sur WhatsApp.
3. CallMeBot répond avec votre clé API. C'est votre `{apikey}`, et votre propre numéro de téléphone est votre `{phone_no}`.

### Signal

1. Suivez les étapes de la [page Signal de CallMeBot](https://www.callmebot.com/blog/free-api-signal-send-messages/) : envoyez `I allow callmebot to send me messages` au numéro Signal de CallMeBot qui y est indiqué.
2. CallMeBot répond avec votre clé API. C'est votre `{apikey}`.
3. Utilisez votre propre numéro de téléphone comme `{phone_no}`, ou l'UUID de votre compte Signal comme `{uuid}` si vous masquez votre numéro.

### Facebook Messenger

1. Suivez les étapes de la [page Messenger de CallMeBot](https://www.callmebot.com/blog/free-api-facebook-messenger/) : envoyez `create apikey` à CallMeBot sur Messenger.
2. CallMeBot répond avec votre clé API. C'est votre `{apikey}`. Rien d'autre n'est nécessaire.

### Messages et appels vocaux Telegram

1. Assurez-vous que votre compte Telegram a un nom d'utilisateur (**Paramètres** > **Nom d'utilisateur**). C'est votre `{user}`.
2. Suivez les étapes de la [page Telegram de CallMeBot](https://www.callmebot.com/blog/telegram-text-messages/) pour autoriser CallMeBot à vous contacter. Aucune clé API n'est nécessaire.
3. Les appels vocaux se configurent de la même façon. Consultez la [page des appels Telegram de CallMeBot](https://www.callmebot.com/telegram-call-api/).

## Syntaxe

La syntaxe valide est la suivante :

- `callmebot://{apikey}/{phone_no}` (WhatsApp)
- `callmebot://{apikey}/{phone_no}?mode=signal` (Signal)
- `callmebot://{apikey}/{uuid}` (Signal)
- `callmebot://{apikey}` (Facebook Messenger)
- `callmebot://@{user}` (Telegram)
- `callmebot://@{user1}/@{user2}/@{userN}` (Telegram)
- `callmebot://{user}?mode=telegram` (Telegram)
- `callmebot://@{user}?mode=call` (appel vocal Telegram)
- `callmebot://{phone_no}?mode=call` (appel vocal Telegram)

Apprise déduit l'application à utiliser à partir de l'URL :

- Sans clé API, un simple `@user` Telegram signifie Telegram.
- Une clé API seule signifie Facebook Messenger.
- Une clé API suivie d'UUID Signal signifie Signal.
- Une clé API suivie de numéros de téléphone signifie WhatsApp. Ajoutez `?mode=signal` pour envoyer plutôt les numéros de téléphone par Signal.

Les adresses web que CallMeBot vous donne peuvent aussi être utilisées telles quelles, par exemple `https://api.callmebot.com/whatsapp.php?phone=+15551234567&apikey=123456&text=`.

## Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                                                |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui\*  | La clé API que CallMeBot vous a envoyée. Elle n'est pas utilisée pour Telegram. Elle peut aussi être donnée avec `?apikey=`.                                                                                                                               |
| phone_no | Non    | Votre numéro de téléphone, avec l'indicatif du pays. Utilisé par WhatsApp, Signal et les appels vocaux.                                                                                                                                                    |
| uuid     | Non    | L'UUID de votre compte Signal, utilisé à la place d'un numéro de téléphone.                                                                                                                                                                                |
| user     | Non    | Votre nom d'utilisateur Telegram, avec ou sans le `@`. Plusieurs utilisateurs peuvent être indiqués pour les messages Telegram.                                                                                                                            |
| mode     | Non    | L'application à utiliser : `whatsapp`, `signal`, `messenger`, `telegram` ou `call`. Apprise en choisit une à partir de l'URL si elle est omise.                                                                                                            |
| preview  | Non    | Telegram uniquement. Mettez `yes` pour afficher un aperçu du premier lien du message. La valeur par défaut est `no`.                                                                                                                                       |
| lang     | Non    | Appels vocaux uniquement. La voix utilisée pour lire le message, par exemple `en-GB-Standard-B`. Choisissez une voix **Standard** dans la [liste des noms de voix](https://cloud.google.com/text-to-speech/docs/voices). L'anglais est utilisé par défaut. |
| repeat   | Non    | Appels vocaux uniquement. Le nombre de fois que le message est lu, de `1` à `3`. CallMeBot le lit deux fois si rien n'est indiqué.                                                                                                                         |
| cc       | Non    | Appels vocaux uniquement. Quand envoyer aussi le message par écrit : `yes` (toujours, par défaut), `no`, `missed` (seulement si l'appel est manqué ou refusé) ou `only` (envoyer le texte sans appeler, bots dédiés uniquement).                           |
| timeout  | Non    | Appels vocaux uniquement. Le nombre de secondes pendant lesquelles l'appel sonne avant d'être terminé. Bots dédiés uniquement.                                                                                                                             |

\*Une clé API est nécessaire pour WhatsApp, Signal et Facebook Messenger.

CallMeBot refuse les requêtes trop rapprochées, Apprise attend donc 10 secondes entre les messages et 65 secondes entre les appels vocaux. Un appel vocal lit au plus 256 caractères.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message WhatsApp à vous-même :

```bash
# Remplacez 123456 par votre clé API et 15551234567 par votre numéro
apprise -vv -t "Alerte" -b "Sauvegarde terminée." \
    callmebot://123456/15551234567
```

Envoyer un message Signal à vous-même :

```bash
apprise -vv -b "Sauvegarde terminée." \
    "callmebot://123456/15551234567?mode=signal"
```

Envoyer un message Telegram à vous-même :

```bash
# Remplacez johndoe par votre nom d'utilisateur Telegram
apprise -vv -b "Sauvegarde terminée." \
    callmebot://@johndoe
```

Recevoir un appel vocal Telegram qui lit le message trois fois avec une voix en anglais britannique, avec un texte seulement si vous manquez l'appel :

```bash
apprise -vv -b "The server is not responding." \
    "callmebot://@johndoe?mode=call&lang=en-GB-Standard-B&repeat=3&cc=missed"
```
