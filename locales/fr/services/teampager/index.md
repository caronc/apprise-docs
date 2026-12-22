---
title: "Notifications TeamPager"
description: "Ouvrir et résoudre des pages TeamPager à l'aide de son webhook entrant."
sidebar:
  label: "TeamPager"

source: https://www.teampager.io

schemas:
  - teampager

has_incident: true

body_formats:
  - text

sample_urls:
  - teampager://{org_id}/{secret}
  - teampager://{org_id}/{secret}/{board}
  - teampager://{org_id}/{secret}?action=resolve&dedup={key}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du compte

[TeamPager](https://www.teampager.io) est un pager d'astreinte. Chaque notification d'Apprise ouvre une page : TeamPager appelle, envoie un SMS ou un courriel à la personne d'astreinte, puis passe à la suivante si personne n'acquitte.

Vous devez être propriétaire (owner) de l'organisation :

1. Connectez-vous à TeamPager et ouvrez **Organization**. L'identifiant de votre organisation est affiché sous **Overview**.
2. Sous **Integrations**, trouvez **Webhook secret** et cliquez sur **Show once**. Le secret commence par `tpwh_`.
3. Pour viser un board précis plutôt que celui par défaut, copiez l'identifiant du board dans l'adresse qu'**Integrations** affiche pour ce board (la valeur après `scheduleId=`).

## Syntaxe

La syntaxe valide est la suivante :

- `teampager://{org_id}/{secret}`
- `teampager://{org_id}/{secret}/{board}`
- `teampager://{org_id}/{secret}?action=resolve&dedup={key}`

## Détails des paramètres

| Variable | Requis | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| -------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| org_id   | Oui    | L'identifiant de votre organisation TeamPager.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| secret   | Oui    | Le secret de webhook de votre organisation. Il commence par `tpwh_`.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| board    | Non    | Le board à alerter. Sans cette valeur, TeamPager utilise votre board par défaut.                                                                                                                                                                                                                                                                                                                                                                                                          |
| action   | Non    | Ce qu'il faut faire de la page. Les valeurs possibles sont **map**, **trigger** et **resolve**. **map** résout la page quand le type de notification est `success` et en ouvre une pour tous les autres types. **trigger** ouvre une nouvelle page à chaque fois, même si le titre se répète, et **resolve** la résout toujours. La valeur par défaut est **map**.                                                                                                                        |
| dedup    | Non    | La clé que TeamPager utilise pour rattacher les notifications à une même page. Tant qu'une page est ouverte, les notifications avec la même clé n'en ouvrent pas une seconde. Sans cette valeur, **map** et **resolve** utilisent le titre (ou la première ligne du message s'il n'y a pas de titre) comme clé : une notification `success` résout donc la page qu'une notification `failure` avec le même titre a ouverte, tandis que **trigger** ouvre une nouvelle page à chaque fois. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Alerter la personne d'astreinte :

```bash
apprise -vv -t "Base de données en panne" -b "La base de données principale ne répond pas" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

Ouvrir une page, puis la résoudre plus tard en envoyant une notification `success` avec le même titre :

```bash
apprise -vv -n failure -t "Disque presque plein" -b "db01 utilise 95 % de son disque" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"

apprise -vv -n success -t "Disque presque plein" -b "db01 est revenu à la normale" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

Alerter un board précis :

```bash
apprise -vv -t "API de paiement en panne" -b "5 erreurs de suite" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef/97631489-168c-4292-bdc5-e0c13b0b0fa3"
```

Si vous n'indiquez pas de titre, le début de votre message sert de titre à la page.

Votre message s'affiche comme détails de la page. TeamPager en affiche jusqu'à 600 caractères.
