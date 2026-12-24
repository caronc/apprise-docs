---
title: "swiftDialog"
description: "Afficher une boîte de dialogue minutée ou une alerte du Centre de notifications sur le Mac qui exécute Apprise."

group: desktop
schemas:
  - swiftdialog: insecure

has_local: true

sample_urls:
  - swiftdialog://
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Installez [swiftDialog](https://github.com/swiftDialog/swiftDialog) sur le Mac où vous exécutez Apprise. Une session de bureau ouverte est nécessaire. Aucun compte de service n'est requis.

```bash
brew install --cask swiftdialog
```

Vérifiez que `/usr/local/bin/dialog --version` affiche la version installée. Pour les alertes du Centre de notifications, autorisez les notifications de swiftDialog dans Réglages Système lorsque cela vous est demandé.

## Syntaxe

- `swiftdialog://`
- `swiftdialog://?mode=dialog`
- `swiftdialog://?mode=dialog&timer=10`

Par défaut, Apprise envoie le message au Centre de notifications et continue sans attendre. Choisissez `mode=dialog` pour afficher plutôt une fenêtre avec une icône selon le type de notification. Apprise attend alors que vous la fermiez ou que la minuterie expire. Les deux cas comptent comme une livraison réussie.

## Détail des Paramètres

| Variable | Requis | Description                                                                                                                                                     |
| -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| mode     | Non    | Utilisez `notification` (par défaut) ou `dialog`.                                                                                                               |
| timer    | Non    | Nombre de secondes avant la fermeture de la boîte de dialogue, de 1 à 45. La valeur par défaut est 15. Utilisé uniquement par les boîtes de dialogue.           |
| rto      | Non    | Secondes supplémentaires pendant lesquelles Apprise attend la fin de swiftDialog, en plus de la minuterie de la boîte de dialogue. La valeur par défaut est 30. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Afficher le résultat d'une sauvegarde pendant 10 secondes au maximum.

```bash
apprise -n success -t "Backup complete" -b "All files were copied." 'swiftdialog://?mode=dialog&timer=10'
```

Envoyer une courte alerte au Centre de notifications.

```bash
apprise -t "Build finished" -b "Tests passed." swiftdialog://
```

## Dépannage

L'URL cible le Mac local. Si Apprise s'exécute sur un autre ordinateur, exécutez [Apprise Server](/services/apprise_api/) sur votre Mac avec une URL `swiftdialog://` enregistrée, puis notifiez-la avec une URL `apprise://`. Si une notification n'apparaît pas, vérifiez les autorisations de notification et les réglages de Concentration sur ce Mac.

:::note
Apprise Server désactive ce service par défaut afin que les appelants ne puissent pas ouvrir de fenêtres ni d'alertes sur le bureau du serveur. Retirez `swiftdialog` de `APPRISE_DENY_SERVICES` pour l'y utiliser.
:::
