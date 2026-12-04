---
title: "Notifications Vikunja"
description: "Transformez les notifications en tâches Vikunja avec une priorité, une échéance, des rappels et des étiquettes, ou ajoutez-les en commentaire sur une tâche existante."
sidebar:
  label: "Vikunja"

source: https://vikunja.io

schemas:
  - vikunja: insecure
  - vikunjas

has_attachments: true
has_selfhosted: true

body_formats:
  - html

sample_urls:
  - vikunjas://{token}/#{project}
  - vikunjas://{token}/{task}
  - vikunjas://{token}/#{project}/{task}
  - vikunja://{token}@{host}:{port}/#{project}
  - vikunjas://{token}@{host}/#{project}?priority=high&due=1d&remind=30m

limits:
  max_chars: 32768
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Vikunja est un gestionnaire de listes de tâches que vous pouvez héberger vous-même, ou utiliser via [Vikunja Cloud](https://vikunja.cloud). Chaque notification peut aller vers un ou plusieurs endroits : un projet, où elle devient une nouvelle tâche, ou une tâche existante, où elle est ajoutée en commentaire (ou à la description de la tâche, si vous préférez).
:::

## Configuration du compte

1. Connectez-vous à Vikunja et ouvrez **Paramètres** > **Jetons d'API**.
2. Créez un nouveau jeton. Donnez-lui un titre et choisissez sa date d'expiration. Les notifications cessent de fonctionner une fois qu'il a expiré.
3. Sous **Permissions**, cliquez sur le préréglage **Task Management**. Il coche tout ce dont Apprise a besoin sauf une chose : si vous utilisez `?assignees=`, cochez aussi **Projects** > **Projectusers**.

   Si vous préférez ne donner au jeton que ce que vous utilisez, laissez le préréglage de côté et cochez seulement ceci :

   | Section           | Cocher           | Nécessaire pour                                         |
   | ----------------- | ---------------- | ------------------------------------------------------- |
   | Tasks             | Create           | Créer une nouvelle tâche dans un projet                 |
   | Projects          | Read All         | Trouver un projet par son nom                           |
   | Tasks Comments    | Create           | Commenter une tâche existante                           |
   | Tasks             | Read One, Update | `?update=` réglé sur `append`, `timestamp` ou `replace` |
   | Labels            | Read All, Create | `?labels=`                                              |
   | Tasks Labels      | Update Bulk      | `?labels=`                                              |
   | Projects          | Projectusers     | `?assignees=`                                           |
   | Tasks Assignees   | Update Bulk      | `?assignees=`                                           |
   | Tasks Attachments | Create           | Envoyer des pièces jointes                              |

4. Cliquez sur **Create Token** et copiez le jeton. Il commence par `tk_` et c'est votre `{token}`.

Vous devez aussi savoir où va chaque notification :

- Un **projet** s'écrit avec un `#` devant, suivi de son nom, comme `#Home Chores` (les majuscules et minuscules n'ont pas d'importance), ou de son identifiant, comme `#5`. L'identifiant est le nombre à la fin de l'adresse web du projet. Pour `https://vikunja.example.com/projects/5`, c'est `5`.
- Une **tâche** s'écrit avec son identifiant seul, comme `42`. L'identifiant est le nombre à la fin de l'adresse web de la tâche. Pour `https://vikunja.example.com/tasks/42`, c'est `42`. N'utilisez pas le numéro `#12` affiché à côté d'une tâche dans sa liste ; il ne compte que les tâches d'un seul projet.

## Syntaxe

La syntaxe valide est la suivante :

### Vikunja Cloud

- `vikunjas://{token}/#{project}`
- `vikunjas://{token}/{task}`
- `vikunjas://{token}/#{project}/{task}`

### Votre propre serveur

- `vikunja://{token}@{host}/#{project}`
- `vikunja://{token}@{host}:{port}/#{project}`
- `vikunjas://{token}@{host}/#{project}`
- `vikunjas://{token}@{host}/{task}`
- `vikunjas://{token}@{host}/#{project}/{task}`

Utilisez `vikunjas://` lorsque votre serveur est joint en `https://`, par exemple derrière un proxy inverse. Vikunja Cloud est toujours joint en `https://`.

Des options peuvent être ajoutées à chacune de ces formes, comme `?priority={priority}&due={due}&remind={remind}&labels={labels}`.

### Options seulement

Chaque partie peut aussi être fournie comme option, ce qui est pratique pour construire l'URL à partir d'un modèle ou d'un fichier YAML :

- `vikunjas://?token={token}&to={targets}`
- `vikunjas://?token={token}&host={host}&port={port}&to={targets}`

## Détail des paramètres

| Variable  | Requis | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| --------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token     | Oui    | Votre jeton d'API Vikunja. Il peut aussi être fourni avec `?token=`.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| host      | \*Non  | Le nom d'hôte ou l'adresse IP de votre propre serveur Vikunja. Omettez-le pour utiliser Vikunja Cloud. Il peut aussi être fourni avec `?host=`.                                                                                                                                                                                                                                                                                                                                                                       |
| port      | Non    | Le port sur lequel votre serveur Vikunja écoute, s'il ne s'agit pas du port habituel. Il peut aussi être fourni avec `?port=`.                                                                                                                                                                                                                                                                                                                                                                                        |
| project   | \*Non  | Un projet dans lequel créer une nouvelle tâche, par son nom ou son identifiant, avec un `#` devant (`#Home` ou `#5`). Le `#` est facultatif pour un nom.                                                                                                                                                                                                                                                                                                                                                              |
| task      | \*Non  | L'identifiant d'une tâche existante à mettre à jour, écrit comme un nombre seul (`42`). Voir `update` pour ce qui arrive à la tâche.                                                                                                                                                                                                                                                                                                                                                                                  |
| to        | Non    | D'autres projets et tâches, séparés par une virgule (`?to=%23Home,42`). Cela revient à les ajouter au chemin.                                                                                                                                                                                                                                                                                                                                                                                                         |
| mode      | Non    | `cloud` pour Vikunja Cloud ou `private` pour votre propre serveur. Il est déduit de l'URL, vous en avez donc rarement besoin.                                                                                                                                                                                                                                                                                                                                                                                         |
| update    | Non    | Ce qu'une notification fait à une tâche existante : `comment` (par défaut), `append`, `timestamp` ou `replace`. Voir [Mettre à jour une tâche existante](#mettre-à-jour-une-tâche-existante). La première lettre suffit, comme `update=t`.                                                                                                                                                                                                                                                                            |
| priority  | Non    | La priorité des nouvelles tâches, comme `low` ou `urgent`. Voir [Priorités](#priorités). Sans valeur, elle suit le type de message.                                                                                                                                                                                                                                                                                                                                                                                   |
| due       | Non    | Fixe l'échéance des nouvelles tâches à ce délai à partir de maintenant, par exemple `30m`, `2h`, `1d` ou `1w`. Un nombre seul est en minutes.                                                                                                                                                                                                                                                                                                                                                                         |
| remind    | Non    | Ajoute un rappel aux nouvelles tâches à ce délai à partir de maintenant, écrit comme pour `due`. Séparez-en plusieurs par une virgule (`30m,1d`). Chacun doit être à au moins `1m`.                                                                                                                                                                                                                                                                                                                                   |
| labels    | Non    | Les étiquettes à ajouter aux nouvelles tâches, par leur nom, séparées par une virgule. Une étiquette qui n'existe pas encore est créée.                                                                                                                                                                                                                                                                                                                                                                               |
| assignees | Non    | Les utilisateurs à qui attribuer les nouvelles tâches, par nom d'utilisateur, nom complet ou adresse courriel, séparés par une virgule. Les majuscules et minuscules n'ont pas d'importance (sauf dans une adresse courriel, que Vikunja ne confirme que si elle est écrite exactement comme dans le compte) et un `@` devant est facultatif. Un nombre que personne n'utilise comme nom sert d'identifiant d'utilisateur. Chaque utilisateur doit pouvoir voir le projet. Il peut aussi être fourni avec `?assign=`. |
| color     | Non    | Colore les nouvelles tâches selon le type de message. La valeur par défaut est `yes`.                                                                                                                                                                                                                                                                                                                                                                                                                                 |

\*Au moins un `project` ou une `task` doit être fourni. Séparez-en plusieurs par un `/`, comme `/#Home/42/#5`. Un `host` est nécessaire pour votre propre serveur.

Les noms de projets et d'étiquettes, ainsi que la liste des personnes qui peuvent voir chaque projet, sont recherchés une seule fois puis mémorisés pendant 6 heures, de sorte que les notifications suivantes y vont directement. Si un utilisateur à attribuer est introuvable, cette liste est récupérée à nouveau à la notification suivante, de sorte qu'une personne qui vient de recevoir l'accès est prise en compte tout de suite.

Si le jeton n'a pas le droit de rechercher quelque chose (par exemple, **Projects: Read All** n'est pas coché), Apprise le mémorise pendant 6 heures et ne redemande pas avant. Ce n'est signalé que dans la sortie de débogage (`-vvv`). En attendant :

- Un projet fourni par son identifiant, comme `#5`, fonctionne toujours. Un projet fourni par son nom est introuvable et ne reçoit donc pas la notification.
- Les étiquettes et les utilisateurs qui ne peuvent pas être recherchés sont omis de la nouvelle tâche. Un utilisateur fourni par son numéro est quand même transmis, et Vikunja l'accepte ou le refuse.

Si une tâche n'existe pas, ou si un projet ou un utilisateur à attribuer est introuvable, la notification échoue pour ce projet ou cette tâche. Les autres la reçoivent quand même.

Les rappels sont envoyés par Vikunja lui-même, selon ce que vous avez activé dans **Paramètres** > **Général**, comme les rappels par courriel.

Les pièces jointes sont téléversées sur chaque tâche, qu'elle soit nouvelle ou existante.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Priorités

| priority               | Vikunja affiche | Utilisée par défaut pour |
| ---------------------- | --------------- | ------------------------ |
| `low` ou `1`           | Low             | info, success            |
| `medium` ou `2`        | Medium          |                          |
| `high` ou `3`          | High            | warning                  |
| `urgent` ou `4`        | Urgent          | failure                  |
| `do now`, `now` ou `5` | DO NOW          |                          |

## Échéances et rappels

`due` et `remind` sont comptés à partir du moment où la notification est envoyée. Écrivez un nombre suivi d'une unité : `s` (secondes), `m` (minutes), `h` (heures), `d` (jours) ou `w` (semaines). Il n'y a pas d'unité pour les mois ou les années ; utilisez plutôt des jours ou des semaines. Le nombre peut aller jusqu'à `9999`.

| Quand                  | Écrire                |
| ---------------------- | --------------------- |
| Dans 30 minutes        | `30m` (ou juste `30`) |
| Dans 2 heures          | `2h`                  |
| Demain à la même heure | `1d`                  |
| La semaine prochaine   | `1w` (ou `7d`)        |
| Dans deux semaines     | `2w`                  |
| Le mois prochain       | `30d` (ou `4w`)       |
| L'année prochaine      | `52w` (ou `365d`)     |

Par exemple, une tâche à échéance dans une semaine, avec un rappel demain puis la veille de l'échéance :

```bash
apprise -vv -t "Renouveler le domaine" -b "Le domaine expire bientôt." \
    "vikunjas://tk_abc123/#Home?due=1w&remind=1d,6d"
```

## Mettre à jour une tâche existante

| update             | La tâche `42` reçoit                             |
| ------------------ | ------------------------------------------------ |
| `comment` (défaut) | Un nouveau commentaire                           |
| `append`           | Le message ajouté à la fin de sa description     |
| `timestamp`        | La même chose, avec la date et l'heure au-dessus |
| `replace`          | Le message comme nouveau titre et description    |

Un projet reçoit toujours une nouvelle tâche, quel que soit `update`. `append`, `timestamp` et `replace` demandent aussi **Tasks: Read One** et **Update** sur le jeton.

## Configuration YAML

Chaque partie de l'URL peut aussi être fournie comme sa propre clé :

```yaml
urls:
  - vikunjas://:
      - token: tk_abc123
        host: vikunja.example.com
        to:
          - "#Home Chores"
          - 42
        update: timestamp
        assign: Jane Doe
        due: 1d
```

Omettez `host` pour utiliser Vikunja Cloud.

## Exemples

Créer une tâche dans votre projet `Home Chores` sur Vikunja Cloud pour chaque notification :

```bash
# Remplacez tk_abc123 par votre jeton d'API
apprise -vv -t "Échec de la sauvegarde" -b "La sauvegarde nocturne ne s'est pas terminée." \
    "vikunjas://tk_abc123/#Home%20Chores"
```

Créer une tâche urgente dans le projet d'identifiant `5` sur votre propre serveur, à échéance demain, avec un rappel dans 30 minutes, une étiquette `alerts`, et attribuée à l'utilisateur `jane` :

```bash
apprise -vv -t "Disque presque plein" -b "Il ne reste que 2 % sur /data." \
    "vikunjas://tk_abc123@vikunja.example.com/#5?priority=urgent&due=1d&remind=30m&labels=alerts&assign=jane"
```

Ajouter chaque notification en commentaire sur la tâche `42`, avec une pièce jointe :

```bash
apprise -vv -b "Voici le rapport du jour." \
    --attach=/path/to/report.pdf \
    "vikunjas://tk_abc123@vikunja.example.com/42"
```

Créer une tâche dans les projets `Home` et `Work`, et commenter la tâche `42`, avec une seule notification :

```bash
apprise -vv -t "Panne de courant" -b "L'onduleur fonctionne sur batterie." \
    "vikunjas://tk_abc123@vikunja.example.com/#Home/#Work/42"
```
