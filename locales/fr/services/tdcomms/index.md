---
title: "Notifications Todoist Comms"
description: "Démarrez un nouveau fil dans un canal Todoist Comms, ou ajoutez un commentaire à un fil existant."
sidebar:
  label: "Todoist Comms"

source: https://comms.todoist.com

schemas:
  - tdcomms

has_attachments: true
has_chat: true

body_formats:
  - markdown: default

sample_urls:
  - tdcomms://{token}/#{channel_id}
  - tdcomms://{token}/+{thread_id}
  - tdcomms://{token}/#{channel_id}/+{thread_id}
  - tdcomms://?token={token}&to={channel_id}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Todoist Comms est la messagerie d'équipe de Todoist qui remplace [Twist](/services/twist/).

## Configuration du Compte

1. Connectez-vous à [Todoist](https://app.todoist.com) avec le compte qui doit publier les messages. Un compte Todoist distinct pour votre bot garde ses messages séparés des vôtres.
2. Ouvrez **Paramètres > Intégrations > Développeur** et copiez le jeton d'API. C'est votre `{token}`.
3. Ouvrez le canal ou le fil dans [Todoist Comms](https://comms.todoist.com). Son identifiant fait partie de l'adresse web :

   ```text
   https://comms.todoist.com/{team_id}/ch/{channel_id}/t/{thread_id}
   ```

Todoist explique comment déplacer un bot Twist dans [Move your Twist bots to Todoist Comms](https://www.todoist.com/help/comms/integrations/move-your-twist-bots-to-todoist-comms-2KXEvktYi) (en anglais).

## Publication d'une Notification

- Une cible de canal démarre un nouveau fil pour chaque notification. Le titre devient le titre du fil. Un message sans titre reçoit le titre de fil `Apprise Notifications`.
- Une cible de fil ajoute un commentaire à ce fil. Un commentaire n'a pas de titre propre, donc le titre s'affiche comme un en-tête en haut du commentaire.
- Les pièces jointes sont téléversées dans l'espace de travail auquel appartient le canal ou le fil, puis ajoutées au message.
- Chaque message porte son propre identifiant. Si Apprise réessaie un message, il renvoie le même identifiant, donc Todoist Comms ne le publie jamais deux fois.

## Syntaxe

La syntaxe valide est la suivante :

- `tdcomms://{token}/#{channel_id}`
- `tdcomms://{token}/+{thread_id}`
- `tdcomms://{token}/#{channel_id1}/#{channel_id2}/+{thread_id}`
- `tdcomms://{channel_id}?token={token}`
- `tdcomms://?token={token}&to={channel_id}`

## Détail des Paramètres

| Variable   | Requis | Description                                                                                                                                                   |
| ---------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token      | Oui    | Le jeton d'API du compte Todoist qui publie les messages. Il peut aussi être fourni avec `?token=`.                                                           |
| channel_id | Non    | Un canal dans lequel démarrer un nouveau fil. Écrivez-le avec un `#` devant, ou sans préfixe. Séparez plusieurs cibles par un `/`.                            |
| thread_id  | Non    | Un fil auquel ajouter un commentaire. Écrivez-le avec un `+` devant.                                                                                          |
| to         | Non    | D'autres canaux et fils, séparés par une virgule. Cela revient à les ajouter au chemin. Écrivez ici un `#` sous la forme `%23` et un `+` sous la forme `%2B`. |

Au moins un canal ou un fil est nécessaire. Une cible qui n'est pas un identifiant valide est ignorée avec un avertissement.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Démarrer un nouveau fil dans un canal :

```bash
# Remplacez abc123 par votre jeton d'API Todoist
# Remplacez 7YpL3oZ4kZ9vP7Q1tR2sX4 par l'identifiant de votre canal
apprise -vv -t "Échec de la sauvegarde" -b "La sauvegarde de nuit ne s'est pas terminée." \
    "tdcomms://abc123/7YpL3oZ4kZ9vP7Q1tR2sX4"
```

Ajouter un commentaire à un fil existant, avec un fichier joint :

```bash
# Remplacez 9AbN5qB6nB2xR9S3vT4uZ6 par l'identifiant de votre fil
apprise -vv -b "Voici le dernier rapport." --attach=report.pdf \
    "tdcomms://abc123/+9AbN5qB6nB2xR9S3vT4uZ6"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - tdcomms://:
      token: abc123
      to: 7YpL3oZ4kZ9vP7Q1tR2sX4
```
