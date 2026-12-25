---
title: "Notifications ArabyBot"
description: "Envoyer des messages WhatsApp vers un ou plusieurs numéros de téléphone via ArabyBot, en texte libre ou avec des modèles approuvés."
sidebar:
  label: "ArabyBot"

source: https://arabybot.com

schemas:
  - arabybot

has_chat: true

body_formats:
  - text

sample_urls:
  - arabybot://{apikey}/{phone_no}
  - arabybot://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - arabybot://{apikey}/{phone_no}?template={template}&:body=1

limits:
  - name: "Texte Libre"
    max_chars: 4096
  - name: "Modèle"
    max_chars: 1024
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[ArabyBot](https://arabybot.com/?lang=fr) relie une entreprise à WhatsApp par l'API officielle de Meta. Apprise envoie depuis le numéro WhatsApp connecté à votre compte.

1. Connectez-vous à votre [tableau de bord ArabyBot](https://app.arabybot.com/) et connectez un numéro WhatsApp.
2. Ouvrez **Developer tools** et créez une clé d'envoi. Elle commence par `abk_` et n'est affichée qu'une fois. C'est votre `{apikey}`.

:::note
Votre forfait ArabyBot doit inclure l'API d'envoi.
:::

### Texte Libre ou Modèle

WhatsApp ne remet un texte libre que dans les 24 heures qui suivent le dernier message envoyé par la personne à votre numéro. Pour notifier quelqu'un à un autre moment, utilisez un modèle approuvé par Meta pour votre compte et indiquez son nom avec `?template=`.

Chaque variable du modèle doit recevoir une valeur. Écrivez-les sous la forme `:{variable}={valeur}`, où `{variable}` est son numéro ou son nom :

- `:1=db01` place `db01` dans `{{1}}`.
- `:body=2` place le message dans `{{2}}`.
- `:type=3` place le type de notification (`info`, `success`, `warning` ou `failure`) dans `{{3}}`.

:::note
Une valeur de modèle contient jusqu'à 1024 caractères et ne peut pas contenir de saut de ligne. Apprise place donc le titre et le message sur une seule ligne. Les pièces jointes ne sont pas prises en charge.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `arabybot://{apikey}/{phone_no}`
- `arabybot://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `arabybot://{apikey}/{phone_no}?from={from_phone_no}`
- `arabybot://{apikey}/{phone_no}?template={template}&lang={lang}&:body=1`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                       |
| -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui    | Votre clé d'envoi ArabyBot. Elle commence par `abk_`. Elle peut aussi être indiquée avec `?key=`.                                                                                 |
| phone_no | Oui    | Le numéro de téléphone à notifier, avec l'indicatif du pays. Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique. Ils peuvent aussi être indiqués avec `?to=`. |
| from     | Non    | Le numéro WhatsApp d'envoi lorsque votre compte en possède plusieurs. S'il n'est pas défini, ArabyBot utilise le numéro propre à la clé.                                          |
| template | Non    | Le nom d'un modèle approuvé. S'il n'est pas défini, le message est envoyé en texte libre.                                                                                         |
| lang     | Non    | Le code de langue du modèle, par exemple `en` ou `ar`. Il n'est utile que si le même nom de modèle existe en plusieurs langues.                                                   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un texte libre à un numéro de téléphone :

```bash
# Remplacez la valeur abk_ par votre clé d'envoi
# Remplacez 15555550100 par le numéro de téléphone à notifier
apprise -vv -b "Sauvegarde terminée." \
    arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100
```

Envoyer à deux numéros de téléphone :

```bash
apprise -vv -t "Alerte" -b "Un événement est survenu." \
    arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100/15555550101
```

Envoyer un modèle approuvé nommé `server_alert`, dont le texte est `Le serveur {{1}} signale : {{2}}` :

```bash
apprise -vv -b "Le disque est plein à 95 %." \
    "arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100?template=server_alert&lang=fr&:1=db01&:body=2"
```
