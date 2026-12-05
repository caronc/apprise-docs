---
title: "Notifications MAX"
description: "Envoyer des messages et des fichiers aux utilisateurs, groupes et canaux MAX au moyen d'un bot MAX."
sidebar:
  label: "MAX"

source: https://max.ru/

schemas:
  - max

has_attachments: true
has_chat: true

body_formats:
  - text: default
  - markdown
  - html

sample_urls:
  - max://{token}/{chat_id}
  - max://{token}/@{user_id}
  - max://{token}/{chat_id1}/{chat_id2}/@{user_id}

limits:
  max_chars: 4000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

MAX est une messagerie russe. Apprise envoie les notifications au moyen d'un bot MAX, qui peut écrire à ses utilisateurs, dans des groupes et dans des canaux.

## Configuration du compte

1. Inscrivez-vous sur la [plateforme partenaires MAX](https://business.max.ru/self). MAX ne permet de créer des bots qu'aux organisations, entrepreneurs individuels et auto-entrepreneurs vérifiés, votre profil doit donc d'abord être vérifié.
2. Créez un bot et attendez qu'il passe la modération.
3. Copiez le jeton du bot depuis ses paramètres (**Chat bots**, puis le menu du bot, puis **Settings**). C'est votre `{token}`.
4. Démarrez une conversation avec le bot, ou ajoutez-le à un groupe ou à un canal. Un bot qui publie dans un canal doit en être administrateur.

Pour trouver un `{chat_id}` ou un `{user_id}`, envoyez un message au bot (ou dans le groupe où il a été ajouté), puis demandez à MAX les dernières mises à jour du bot :

```bash
# Remplacez {token} par le jeton de votre bot
curl -H "Authorization: {token}" "https://platform-api.max.ru/updates?timeout=0"
```

Cherchez `chat_id` sous `recipient`, et `user_id` sous `sender`. Les identifiants des groupes et des canaux sont des nombres négatifs. Cela ne fonctionne que tant que le bot n'a pas de webhook configuré.

### Quel hôte d'API utiliser

MAX sert son API Bot depuis deux hôtes, choisis avec `?v=` :

- `v=1` (par défaut) utilise `platform-api.max.ru`, dont le certificat est reconnu partout, il fonctionne donc sans configuration supplémentaire. MAX a marqué cet hôte comme obsolète et demande aux bots de passer à `platform-api2.max.ru`, mais n'a pas annoncé quand il sera arrêté.
- `v=2` utilise `platform-api2.max.ru`. Son certificat est émis par l'autorité Russian Trusted Root CA, à laquelle Apprise ne fait pas confiance par défaut. Les notifications échouent avec une erreur de certificat tant que cette autorité n'est pas reconnue.

Pour utiliser `?v=2`, faites d'abord confiance à l'autorité Russian Trusted Root CA :

- Si Apprise provient des paquets de votre système (comme `dnf` ou `apt`), ajoutez l'autorité aux certificats de confiance du système.
- Si Apprise a été installé avec `pip`, il utilise sa propre liste de certificats. Définissez la variable d'environnement `REQUESTS_CA_BUNDLE` sur une copie de votre fichier de certificats à laquelle l'autorité russe a été ajoutée.

Ajouter `?verify=no` permet aussi d'éviter l'erreur de certificat, mais cela désactive la vérification du certificat pour la connexion, utilisez-le donc à vos propres risques.

## Syntaxe

La syntaxe valide est la suivante :

- `max://{token}/{chat_id}`
- `max://{token}/@{user_id}`
- `max://{token}/{chat_id1}/{chat_id2}/@{user_id}`
- `max://{token}/{chat_id}?v=2`

## Paramètres

| Variable | Requis | Description                                                                                                                                                            |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Oui    | Le jeton de votre bot.                                                                                                                                                 |
| chat_id  | Non    | Une conversation, un groupe ou un canal à notifier. Les groupes et les canaux ont des identifiants négatifs.                                                           |
| user_id  | Non    | Un utilisateur à notifier, écrit après un `@` (par exemple `@123456789`). L'utilisateur doit avoir démarré une conversation avec le bot.                               |
| v        | Non    | L'hôte d'API à utiliser : `1` (par défaut) pour `platform-api.max.ru`, ou `2` pour `platform-api2.max.ru`. Voir [plus haut](#quel-hôte-dapi-utiliser).                 |
| silent   | Non    | Mettez `yes` pour envoyer sans son de notification. La valeur par défaut est `no`. Ne l'utilisez pas pour les canaux, car MAX notifie toujours les abonnés d'un canal. |
| preview  | Non    | Mettez `no` pour que MAX n'affiche pas l'aperçu du premier lien du message. La valeur par défaut est `yes`.                                                            |

Au moins un groupe, une conversation ou un utilisateur doit être indiqué. Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique.

Les pièces jointes sont envoyées après le message, une par message. Les images, les vidéos et les fichiers audio MP3 ou M4A s'affichent dans la conversation, et tout autre fichier est envoyé comme document.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message à un groupe :

```bash
# Remplacez {token} par le jeton de votre bot
# et -70801090403050 par l'identifiant de votre groupe
apprise -vv -t "Alerte" -b "Le serveur principal ne répond pas." \
    "max://{token}/-70801090403050"
```

Envoyer un message avec une pièce jointe à un groupe et à un utilisateur, par le nouvel hôte d'API :

```bash
apprise -vv -b "Voici le rapport du jour." \
    --attach=/path/to/report.pdf \
    "max://{token}/-70801090403050/@123456789?v=2"
```
