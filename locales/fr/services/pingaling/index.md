---
title: "Notifications pingaling"
description: "Envoyer des notifications push à l'application pingaling sur votre iPhone ou iPad, via un watcher que vous hébergez vous-même."
sidebar:
  label: "pingaling"

source: https://www.threeluckystars.com/pingaling

schemas:
  - pingaling

has_selfhosted: true

body_formats:
  - text

sample_urls:
  - pingaling://{host}/{token}
  - pingaling://{host}:{port}/{token}

limits:
  - name: "Titre"
    max_chars: 80
  - name: "Corps"
    max_chars: 400
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

pingaling est une application iPhone et iPad qui surveille votre réseau et vous prévient en cas de panne. Il n'y a ni compte ni API centrale : l'application met en place un petit watcher que vous hébergez vous-même sur Cloudflare, Fly.io ou Docker, et Apprise envoie ses notifications à ce watcher.

1. Installez [pingaling](https://www.threeluckystars.com/pingaling) et configurez votre watcher. Les alertes entrantes nécessitent pingaling Pro, un achat unique.
1. Dans l'application, ouvrez **Settings** > **Incoming alerts** et ajoutez un lien.
1. Copiez le lien. Il ressemble à `https://{host}/in/{token}`. Traitez-le comme un mot de passe.

## Syntaxe

La syntaxe valide est la suivante :

- `pingaling://{host}/{token}`
- `pingaling://{host}:{port}/{token}`

Vous pouvez aussi remplacer `https://` par `pingaling://` dans le lien copié :

- `pingaling://{host}/in/{token}`

Un watcher sur Docker ne répond qu'à l'intérieur de votre tailnet. Apprise doit donc s'exécuter sur un appareil du même tailnet.

## Détail des Paramètres

| Variable | Requis | Description                                                                                                               |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------------------- |
| host     | Oui    | L'adresse de votre watcher.                                                                                               |
| port     | Non    | Le port de votre watcher, s'il est différent de 443.                                                                      |
| token    | Oui    | La dernière partie de votre lien : 24 lettres et chiffres, dont les majuscules et les minuscules doivent être respectées. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Types de Notification

| Type Apprise                 | Dans pingaling                                 |
| ---------------------------- | ---------------------------------------------- |
| `success`                    | Livrée discrètement, comme une bonne nouvelle. |
| `info`, `warning`, `failure` | Livrée comme une alerte.                       |

`info` est le type utilisé par Apprise lorsqu'aucun n'est précisé. Il est donc lui aussi envoyé comme une alerte.

## Limites

Un lien accepte jusqu'à 10 notifications par heure. Tous les liens d'un watcher réunis en acceptent jusqu'à 20 par heure et 50 par jour. Au-delà, le watcher refuse la notification et Apprise signale l'échec.

Un message conserve ses 4 premières lignes. Les emojis sont retirés, car pingaling ajoute les siens.

## Exemples

Envoyer une notification pingaling :

```bash
# En supposant que notre {host} est pingaling.example.workers.dev
# En supposant que notre {token} est aB3dE6gH9jK2mN5pQ8sT1vW4
apprise -vv -n failure -t "Sauvegarde échouée" -b "Disque plein sur nas-garage" \
   pingaling://pingaling.example.workers.dev/aB3dE6gH9jK2mN5pQ8sT1vW4
```

Utiliser le lien de l'application en remplaçant `https://` par `pingaling://`, ici pour un watcher sur Docker :

```bash
# En supposant que notre {host} est pingaling.example.ts.net
# En supposant que notre {token} est aB3dE6gH9jK2mN5pQ8sT1vW4
apprise -vv -n success -t "Sauvegarde terminée" -b "42 Go en 12 minutes" \
   pingaling://pingaling.example.ts.net/in/aB3dE6gH9jK2mN5pQ8sT1vW4
```
