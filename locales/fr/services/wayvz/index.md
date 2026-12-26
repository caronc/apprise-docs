---
title: "Notifications WAYVZ SMS"
description: "Envoyer des SMS à un ou plusieurs numéros via l'API WAYVZ SMS avec votre clé d'API et un identifiant d'expéditeur."
sidebar:
  label: "WAYVZ SMS"

source: https://api.wayvzgroup.com

schemas:
  - wayvz

has_sms: true

sample_urls:
  - wayvz://{sender}@{apikey}/{phone_no}

limits:
  max_chars: 670
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

1. Créez un compte sur [api.wayvzgroup.com/signup](https://api.wayvzgroup.com/signup).
2. Dans le tableau de bord, créez une clé d'API. Les clés qui commencent par `sk_live_` envoient de vrais messages. Les clés qui commencent par `sk_test_` sont un bac à sable : les messages sont simulés et jamais facturés, ce qui permet d'essayer Apprise sans rien envoyer.
3. Utilisez un identifiant d'expéditeur enregistré sur votre compte lorsque le pays de destination l'exige.

:::note
Un message peut utiliser jusqu'à 10 parties SMS. Apprise limite chaque message à 670 caractères pour qu'il tienne toujours, même lorsque le texte nécessite l'Unicode (par exemple l'arabe ou des emoji).
:::

## Syntaxe

La syntaxe valide est la suivante :

- `wayvz://{sender}@{apikey}/{phone_no}`
- `wayvz://{sender}@{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `wayvz://{apikey}/{phone_no}?from={sender}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                          |
| -------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui         | Votre clé d'API WAYVZ. Elle commence par `sk_live_` ou `sk_test_`.                                                                                                   |
| sender   | Oui         | L'identifiant d'expéditeur : jusqu'à 11 lettres ou chiffres, ou un numéro de téléphone d'au plus 15 chiffres. Il peut aussi être indiqué avec `from=` ou `source=`.  |
| phone_no | Oui         | Un ou plusieurs numéros de téléphone au format international à notifier. Ils peuvent aussi être indiqués avec `to=`. Jusqu'à 1 000 numéros partent dans une requête. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification WAYVZ SMS :

```bash
# Supposons que notre {apikey} soit sk_test_abcdef
# Supposons que notre {sender} soit WAYVZ
# Supposons que nous voulions notifier +971501234567
apprise -vv -t "Titre de Test" -b "Message de Test" \
   wayvz://WAYVZ@sk_test_abcdef/971501234567
```

Notifier plusieurs numéros de téléphone :

```bash
apprise -vv -t "Titre de Test" -b "Message de Test" \
   wayvz://WAYVZ@sk_test_abcdef/971501234567/15551234567
```
