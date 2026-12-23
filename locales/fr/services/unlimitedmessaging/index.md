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
has_attachments: true

body_formats:
  - text: default
  - html

sample_urls:
  - umsg://{token}/{target}
  - umsg://{account}@{token}/{target}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Créez un compte sur [Unlimited Messaging](https://unlimitedmessaging.app/fr) (le plan gratuit suffit) et liez au moins un compte depuis le tableau de bord : un numéro WhatsApp (par QR code), une boîte mail (IMAP/SMTP) ou un téléphone Android (avec l'[application Android](https://github.com/UnlimitedMessaging/unlimited-messaging-android) gratuite et open source).

Créez ensuite un jeton d'API depuis la [page API](https://app.unlimitedmessaging.app/api) du tableau de bord : c'est votre `{token}`.

La cible choisit le canal : un numéro de téléphone part sur WhatsApp ou par SMS (selon le compte lié, ou celui indiqué dans `{account}`), une adresse email part par email. Avec un email, le titre de la notification devient l'objet (un objet par défaut est utilisé s'il n'y a pas de titre) ; avec un numéro, il est placé en haut du message. Un contenu HTML garde sa mise en forme dans un email, tandis qu'un numéro reçoit toujours du texte brut.

Des fichiers peuvent être joints lorsque votre [offre](https://unlimitedmessaging.app/pricing) les inclut. Un email emporte tous les fichiers ; un numéro reçoit le premier fichier avec le message, puis chaque autre fichier dans un message séparé. Si votre offre n'inclut pas les fichiers, un message avec du texte est tout de même envoyé sans eux (une notification composée uniquement de fichiers échoue), et Apprise cesse d'essayer d'envoyer des fichiers pendant une journée.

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

Envoyer une photo avec le message :

```bash
apprise -vv -b "Quelqu'un est à la porte d'entrée" --attach=/chemin/vers/porte.jpg \
   umsg://ak_abcd1234/+33612345678
```
