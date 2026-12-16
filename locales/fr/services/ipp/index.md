---
title: "Notifications Imprimante IPP"
description: "Imprimer des notifications et des pièces jointes (PDF, photos) sur une imprimante réseau via IPP, dont les imprimantes AirPrint, Mopria ou un serveur CUPS."
sidebar:
  label: "Imprimante IPP"

source: https://www.pwg.org/ipp/

schemas:
  - ipp: insecure
  - ipps

has_attachments: true
has_selfhosted: true

keywords: "Internet Printing Protocol, AirPrint, Mopria"

body_formats:
  - text

sample_urls:
  - ipp://{host}
  - ipps://{host}:{port}
  - ipps://{user}:{password}@{host}/{fullpath}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Presque toutes les imprimantes réseau de la dernière décennie parlent IPP (Internet Printing Protocol), y compris celles compatibles AirPrint, Mopria ou IPP Everywhere. Aucun compte ni pilote n'est nécessaire.

1. Trouvez l'adresse de votre imprimante. La plupart des imprimantes affichent leur adresse IP sur leur écran ou sur une page d'état réseau imprimée.
2. Utilisez cette adresse dans votre URL Apprise, par exemple `ipp://192.168.1.50`.

Chaque notification est imprimée sous forme d'une simple page de texte. Les messages longs continuent sur d'autres pages. Les pièces jointes, comme un PDF ou une photo, sont imprimées telles quelles, chacune dans sa propre tâche d'impression. La plupart des imprimantes acceptent les fichiers PDF et JPEG.

La page imprimée couvre les langues d'Europe occidentale, et quelques imprimantes d'entrée de gamme n'acceptent que des images plutôt que du PDF. Pour imprimer d'autres langues, ou sur l'une de ces imprimantes, ajoutez l'imprimante à CUPS sur un ordinateur et utilisez plutôt [`cups://`](/services/cups/).

:::tip
Les imprimantes utilisent souvent un certificat auto-signé. Ajoutez `?verify=no` lorsque vous utilisez `ipps://` avec l'une d'elles.
:::

:::note
Apprise Server désactive ce service par défaut afin que les appelants ne puissent pas imprimer sur votre réseau. Retirez `ipp` de `APPRISE_DENY_SERVICES` pour l'y utiliser.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `ipp://{host}`
- `ipp://{host}:{port}`
- `ipp://{host}/{fullpath}`
- `ipp://{host}:{port}/{fullpath}`
- `ipp://{user}@{host}/{fullpath}`
- `ipp://{user}:{password}@{host}:{port}/{fullpath}`
- `ipps://{host}`
- `ipps://{host}:{port}`
- `ipps://{host}/{fullpath}`
- `ipps://{host}:{port}/{fullpath}`
- `ipps://{user}@{host}/{fullpath}`
- `ipps://{user}:{password}@{host}:{port}/{fullpath}`

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                                                            |
| -------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| host     | Oui    | L'adresse IP ou le nom d'hôte de votre imprimante ou de votre serveur d'impression.                                                                                                                    |
| port     | Non    | Le port sur lequel l'imprimante écoute. La valeur par défaut est **631** pour **ipp://** comme pour **ipps://**.                                                                                       |
| fullpath | Non    | Le chemin de l'imprimante. La valeur par défaut est `/ipp/print`, utilisé par les imprimantes AirPrint et IPP Everywhere. Un serveur d'impression CUPS place chaque imprimante sous `/printers/{nom}`. |
| user     | Non    | Le nom d'utilisateur, si votre imprimante ou votre serveur d'impression demande une connexion. Il apparaît aussi comme propriétaire de la tâche d'impression.                                          |
| password | Non    | Le mot de passe, si votre imprimante ou votre serveur d'impression demande une connexion.                                                                                                              |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Imprimer une notification sur l'imprimante à l'adresse `192.168.1.50` :

```bash
apprise -vv -t "Sauvegarde terminée" -b "La sauvegarde de nuit est terminée." \
   ipp://192.168.1.50
```

Imprimer par une connexion chiffrée sur une imprimante avec un certificat auto-signé :

```bash
apprise -vv -t "Sauvegarde terminée" -b "La sauvegarde de nuit est terminée." \
   "ipps://192.168.1.50/?verify=no"
```

Imprimer un PDF avec le message :

```bash
apprise -vv -b "Votre facture est jointe." --attach=facture.pdf \
   ipp://printer.local
```

Imprimer sur une imprimante partagée par un serveur d'impression CUPS :

```bash
apprise -vv -b "L'espace disque est faible." \
   ipp://cups.local/printers/office
```
