---
title: "Notifications EasySendSMS"
description: "Envoyer des alertes par SMS avec l'API REST d'EasySendSMS."
sidebar:
  label: "EasySendSMS"

source: https://www.easysendsms.com

schemas:
  - easysendsms

has_sms: true

body_formats:
  - text

sample_urls:
  - easysendsms://{apikey}/{sender}/{phone_no}
  - easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}

limits:
  - name: "Texte simple"
    max_chars: 765
  - name: "Unicode"
    max_chars: 335
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

EasySendSMS est une passerelle SMS qui permet aux applications d'envoyer des messages texte avec une API REST. Utilisez ce service pour envoyer des alertes de supervision, des notifications d'applications et d'autres SMS à des destinataires autorisés.

## Configuration du Compte

1. Créez un compte sur [EasySendSMS](https://www.easysendsms.com).
2. Ouvrez les paramètres du compte (Account Settings) dans le tableau de bord et générez une clé d'API REST.
3. Choisissez un identifiant d'expéditeur autorisé pour la destination de votre destinataire.
4. Vérifiez que le compte dispose de crédits suffisants.

Consultez la [documentation de l'API REST](https://www.easysendsms.com/rest-api) pour les conditions liées au compte et les détails de l'API.

## Syntaxe

- `easysendsms://{apikey}/{sender}/{phone_no}`
- `easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}`

Les numéros de téléphone doivent inclure l'indicatif du pays. Le `+` au début est facultatif.

Encodez les caractères réservés de la clé d'API et de l'identifiant d'expéditeur pour les placer dans l'URL. Par exemple, un signe plus dans une clé d'API s'écrit `%2B`.

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                        |
| -------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui    | Clé d'API REST. Elle peut aussi être indiquée avec `?key=`.                                                                                                                                                                        |
| sender   | Oui    | Identifiant d'expéditeur autorisé : jusqu'à 11 caractères de texte, ou jusqu'à 15 chiffres pour un expéditeur numérique. Il peut aussi être indiqué avec `?from=`.                                                                 |
| phone_no | Oui    | Numéro international du destinataire. Ajoutez plusieurs destinataires séparés par des barres obliques, ou utilisez `?to=` avec des numéros séparés par des virgules.                                                               |
| unicode  | Non    | Envoyer chaque message en Unicode, ce qui réduit la limite à 335 caractères. Choisissez `yes` lorsque vous découpez ou raccourcissez de longs messages contenant des emojis ou d'autres caractères spéciaux. Vaut `no` par défaut. |
| batch    | Non    | Envoyer à un maximum de 30 destinataires par requête plutôt qu'une requête par destinataire. Vaut `no` par défaut.                                                                                                                 |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Traitement des Messages

- Le texte simple ou l'Unicode est choisi automatiquement.
- Un titre fourni à Apprise est inclus dans le corps du message.
- Chaque destinataire reçoit une requête distincte, sauf si vous ajoutez `?batch=yes`. Les numéros en double sont retirés.
- Un numéro de téléphone invalide est ignoré avec un avertissement. Les autres destinataires sont tout de même notifiés.
- L'acceptation par l'API confirme l'envoi de la demande, pas la réception sur le téléphone.

## Longueur du Message

EasySendSMS accepte jusqu'à cinq parties SMS par message. Cela représente 765 caractères de texte SMS de base, ou 335 caractères lorsque le message contient un emoji ou tout autre caractère hors de l'alphabet SMS de base. Certains symboles, comme `€`, `[` et `{`, comptent pour deux.

Un message plus long est transmis tel quel, et EasySendSMS le refuse. Ajoutez `?overflow=truncate` ou `?overflow=split` pour le raccourcir ou le découper à 765 caractères. Pour les messages contenant des emojis ou d'autres caractères spéciaux, ajoutez aussi `?unicode=yes` afin que cela se fasse à 335 caractères.

## Nouvelles Tentatives

Lorsque vous ajoutez `?retry=`, Apprise ne renvoie le message qu'aux destinataires en échec. EasySendSMS demande de ne pas renvoyer un message après l'une de ses erreurs de serveur, donc Apprise ne réessaie pas dans ce cas. Apprise ne réessaie pas non plus lorsqu'EasySendSMS n'a jamais répondu, car le message est peut-être déjà en route.

## Exemples

Envoyer une alerte par SMS (remplacez d'abord la clé, l'expéditeur et le destinataire fictifs) :

```bash
apprise -b "Sauvegarde du serveur terminée" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123'
```

Notifier plusieurs destinataires avec une seule requête :

```bash
apprise -b "Sauvegarde du serveur terminée" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123/15555550124?batch=yes'
```

Découper un long message contenant des caractères spéciaux :

```bash
apprise -b "$(cat rapport.txt)" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123?unicode=yes&overflow=split'
```

Pour une configuration YAML locale, gardez le fichier privé et placez les numéros de téléphone entre guillemets :

```yaml
urls:
  - easysendsms://:
      key: "EXAMPLE_KEY"
      from: "Alert"
      to: "15555550123,15555550124"
```

Ne publiez pas de fichiers de configuration contenant de vraies clés d'API.
