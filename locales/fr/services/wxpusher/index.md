---
title: "Notifications WxPusher"
description: "Recevez vos notifications avec un jeton personnel (SPT) ou utilisez un jeton d’application pour cibler des utilisateurs et des sujets."
sidebar:
  label: "WxPusher"

source: https://wxpusher.zjiecode.com/

schemas:
  - wxpusher

sample_urls:
  - wxpusher://{spt}
  - wxpusher://{spt1}/{spt2}/{sptN}
  - wxpusher://{app_token}/{userid}
  - wxpusher://{app_token}/{userid1}/{userid2}/{useridN}
  - wxpusher://{app_token}/{topic}
  - wxpusher://{app_token}/{topic1}/{topic2}/{topicN}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

### Notifications Personnelles

Utilisez un jeton personnel (SPT) pour recevoir vos propres notifications sans créer d’application.

1. Ouvrez **Moi → SPT** dans le client WxPusher ou consultez le [guide Simple Push](https://wxpusher.zjiecode.com/docs/#/?id=spt).
2. Copiez le jeton complet, préfixe `SPT_` inclus, dans votre configuration privée Apprise.
3. Envoyez une notification de test et consultez la boîte de réception du même compte.

```text
wxpusher://SPT_example
```

Le jeton identifie déjà le destinataire. Pour prévenir plusieurs personnes à la fois, comme les membres de votre famille, ajoutez leurs SPT les uns après les autres dans le chemin. Les utilisateurs et les sujets ne peuvent pas être ajoutés à une URL SPT, car ils nécessitent un jeton d’application. Gardez cette URL secrète, car toute personne qui connaît un jeton peut envoyer des notifications à son propriétaire.

### Notifications d’Application

1. Créez une application dans la [console WxPusher](https://wxpusher.zjiecode.com/admin/).
2. Copiez le jeton de l’application dans ses paramètres.
3. Ajoutez au moins un identifiant d’utilisateur abonné ou un numéro de sujet après le jeton.

<img width="1428" alt="appToken" src="./images/1cfd1232081adc73.png"/>

## Syntaxe

- `wxpusher://{spt}`
- `wxpusher://{spt1}/{spt2}/{sptN}`
- `wxpusher://{app_token}/{userid}`
- `wxpusher://{app_token}/{topic}`
- `wxpusher://{app_token}/{topic}/{userid}`

## Détail des paramètres

| Variable  | Obligatoire          | Description                                             |
| --------- | -------------------- | ------------------------------------------------------- |
| spt       | Mode personnel       | Un ou plusieurs jetons personnels commençant par `SPT_` |
| app_token | Mode application     | Jeton d’application commençant par `AT_`                |
| userid    | Utilisateur ou sujet | Identifiant commençant par `UID_`                       |
| topic     | Utilisateur ou sujet | Numéro de sujet                                         |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification WxPusher personnelle à vous-même et à une autre personne :

```bash
# Supposons que nos {spt} soient SPT_abc123 et SPT_def456
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   wxpusher://SPT_abc123/SPT_def456
```

Envoyer une notification WxPusher en utilisant un topic :

```bash
# Supposons que notre {app_token} soit AT_12345
# Supposons que notre {topic} soit 987
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" -n failure  \
   wxpusher://AT_12345/987
```

Voici un exemple de notification d'un utilisateur :

```bash
# Supposons que notre {app_token} soit AT_12345
# Supposons que notre {user} soit UID_123
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" -n failure  \
   wxpusher://AT_12345/UID_123
```

Nous pouvons notifier plusieurs utilisateurs et topics en les precisant simplement dans le chemin :

```bash
# Supposons que notre {app_token} soit AT_12345
# Supposons que nos {user} soient UID_123 et UID_456
# Supposons que nos {topic} soient 5555 et 4444
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" -n failure  \
   wxpusher://AT_12345/UID_123/5555/4444/UID_456
```
