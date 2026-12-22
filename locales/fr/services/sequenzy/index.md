---
title: "Notifications Sequenzy"
description: "Envoyer des e-mails via l'API transactionnelle Sequenzy depuis votre domaine d'envoi vérifié à un ou plusieurs destinataires, avec CC, CCI, Reply-To et pièces jointes."
sidebar:
  label: "Sequenzy"

source: https://sequenzy.com/

schemas:
  - sequenzy

has_email: true
has_attachments: true

body_formats:
  - html

sample_urls:
  - sequenzy://{apikey}:{from_email}
  - sequenzy://{apikey}:{from_email}/{to_email}
  - sequenzy://{apikey}:{from_email}/{to_email1}/{to_email2}/{to_email3}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

1. Créez un compte sur [sequenzy.com](https://sequenzy.com/).
2. Vérifiez le domaine depuis lequel vous voulez envoyer dans votre tableau de bord Sequenzy. Votre adresse _From_ doit utiliser un domaine vérifié.
3. Depuis **Settings -> API Keys**, créez une clé API disposant de la permission d'**envoi transactionnel**.

## Syntaxe

La syntaxe valide est la suivante :

- `sequenzy://{apikey}:{from_email}`
- `sequenzy://{apikey}:{from_email}/{to_email}`
- `sequenzy://{apikey}:{from_email}/{to_email1}/{to_email2}/{to_email3}`

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                                                                            |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Oui         | La clé API créée dans votre tableau de bord Sequenzy.                                                                                                                                  |
| from_email | Oui         | L'adresse e-mail d'où provient le message (l'adresse _From_). Elle **doit** utiliser un domaine vérifié chez Sequenzy. Un nom peut être ajouté sous la forme `A User<user@email.com>`. |
| to_email   | Non         | Une ou plusieurs adresses e-mail destinataires (l'adresse _To_). Si aucune n'est fournie, `from_email` est utilisée à la place.                                                        |
| cc         | Non         | Les adresses en _Carbon Copy_ (CC:). Une adresse qui est aussi destinataire ou présente dans la liste CCI est retirée automatiquement de la liste CC.                                  |
| bcc        | Non         | Les adresses en _Blind Carbon Copy_ (BCC:). Une adresse qui est aussi destinataire est retirée automatiquement de la liste CCI.                                                        |
| name       | Non         | Le nom affiché avec l'adresse `{from_email}`. Vous pouvez aussi utiliser la forme `A User<user@email.com>` dans `from=`, qui a priorité sur `name=`.                                   |
| reply      | Non         | Une ou plusieurs adresses Reply-To. Séparez-les par un espace et/ou une virgule.                                                                                                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification Sequenzy :

```bash
# Supposons que notre {apikey} soit seq_live_abc123
# Supposons que notre domaine vérifié soit example.com, et que nous voulions
#  définir notre {from_email} sur noreply@example.com
# Supposons que notre {to_email} soit someone@example.org
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   sequenzy://seq_live_abc123:noreply@example.com/someone@example.org
```

Envoyer à plusieurs adresses, avec une adresse Reply-To :

```bash
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   "sequenzy://seq_live_abc123:noreply@example.com/one@example.org/two@example.org?reply=support@example.com"
```
