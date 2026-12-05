---
title: "Notifications Teltonika"
description: "Envoyer des SMS depuis votre propre routeur ou passerelle Teltonika, sans fournisseur SMS."
sidebar:
  label: "Teltonika"

source: https://teltonika-networks.com/

schemas:
  - teltonika: insecure
  - teltonikas

has_sms: true
has_selfhosted: true

sample_urls:
  - teltonikas://{user}:{password}@{hostname}/{phone_no}
  - teltonikas://{user}:{password}@{hostname}:{port}/{phone_no1}/{phone_no2}
  - teltonikas://{user}:{password}@{hostname}/{phone_no}?modem={modem}

limits:
  max_chars: 459
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Les routeurs et passerelles Teltonika équipés d'une carte SIM (comme les séries RUT, RUTX, RUTM, RUTC et TRB) peuvent envoyer eux-mêmes des SMS. Apprise se connecte à l'API web du routeur et lui demande d'envoyer le message, aucun fournisseur ni compte SMS n'est donc nécessaire.

## Configuration du compte

1. Assurez-vous que le routeur fonctionne sous RutOS 7.6 ou plus récent et possède une carte SIM capable d'envoyer des SMS.
2. Utilisez le nom d'utilisateur et le mot de passe avec lesquels vous vous connectez à la page web du routeur (comme `admin`). Un autre utilisateur convient aussi, tant qu'il est autorisé à envoyer des messages (**System** > **Administration** > **User Settings**).
3. La connexion à deux facteurs doit être désactivée pour cet utilisateur, car Apprise ne peut pas répondre à la demande supplémentaire.

## Syntaxe

La syntaxe valide est la suivante :

- `teltonikas://{user}:{password}@{hostname}/{phone_no}`
- `teltonikas://{user}:{password}@{hostname}:{port}/{phone_no}`
- `teltonikas://{user}:{password}@{hostname}/{phone_no1}/{phone_no2}/{phone_noN}`
- `teltonikas://{user}:{password}@{hostname}/{phone_no}?modem={modem}`

`teltonika://` utilise le port 80 (sans chiffrement) tandis que `teltonikas://` sécurise la connexion et utilise le port 443 par défaut. Les routeurs sont livrés avec leur propre certificat auto-signé, ajoutez donc `?verify=no` à `teltonikas://` sauf si vous avez installé un certificat de confiance.

## Paramètres

| Variable | Requis | Description                                                                                                                                                                                  |
| -------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| user     | Oui    | Le nom d'utilisateur avec lequel vous vous connectez au routeur.                                                                                                                             |
| password | Oui    | Le mot de passe de cet utilisateur.                                                                                                                                                          |
| hostname | Oui    | L'adresse du routeur, par exemple `192.168.1.1`.                                                                                                                                             |
| port     | Non    | Le port de la page web du routeur, s'il ne s'agit pas du port par défaut.                                                                                                                    |
| phone_no | Oui    | Le numéro de téléphone auquel envoyer le SMS, avec l'indicatif du pays. Plusieurs numéros peuvent être indiqués.                                                                             |
| modem    | Non    | Le modem à utiliser pour l'envoi, par exemple `1-1` ou `2-1`. Apprise utilise le modem principal du routeur s'il est omis, il n'est donc utile que sur les routeurs qui ont plus d'un modem. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer un SMS par le routeur à l'adresse `192.168.1.1` :

```bash
# Remplacez admin et MyPassword par vos identifiants du routeur
# et 15551234567 par le numéro de téléphone destinataire
apprise -vv -b "Le serveur principal ne répond pas." \
    "teltonikas://admin:MyPassword@192.168.1.1/15551234567?verify=no"
```

Envoyer à deux numéros de téléphone depuis le second modem du routeur :

```bash
apprise -vv -b "Sauvegarde terminée." \
    "teltonikas://admin:MyPassword@192.168.1.1/15551234567/15557654321?modem=2-1&verify=no"
```
