---
title: "Notifications ClawdCall"
description: "Recevez vos notifications par appel téléphonique, lues par un agent vocal IA."
sidebar:
  label: "ClawdCall"

source: https://clawdcall.com

schemas:
  - clawdcall

body_formats:
  - text

sample_urls:
  - clawdcall://{apikey}/{phone_no}
  - clawdcall://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}

limits:
  max_chars: 4000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[ClawdCall](https://clawdcall.com) passe un véritable appel téléphonique, et un agent vocal IA lit votre notification à la personne qui répond. Il convient aux alertes urgentes qu'un simple texte risquerait de faire manquer.

:::caution
Chaque appel consomme des minutes payantes (un compte gratuit commence avec 5 minutes). N'appelez que votre propre numéro, ou une personne qui a accepté de recevoir ces appels.
:::

## Configuration du Compte

1. Inscrivez-vous sur [app.clawdcall.com/signup](https://app.clawdcall.com/signup) et vérifiez votre numéro de téléphone.
2. Copiez la clé API qui vous est fournie. Elle ressemble à `sk_live_abcdef123456`.

## Syntaxe

La syntaxe valide est la suivante :

- `clawdcall://{apikey}/{phone_no}`
- `clawdcall://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`

Chaque numéro de téléphone reçoit son propre appel. Écrivez les numéros au format international, en commençant par un `+` et l'indicatif du pays (par exemple `+15551234567`).

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                      |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Oui         | Votre clé API ClawdCall. Elle peut aussi être fournie avec `?key=`.                                                                              |
| phone_no | Oui         | Le numéro de téléphone à appeler. Plusieurs numéros peuvent être indiqués. Ils peuvent aussi être fournis avec `?to=`, séparés par des virgules. |
| intro    | Non         | La première phrase prononcée par l'agent vocal lorsque l'appel est décroché. Si elle est omise, ClawdCall choisit sa propre phrase d'ouverture.  |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Appeler un numéro de téléphone avec une notification :

```bash
# Supposons que notre {apikey} soit sk_live_abcdef123456
# Supposons que le {phone_no} à appeler soit +15551234567
apprise -vv -t "Échec de la sauvegarde" -b "La sauvegarde nocturne de db1 ne s'est pas terminée." \
   clawdcall://sk_live_abcdef123456/+15551234567
```

Appeler deux numéros de téléphone et choisir comment l'appel commence :

```bash
apprise -vv -b "Le service de paiement est en panne depuis 10 minutes." \
   "clawdcall://sk_live_abcdef123456/+15551234567/+15557654321?intro=Alerte+urgente+d'Apprise"
```
