---
title: "Notifications Amonit"
description: "Déclencher et résoudre des alertes Amonit via une intégration Webhook."
sidebar:
  label: "Amonit"

source: https://amonit.dev

schemas:
  - amonit

has_incident: true

body_formats:
  - text

limits:
  max_chars: 1000

sample_urls:
  - amonit://{token}@{instance}
  - amonit://{token}@{instance}?priority=P1
  - amonit://{token}@{instance}?alias={key}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[Amonit](https://amonit.dev) est un service d'astreinte et d'alertes. Il reçoit les notifications Apprise sous forme d'alertes, qui préviennent ensuite la personne d'astreinte.

1. Connectez-vous à votre instance sur `https://{instance}.amonit.dev` et ouvrez **Integrations**.
2. Créez une nouvelle intégration et choisissez le type **Webhook**.
3. Copiez l'URL du webhook. Elle ressemble à `https://{instance}.amonit.dev/api/v1/integrations/{token}/events`.

Vous pouvez coller cette URL telle quelle dans Apprise, ou en extraire l'instance et le jeton pour construire une URL `amonit://`.

## Syntaxe

La syntaxe valide est la suivante :

- `amonit://{token}@{instance}`
- `amonit://{token}@{instance}?priority=P1`
- `amonit://{token}@{instance}?alias={key}`
- `https://{instance}.amonit.dev/api/v1/integrations/{token}/events`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                                                                                                                  |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| token    | Oui         | Le jeton de votre intégration Webhook.                                                                                                                                                                                                                       |
| instance | Oui         | Le nom de votre instance Amonit. C'est la première partie de `{instance}.amonit.dev`, et non le nom d'hôte complet.                                                                                                                                          |
| priority | Non         | La priorité de l'alerte, de **P1** (la plus haute) à **P5**. Un simple chiffre comme `2` fonctionne aussi. Sans valeur, Amonit utilise **P3**.                                                                                                               |
| alias    | Non         | Une clé de 255 caractères au plus qui rattache les notifications à une même alerte. Tant qu'une alerte avec cet alias est ouverte, les nouvelles notifications lui sont ajoutées au lieu d'en déclencher une autre, et une notification `success` la résout. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Résolution des Alertes

Une notification `success` résout une alerte. Tous les autres types de notification (`info`, `warning` et `failure`) en déclenchent une.

Définissez `alias` si vous voulez que vos alertes soient résolues. Sans lui, Amonit ne peut résoudre qu'une alerte ouverte dont le message est exactement le même, et Apprise affiche un avertissement. Utilisez un alias différent pour chaque problème surveillé, afin qu'un retour à la normale ne résolve pas une alerte sans rapport.

## Longueur du Message

Un message Amonit peut compter jusqu'à 1 000 caractères. Apprise place le titre au-dessus du corps, car une alerte n'a pas de champ de titre séparé. Par défaut, un message plus long est envoyé tel quel et Amonit peut le refuser. Ajoutez `?overflow=truncate` à votre URL pour le couper à 1 000 caractères, afin que l'alerte soit tout de même envoyée.

## Exemples

Déclencher une alerte :

```bash
apprise -vv -t "Base de données hors service" -b "La base de données principale ne répond pas" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?priority=P1"
```

Déclencher une alerte, puis la résoudre plus tard en envoyant une notification `success` avec le même alias :

```bash
apprise -vv -n failure -t "Disque presque plein" -b "db01 utilise 95 % du disque" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?alias=db01-disk"

apprise -vv -n success -t "Disque revenu à la normale" -b "db01 utilise 60 % du disque" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?alias=db01-disk"
```
