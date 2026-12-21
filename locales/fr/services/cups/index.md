---
title: "Notifications Imprimante CUPS"
description: "Imprimer des notifications sur des imprimantes configurées dans CUPS, sur cet ordinateur ou un serveur d'impression."
sidebar:
  label: "Imprimante CUPS"

source: https://openprinting.github.io/cups/

schemas:
  - cups: insecure
  - cupss

has_attachments: true
has_local: true
has_selfhosted: true

keywords: "Common UNIX Printing System"

body_formats:
  - text

sample_urls:
  - cups://{printer}
  - cups://{host}/{printer}
  - cupss://{user}:{password}@{host}:{port}/{printer}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

CUPS est le système d'impression de Linux, de macOS et des BSD. Apprise imprime sur toute imprimante déjà connue de CUPS, à l'aide de son nom. Pour lister les imprimantes configurées sur un ordinateur, lancez :

```bash
lpstat -p
```

Chaque notification est envoyée sous forme de texte, et CUPS la met en page pour l'imprimante, avec son format de papier et des polices pour de nombreuses langues. Les messages longs continuent sur d'autres pages. Les pièces jointes, comme un PDF ou une photo, sont imprimées telles quelles, chacune dans sa propre tâche d'impression.

### Mode Local

Le mode local imprime sur les imprimantes configurées sur le même ordinateur qu'Apprise, par exemple `cups://HL-L8360CDW`. Apprise communique directement avec CUPS, comme le fait la commande `lp`, donc aucun port ni identifiant n'est nécessaire.

### Mode Distant

Le mode distant imprime sur les imprimantes partagées par un serveur CUPS ailleurs sur votre réseau, par exemple `cups://printserver.lan/HL-L8360CDW`. Le serveur doit partager ses imprimantes avec les autres ordinateurs. Sur le serveur, lancez `cupsctl --share-printers`.

### Choix du Mode

Apprise utilise le mode distant lorsque l'URL contient l'un des éléments suivants, et le mode local sinon :

- un nom de serveur contenant un point, une adresse IP, ou `localhost`
- un port, un nom d'utilisateur ou un mot de passe
- le schéma `cupss://`

Utilisez `?mode=local` ou `?mode=remote` pour le choisir vous-même, par exemple pour un nom de serveur sans point (`cups://printserver/office?mode=remote`).

:::note
Apprise Server désactive ce service par défaut afin que les appelants ne puissent pas imprimer sur votre réseau. Retirez `cups` de `APPRISE_DENY_SERVICES` pour l'y utiliser.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `cups://{printer}`
- `cups://{printer1}/{printer2}/{printerN}`
- `cups://{host}/{printer}`
- `cups://{host}:{port}/{printer}`
- `cups://{user}@{host}/{printer}`
- `cups://{user}:{password}@{host}:{port}/{printer1}/{printer2}/{printerN}`
- `cupss://{host}/{printer}`
- `cupss://{host}:{port}/{printer}`
- `cupss://{user}@{host}/{printer}`
- `cupss://{user}:{password}@{host}:{port}/{printer1}/{printer2}/{printerN}`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                  |
| -------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| printer  | Oui    | Le nom de l'imprimante, tel que `lpstat -p` l'affiche. Indiquez-en plusieurs pour imprimer sur chacune d'elles.                              |
| host     | Non    | L'adresse IP ou le nom d'hôte du serveur CUPS. Laissez-le vide pour imprimer sur cet ordinateur.                                             |
| port     | Non    | Le port sur lequel le serveur CUPS écoute. La valeur par défaut est **631** pour **cups://** comme pour **cupss://**.                        |
| user     | Non    | Le nom d'utilisateur, si le serveur CUPS demande une connexion. Il apparaît aussi comme propriétaire de la tâche d'impression.               |
| password | Non    | Le mot de passe, si le serveur CUPS demande une connexion.                                                                                   |
| mode     | Non    | Indiquez `local` pour imprimer sur cet ordinateur, ou `remote` pour imprimer par un serveur CUPS. Il est déduit de l'URL lorsqu'il est omis. |
| to       | Non    | Une autre façon d'indiquer les noms d'imprimantes, séparés par des virgules.                                                                 |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Imprimer une notification sur une imprimante configurée sur cet ordinateur :

```bash
apprise -vv -t "Sauvegarde terminée" -b "La sauvegarde de nuit est terminée." \
   cups://HL-L8360CDW
```

Imprimer sur deux imprimantes à la fois :

```bash
apprise -vv -b "La salle des serveurs est trop chaude." \
   cups://Office/Upstairs
```

Imprimer un PDF sur une imprimante partagée par un serveur CUPS :

```bash
apprise -vv -b "Votre facture est jointe." --attach=facture.pdf \
   cups://printserver.lan/HL-L8360CDW
```

Imprimer par un serveur CUPS qui demande une connexion, par une connexion chiffrée :

```bash
apprise -vv -b "L'espace disque est faible." \
   "cupss://alice:secret@printserver.lan/HL-L8360CDW?verify=no"
```
