---
title: "Notifications GatewayAPI"
description: "Envoyer des notifications par SMS avec GatewayAPI."
sidebar:
  label: "GatewayAPI"

source: https://gatewayapi.com

schemas:
  - gatewayapi

has_sms: true

body_formats:
  - text

sample_urls:
  - gatewayapi://{apikey}/{phone_no}
  - gatewayapi://{sender}@{apikey}/{phone_no}
  - gatewayapi://{sender}@{apikey}/{phone_no1}/{phone_no2}

limits:
  max_chars: 39015
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

GatewayAPI est une passerelle SMS qui achemine des messages texte vers des téléphones partout dans le monde.

## Configuration du Compte

1. Créez un compte sur [GatewayAPI](https://gatewayapi.com) et ajoutez-y du crédit.
2. Connectez-vous à votre tableau de bord. Il s'agit de [app.gatewayapi.com](https://app.gatewayapi.com), ou de [app.gatewayapi.eu](https://app.gatewayapi.eu) si votre compte est sur la plateforme européenne.
3. Générez un nouveau jeton d'API et copiez-le.

Un jeton d'API ne fonctionne que sur la plateforme où il a été créé. Ajoutez `?region=eu` à votre URL Apprise si le vôtre provient du tableau de bord européen.

Consultez la [documentation de GatewayAPI](https://gatewayapi.com/docs/message/overview/) pour plus de détails.

## Syntaxe

- `gatewayapi://{apikey}/{phone_no}`
- `gatewayapi://{sender}@{apikey}/{phone_no}`
- `gatewayapi://{sender}@{apikey}/{phone_no1}/{phone_no2}`

Les numéros de téléphone doivent inclure l'indicatif du pays. Le `+` au début est facultatif.

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                  |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui    | Votre jeton d'API. Il peut aussi être indiqué avec `?key=`.                                                                                                                                                                  |
| phone_no | Oui    | Le numéro de téléphone à notifier. Séparez-en plusieurs par des barres obliques, ou utilisez `?to=` avec une virgule entre chacun.                                                                                           |
| sender   | Non    | Le nom ou le numéro d'où provient le message, de 3 à 18 caractères. Les téléphones affichent en général jusqu'à 11 lettres et chiffres, ou 15 chiffres. Vaut `Apprise` par défaut. Il peut aussi être indiqué avec `?from=`. |
| region   | Non    | La plateforme de votre compte, soit `com` ou `eu`. Vaut `com` par défaut.                                                                                                                                                    |
| priority | Non    | Soit `normal` ou `urgent`. Un message `urgent` est livré avant les autres, et peut coûter plus cher. Vaut `normal` par défaut.                                                                                               |
| batch    | Non    | Envoyer à un maximum de 1000 numéros par requête plutôt qu'une requête par numéro. Vaut `no` par défaut.                                                                                                                     |

Certains pays n'acceptent qu'un expéditeur enregistré au préalable. Vérifiez les règles du pays de destination si vos messages n'arrivent pas.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Traitement des Messages

- Un long message est envoyé en plusieurs parties SMS, et GatewayAPI facture chaque partie.
- Un numéro de téléphone invalide est ignoré avec un avertissement. Les autres sont tout de même notifiés.
- Avec `?batch=yes`, GatewayAPI accepte ou refuse ensemble tous les numéros d'une même requête.
- Une notification réussie signifie que GatewayAPI a accepté le message. Le tableau de bord de GatewayAPI indique s'il est arrivé sur le téléphone.

## Exemples

Envoyer un SMS :

```bash
# En supposant que notre {apikey} est abc123
# En supposant que notre {phone_no} est +1 555 555 0123
apprise -vv -b "Sauvegarde du serveur terminée" \
    "gatewayapi://abc123/15555550123"
```

Choisir d'où provient le message :

```bash
apprise -vv -b "Sauvegarde du serveur terminée" \
    "gatewayapi://Backups@abc123/15555550123"
```

Notifier deux numéros avec une seule requête, depuis un compte sur la plateforme européenne :

```bash
apprise -vv -b "Sauvegarde du serveur terminée" \
    "gatewayapi://Backups@abc123/15555550123/15555550124?region=eu&batch=yes"
```
