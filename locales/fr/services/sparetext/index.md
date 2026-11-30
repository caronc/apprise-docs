---
title: "Notifications Sparetext"
description: "Envoyez des SMS depuis votre propre téléphone Android ou iPhone, et votre propre numéro, avec Sparetext."
sidebar:
  label: "Sparetext"

source: https://sparetext.dev

schemas:
  - sparetext: insecure
  - sparetexts

has_sms: true
has_attachments: true

body_formats:
  - text

sample_urls:
  - sparetext://{apikey}/{phone_no}
  - sparetext://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - sparetext://{apikey}/{phone_no}?device={device_id}
  - sparetexts://{host}/{apikey}/{phone_no}
  - sparetexts://{user}:{password}@{host}:{port}/{apikey}/{phone_no}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Sparetext envoie vos notifications sous forme de SMS depuis votre propre téléphone, avec votre propre numéro. Les personnes que vous notifiez voient un numéro qu'elles connaissent déjà et peuvent y répondre.

Apprise transmet le texte à votre compte Sparetext, puis l'application Sparetext de votre téléphone l'envoie avec la carte SIM du téléphone. Le titre de la notification est placé au début du texte, car un SMS n'a pas de titre. Jusqu'à 100 numéros de téléphone sont transmis à Sparetext en une seule requête.

## Configuration du Compte

1. Inscrivez-vous sur [sparetext.dev](https://sparetext.dev).
2. Installez l'application Sparetext sur votre téléphone depuis la [page de téléchargement](https://sparetext.dev/download) et liez-la à votre compte. Le tableau de bord vous guide pas à pas.
3. Ouvrez **API keys** dans le tableau de bord et choisissez **New API key**. La clé commence par `spt_live_`. C'est votre `{apikey}`.

Sur Android, l'application envoie chaque SMS d'elle-même. Sur un iPhone, l'envoi est semi-automatique (avec un Raccourci, ou une touche par SMS), et entièrement automatique lorsqu'un Mac équipé de Sparetext for Mac envoie les SMS à sa place.

Si plusieurs téléphones sont liés à votre compte, vous pouvez choisir celui qui envoie avec `?device=`. Le Device ID est l'`id` de chaque téléphone dans la liste que renvoie Sparetext :

```bash
curl -H "x-api-key: {apikey}" https://sparetext.dev/api/v1/devices
```

Si votre téléphone est hors ligne, le SMS attend et part dès que le téléphone est de nouveau en ligne. Par défaut, un SMS attend jusqu'à un jour. Vous pouvez changer ce délai pour chaque téléphone dans le tableau de bord.

:::note
Chaque SMS passe par le forfait de votre propre opérateur, donc les règles de votre opérateur s'appliquent. Les opérateurs filtrent les envois en masse depuis des numéros personnels. N'envoyez que des SMS que les destinataires attendent, comme des alertes pour vous-même ou votre équipe.
:::

:::note
Une personne qui répond STOP est ajoutée à votre liste de désinscription, et Sparetext ne lui écrit plus tant qu'elle n'a pas répondu START. Apprise affiche un avertissement pour chaque numéro laissé de côté, et les autres reçoivent quand même le SMS.
:::

## Images

Les pièces jointes JPEG, PNG et GIF sont envoyées comme images (MMS), jusqu'à 5 Mo chacune. Toutes les images sont envoyées, quel que soit leur nombre. Sparetext place 3 images dans un SMS, donc Apprise les envoie par groupes de 3. Par exemple, 7 images partent en 3 SMS contenant 3, 3 et 1 images. Seul le premier SMS contient le message. Les autres types de fichiers sont laissés de côté, et Apprise affiche un avertissement pour chacun.

## Longueur du Message

Un SMS peut compter jusqu'à 1 600 caractères. Sparetext refuse une notification plus longue, sauf si vous ajoutez `?overflow=truncate` (pour garder les 1 600 premiers caractères) ou `?overflow=split` (pour l'envoyer en plusieurs SMS).

Votre téléphone envoie un long SMS en plusieurs parties, qui arrivent réunies. Un texte écrit avec l'alphabet SMS de base (GSM-7) tient 160 caractères dans une partie. Un seul caractère hors de cet alphabet, comme un emoji (🔴 ou ✅) ou un guillemet typographique, envoie tout le texte en UCS-2, qui ne tient que 70 caractères dans une partie. Votre opérateur peut compter chaque partie comme un SMS.

Dans les réglages du tableau de bord Sparetext, **Swap look-alike characters** remplace les guillemets typographiques, les tirets longs et les points de suspension par leurs équivalents simples lorsque cela garde le texte en GSM-7. Les emojis restent tels quels.

## Serveur Privé

Par défaut, Apprise envoie par Sparetext sur sparetext.dev avec une connexion sécurisée (https), que vous écriviez `sparetext://` ou `sparetexts://`.

Pour envoyer plutôt par un autre serveur Sparetext, comme un serveur de test local, placez d'abord le nom d'hôte du serveur (et son port, si besoin), suivi de votre clé d'API :

