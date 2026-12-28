---
title: "Notifications SupaBird"
description: "Enregistrez vos notifications comme brouillons de publications sociales dans SupaBird, ou programmez-les dans votre prochain créneau libre."
sidebar:
  label: "SupaBird"

source: https://supabird.io

group: social

schemas:
  - supabird

has_attachments: true

body_formats:
  - text

sample_urls:
  - supabird://{apikey}
  - supabird://{apikey}/{social_set}
  - supabird://{apikey}/{social_set1}/{social_set2}

limits:
  max_chars: 25000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[SupaBird](https://supabird.io) est un planificateur de publications pour les réseaux sociaux. Apprise enregistre chaque notification comme **brouillon** dans votre compte SupaBird, afin que vous puissiez la relire et la modifier avant qu'elle ne soit diffusée. Rien n'est publié.

C'est utile pour ce que vous pourriez vouloir annoncer, comme une nouvelle version, un nouvel article de blogue ou une étape importante.

:::note
SupaBird est une application **payante** avec un essai gratuit ; il n'y a pas de forfait gratuit.
:::

## Configuration du Compte

1. Connectez-vous à [SupaBird](https://x.supabird.io).
1. Ouvrez **Profile → API & Apps** et créez une clé API. La clé commence par `sb_live_` et n'est affichée qu'une seule fois. C'est votre `{apikey}`.

:::caution
Toute personne qui possède votre clé API peut publier en votre nom. Gardez-la privée. Vous pouvez la révoquer dans **Profile → API & Apps**.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `supabird://{apikey}`
- `supabird://{apikey}/{social_set}`
- `supabird://{apikey}/{social_set1}/{social_set2}/{social_setN}`
- `supabird://{apikey}?networks={network1},{network2}`
- `supabird://{apikey}?schedule=next_slot`

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                                                                                                                                                         |
| ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Oui         | Votre clé API SupaBird. Elle peut aussi être fournie avec `?key=` ou `?apikey=`.                                                                                                                                                                                    |
| social_set | Non         | L'ensemble social (la marque) à utiliser : son nom, son identifiant ou l'un de ses comptes. Chaque ensemble nommé reçoit sa propre copie. Ils peuvent aussi être fournis avec `?to=` ou `?set=`, séparés par des virgules. Écrivez les espaces sous la forme `%20`. |
| networks   | Non         | Liste séparée par des virgules des destinations de la publication : `x`, `linkedin`, `threads`, `bluesky`, `instagram`, `tiktok`, `facebook` (Pages) ou `all`. SupaBird utilise uniquement X lorsqu'aucune n'est indiquée.                                          |
| schedule   | Non         | `off` (par défaut) enregistre un brouillon. `next_slot` programme la notification dans votre prochain créneau libre, et SupaBird **la publie automatiquement** à ce moment-là.                                                                                      |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Ensembles Sociaux

La plupart des comptes ont un seul ensemble social, et vous n'avez pas besoin de le nommer. SupaBird ignore le nom dans ce cas.

Si votre compte en a plusieurs, un brouillon est enregistré dans votre ensemble par défaut, sauf si vous en nommez un. La programmation exige d'en nommer un ; sans cela, SupaBird refuse la demande.

## Programmation

Apprise ne programme une publication que si votre URL contient `?schedule=next_slot`. Il n'existe aucune option pour publier immédiatement.

Chaque notification occupe un créneau, alors évitez cette option pour les alertes qui se répètent souvent. Des créneaux de publication doivent être configurés dans SupaBird, dont un libre dans les 8 prochains jours ; sinon, la notification est signalée comme échouée.

TikTok ne peut être utilisé qu'avec les brouillons, car programmer une publication TikTok demande des choix que SupaBird vous laisse faire vous-même.

## Pièces Jointes

Des images et des vidéos peuvent être jointes, jusqu'à 20 par notification. Instagram et TikTok en exigent au moins une. Chaque réseau a ses propres règles sur ce qu'il accepte, et Apprise consigne un avertissement pour ceux qui ne peuvent pas prendre vos fichiers.

## Limites

- Une notification peut contenir jusqu'à 25 000 caractères. Apprise place le titre au-dessus du corps, car SupaBird n'a pas de champ distinct pour le titre. Chaque réseau a ses propres limites, plus courtes : un brouillon est tout de même enregistré, et Apprise consigne un avertissement si SupaBird en renvoie un. Lors de la programmation, une publication que X ne peut pas accepter est refusée.
- SupaBird autorise 60 requêtes par minute et par clé API, dont 20 écritures au maximum. Apprise se limite à une notification toutes les 3 secondes par URL. Si SupaBird répond `429` et demande d'attendre 30 secondes ou moins, Apprise attend et réessaie une fois.

Si la connexion est interrompue pendant l'envoi, vérifiez vos brouillons avant de renvoyer la notification, car SupaBird l'a peut-être déjà reçue.

## Exemples

Enregistrer une notification comme brouillon :

```bash
# Remplacez sb_live_your_api_key par votre clé API
apprise -vv -t "La version 2.0 est sortie" -b "Mode sombre et exportations plus rapides." \
    "supabird://sb_live_your_api_key"
```

Enregistrer un brouillon pour X et LinkedIn dans l'ensemble social nommé « My Brand » :

```bash
apprise -vv -b "Nous venons de dépasser 1 000 utilisateurs." \
    "supabird://sb_live_your_api_key/My%20Brand?networks=x,linkedin"
```

Enregistrer un brouillon avec une image :

```bash
apprise -vv -b "Notre nouveau tableau de bord." --attach=dashboard.png \
    "supabird://sb_live_your_api_key?networks=x,instagram"
```

Programmer dans votre prochain créneau libre (la notification sera publiée) :

```bash
apprise -vv -b "Un nouvel article est sur le blogue." \
    "supabird://sb_live_your_api_key?schedule=next_slot"
```

Utiliser un fichier de configuration YAML :

```yaml
urls:
  - supabird://sb_live_your_api_key:
      tag: social
```
