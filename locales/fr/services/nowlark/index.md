---
title: "Notifications Nowlark"
description: "Envoyer des notifications push sur votre iPhone, iPad et Apple Watch."
sidebar:
  label: "Nowlark"

source: https://nowlark.com

schemas:
  - nowlark

sample_urls:
  - nowlark://{apikey}
  - nowlark://{apikey}/{source}
  - nowlark://{apikey}/{source}?priority=high
  - nowlark://{apikey}/{source}?url=https://example.com/run/42

limits:
  - name: "Titre"
    max_chars: 1024
  - name: "Corps"
    max_chars: 10000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Nowlark envoie des notifications push à l'application Nowlark sur iPhone, iPad et Apple Watch :

1. Installez Nowlark depuis l'App Store et ouvrez l'application.
2. Allez dans **Settings › Connect an App › Create Your Key**.
3. Copiez la clé. Elle commence par `nlk_` et n'est affichée qu'une seule fois.

Votre URL Apprise est alors `nowlark://nlk_votrecle`.

## Syntaxe

La syntaxe valide est la suivante :

- `nowlark://{apikey}`
- `nowlark://{apikey}/{source}`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                                                                                                           |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Oui    | Votre clé Nowlark, qui commence par `nlk_`.                                                                                                                                                                                                                                           |
| source   | Non    | Le nom de l'expéditeur, affiché sur chaque notification et listé sous **Sources** dans l'application, où chaque source peut être mise en sourdine ou limitée séparément. Utilisez-en une par script ou par tâche, par exemple `Nightly backup`. La valeur par défaut est **Apprise**. |
| priority | Non    | Peut être **low**, **moderate**, **normal**, **high** ou **emergency** (ou **-2** à **2**). **high** passe outre le mode Concentration (Focus). **emergency** se répète en plus jusqu'à ce que la notification soit ouverte. La valeur par défaut est **normal**.                     |
| url      | Non    | Le lien ouvert lorsque l'on touche la notification : une page web, ou le lien d'une autre application comme `slack://` ou `mailto:`. Jusqu'à 512 caractères.                                                                                                                          |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification :

```bash
# En supposant que notre {apikey} est nlk_ab12cd34ef56gh78ij90kl12
apprise -vv -t "Sauvegarde terminée" -b "Les 3 volumes ont été copiés" \
   "nowlark://nlk_ab12cd34ef56gh78ij90kl12/Nightly%20backup"
```

Envoyer une alerte qui passe outre le mode Concentration et ouvre le journal de l'exécution lorsqu'on la touche :

```bash
apprise -vv -t "Sauvegarde échouée" -b "Disque plein sur nas-1" \
   "nowlark://nlk_ab12cd34ef56gh78ij90kl12/Nightly%20backup?priority=high&url=https://example.com/run/42"
```
