---
title: "Notifications WirePusher"
description: "Envoyer des notifications push vers des téléphones Android avec WirePusher : types personnalisés, images, chiffrement de bout en bout et alertes d'urgence."
sidebar:
  label: "WirePusher"

source: https://wirepusher.com/

schemas:
  - wirepusher

sample_urls:
  - wirepusher://{id}
  - wirepusher://{id1}/{id2}/{idN}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Installez l'application [WirePusher](https://play.google.com/store/apps/details?id=com.mrivan.wirepusher) sur votre téléphone Android et ouvrez-la. Votre identifiant WirePusher s'affiche sur son écran d'accueil. Aucun compte ni jeton n'est nécessaire.

Dans l'application, vous pouvez créer des **types** de notification, chacun avec sa propre sonnerie, ses vibrations et sa LED, et éventuellement un mot de passe de chiffrement. Envoyez vers un type avec `type=`.

Un abonnement WirePusher apporte une limite quotidienne plus élevée et les notifications **d'urgence** : l'alarme continue de sonner, même avec le téléphone en mode silencieux, jusqu'à ce que vous appuyiez sur Acknowledge.

## Syntaxe

Les syntaxes valides sont les suivantes :

- `wirepusher://{id}`
- `wirepusher://{id1}/{id2}/{idN}`

## Détail des Paramètres

| Variable  | Obligatoire | Description                                                                                                                                                 |
| --------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id        | Oui         | L'identifiant WirePusher affiché dans l'application. Plusieurs identifiants peuvent être indiqués, et ils sont envoyés par groupes de 5 par requête.        |
| type      | Non         | Un type de notification configuré dans l'application.                                                                                                       |
| priority  | Non         | `normal` (par défaut) ou `emergency`. Une urgence se répète jusqu'à ce qu'elle soit confirmée. Sans abonnement, elle arrive comme une notification normale. |
| callback  | Non         | Pour les urgences : une URL que WirePusher appelle lorsque l'alerte est confirmée.                                                                          |
| action    | Non         | Une URL ouverte lorsque l'on appuie sur la notification. `click` est accepté comme autre nom.                                                               |
| image_url | Non         | L'URL d'une image à afficher dans la notification.                                                                                                          |
| password  | Non         | Chiffre le titre et le message de bout en bout. Définissez le même mot de passe sur ce type dans l'application. Nécessite le paquet `cryptography`.         |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification WirePusher :

```bash
# En supposant que notre {id} WirePusher est abc12
apprise -vv -t "Titre du message de test" -b "Corps du message de test" \
   "wirepusher://abc12"
```

Envoyer une urgence vers le type `Alerts`, et être prévenu lorsqu'elle est confirmée :

```bash
apprise -vv -t "Serveur en panne" -b "web01 ne répond plus" \
   "wirepusher://abc12?type=Alerts&priority=emergency&callback=https://example.com/ack"
```

Envoyer une notification chiffrée vers deux téléphones :

```bash
apprise -vv -t "Porte" -b "Porte d'entrée ouverte" \
   "wirepusher://abc12/def34?type=Security&password=mysecret"
```
