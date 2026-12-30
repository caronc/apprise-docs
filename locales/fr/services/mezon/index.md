---
title: "Notifications Mezon"
description: "Envoyer des notifications en texte brut vers un salon Mezon via un webhook entrant."
sidebar:
  label: "Mezon"

source: https://mezon.ai

schemas:
  - mezon

has_chat: true

body_formats:
  - text

sample_urls:
  - mezon://{channel_id}/{token}
  - https://webhook.mezon.ai/webhooks/{channel_id}/{token}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Les webhooks de salon [Mezon](https://mezon.ai) envoient des notifications en texte brut dans un salon.

:::note
Seuls les webhooks de salon sont pris en charge. Les webhooks de clan (`/clanwebhooks/...`), les pièces jointes, les mentions et les noms d'utilisateur personnalisés ne sont pas pris en charge.
:::

## Configuration du Compte

Vous devez disposer de l'autorisation **Manage Channel** pour créer un webhook.

1. Faites un clic droit sur le salon et sélectionnez **Edit Channel**.
2. Ouvrez **Integrations**.
3. Sélectionnez **Create Webhook** (ou **View Webhook** si le salon en possède déjà un), puis **New Webhook**.
4. Ouvrez le nouveau webhook et sélectionnez **Copy Webhook URL**.

L'URL du webhook ressemble à ceci :

```text
https://webhook.mezon.ai/webhooks/1234567890123456789/abcDEF123_-xyz.987UVW_-456
```

Cela correspond à `https://webhook.mezon.ai/webhooks/{channel_id}/{token}`. Consultez le [guide des webhooks de salon Mezon](https://mezon.ai/docs/en/developer/webhooks/channel-webhook) pour plus de détails.

:::caution
Toute personne qui possède votre URL de webhook peut publier dans le salon. Gardez-la privée.
:::

## Format et Longueur des Messages

Mezon n'a pas de champ de titre séparé, Apprise place donc le titre sur la première ligne au-dessus du corps.

- Mezon met automatiquement en forme les liens `http://` et `https://` ainsi que les blocs de code délimités par trois accents graves.
- Le reste du Markdown (comme `**gras**` ou `[texte](url)`) arrive tel quel. L'entrée HTML est convertie en texte brut.
- Apprise tronque les messages à 2 000 octets UTF-8 par défaut. Ajoutez `?overflow=split` pour envoyer les messages plus longs en plusieurs publications.

## Limites

Un webhook accepte 5 requêtes par seconde. Apprise attend 0,2 seconde entre deux requêtes pour respecter cette limite. Un envoi trop rapide renvoie l'erreur `429` et Apprise signale l'échec de la notification.

Si un message de 2 000 octets contient presque uniquement des liens ou des caractères `<`, `>` et `&`, il peut quand même dépasser la limite encodée de Mezon. Mezon le refuse alors ou publie un avis de longueur à la place.

## Syntaxe

La syntaxe valide est la suivante :

- `mezon://{channel_id}/{token}`
- `https://webhook.mezon.ai/webhooks/{channel_id}/{token}`

Une barre oblique finale et des options de requête (comme `?overflow=split`) sont acceptées sur les deux formes.

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                |
| ---------- | ----------- | ------------------------------------------------------------------------------------------ |
| channel_id | Oui         | L'identifiant numérique du salon issu de votre URL de webhook.                             |
| token      | Oui         | Le jeton du webhook issu de votre URL (deux parties base64url séparées par un point, `.`). |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification avec l'URL `mezon://` :

```bash
# Remplacez ces valeurs d'exemple par votre Channel ID et votre Webhook Token
apprise -vv -t "Sauvegarde" -b "La sauvegarde de la nuit est terminée." \
    "mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456"
```

Envoyer une notification avec l'URL de webhook copiée directement :

```bash
apprise -vv -t "Sauvegarde" -b "La sauvegarde de la nuit est terminée." \
    "https://webhook.mezon.ai/webhooks/1234567890123456789/abcDEF123_-xyz.987UVW_-456"
```

Envoyer une longue notification en plusieurs messages :

```bash
apprise -vv -b "$(cat report.txt)" \
    "mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456?overflow=split"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456:
      tag: alerts
```
