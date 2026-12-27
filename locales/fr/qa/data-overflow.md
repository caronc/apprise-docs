---
title: "Débordement de Données"
description: "Utilisez l'option d'URL overflow pour découper un long message en plusieurs notifications, le tronquer, l'envoyer en fichier ou laisser le service appliquer sa propre limite."
sidebar:
  order: 10
---

## Introduction

Apprise envoie normalement le message et le titre en entier. Certains services
limitent leur longueur. Lorsqu'elles sont connues, ces limites figurent sur la
[page du service](../../services/).

Utilisez le paramètre **overflow** pour demander à Apprise de gérer ces limites. Ajoutez-le à votre URL Apprise, par exemple :

- `schema://path/?overflow=attach`
- `schema://path/?overflow=split`
- `schema://path/?overflow=truncate`
- `schema://path/?overflow=upstream`
- `schema://path/?other=options&more=settings&overflow=split`

Choisissez l'une des valeurs suivantes :

| Variable     | Description                                                                                                                                                                 |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **attach**   | Envoie un texte trop long sous forme de fichier. Un texte plus court est envoyé normalement. Voir [Envoyer un Long Texte en Fichier](#envoyer-un-long-texte-en-fichier).    |
| **split**    | Préserve le message complet en le répartissant sur autant de notifications que nécessaire. Chaque partie est adaptée à la limite connue du service et envoyée dans l'ordre. |
| **truncate** | Envoie une seule notification contenant uniquement le début qui respecte la limite du service documentée par le plugin. Le reste est supprimé.                              |
| **upstream** | Transmet le corps complet au service, qui applique sa propre limite. C'est le comportement par défaut de la plupart des services.                                           |

:::caution
Les limites varient selon les services. Cette option aide à les respecter, mais
ne peut pas garantir que chaque service acceptera le message :

- Apprise essaie de couper entre les mots.
- La mise en forme peut changer légèrement lorsque le message est découpé.
- Un service peut encore refuser une partie proche de sa limite stricte.
- `split` peut transformer un contenu volumineux en de nombreuses notifications. Soyez particulièrement prudent avec les SMS et les services mobiles, car chaque message peut être décompté de votre forfait ou facturé. Utilisez `truncate` si perdre la fin est préférable à l'envoi de nombreux messages.

:::

## Envoyer un Long Texte en Fichier

Utilisez `overflow=attach` avec les services qui acceptent les pièces jointes, comme ntfy, Telegram ou le courriel :

```bash
apprise -vv -t "Sauvegarde nocturne" -b "$(cat backup.log)" \
   "ntfy://ntfy.sh/mytopic?overflow=attach"
```

Lorsque le texte est trop long pour le service :

- Le titre est toujours envoyé comme titre.
- Le texte devient un fichier nommé selon la date et l'heure, par exemple `20261225143005-message.txt`. Il se termine par `.txt`, `.html` ou `.md`, selon le format reçu par le service.
- Pour conserver le Markdown tel quel, ajoutez `format=markdown` à l'URL et utilisez `--input-format=markdown`. Un texte sans format déclaré devient un fichier `.txt`.
- Vos propres pièces jointes sont également envoyées.

:::note
Certains services n'acceptent pas les pièces jointes, ou acceptent seulement les images ou les fichiers dans l'un de leurs modes. Le texte ne peut pas y être livré, et Apprise signale donc un échec pour ce service. Utilisez `split` ou `truncate` dans ce cas.
:::
