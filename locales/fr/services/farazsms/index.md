---
title: "Notifications Faraz SMS"
description: "Envoyer des SMS via Faraz SMS vers un ou plusieurs numéros mobiles iraniens avec votre clé d'API et votre numéro de ligne d'expédition."
sidebar:
  label: "Faraz SMS"

source: https://farazsms.com/

schemas:
  - farazsms

has_sms: true

body_formats:
  - text

keywords: "iranpayamak"

sample_urls:
  - farazsms://{apikey}/{from_phone}/{to_phone}
  - farazsms://{apikey}/{from_phone}/{to_phone1}/{to_phone2}/{to_phoneN}
  - farazsms://{apikey}/{from_phone}/{to_phone}?batch=yes

limits:
  max_chars: 160
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[Faraz SMS](https://farazsms.com/) envoie vos notifications sous forme de SMS vers des numéros mobiles iraniens. Le titre de la notification est placé au début du message, car un SMS n'a pas de titre.

## Configuration du Compte

1. Connectez-vous à votre panneau sur [farazsms.com](https://farazsms.com/).
2. Ouvrez **Web Service**, puis **Access Keys**, et générez une clé. C'est votre `{apikey}`.
3. Notez le numéro de ligne d'expédition qui vous est attribué, comme `90008361` ou `3000505`. C'est votre `{from_phone}`.

La [documentation de l'API Faraz SMS](https://docs.farazsms.com/) présente le service plus en détail.

## Syntaxe

La syntaxe valide est la suivante :

- `farazsms://{apikey}/{from_phone}/{to_phone}`
- `farazsms://{apikey}/{from_phone}/{to_phone1}/{to_phone2}/{to_phoneN}`
- `farazsms://{apikey}?from={from_phone}&to={to_phone1},{to_phone2}`

## Détail des Paramètres

| Variable      | Obligatoire | Description                                                                                                                                                                |
| ------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey        | Oui         | La clé d'accès générée dans votre panneau Faraz SMS. Vous pouvez aussi la définir avec `?key=`.                                                                            |
| from_phone    | Oui         | Le numéro de ligne d'expédition attribué à votre compte. Vous pouvez aussi le définir avec `?from=`.                                                                       |
| to_phone      | Oui         | Un ou plusieurs numéros mobiles iraniens à notifier. `09120000000`, `9120000000` et `+989120000000` joignent le même téléphone. Vous pouvez aussi les définir avec `?to=`. |
| batch         | Non         | Indiquez `yes` pour envoyer jusqu'à 100 numéros de téléphone en une seule requête. La valeur par défaut est `no`, qui envoie une requête par numéro.                       |
| number_format | Non         | La façon d'écrire les chiffres de votre message. Utilisez `english` pour `0123456789` ou `persian` pour les chiffres persans. La valeur par défaut est `english`.          |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un SMS :

```bash
# Supposons que notre {apikey} soit MyApiKey123
# Supposons que notre {from_phone} soit 90008361
# Supposons que notre {to_phone} soit 09120000000
apprise -vv -t "Alerte serveur" -b "Le processeur dépasse 95 %" \
   "farazsms://MyApiKey123/90008361/09120000000"
```

Notifier deux téléphones avec une seule requête :

```bash
apprise -vv -b "Déploiement terminé" \
   "farazsms://MyApiKey123/90008361/09120000001/09120000002?batch=yes"
```

Écrire les chiffres de votre message en persan :

```bash
apprise -vv -b "Votre commande 1234 est prête" \
   "farazsms://MyApiKey123/90008361/09120000000?number_format=persian"
```
