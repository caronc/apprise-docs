---
title: "Notifications Notifiarr"
description: "Envoyez des messages vers un ou plusieurs canaux Discord via Notifiarr avec votre clé API, avec mentions d'utilisateurs et de rôles et suivi d'événements."

sample_urls:
  - notifiarr://{api_key}/{channel_id}

limits:
  max_chars: 4096
---

## Notifications Notifiarr

- **Source** : [https://notifiarr.com](https://notifiarr.com)
- **Prise en Charge des Icônes** : Non
- **Prise en Charge des Pièces Jointes** : Non
- **Format des Messages** : Texte
- **Limite des Messages** : 32768 caractères par message

## Configuration du Compte

Vous devez d'abord créer un compte chez [Notifiarr](https://notifiarr.com) si vous n'en avez pas déjà un. À partir de là, vous pourrez générer votre `{api_key}`. Vous devrez utiliser votre clé API "globale" ; les clés API Notifiarr spécifiques aux intégrations ne fonctionnent pas avec Apprise.

### Identifiants de Canal Discord

Pour utiliser Notifiarr, vous avez besoin de votre identifiant de canal Discord. **Il doit s'agir de sa version numérique**. [Voici de bonnes instructions pour le récupérer](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

En bref :

- **Activez le mode développeur** en allant dans les _paramètres Discord_, puis dans **Appearance**.

### Mentionner des rôles, tags et utilisateurs

Le corps du message Notifiarr peut contenir des éléments comme les suivants pour déclencher les pings appropriés :

- **user** : `<@123>`
- **role** : `<@&456>`
- **tag** : `@everyone`

**Remarque :** à la date du 28 juillet 2024, le webhook amont vers Notifiarr ne prend en charge qu'un seul utilisateur ou rôle dans la charge utile. Si vous en fournissez plusieurs, seul le premier sera transmis en amont.

## Syntaxe

La syntaxe valide est la suivante :

- `notifiarr://{api_key}/{channel_id}`
- `notifiarr://{api_key}/{channel1_id}/{channel2_id}/{channelN_id}`

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                              |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| api_key  | Oui         | Votre clé API Notifiarr globale, et non spécifique à une intégration.                                                                                                    |
| source   | Non         | Permet facultativement de fournir la source de la notification sous forme de chaîne descriptive ; vous pouvez aussi utiliser `from` comme alias.                         |
| event    | Non         | Permet facultativement de spécifier l'identifiant d'événement Notifiarr que vous souhaitez mettre à jour. Si aucun n'est précisé, une nouvelle notification est générée. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Discord :

```bash
# Supposons que notre {APIKey} soit 4174216298
# Supposons que notre {ChannelID} soit 123456789
# Testez les changements avec la commande suivante :
apprise -t "Titre de Test" -b "Message de Test" \
"notifiarr://4174216298/123456789"

```

Si vous avez un Discord Event ID que vous souhaitez réutiliser, vous pouvez faire ceci :

```bash
# Supposons que notre {APIKey} soit 4174216298
# Supposons que notre {ChannelID} soit 123456789
# Supposons que notre {EventID} soit 1234
# Testez les changements avec la commande suivante :
apprise -t "Titre de Test" -b "Message de Test" \
"notifiarr://4174216298/123456789?event=1234"

```