- `sparetext://` se connecte à ce serveur sans chiffrement (http). Votre clé d'API, les numéros de téléphone et le message circulent en clair, donc ne l'utilisez que sur un réseau de confiance.
- `sparetexts://` s'y connecte de façon sécurisée (https).
- Si le serveur se trouve derrière un proxy qui demande un nom d'utilisateur et un mot de passe, placez-les devant l'hôte (`user:password@host`).

Apprise déduit de l'URL le serveur que vous voulez utiliser :

- Votre clé d'API, ou `sparetext.dev`, comme hôte désigne sparetext.dev.
- Un nom d'hôte contenant un point (comme `sms.example.com`), une adresse IP, un port, ou un nom d'utilisateur et un mot de passe désignent votre propre serveur.
- Un nom d'hôte comme `localhost` désigne votre propre serveur lorsque la clé d'API qui le suit commence par `spt_`.

Si Apprise se trompe, ajoutez `?mode=cloud` ou `?mode=private` pour indiquer celui que vous voulez.

:::note
`?mode=private` choisit seulement le serveur auquel Apprise s'adresse. Ce n'est pas le **Private mode** de Sparetext, qui chiffre vos SMS et s'active dans les réglages du tableau de bord Sparetext.
:::

## Syntaxe

La syntaxe valide est la suivante :

### Mode Cloud

- `sparetext://{apikey}/{phone_no}`
- `sparetext://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `sparetext://{apikey}/{phone_no}?device={device_id}`
- `sparetext://?key={apikey}&to={phone_no1},{phone_no2}`

### Mode Privé

- `sparetext://{host}/{apikey}/{phone_no}`
- `sparetext://{host}:{port}/{apikey}/{phone_no}`
- `sparetexts://{host}/{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `sparetexts://{user}:{password}@{host}:{port}/{apikey}/{phone_no}`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                                                                                                                                      |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Oui    | Votre clé d'API Sparetext. Elle peut aussi être indiquée avec `?key=`.                                                                                                                                                                                                                                                                           |
| phone_no | Oui    | Le numéro de téléphone à notifier, avec l'indicatif du pays (par exemple `+12025550123`). Ajoutez-en autant que vous le souhaitez, séparés par une barre oblique. Vous pouvez aussi utiliser `?to=` avec des virgules entre les numéros. Un numéro qui ne commence ni par `+` ni par `00` est lu dans le pays défini sur votre compte Sparetext. |
| device   | Non    | Le Device ID du téléphone qui envoie le SMS. S'il n'est pas indiqué, Sparetext utilise le téléphone qui a écrit en dernier à cette personne, ou sinon votre téléphone par défaut.                                                                                                                                                                |
| batch    | Non    | `yes` (par défaut) transmet jusqu'à 100 numéros de téléphone à Sparetext en une seule requête. `no` envoie une requête par numéro de téléphone, ainsi un numéro refusé par Sparetext ne bloque pas les autres.                                                                                                                                   |
| mode     | Non    | `cloud` envoie par sparetext.dev. `private` envoie par le serveur indiqué dans `host`. Apprise le déduit de l'URL, donc vous n'en avez besoin que lorsqu'il se trompe.                                                                                                                                                                           |
| host     | Non    | Le nom d'hôte ou l'adresse IP de votre propre serveur Sparetext. Omettez-le pour envoyer par sparetext.dev.                                                                                                                                                                                                                                      |
| port     | Non    | Le port sur lequel écoute votre serveur Sparetext. Par défaut, 80 pour `sparetext://` et 443 pour `sparetexts://`.                                                                                                                                                                                                                               |
| user     | Non    | Le nom d'utilisateur demandé par le proxy de votre serveur, le cas échéant. Utilisé uniquement avec votre propre serveur.                                                                                                                                                                                                                        |
| password | Non    | Le mot de passe demandé par le proxy de votre serveur, le cas échéant. Utilisé uniquement avec votre propre serveur.                                                                                                                                                                                                                             |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un SMS à un numéro de téléphone :

```bash
# Remplacez spt_live_abc123 par votre clé d'API
# Remplacez +12025550123 par le numéro de téléphone à notifier
apprise -vv -t "Sauvegarde" -b "La sauvegarde de la nuit est terminée." \
    sparetext://spt_live_abc123/+12025550123
```

Envoyer la même notification à deux numéros de téléphone :

```bash
apprise -vv -b "Le site web est hors service." \
    sparetext://spt_live_abc123/+12025550123/+12025550124
```

Choisir lequel de vos téléphones envoie le SMS :

```bash
apprise -vv -b "L'espace disque est faible." \
    "sparetext://spt_live_abc123/+12025550123?device=dev_abcdefghjkmn"
```

Faire tenir une longue notification, comme les changements d'une page web surveillée, en un seul SMS :

```bash
apprise -vv -b "$(cat changes.txt)" \
    "sparetext://spt_live_abc123/+12025550123?overflow=truncate"
```

Envoyer une image avec la notification :

```bash
apprise -vv -b "Quelqu'un est à la porte d'entrée." \
    --attach=/chemin/vers/capture.jpg \
    sparetext://spt_live_abc123/+12025550123
```

Envoyer par un serveur Sparetext placé derrière votre propre proxy, qui demande un nom d'utilisateur et un mot de passe :

```bash
apprise -vv -b "Test de mes alertes." \
    "sparetexts://user:password@sms.example.com/spt_live_abc123/+12025550123"
```
