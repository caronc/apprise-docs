---
title: "Notifications SelfPing"
description: "Envoyer des SMS sur votre propre téléphone via SelfPing avec une simple clé API. Les longues notifications peuvent être réparties sur plusieurs SMS."
sidebar:
  label: "SelfPing"

source: https://www.selfping.com

schemas:
  - selfping

has_sms: true

body_formats:
  - text

sample_urls:
  - selfping://{apikey}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[SelfPing](https://www.selfping.com) envoie vos notifications sous forme de SMS sur votre propre téléphone. Il n'y a aucune application à installer ni aucun compte de fournisseur SMS à créer.

:::note
Une clé d'API ne peut envoyer de SMS qu'au numéro de téléphone qui l'a créée, il n'y a donc aucun destinataire à configurer. SelfPing ne permet pas d'envoyer des SMS à d'autres personnes.
:::

## Configuration du Compte

1. Connectez-vous sur [selfping.com/dashboard](https://www.selfping.com/dashboard) avec votre numéro de téléphone. Un code est envoyé sur ce téléphone pour confirmer qu'il vous appartient.
2. Copiez la clé d'API affichée sur le tableau de bord. C'est votre `{apikey}`.

L'offre gratuite comprend 10 SMS par mois. Les offres payantes commencent à 5 $ par mois pour 100 SMS. Chaque notification envoyée par Apprise utilise un SMS.

:::caution
Toute personne qui possède votre clé d'API peut envoyer des SMS sur votre téléphone et épuiser vos SMS du mois. Gardez-la privée. Vous pouvez générer une nouvelle clé depuis le tableau de bord, ce qui désactive l'ancienne.
:::

## Longueur des Messages

Un message peut contenir jusqu'à 1 600 caractères. Apprise place le titre au-dessus du corps, car SelfPing n'a pas de champ de titre séparé.

Par défaut, Apprise envoie un message plus long tel quel, et SelfPing le coupe à 1 600 caractères. Cela utilise tout de même un SMS. Ajoutez `?overflow=split` pour l'envoyer plutôt en plusieurs SMS, chacun utilisant un SMS de votre offre.

Une notification de 160 caractères ou moins tient dans un seul SMS, ce qui est le plus facile à lire sur un écran verrouillé.

## Limites

Lorsque vos SMS du mois sont épuisés, SelfPing répond avec l'erreur `429` et Apprise signale l'échec de la notification. Les SMS sont rechargés le 1er de chaque mois. Un envoi trop rapide renvoie aussi `429`.

Si le SMS n'a pas pu être remis, SelfPing répond avec l'erreur `502` et ne le décompte pas de votre offre.

## Syntaxe

La syntaxe valide est la suivante :

- `selfping://{apikey}`
- `selfping://?key={apikey}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                              |
| -------- | ----------- | -------------------------------------------------------------------------------------------------------- |
| apikey   | Oui         | La clé d'API de votre tableau de bord SelfPing. Elle peut aussi être fournie avec `?key=` ou `?apikey=`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un SMS sur votre téléphone :

```bash
# Remplacez abcdefghijklmnopqrstuv par votre clé d'API
apprise -vv -t "Sauvegarde" -b "La sauvegarde de la nuit est terminée." \
    selfping://abcdefghijklmnopqrstuv
```

Envoyer une longue notification en plusieurs SMS :

```bash
apprise -vv -b "$(cat rapport.txt)" \
    "selfping://abcdefghijklmnopqrstuv?overflow=split"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - selfping://abcdefghijklmnopqrstuv:
      tag: alerts
```
