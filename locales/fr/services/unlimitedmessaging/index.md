---
title: "Notifications Unlimited Messaging"
description: "Envoyer des messages WhatsApp, des emails et des SMS via Unlimited Messaging, depuis votre propre numéro WhatsApp, votre boîte mail ou votre téléphone Android, vers un ou plusieurs numéros et adresses email."
sidebar:
  label: "Unlimited Messaging"

source: https://unlimitedmessaging.app/

schemas:
  - umsg
  - unlimitedmessaging

has_sms: true
has_email: true
has_chat: true

sample_urls:
  - umsg://{token}/{target}
  - umsg://{account}@{token}/{target}

limits:
  max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Créez un compte sur [Unlimited Messaging](https://unlimitedmessaging.app/fr) (le plan gratuit suffit) et liez au moins un compte depuis le tableau de bord : un numéro WhatsApp (par QR code), une boîte mail (IMAP/SMTP) ou un téléphone Android (avec l'[application Android](https://github.com/UnlimitedMessaging/unlimited-messaging-android) gratuite et open source).

Créez ensuite un jeton d'API depuis la [page API](https://app.unlimitedmessaging.app/api) du tableau de bord : c'est votre `{token}`.

La cible choisit le canal : un numéro de téléphone part sur WhatsApp ou par SMS (selon le compte lié, ou celui indiqué dans `{account}`), une adresse email part par email. Avec un email, le titre de la notification devient l'objet ; avec un numéro, il est placé en haut du message.

## Syntaxe

Les syntaxes valides sont les suivantes :

- `umsg://{token}/{target}`
- `umsg://{token}/{target1}/{target2}/{targetN}`
- `umsg://{account}@{token}/{target}`

`unlimitedmessaging://` peut remplacer `umsg://`.

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                   |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Oui    | Votre jeton d'API, créé depuis la [page API](https://app.unlimitedmessaging.app/api) du tableau de bord.                                                      |
| target   | Oui    | Un numéro de téléphone au format international, ou une adresse email. Vous pouvez en indiquer autant que vous voulez.                                         |
| account  | Non    | L'identifiant du compte lié qui envoie le message (un numéro WhatsApp, une boîte mail ou un téléphone Android). Sans lui, un compte est choisi pour le canal. |
| to       | Non    | Un alias de `targets`, pratique en configuration YAML. Séparez plusieurs entrées par des virgules.                                                            |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer en une fois un message WhatsApp ou SMS et un email :

```bash
# En supposant que notre {token} est ak_abcd1234
# En supposant que nous voulons notifier le +33 6 12 34 56 78 et ops@example.com
apprise -vv -t "Sauvegarde échouée" -b "La sauvegarde de nuit s'est arrêtée à 03:12" \
   umsg://ak_abcd1234/+33612345678/ops@example.com
```
