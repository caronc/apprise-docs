---
title: "Notifications Opsgenie"
description: "Créez, fermez, acquittez ou annotez des alertes Opsgenie pour des utilisateurs, équipes, plannings et escalades, avec priorités, tags et détails en plus."
sidebar:
  label: "Opsgenie"

source: https://www.opsgenie.com

schemas:
  - opsgenie

has_incident: true

sample_urls:
  - opsgenie://{apikey}/
  - opsgenie://{apikey}/@{user}
  - opsgenie://{apikey}/*{schedule}
  - opsgenie://{apikey}/^{escalation}
  - opsgenie://{apikey}/#{team}

limits:
  max_chars: 15000
---

:::note[Retrait prochain du service]
Atlassian a cessé les nouvelles ventes d'Opsgenie le 4 juin 2025 et mettra fin
au support le 5 avril 2027. Opsgenie reste disponible dans Apprise tant que le
service fonctionne. Pour une nouvelle configuration ou une migration, consultez
[`jira://`](/services/jira/) et le [guide de migration officiel d'Atlassian](https://support.atlassian.com/jira-service-management-cloud/docs/merge-opsgenie-with-jira-service-management/).
:::

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

1. Connectez-vous à votre compte existant sur [Opsgenie](https://www.opsgenie.com).
2. [Générez votre clé API d'intégration](https://app.opsgenie.com/settings/integration/add/API/)

:::note
Vous devez générer une clé API d'intégration ; ne la confondez pas avec la clé API de gestion Opsgenie.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `opsgenie://{apikey}/`
- `opsgenie://{apikey}/@{user}`
- `opsgenie://{apikey}/@{user1}/@{user2}/@{userN}`
- `opsgenie://{apikey}/*{schedule}`
- `opsgenie://{apikey}/*{schedule1}/*{schedule2}/*{scheduleN}`
- `opsgenie://{apikey}/^{escalation}`
- `opsgenie://{apikey}/^{escalation1}/^{escalation2}/^{escalationN}`
- `opsgenie://{apikey}/#{team}`
- `opsgenie://{apikey}/#{team1}/#{team2}/#{teamN}`

:::note
Si aucun caractere de prefixe n'est precise, alors la cible est presumee etre un utilisateur, c'est-a-dire qu'un symbole `@` est suppose se trouver devant.
:::

Vous pouvez aussi melanger les cibles :

- `opsgenie://{apikey}/@{user}/#{team}/*{schedule}/^{escalation}`

Les noms peuvent contenir des espaces. Remplacez chaque espace par `%20`. Séparez vos cibles par un `/`, ou par une virgule avec `to=` :

- `opsgenie://{apikey}/#Ops%20Team/@{user}`
- `opsgenie://{apikey}/?to=#Ops%20Team,@{user}`

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                                                                                                                                     |
| ---------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Oui         | Clé API associée à votre compte Opsgenie.                                                                                                                                                                                                       |
| user       | Non         | Utilisateur a notifier ; il peut s'agir d'un `username`, d'un `email` ou d'un `uuid4`. C'est le type de cible suppose par defaut, mais il est recommande de prefixer tous les utilisateurs avec le symbole `@` afin d'eliminer toute ambiguite. |
| team       | Non         | Equipe a notifier ; il peut s'agir du nom de l'equipe elle-meme ou d'un `uuid4` qui lui est associe. <br/>**Remarque :** les equipes doivent etre prefixees par un symbole `#`.                                                                 |
| schedule   | Non         | Planning a notifier ; il peut s'agir du nom du planning lui-meme ou d'un `uuid4` qui lui est associe. <br/>**Remarque :** les plannings doivent etre prefixes par un symbole `*`.                                                               |
| escalation | Non         | Escalade a notifier ; il peut s'agir du nom de l'escalade elle-meme ou d'un `uuid4` qui lui est associe. <br/>**Remarque :** les escalades doivent etre prefixees par un symbole `^`.                                                           |
| region     | Non         | Code region a 2 caracteres. Par defaut, cette valeur est `us` si rien n'est precise. Les utilisateurs europeens doivent definir cette valeur sur `eu` pour que cela fonctionne correctement.                                                    |
| batch      | Non         | Definissez cette valeur sur **Yes** si vous souhaitez notifier toutes les cibles identifiees en lot, au lieu de maniere individuelle. Par defaut, cette option est definie sur **No**.                                                          |
| tags       | Non         | Liste de tags séparés par des virgules que vous pouvez associer à votre message Opsgenie.                                                                                                                                                       |
| priority   | Non         | Priorite a associer au message. Elle se situe sur une echelle de 1 a 5. La valeur par defaut est `3` si rien n'est precise.                                                                                                                     |
| alias      | Non         | Alias a associer au message.                                                                                                                                                                                                                    |
| entity     | Non         | Entite a associer au message.                                                                                                                                                                                                                   |
| action     | Non         | Action a effectuer. Voir [Actions d'Alerte](#actions-dalerte) ci-dessous. Par defaut, cette valeur est `map`.                                                                                                                                   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Actions d'Alerte

Le paramètre `action` contrôle l'opération Opsgenie effectuée lors de l'envoi d'une notification. Les actions suivantes sont prises en charge :

| Action        | Description                                                                                                            |
| ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `map`         | **par defaut** choisit automatiquement une action selon le type de notification Apprise. Voir le tableau ci-dessous.   |
| `new`         | Cree toujours une nouvelle alerte, quel que soit le type de notification.                                              |
| `close`       | Ferme une alerte precedemment ouverte, exige un identifiant de requete stocke a partir d'une action `new`.             |
| `acknowledge` | Acquitte une alerte precedemment ouverte, exige un identifiant de requete stocke a partir d'une action `new`.          |
| `note`        | Ajoute une note a une alerte precedemment ouverte, exige un identifiant de requete stocke a partir d'une action `new`. |
| `delete`      | Supprime une alerte precedemment ouverte, exige un identifiant de requete stocke a partir d'une action `new`.          |

Lorsque `action=map`, valeur par defaut, la correspondance suivante est appliquee :

| Type Apprise | Action par Defaut | Raison                                                      |
| ------------ | ----------------- | ----------------------------------------------------------- |
| `failure`    | `new`             | Quelque chose a mal tourne, ouvrir une nouvelle alerte.     |
| `warning`    | `new`             | Quelque chose peut mal tourner, ouvrir une nouvelle alerte. |
| `success`    | `close`           | Probleme resolu, fermer l'alerte associee.                  |
| `info`       | `note`            | Contexte informatif, annoter une alerte existante.          |

:::note
Les actions autres que `new` exigent un identifiant de requete stocke a partir d'une notification `new` precedente avec le meme `entity`, `alias` ou titre. Apprise met automatiquement ces identifiants en cache pendant 60 jours maximum.
:::

### Mappage d'Action Personnalise

Vous pouvez remplacer la correspondance type-vers-action par defaut en utilisant des parametres d'URL `:key=value` :

- `opsgenie://{apikey}/?:failure=new&:warning=new&:success=close&:info=note`

Par exemple, pour faire en sorte que les notifications `info` creent une nouvelle alerte au lieu d'ajouter une note :

```bash
apprise -vv -t "Titre de Test" -b "Corps de Test" \
   "opsgenie://a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty/?:info=new"
```

## Exemples

Envoyer une notification Opsgenie à tous les appareils associés à un projet :

```bash
# Supposons que notre {apikey} soit a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   opsgenie://a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty
```

### Inclure des Détails (Paires Clé/Valeur)

Opsgenie accepte des détails composés de paires clé/valeur. Ajoutez simplement un symbole plus, **+**, devant chaque paramètre dans votre URL.

```bash
# L'exemple ci-dessous definirait la paire cle/valeur foo=bar :
# Supposons que notre {apikey} soit a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   "opsgenie://a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty/?+foo=bar"

# Pour plusieurs paires cle/valeur, il suffit d'ajouter plus d'entrees :
# L'exemple ci-dessous definirait les paires suivantes :
#    foo=bar
#    apprise=awesome
#
# Supposons que notre {apikey} soit a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty
apprise -vv -t "Titre du Message de Test" -b "Corps du Message de Test" \
   "opsgenie://a6k4ABnck26hDh8AA3EDHoOVdDEUlw3nty/?+foo=bar&+apprise=awesome"
```
