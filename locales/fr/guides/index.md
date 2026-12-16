---
title: Guides
description: Guides pratiques et orientes usage pour integrer et utiliser Apprise dans des environnements reels.
sidebar:
  label: Introduction
  order: 1
---

Les guides proposent une **documentation pratique, orientee scenarios**, pour utiliser Apprise dans des systemes reels.

Si vous cherchez des references, des API ou la syntaxe de configuration, consultez plutot les sections [Bibliotheque](../library/), [CLI](../cli/) ou [API](../server/).

## Guides

- **[Utiliser Apprise avec Home Assistant](./hassio/)** : apprenez a integrer Apprise avec Home Assistant afin de diffuser des notifications sur plusieurs services a l'aide d'une configuration unique et coherente.

- **[Utiliser Apprise avec Fail2Ban](./fail2ban/)** : faites evoluer votre instance Fail2Ban pour envoyer des notifications vers un ou plusieurs des <!-- SERVICES:COUNT --> services pris en charge par Apprise.

- **[Transformer le Courrier Système en Notifications](./system-mail/)** : envoyez le courrier que votre serveur Linux écrit à `root` (sortie de cron, rapports de mises à jour, alertes disque et RAID) vers l'un des <!-- SERVICES:COUNT --> services pris en charge.

## Développer Cette Section

La section Guides s'etoffera avec le temps pour couvrir davantage de plateformes et de cas d'usage, comme :

- pipelines CI/CD
- orchestration de conteneurs
- systemes de supervision et d'alerte
- hubs de notification auto-heberges

### Contribuer

Si vous avez une integration ou un flux de travail reel dont d'autres pourraient beneficier, vos contributions sont les bienvenues !

Consultez notre [section de contribution a la documentation Apprise](../contributing/documentation/).
