---
title: "Notifications WAHA"
description: "Envoyer des notifications WhatsApp depuis votre propre numéro via un serveur WAHA (WhatsApp HTTP API) auto-hébergé."
sidebar:
  label: "WAHA"

source: https://waha.devlike.pro

schemas:
  - waha: insecure
  - wahas

has_attachments: true
has_chat: true
has_selfhosted: true

body_formats:
  - markdown

sample_urls:
  - waha://{host}:{port}/{phone_no}
  - waha://{apikey}@{host}:{port}/{phone_no}
  - wahas://{apikey}@{host}/{phone_no1}/{group_id}/{chat_id}

limits:
  max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
WAHA (WhatsApp HTTP API) fonctionne sur votre propre serveur et envoie les messages depuis votre propre numéro WhatsApp en le liant de la même façon que WhatsApp Web. Il peut joindre des personnes, des groupes et des chaînes WhatsApp, et ne demande ni vérification d'entreprise Meta ni modèles de message.
:::

## Configuration du compte

1. Démarrez WAHA sur votre serveur. Avec Docker, c'est `docker run -it -p 3000:3000 devlikeapro/waha`. Consultez le [démarrage rapide de WAHA](https://waha.devlike.pro/docs/overview/quick-start/) pour plus d'options.
2. Ouvrez le tableau de bord WAHA (par exemple `http://localhost:3000/dashboard`) et démarrez la session `default`.
3. Sur votre téléphone, ouvrez WhatsApp et allez dans **Paramètres** > **Appareils connectés** > **Connecter un appareil**, puis scannez le code QR affiché dans le tableau de bord.
4. Si vous avez démarré WAHA avec une clé d'API (`WAHA_API_KEY`), gardez-la sous la main. C'est votre `{apikey}`.

Pour envoyer à un groupe, il vous faut son identifiant. La page d'API intégrée de WAHA liste vos groupes et leurs identifiants dans la section **Groups**. Un identifiant de groupe ressemble à `120363042829563251@g.us`.

## Syntaxe

La syntaxe valide est la suivante :

- `waha://{host}:{port}/{phone_no}`
- `waha://{apikey}@{host}:{port}/{phone_no}`
- `waha://{apikey}@{host}:{port}/{group_id}`
- `wahas://{apikey}@{host}/{phone_no1}/{group_id}/{chat_id}`

Utilisez `wahas://` lorsque WAHA est joint en `https://`, par exemple derrière un proxy inverse.

## Détail des paramètres

| Variable | Requis | Description                                                                                                                                                            |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| host     | Oui    | Le nom d'hôte ou l'adresse IP de votre serveur WAHA.                                                                                                                   |
| port     | Non    | Le port sur lequel WAHA écoute. WAHA utilise `3000` sauf si vous l'avez changé.                                                                                        |
| apikey   | Non    | La clé d'API avec laquelle WAHA a été démarré (`WAHA_API_KEY`). Omettez-la si WAHA n'a pas de clé d'API. Elle peut aussi être fournie avec `?apikey=`.                 |
| phone_no | Non    | Un numéro de téléphone à notifier, indicatif du pays compris.                                                                                                          |
| group_id | Non    | Un groupe à notifier. Indiquez le numéro seul (`120363042829563251`) ou l'identifiant complet (`120363042829563251@g.us`).                                             |
| chat_id  | Non    | Tout autre identifiant de discussion WhatsApp, envoyé tel quel. Par exemple une chaîne WhatsApp se terminant par `@newsletter`, ou un contact se terminant par `@lid`. |
| session  | Non    | La session WAHA depuis laquelle envoyer. La valeur par défaut est `default`.                                                                                           |
| preview  | Non    | Mettez `no` pour que WhatsApp n'affiche pas d'aperçu du premier lien du message. La valeur par défaut est `yes`.                                                       |

Au moins un numéro de téléphone, un groupe ou une discussion doit être fourni. Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique.

Les pièces jointes sont envoyées après le message. Les images JPEG sont envoyées comme photos et les fichiers MP4 comme vidéos. Tout autre fichier est envoyé comme document.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un message WhatsApp à un numéro de téléphone :

```bash
# Remplacez 15551234567 par le numéro de téléphone à notifier
apprise -vv -t "Alerte" -b "Sauvegarde terminée." \
    waha://localhost:3000/15551234567
```

Envoyer un message WhatsApp à un numéro de téléphone et à un groupe, avec une pièce jointe, en utilisant une clé d'API :

```bash
# Remplacez abcd1234 par votre clé d'API WAHA
apprise -vv -b "Voici le rapport du jour." \
    --attach=/chemin/vers/rapport.pdf \
    waha://abcd1234@localhost:3000/15551234567/120363042829563251
```

Envoyer depuis une deuxième session, sans aperçu de lien, en `https://` :

```bash
apprise -vv -b "Page d'état : https://example.com/status" \
    "wahas://abcd1234@waha.example.com/15551234567?session=work&preview=no"
```
