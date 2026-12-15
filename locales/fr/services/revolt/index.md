---
title: "Notifications Stoat (Anciennement Revolt)"
description: "Envoyer des messages dans des salons Stoat (ex-Revolt) avec un jeton de bot, sur le service officiel ou votre serveur auto-hébergé, avec liens et icônes."
sidebar:
  label: "Stoat (Anciennement Revolt)"

source: https://stoat.chat

schemas:
  - stoat: insecure
  - stoats
  - revolt: insecure
  - revolts

has_chat: true
has_image: true
has_selfhosted: true

sample_urls:
  - stoat://{bot_token}/{channel_id}
  - stoat://{bot_token}/{channel_id1}/{channel_id2}/{channel_id3}
  - stoats://{host}/{bot_token}/{channel_id}
  - stoat://{host}:{port}/{bot_token}/{channel_id}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Revolt a été renommé Stoat en 2025. Rien ne change pour vous : votre jeton de robot et vos canaux continuent de fonctionner, et les URL `revolt://` et `revolts://` existantes fonctionnent exactement comme `stoat://` et `stoats://`.
:::

## Configuration du compte

Configurez votre compte sur [Stoat](https://stoat.chat/) puis generez un jeton de robot.

## Syntaxe

La syntaxe valide est la suivante :

- `stoat://{bot_token}/{channel_id}`
- `stoat://{bot_token}/{channel_id1}/{channel_id2}/{channel_id3}`

### Serveur Auto-Hébergé

Si vous exploitez votre propre serveur Stoat (ou Revolt), placez son nom d'hôte devant le jeton du robot. Utilisez `stoats://` pour un serveur sécurisé (https) et `stoat://` pour un serveur non chiffré (http) :

- `stoats://{host}/{bot_token}/{channel_id}`
- `stoats://{host}:{port}/{bot_token}/{channel_id1}/{channel_id2}`
- `stoat://{host}/{bot_token}/{channel_id}`
- `stoat://{host}:{port}/{bot_token}/{channel_id}`

L'installation auto-hébergée officielle sert son API sous `/api` (par exemple `https://stoat.example.com/api`), et Apprise utilise ce chemin par défaut. Si votre API se trouve ailleurs, indiquez-le avec `path=`. Utilisez `path=/` lorsque l'API est servie à la racine de l'hôte, comme `https://api.example.com/`.

:::note
Apprise choisit de lui-même le serveur auto-hébergé lorsqu'un nom d'hôte est suivi du jeton du robot et d'au moins un canal. Ajoutez `mode=private` lorsque les canaux ne sont fournis que par `to=`, et `mode=cloud` pour imposer les serveurs officiels de Stoat. Un nom d'hôte tel que `api.stoat.chat` ou `api.revolt.chat` utilise toujours les serveurs officiels.
:::

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| bot_token  | Oui         | Jeton identifiant le robot que vous avez cree depuis l'interface d'administration Stoat.                                   |
| channel_id | Oui         | Identifie les canaux auxquels votre robot doit remettre vos notifications. Vous devez preciser au moins un `_channel_id_`. |
| url        | Non         | Permet facultativement de specifier une URL d'embed a utiliser avec l'API.                                                 |
| icon_url   | Non         | Permet facultativement de specifier l'URL d'une image pour remplacer l'icone par defaut.                                   |
| host       | Non         | Le nom d'hôte de votre serveur Stoat auto-hébergé.                                                                         |
| port       | Non         | Le port de votre serveur Stoat auto-hébergé.                                                                               |
| path       | Non         | Le chemin de l'API de votre serveur Stoat auto-hébergé. La valeur par défaut est `/api` ; utilisez `/` pour la racine.     |
| mode       | Non         | `cloud` (les serveurs officiels de Stoat) ou `private` (votre propre serveur). Apprise le détecte pour vous.               |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Stoat a `lead2gold` :

```bash
# Supposons que notre {bot_token} soit Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh
# Supposons que le {channel_id} associe a lead2gold soit 01HQX4B3Y6ZK8N1QW3E5R7T9VA
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   stoat://Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh/01HQX4B3Y6ZK8N1QW3E5R7T9VA/
```

Envoyer une notification Stoat par votre propre serveur auto-hébergé :

```bash
# Supposons que notre serveur soit stoat.example.com (API sous /api)
# Supposons que notre {bot_token} soit Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh
# Supposons que notre {channel_id} soit 01HQX4B3Y6ZK8N1QW3E5R7T9VA
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   stoats://stoat.example.com/Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh/01HQX4B3Y6ZK8N1QW3E5R7T9VA
```
