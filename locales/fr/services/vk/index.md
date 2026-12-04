---
title: "Notifications VK (Vkontakte)"
description: "Envoyer des messages et des fichiers depuis une communauté VK à des personnes et à des groupes."
sidebar:
  label: "VK"

source: https://vk.com/

schemas:
  - vk

has_attachments: true
has_chat: true

body_formats:
  - text

keywords: "vkontakte"

sample_urls:
  - vk://{token}/{peer_id}
  - vk://{token}/{peer_id1}/{peer_id2}

limits:
  max_chars: 9000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

VK (VKontakte) est un réseau social russe. Apprise envoie les notifications sous forme de messages d'une communauté VK, aux personnes qui ont écrit à la communauté et aux groupes auxquels la communauté a été ajoutée.

## Configuration du compte

Vous devez être administrateur d'une communauté VK.

1. Ouvrez votre communauté, allez dans **Gérer**, puis **Messages**, et activez les **messages de la communauté**.
2. Pour publier dans des groupes, ouvrez les **paramètres du bot** sur la même page et autorisez l'ajout de la communauté aux conversations. Ajoutez ensuite la communauté au groupe.
3. Allez dans **Gérer**, puis **Utilisation de l'API**, puis **Clés d'accès**, et créez une clé. Donnez-lui accès aux messages, aux photos et aux documents de la communauté. C'est votre `{token}`.

Une communauté ne peut écrire à une personne qu'après que cette personne lui a écrit en premier.

Pour trouver un `{peer_id}`, envoyez un message à la communauté (ou dans le groupe où elle a été ajoutée), puis demandez à VK la liste des conversations de la communauté :

```bash
# Remplacez {token} par la clé de votre communauté
curl -H "Authorization: Bearer {token}" \
    "https://api.vk.ru/method/messages.getConversations?v=5.199"
```

Cherchez `id` sous `peer`. L'identifiant d'une personne est son identifiant d'utilisateur. Celui d'un groupe est 2000000000 plus le numéro du groupe, donc le premier groupe rejoint par la communauté est `2000000001`. Celui d'une communauté est son identifiant précédé d'un signe moins, par exemple `-123456`.

## Syntaxe

La syntaxe valide est la suivante :

- `vk://{token}/{peer_id}`
- `vk://{token}/{peer_id1}/{peer_id2}`

## Paramètres

| Variable | Requis | Description                                                                                                   |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------- |
| token    | Oui    | La clé d'accès de votre communauté.                                                                           |
| peer_id  | Oui    | Une personne ou un groupe à notifier. Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique. |
| preview  | Non    | Mettez `no` pour que VK n'affiche pas l'aperçu du premier lien du message. La valeur par défaut est `yes`.    |

Les pièces jointes sont envoyées avec le message, jusqu'à 10 par message. Les fichiers supplémentaires suivent dans d'autres messages. Les images JPEG, PNG, WebP et HEIC s'affichent dans la conversation, et tout autre fichier est envoyé comme document. Les GIF sont aussi envoyés comme documents, pour que VK les garde animés.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message à une personne :

```bash
# Remplacez {token} par la clé de votre communauté
# et 123456789 par l'identifiant d'utilisateur de la personne
apprise -vv -t "Alerte" -b "Le serveur principal ne répond pas." \
    "vk://{token}/123456789"
```

Envoyer un message avec une pièce jointe à une personne et à un groupe :

```bash
apprise -vv -b "Voici le rapport du jour." \
    --attach=/path/to/report.pdf \
    "vk://{token}/123456789/2000000001"
```
