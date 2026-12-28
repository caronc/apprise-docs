---
title: "Notifications ActivitySmith"
description: "Envoyer des notifications push sur votre iPhone et votre iPad avec ActivitySmith, avec canaux, niveaux d'interruption, sons, icônes personnalisées et liens à ouvrir."
sidebar:
  label: "ActivitySmith"

source: https://activitysmith.com

schemas:
  - activitysmith

body_formats:
  - text

sample_urls:
  - activitysmith://{apikey}
  - activitysmith://{apikey}/{channel}
  - activitysmith://{apikey}/{channel1}/{channel2}/{channelN}

limits:
  - name: "Titre"
    max_chars: 250
  - name: "Corps"
    max_chars: 3072
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

[ActivitySmith](https://activitysmith.com) envoie des notifications push sur votre iPhone et votre iPad. C'est un service payant avec un essai gratuit de 7 jours.

1. Installez [ActivitySmith depuis l'App Store](https://apps.apple.com/us/app/activitysmith/id6752254835) et associez votre appareil.
1. Ouvrez [API Keys](https://activitysmith.com/app/keys) et créez une clé.
1. Copiez la clé. Elle n'est affichée qu'une seule fois.

## Syntaxe

La syntaxe valide est la suivante :

- `activitysmith://{apikey}`
- `activitysmith://{apikey}/{channel}`
- `activitysmith://{apikey}/{channel1}/{channel2}/{channelN}`

Sans canal, tous les appareils accessibles avec la clé API sont notifiés.

## Détail des Paramètres

| Variable | Obligatoire | Description                                                                                                                                                                                                                                    |
| -------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui         | Votre clé API ActivitySmith. Peut aussi être fournie avec `?key=`.                                                                                                                                                                             |
| channel  | Non         | L'identifiant (slug) d'un [canal](https://activitysmith.com/app/channels) à notifier. Un appareil présent dans plusieurs de ces canaux n'est notifié qu'une fois. Les canaux peuvent aussi être fournis avec `?to=`, séparés par des virgules. |
| level    | Non         | `passive` arrive discrètement dans la liste des notifications, `active` est l'envoi normal, et `time-sensitive` peut passer outre un mode de concentration si vous l'autorisez dans iOS. La valeur par défaut est `active`.                    |
| sound    | Non         | Le nom d'un [son](https://activitysmith.com/docs/api-reference/endpoint/push-notification) de l'application, comme `chime`, ou `none`. Sans ce paramètre, le son choisi sur l'appareil est utilisé.                                            |
| click    | Non         | Le lien ouvert lorsque vous touchez la notification. Il peut s'agir d'une page web ou de l'URL d'une application installée, comme `shortcuts://`.                                                                                              |
| icon     | Non         | L'adresse `https://` d'une image à afficher comme icône.                                                                                                                                                                                       |
| image    | Non         | Utilisez `yes` pour afficher une icône selon le type de notification Apprise. Si `icon` est aussi défini, il est prioritaire. La valeur par défaut est `no`.                                                                                   |
| xtags    | Non         | Un ou plusieurs tags, séparés par des virgules, pour filtrer l'historique des notifications.                                                                                                                                                   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Longueur du Message

Apple limite une notification à 4096 octets. ActivitySmith raccourcit un message plus long sur l'appareil et en conserve jusqu'à 16 Ko dans l'historique des notifications. Ajoutez `?overflow=split` pour recevoir la suite dans d'autres notifications.

## Exemples

Envoyer une notification ActivitySmith à tous vos appareils :

```bash
# Supposons que notre {apikey} soit ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Sauvegarde Terminée" -b "nas01, 4 minutes" \
   "activitysmith://ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```

Envoyer au canal `ops` une notification qui peut passer outre un mode de concentration, avec un lien à ouvrir :

```bash
# Supposons que notre {apikey} soit ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Échec de la Sauvegarde" -b "Disque plein sur nas01" -n failure \
   "activitysmith://ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa/ops?level=time-sensitive&click=https://example.com"
```
