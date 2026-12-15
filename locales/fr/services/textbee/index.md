---
title: "Notifications textbee"
description: "Envoyer des SMS depuis votre propre téléphone Android et votre numéro via textbee, à un ou plusieurs destinataires, avec choix de la SIM et envoi différé."
sidebar:
  label: "textbee"

source: https://textbee.dev

schemas:
  - textbee

has_sms: true

body_formats:
  - text

sample_urls:
  - textbee://{apikey}/{phone_no}
  - textbee://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - textbee://{apikey}/{phone_no}?device={device_id}&sim=2
  - textbee://{apikey}/{phone_no}?delay=30m

limits:
  max_chars: 1500
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[textbee](https://textbee.dev) envoie vos notifications sous forme de SMS depuis votre propre appareil Android, avec votre propre numéro. Les personnes que vous notifiez voient un numéro qu'elles connaissent déjà et peuvent y répondre.

Apprise transmet le message à votre compte textbee sur `api.textbee.dev`, puis l'application textbee de votre appareil l'envoie avec la carte SIM de l'appareil. Le titre de la notification est placé au début du message, car un SMS n'a pas de titre. Jusqu'à 50 numéros de téléphone sont transmis à textbee en une seule requête.

## Configuration du Compte

1. Inscrivez-vous sur [textbee.dev](https://textbee.dev).
2. Installez l'application textbee sur votre appareil Android depuis la [page de téléchargement](https://textbee.dev/download) et liez-la à votre compte. Le tableau de bord vous guide pas à pas.
3. Créez une clé d'API dans le tableau de bord. C'est votre `{apikey}`.

La [documentation de textbee](https://textbee.dev/docs) explique plus en détail la configuration de l'appareil, les appareils à double SIM et les messages programmés.

Vous pouvez écrire un numéro de téléphone avec `+` et l'indicatif du pays, par exemple `+15555550123`. Un numéro écrit sans indicatif est envoyé tel quel, et votre appareil le lit dans le pays de sa carte SIM. Les numéros courts (comme `900`) fonctionnent aussi.

:::note
Chaque message passe par le forfait de votre propre opérateur, donc les règles de votre opérateur s'appliquent. Les opérateurs filtrent les envois en masse depuis des numéros personnels. N'envoyez que des messages que les destinataires attendent, comme des alertes pour vous-même ou votre équipe.
:::

## Appareil et SIM

textbee envoie depuis votre appareil par défaut. Si plusieurs appareils sont liés à votre compte, choisissez celui qui envoie avec `?device=`. Copiez son Device ID depuis la liste des appareils dans le tableau de bord textbee.

Sur un appareil à double SIM, `?sim=2` envoie depuis la deuxième SIM et `?sim=1` depuis la première. Sans ce paramètre, l'appareil utilise sa SIM par défaut. Consultez la [documentation de textbee](https://textbee.dev/docs) si votre appareil ne change pas de SIM.

## Envoi Différé

`?delay=` demande à textbee d'envoyer le message plus tard. Il accepte deux formes :

- Une durée, comptée à partir de chaque notification : `30m`, `2h`, `1d`, `1h30m` ou `45s`. Une URL enregistrée continue de fonctionner, car chaque notification reçoit sa propre heure.
- Une heure fixe au format ISO 8601, comme `2026-12-24T09:00:00Z` ou `2026-12-24T09:00:00+01:00`. Une heure écrite sans décalage est lue dans le fuseau horaire indiqué avec `?tz=`. Sans `?tz=`, elle est lue dans le fuseau horaire de votre système, avec ses règles d'heure d'été.

`?schedule=` est un autre nom pour `?delay=`.

:::note
Une heure fixe ne fonctionne que jusqu'à ce qu'elle soit passée. Ensuite, Apprise affiche un avertissement et n'envoie rien, afin de ne jamais envoyer un message en retard au mauvais moment. Utilisez une durée dans une URL que vous enregistrez et réutilisez.
:::

## Lots et Nouvelles Tentatives

Jusqu'à 50 numéros de téléphone sont transmis à textbee en une seule requête. Ajoutez `?batch=no` pour envoyer une requête par numéro de téléphone. Utilisez-le lorsque votre forfait autorise moins de 50 destinataires par requête, ou lorsque vous voulez que chaque numéro ait son propre lot.

Lorsque vous ajoutez `?retry=`, Apprise renvoie une requête qui a échoué. Chaque requête porte une `Idempotency-Key` qui reste la même à chaque tentative. textbee utilise cette clé pour ne pas envoyer un lot deux fois lorsqu'une nouvelle tentative suit une réponse perdue.

## Longueur du Message

Un message peut contenir jusqu'à 1 500 caractères. Une notification plus longue est transmise telle quelle à textbee, qui la refuse si elle est trop grande. Ajoutez `?overflow=truncate` pour garder les 1 500 premiers caractères, ou `?overflow=split` pour l'envoyer en plusieurs messages.

Votre appareil envoie un long message en plusieurs parties SMS, qui arrivent réunies. Un message écrit avec l'alphabet SMS de base (GSM-7) tient 160 caractères dans une partie. Un seul caractère hors de cet alphabet, comme un emoji, envoie tout le message en UCS-2, qui ne tient que 70 caractères dans une partie. Votre opérateur peut compter chaque partie comme un SMS.

## Syntaxe

La syntaxe valide est la suivante :

- `textbee://{apikey}/{phone_no}`
- `textbee://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `textbee://{apikey}/{phone_no}?device={device_id}`
- `textbee://{apikey}/{phone_no}?sim=2`
- `textbee://{apikey}/{phone_no}?delay=30m`
- `textbee://?key={apikey}&to={phone_no1},{phone_no2}`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                                                                                                    |
| -------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui    | Votre clé d'API textbee. Elle peut aussi être indiquée avec `?key=`.                                                                                                                                                                                                                                           |
| phone_no | Oui    | Le numéro de téléphone à notifier, par exemple `+15555550123`. Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique. Vous pouvez aussi utiliser `?to=` avec des virgules entre les numéros. Un numéro écrit sans `+` ni indicatif du pays est lu dans le pays de la carte SIM de l'appareil. |
| device   | Non    | Le Device ID de l'appareil qui envoie le message. S'il n'est pas indiqué, textbee utilise votre appareil par défaut.                                                                                                                                                                                           |
| sim      | Non    | La SIM qui envoie le message : `1` pour la première SIM, `2` pour la deuxième (jusqu'à `8`). Si elle n'est pas indiquée, l'appareil utilise sa SIM par défaut.                                                                                                                                                 |
| delay    | Non    | Envoyer le message plus tard : une durée comme `30m`, `2h`, `1d` ou `1h30m`, ou une heure fixe au format ISO 8601 comme `2026-12-24T09:00:00Z`. `?schedule=` est un autre nom pour ce paramètre.                                                                                                               |
| batch    | Non    | `yes` (par défaut) transmet jusqu'à 50 numéros de téléphone à textbee en une seule requête. `no` envoie une requête par numéro de téléphone.                                                                                                                                                                   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un SMS à un numéro de téléphone :

```bash
# Remplacez txb_abc123 par votre clé d'API
# Remplacez +15555550123 par le numéro de téléphone à notifier
apprise -vv -t "Sauvegarde" -b "La sauvegarde de la nuit est terminée." \
    textbee://txb_abc123/+15555550123
```

Envoyer la même notification à deux numéros de téléphone :

```bash
apprise -vv -b "Le site web est hors service." \
    textbee://txb_abc123/+15555550123/+15555550124
```

Choisir l'appareil et la SIM qui envoient le message :

```bash
apprise -vv -b "L'espace disque est faible." \
    "textbee://txb_abc123/+15555550123?device=6750f0c2a1b2c3d4e5f60718&sim=2"
```

Envoyer le message 30 minutes après la notification :

```bash
apprise -vv -b "Rappel : la fenêtre de maintenance commence maintenant." \
    "textbee://txb_abc123/+15555550123?delay=30m"
```

Envoyer le message à une heure fixe, lue à l'heure de Berlin :

```bash
apprise -vv -b "Joyeuses fêtes de la part de l'équipe." \
    "textbee://txb_abc123/+15555550123?delay=2026-12-24T09:00:00&tz=Europe/Berlin"
```

Garder une longue notification, comme les changements d'une page web surveillée, en un seul message :

```bash
apprise -vv -b "$(cat changes.txt)" \
    "textbee://txb_abc123/+15555550123?overflow=truncate"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - textbee://:
      key: txb_abc123
      to: +15555550123, +15555550124
      device: 6750f0c2a1b2c3d4e5f60718
      sim: 2
```
