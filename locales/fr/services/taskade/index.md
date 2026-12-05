---
title: "Notifications Taskade"
description: "Transformez les notifications en nouvelles tâches dans un ou plusieurs projets Taskade, avec le corps du message comme note de la tâche."
sidebar:
  label: "Taskade"

source: https://www.taskade.com

schemas:
  - taskade

body_formats:
  - text

sample_urls:
  - taskade://{token}/{project_id}
  - taskade://{token}/{project_id1}/{project_id2}/{project_idN}
  - taskade://?token={token}&to={project_id}

limits:
  - name: "Titre"
    max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Taskade est un espace de travail natif IA où Taskade Genesis transforme une seule requête en une application hébergée et en ligne, avec des agents IA et des automatisations. Chaque notification devient une nouvelle tâche dans un ou plusieurs projets Taskade.
:::

## Configuration du Compte

1. Connectez-vous à Taskade et ouvrez [Settings > API](https://www.taskade.com/settings/api).
2. Créez un jeton d'accès personnel et copiez-le. Il commence par `tskdp_` et n'est affiché qu'une seule fois. C'est votre `{token}`.
3. Trouvez l'identifiant de chaque projet à notifier. L'API REST de Taskade liste les projets auxquels vous avez accès, avec leurs identifiants :

   ```bash
   curl -H "Authorization: Bearer {token}" \
       https://www.taskade.com/api/v1/me/projects
   ```

La [documentation de l'API Taskade](https://www.taskade.com/api/documentation/v1) décrit les points d'accès utilisés par Apprise.

## Comment une Notification Devient une Tâche

- Le titre devient la tâche, et le corps devient la note de la tâche.
- Un message sans titre utilise la première ligne de son corps comme tâche, et les autres lignes comme note. Un message d'une seule ligne crée une tâche sans note.
- Une note Taskade tient sur une seule ligne de texte, donc les lignes de la note sont jointes par une espace. Les lignes vides sont ignorées.
- Une tâche peut contenir jusqu'à 2000 caractères. Le texte au-delà de cette limite est placé au début de la note, donc rien n'est perdu.
- Chaque projet reçoit une seule tâche. Un projet indiqué deux fois n'en reçoit toujours qu'une.
- Le type du message (info, success, warning ou failure) ne change pas la tâche.

## Syntaxe

La syntaxe valide est la suivante :

- `taskade://{token}/{project_id}`
- `taskade://{token}/{project_id1}/{project_id2}/{project_idN}`
- `taskade://{project_id}?token={token}`
- `taskade://?token={token}&to={project_id}`

## Détail des Paramètres

| Variable   | Requis | Description                                                                                                                               |
| ---------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| token      | Oui    | Votre jeton d'accès personnel Taskade. Il peut aussi être indiqué avec `?token=`.                                                         |
| project_id | Oui    | L'identifiant d'un projet où créer la tâche. Séparez-en plusieurs par un `/`. Un identifiant non valide est ignoré avec un avertissement. |
| to         | Non    | D'autres identifiants de projet, séparés par une virgule. Cela revient à les ajouter au chemin.                                           |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Créer une tâche avec une note dans un projet :

```bash
# Remplacez tskdp_abc123 par votre jeton d'accès personnel
# Remplacez yourProjectId par l'identifiant de votre projet
apprise -vv -t "Backup failed" -b "The nightly backup did not finish." \
    "taskade://tskdp_abc123/yourProjectId"
```

Créer la même tâche dans deux projets :

```bash
apprise -vv -b "Server rebooted" \
    "taskade://tskdp_abc123/projectId1/projectId2"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - taskade://:
      token: tskdp_abc123
      to: projectId1, projectId2
```
