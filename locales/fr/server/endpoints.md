---
title: Points de Terminaison de l'API
description: "Les points de terminaison de l'API REST d'Apprise : santé, envois sans état ou par configuration, formats de requête, pièces jointes, rappels et métriques."
sidebar:
  order: 4
---

Cette section détaille les points de terminaison disponibles dans l'API REST d'Apprise.

## Vérifications d'État

Vous pouvez effectuer des contrôles d'état ou de santé de la configuration de votre serveur.

| Chemin    | Méthode | Description                                                                                                                 |
| :-------- | :------ | :-------------------------------------------------------------------------------------------------------------------------- |
| `/status` | `GET`   | Renvoie l'état du serveur. Le code de réponse HTTP vaut `200` si tout fonctionne correctement, ou `417` en cas de problème. |

**Exemples de réponse :**

- **Texte** : `OK` (si le service est sain) ou `ATTACH_PERMISSION_ISSUE`, `CONFIG_PERMISSION_ISSUE`.
- **JSON** :

  ```json
  {
    "attach_lock": false,
    "config_lock": false,
    "stateful_enabled": true,
    "stateless_enabled": true,
    "degraded": false,
    "max_attachments": 6,
    "attach_size": 209715200,
    "status": {
      "persistent_storage": true,
      "can_write_config": true,
      "can_write_attach": true,
      "details": ["OK"]
    }
  }
  ```

  `degraded` vaut `true` uniquement lorsque `stateful_enabled` et `stateless_enabled` valent tous deux `false`. Le serveur ne peut accepter de notifications tant qu'un administrateur n'a pas activé au moins un mode.

  `config_lock` dépend de l'appelant authentifié et vaut `false` pour un
  administrateur qui peut contourner le verrou. `stateful_enabled` et
  `stateless_enabled` décrivent les modes globaux du serveur ; ils n'accordent
  pas à l'appelant actuel l'autorisation d'utiliser ces modes.

## Notifications sans État

Envoyez des notifications sans utiliser de stockage persistant.

| Chemin     | Méthode | Description                                                                                                     |
| :--------- | :------ | :-------------------------------------------------------------------------------------------------------------- |
| `/notify/` | `POST`  | Envoie une ou plusieurs notifications aux URL identifiées dans la charge utile ou via `APPRISE_STATELESS_URLS`. |

**Paramètres de charge utile :**

- `urls` : facultatif. Une ou plusieurs URL de destination. S'il est omis, une requête avec un en-tête `X-Apprise-Config-ID` envoie plutôt via cette configuration enregistrée (seulement ses URL sans tag, sauf si un tag est fourni). Sinon, `APPRISE_STATELESS_URLS` est utilisé.
- `body` : corps du message. Obligatoire, sauf si une pièce jointe est envoyée.
- `title` : facultatif. Titre du message.
- `type` : facultatif. Type de message : `info` (par défaut), `success`, `warning`, `failure`.
- `format` : facultatif. Format d'entrée : `text`, `markdown` ou `html`. S'il est complètement omis, la conversion automatique est ignorée, sauf si le serveur définit `APPRISE_DEFAULT_FORMAT`. Une valeur vide ou `null` force aussi le mode pass-through, même avec cette valeur par défaut. Les limites, la gestion du dépassement et l'emballage sûr pour le service s'appliquent toujours.
- `attach` : facultatif. Une ou plusieurs pièces jointes. Voir [Pièces jointes](#pièces-jointes) ci-dessous.

Les deux points de terminaison de notification peuvent diffuser leur progression. Utilisez `?stream=yes` ou `Accept: text/event-stream`; consultez [Diffusion en direct de la progression](/server/usage/#diffusion-en-direct-de-la-progression).

Lorsque l'authentification est activée, un administrateur peut appeler `/notify` directement. Un utilisateur de configuration doit fournir des `urls` explicites, Basic Auth et l'en-tête `X-Apprise-Config-ID` correspondant ; l'accès doit être `user`. Sans `urls`, la forme v2 avec en-tête conserve l'envoi stateful avec la configuration enregistrée.

Avec `Content-Type: application/json`, la charge utile doit être un objet JSON. Les autres racines JSON valides, comme les tableaux, chaînes, nombres, booléens et `null`, sont rejetées avec le code HTTP `400`.

### Formats de Requête

`/notify/` et `/notify/{KEY}` lisent le corps de la requête selon son `Content-Type` :

| Content-Type                        | Lecture du corps                                                       |
| :---------------------------------- | :--------------------------------------------------------------------- |
| `application/json`                  | Un objet JSON contenant les paramètres de charge utile ci-dessus       |
| `application/x-www-form-urlencoded` | Des champs de formulaire portant les mêmes noms                        |
| `multipart/form-data`               | Des champs de formulaire, plus des fichiers téléversés dans `attach`   |
| `text/plain`                        | Le corps complet est le message, envoyé comme texte                    |
| `text/html`                         | Le corps complet est le message, envoyé en HTML                        |
| `text/markdown`                     | Le corps complet est le message, envoyé en Markdown                    |
| Tout autre type, ou aucun           | Lu comme des champs de formulaire, comme dans les versions précédentes |

Un corps en texte brut est décodé avec le `charset` de son `Content-Type` (UTF-8 par défaut). `?format=` remplace le format défini par son `Content-Type`. Le mapping de la charge utile (`?:champ=`) ne s'applique pas à un corps en texte brut.

### En-têtes de Notification

Ces en-têtes fonctionnent avec tous les formats de requête pris en charge sur les deux points de terminaison de notification :

| En-tête              | Définit                                                               | Exemple                |
| :------------------- | :-------------------------------------------------------------------- | :--------------------- |
| `X-Apprise-Title`    | Le titre                                                              | `État du déploiement`  |
| `X-Apprise-Type`     | Le type                                                               | `success`              |
| `X-Apprise-Tag`      | L'expression de tags                                                  | `devops, admin`        |
| `X-Apprise-Template` | Les valeurs de substitution, en paires `nom=valeur` encodées pour URL | `api_key=abc&room=ops` |

Un en-tête n'est utilisé que si la charge utile omet ce champ, et il l'emporte sur la chaîne de requête. Consultez [Priorité des champs](/server/usage/#priorité-des-champs) pour l'ordre complet, et [Exemples](/server/usage/#exemples) pour chaque méthode d'envoi.

## Pièces Jointes

Les points de terminaison `/notify/` et `/notify/{KEY}` acceptent un champ `attach` facultatif. Les formes suivantes peuvent être combinées au sein d'une même requête.

### Envoi de Fichier Binaire

Lors de la soumission de la requête en `multipart/form-data`, incluez directement le fichier dans le champ `attach`. Le nom de fichier fourni par le client est utilisé tel quel.

### URL HTTP/HTTPS

Passez une URL `http://` ou `https://` sous forme de chaîne. Apprise télécharge le fichier au moment de la requête et détermine automatiquement le nom de la pièce jointe.

La résolution du nom de fichier suit cet ordre de priorité :

1. Paramètre de requête `?name=` : ajoutez-le à l'URL pour imposer un nom précis.
2. Nom de fichier extrait du chemin de l'URL : dernier segment du chemin (ex. `photo.jpg` depuis `/images/photo.jpg`).
3. Repli : `attachment.001`, `attachment.002`, ... lorsqu'aucun nom ne peut être déterminé.

```text
# Enregistré sous photo.jpg (pris dans le chemin de l'URL)
https://example.com/images/photo.jpg

# Enregistré sous abc123 (pris dans le chemin de l'URL)
https://example.com/thumbnails/abc123

# Enregistré sous thumbnail.jpg (imposé par ?name=)
https://example.com/thumbnails/abc123?name=thumbnail.jpg
```

Un paramètre `?name=` vide ou composé uniquement d'espaces est traité comme absent : Apprise revient alors au chemin de l'URL.

### Objet JSON

Passez un objet avec une clé `url` et une clé `filename` facultative :

```json
{ "url": "https://example.com/thumbnails/abc123", "filename": "thumbnail.jpg" }
```

Lorsque `filename` est présent dans l'objet JSON, il est prioritaire sur tout le reste, y compris le chemin de l'URL et le paramètre `?name=`.

## Points de Terminaison Persistants avec État

Gérez et utilisez des configurations enregistrées associées à une clé `{KEY}`.

Une `{KEY}` contient des lettres, des chiffres, des tirets et des traits de soulignement, 128 octets au maximum. Les lettres simples (`a-z`) sont recommandées. Celles d'autres langues fonctionnent aussi et occupent de 2 à 4 octets chacune, mais les signes séparés d'accent ou de voyelle, comme en hindi et en thaï, ne sont pas acceptés.

Tous les points de terminaison de cette section sont indisponibles avec `APPRISE_STATEFUL_MODE=disabled`, sauf `/resolve`, qui fonctionne dans tous les modes.

| Chemin             | Méthode  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| :----------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/cfg`             | `GET`    | Liste les ID de configuration enregistrés. Le format JSON dépend de l'activation de l'authentification, comme indiqué ci-dessous.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `/add/{KEY}`       | `POST`   | Enregistre une configuration. Charge utile : `urls`, `config`, `format`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `/del/{KEY}`       | `POST`   | Supprime la configuration et ses rappels. Si l’administrateur effectue la suppression, le compte associé est aussi supprimé. L’utilisateur de la configuration conserve son compte s’il effectue lui-même la suppression. Renvoie `204` sans contenu, même si rien n’a été supprimé.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `/move/{KEY}`      | `POST`   | Déplace une configuration vers un nouvel ID. Charge utile : `to` (obligatoire).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/get/{KEY}`       | `POST`   | Renvoie une configuration. Alias : `/cfg/{KEY}`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `/notify/{KEY}`    | `POST`   | Envoie avec la configuration enregistrée. Accepte les mêmes [formats de requête](#formats-de-requête) et [en-têtes](#en-têtes-de-notification) que `/notify/`, ainsi qu'un objet `template` facultatif (ou des champs de formulaire `template[nom]`) pour les configurations utilisant `${NOM}`. `locked` et `public` exigent un tag précis ; `disabled` est réservé à l'administrateur.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `/resolve/{KEY}`   | `POST`   | Vérifie des URL Apprise sans les contacter. Renvoie chacune complète, avec ses secrets masqués, et découpée en champs, comme montré ci-dessous.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/attach/{KEY}`    | `POST`   | Télécharge l'adresse web d'une pièce jointe (`{"url": ...}`) comme le ferait un envoi, pour la vérifier. Renvoie le fichier en `application/octet-stream`, avec son type dans `X-Apprise-Content-Type` et son nom dans `X-Apprise-Filename`. Un téléchargement échoué renvoie `424` avec `logs` qui en donne la raison, comme un `404`. Les mêmes règles de pièces jointes que `/notify` s'appliquent, et les adresses du réseau local sont refusées sauf si `APPRISE_ATTACH_PREVIEW_INTERNAL=yes`. Une adresse refusée renvoie aussi `reason` (`internal` ou `rules`), le `setting` qu'un administrateur changerait et un lien `help` vers [Adresses de Pièces Jointes Bloquées](/server/deployment/#adresses-de-pièces-jointes-bloquées). Un hôte introuvable renvoie seulement `reason` `unresolved`, car aucun réglage ne permettrait de l'atteindre. Une configuration doit être enregistrée sous `{KEY}`. |
| `/json/urls/{KEY}` | `GET`    | Renvoie les URL et les tags enregistrés. Chaque URL indique ses noms de substitution. Avec `privacy=0`, chaque nom porte sa valeur par défaut (ou `null`). Avec `privacy=1`, les secrets des URL sont masqués et chaque nom vaut `null`. Chaque URL a aussi un `privacy_url`, la même URL avec ses secrets masqués, et, avec `privacy=0`, une empreinte (`fingerprint`) qui change dès que son URL complète ou ses valeurs par défaut changent (`null` avec `privacy=1`). Les valeurs de l'environnement du serveur ne sont jamais renvoyées. Avec `APPRISE_CONFIG_LOCK=yes`, les identifiants de l'administrateur global sont requis et chaque nom de substitution vaut `null`.                                                                                                                                                                                                                                |
| `/status/{KEY}`    | `GET`    | Renvoie l'état après authentification. `config_lock` indique si cet appelant peut consulter le contenu de la configuration.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `/qr/{KEY}`        | `GET`    | Renvoie l'URL `apprise://` ou `apprises://`, sans mot de passe, pour ajouter la configuration à Apprise Mobile.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/auth/{KEY}`      | `GET`    | Ouvre l'éditeur Web ou renvoie le mode, `access` et le nom d'utilisateur en JSON. Le mot de passe n'est jamais renvoyé.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `/auth/{KEY}`      | `POST`   | Définit les identifiants et `access`. L'administrateur modifie l'accès ; l'utilisateur modifie uniquement son mot de passe.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `/auth/{KEY}`      | `DELETE` | Supprime l'authentification sans supprimer la configuration. Les identifiants de l'administrateur global sont requis.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

Ces points de terminaison avec état acceptent aussi `X-Apprise-Config-ID`. Par exemple, envoyez `POST /get/` avec `X-Apprise-Config-ID: mykey`. Cela garde la clé hors de l'URL. Encodez en pourcentage une clé contenant des lettres hors de l'ASCII, comme `caf%C3%A9` pour `café`. `/cfg` n'accepte pas cet en-tête.

Le point de terminaison QR renvoie `url` et `uses_admin_credentials` au format JSON. Il peut inclure un nom d'utilisateur à préremplir, mais jamais un mot de passe enregistré. Utilisez `/qr/@` pour la configuration mémorisée par la connexion Web actuelle, ou `/qr` avec `X-Apprise-Config-ID` depuis un client API. Lorsque l'authentification est activée, les identifiants de l'administrateur ou de la configuration sont requis ; l'accès aux notifications `public` ne rend pas ce point de terminaison public. Les réponses ne peuvent pas être mises en cache.

`GET /cfg` conserve la réponse v1 d'origine lorsque l'authentification est désactivée :

```json
["alerts", "monitoring"]
```

Lorsque l'authentification est activée, utilisez le compte administrateur global. Chaque entrée contient alors le nom d'utilisateur associé :

```json
[
  { "key": "alerts", "user": "alice", "access": "locked" },
  { "key": "monitoring", "user": null, "access": "public" }
]
```

Une valeur `user` vide indique un accès par mot de passe uniquement. La valeur `null` signifie qu'aucun nom d'utilisateur de configuration n'est disponible. Les utilisateurs d'une configuration ne peuvent pas obtenir la liste de tous les ID de configuration enregistrés.

`access` accepte `user`, `locked`, `public` ou `disabled`. L'accès public concerne uniquement les notifications avec état et exige un tag précis. L'accès désactivé conserve le compte mais le réserve à l'administrateur. Seul un administrateur peut envoyer le champ `access`. Les utilisateurs peuvent changer leur mot de passe, mais doivent omettre entièrement `access`. Consultez [Authentification et contrôle d'accès](../deployment/#authentification-et-contrôle-daccès).

`/move/{KEY}` déplace une configuration vers un ID libre. Un utilisateur peut déplacer uniquement sa clé lorsque le verrouillage est désactivé. Un utilisateur avec l'accès `user` peut aussi effacer sa configuration ; ses identifiants restent valides pendant la période de nettoyage configurée afin qu'il puisse enregistrer une configuration de remplacement. Avec `APPRISE_CONFIG_LOCK=yes`, seul un administrateur authentifié peut déplacer ou supprimer des entrées.

Avec `APPRISE_CONFIG_LOCK=yes`, un administrateur authentifié conserve un accès complet aux configurations. Les autres appelants ne peuvent pas ajouter, récupérer, inspecter, lister, déplacer ni supprimer une configuration. Les nouveaux comptes utilisent `locked` par défaut et l'accès `user` enregistré se comporte comme `locked` sans être réécrit. L'accès `public` reste public, car il masque déjà le contenu de la configuration.

`/resolve/{KEY}` reçoit `urls` : une seule chaîne, ou une liste de 100 entrées au plus. Chaque entrée est une URL ou les champs d'une URL. L'envoi de `mailtos://user:secret@example.com?to=a@example.com&smtp=smtp.example.com` renvoie :

```json
{
  "urls": [
    {
      "url": "mailtos://user:secret@example.com/a%40example.com?smtp=smtp.example.com",
      "privacy_url": "mailtos://user:****@example.com/a%40example.com?smtp=smtp.example.com",
      "fields": {
        "schema": "mailtos",
        "user": "user",
        "password": "secret",
        "host": "example.com",
        "targets": ["a@example.com"],
        "verify": true,
        "cto": 15.0,
        "overflow": "upstream",
        "retry": 0,
        "wait": 0.5,
        "optional": false,
        "smtp": "smtp.example.com",
        "mode": "starttls"
      },
      "privacy_fields": {
        "schema": "mailtos",
        "user": "user",
        "password": "****",
        "host": "example.com",
        "targets": ["a@example.com"],
        "verify": true,
        "cto": 15.0,
        "overflow": "upstream",
        "retry": 0,
        "wait": 0.5,
        "optional": false,
        "smtp": "smtp.example.com",
        "mode": "starttls"
      },
      "service": "E-Mail",
      "id": "a130f191",
      "valid": true,
      "missing": []
    }
  ]
}
```

- Les champs portent les noms des jetons et des arguments de [`details()`](/library/inspection/), les mêmes que ceux du [générateur d'URL](/url-builder/). Un alias comme `to` est fusionné dans `targets`, et les options clé/valeur reviennent sous forme de tables (`headers`, `params`, `payload`).
- `url` et `privacy_url` omettent les options qu'Apprise réglerait de toute façon de la même manière, pour ne garder que ce qui change quelque chose. `fields` liste toujours toutes les options.
- Renvoyez `fields` à la place d'une URL pour la reconstituer.
- `missing` nomme les champs obligatoires encore vides, comme `targets` ; la liste est vide quand rien d'obligatoire ne manque. Tout nom présent signifie que l'URL seule ne peut avertir personne, même si elle se charge (`schema://host` sans personne à qui envoyer). Les serveurs dont la version d'Apprise est trop ancienne pour le savoir omettent `missing`.
- Une entrée qui ne peut pas être chargée revient avec `valid` à `false`, une `error`, et seulement son schéma dans `privacy_url`. Quand son service est connu, `fields` et `privacy_fields` contiennent tout de même ce qui a pu être lu, comme `mailto://` sans rien après.
- Elle fonctionne quels que soient les modes avec et sans état. Sur une configuration `public` ou `disabled`, seul l'administrateur peut l'utiliser.

Si l'URL et l'en-tête contiennent une clé, l'en-tête est prioritaire. Les en-têtes invalides sont rejetés. L'interface Web et Apprise Mobile peuvent continuer à utiliser les clés dans l'URL.

## Rappels

Les rappels sont des notifications enregistrées maintenant et envoyées plus tard, une seule fois ou de façon répétée. Ils nécessitent le mode avec état et `APPRISE_REMINDER_ENABLED=yes`. Lorsqu'ils sont disponibles, `/status` renvoie `reminders_enabled`, `scheduler_running` et `reminder_urls_max`. `reminders_enabled` indique si l'appelant peut utiliser les rappels de l'identifiant de configuration demandé (envoyé dans `X-Apprise-Config-ID`) : toujours pour l'administrateur, et pour l'identifiant propre à la configuration seulement tant que son accès est `user`. Sans identifiant de configuration, il vaut `true` pour l'administrateur, ou pour tout le monde lorsque les connexions sont désactivées. `scheduler_running` indique si le planificateur qui les envoie fonctionne. `reminder_urls_max` est le nombre maximal d'`urls` qu'un rappel peut contenir (`0` lorsqu'aucune nouvelle URL ne peut être donnée à un rappel, par exemple quand le mode sans état est désactivé). Lorsque les rappels sont désactivés, ces champs sont absents et ces chemins renvoient `404`.

| Chemin                             | Méthode  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| :--------------------------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/reminders`                       | `GET`    | Liste les rappels de chaque Config ID qui n'est pas `disabled`, chacun avec sa `key`, le plus proche en premier. Les mêmes règles que pour `/cfg` s'appliquent : mode avec état simple, `APPRISE_ADMIN`, et la connexion administrateur lorsque les connexions sont requises. Ajoutez `privacy=yes` pour afficher les `urls` propres à chaque rappel, et les adresses web de ses pièces jointes, avec leurs secrets masqués ; la page web les masque toujours.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `/reminder/{KEY}`                  | `GET`    | Liste les rappels de la configuration. Ajoutez `start` et `end` (horodatages UNIX) pour lister aussi les échéances (`occurrences`) de chaque rappel dans cette période (200 au plus chacun), pour un calendrier. La période peut couvrir au plus 400 jours ; une période plus longue est refusée avec un `400` qui désigne `end`. Un rappel en pause n'en liste aucune, sauf si `disabled=show` est ajouté. Ajoutez `privacy=yes` pour afficher les `urls` propres à chaque rappel, et les adresses web de ses pièces jointes, avec leurs secrets masqués, comme le fait `/json/urls`. Avec `APPRISE_CONFIG_LOCK`, ils sont toujours masqués pour tout autre que l'administrateur. Un rappel avec des `urls` liste aussi leurs `url_ids`, les identifiants que `/json/urls` donne aux mêmes URL ; un nouveau rappel ou une modification peut ainsi désigner, en envoyant `@<id>` dans `urls`, toute URL que les rappels de cette configuration contiennent déjà. Deux URL peuvent avoir le même identifiant, et `@<id>` les désigne toutes, sauf si le rappel ou le petit rappel modifié en contient une : il ne désigne alors que les siennes. `@<ref>`, tiré des `url_refs` listées à côté, n'en désigne qu'une seule, et est refusé dès que cette URL est retirée. Les URL désignées ainsi comptent dans `APPRISE_REMINDER_URLS_MAX` comme les autres. |
| `/reminder/{KEY}`                  | `POST`   | Ajoute un rappel. Contenu : `body` (ou une pièce jointe), ainsi que `when`, `name` (par défaut le titre, ou la première ligne du corps), `title`, `type`, `format`, `tag`, `template`, `urls`, `enabled`, `start`, `until`, `count`, `skip`, `nudges` et `language`. Les champs du message prennent les mêmes noms, alias et valeurs par défaut que `/notify`, et les en-têtes `X-Apprise-*`, puis `?title=`, `?type=`, `?format=` et `?tag=`, complètent ce que le contenu omet. `name` contient au plus 100 caractères, `title` 250, `body` 32768, `tag` 1000 et une entrée `cron` 255 ; `template` au plus 256 valeurs, `count` au plus 1000000, et un rappel enregistré au plus 256 Ko. Répond comme `/add` : le rappel enregistré pour les appels JSON, un court message sinon, avec son identifiant dans `X-Apprise-Reminder-ID`. Un `id` facultatif (32 caractères hexadécimaux en minuscules) choisit l'identifiant du nouveau rappel : un nouvel ajout avec un `id` déjà enregistré répond avec ce rappel, inchangé, si bien qu'une nouvelle tentative après une réponse perdue ne l'ajoute jamais deux fois.                                                                                                                                                                                                                                    |
| `/reminder/{KEY}/{ID}`             | `GET`    | Renvoie un rappel. Ajoutez `privacy=yes` pour afficher ses propres `urls`, et les adresses web de ses pièces jointes, avec leurs secrets masqués. Avec `APPRISE_CONFIG_LOCK`, ils sont toujours masqués pour tout autre que l'administrateur.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `/reminder/{KEY}/{ID}`             | `PUT`    | Remplace les champs d'un rappel ; ceux omis prennent leur valeur par défaut, sauf `nudges`, qui sont conservés.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `/reminder/{KEY}/{ID}`             | `PATCH`  | Modifie uniquement les champs envoyés ; un champ envoyé à `null` reprend sa valeur par défaut. Envoyez `{"enabled": false}` pour mettre un rappel en pause, ou `{"last": null}` pour effacer le résultat de son dernier envoi (le déplacer à une nouvelle heure l'efface aussi). Envoyez le `last` reçu dans la liste au lieu de `null` pour ne l'effacer que s'il est toujours le plus récent ; un résultat plus récent donne une `400` et est conservé.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/reminder/{KEY}/{ID}`             | `DELETE` | Supprime un rappel, ainsi que les rappels uniques qui remplacent certaines de ses occurrences. Répond `204` sans corps, comme `/del`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `/reminder/{KEY}/{ID}/test`        | `POST`   | Envoie le rappel maintenant sans changer sa prochaine échéance, et répond comme `/notify`, avec son journal en texte, HTML ou JSON. Ajoutez `?stream=yes` ou `Accept: text/event-stream` pour suivre le journal de chaque service en direct, comme avec `/notify`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `/reminder/{KEY}/{ID}/skip`        | `POST`   | Ignore une occurrence future d’un rappel récurrent et renvoie le rappel mis à jour. Indiquez `occurrence` en secondes Unix. Vous pouvez répéter la requête sans modifier les autres exclusions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `/reminder/{KEY}/{ID}/diagnostics` | `GET`    | Renvoie un résumé à coller dans un ticket d'assistance lorsqu'un rappel n'a pas été envoyé comme prévu. Les mots de passe sont masqués, et son titre, son corps et le Config ID sont omis. Ajoutez `privacy=yes` pour masquer aussi son nom, son tag et ses URL. Voir [Diagnostics des Rappels](/server/reference/reminder-diagnostics/).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/reminder/{KEY}/preview`          | `GET`    | Liste les prochaines heures d'envoi d'un rappel, en horodatages UNIX. Requête : `at` (avec `every`, `interval`, `months` et `days` pour répéter), `cron` ou `holiday` (avec `country` et `region`), ainsi que `tz`, `isc`, `drift`, `start`, `until`, `count` et `limit` (`5` par défaut, `25` au maximum). S'il n'y a rien à envoyer, elle renvoie `202` avec un `next` vide, ainsi qu'un `warning` et un `field` qui disent pourquoi. Une règle qui se répète plus souvent que l'appelant ne le peut renvoie `400` en nommant `when`, comme le ferait l'enregistrement ; passez `id` lors de la modification d'un rappel, qui peut garder les heures qu'il a déjà. Sans planification, elle liste ce qu'un ajout enregistrerait : un rappel unique à `start`, sinon à la prochaine heure pile à plus de 15 minutes dans `tz` (`01:44` commence à `02:00`, et `01:45` à `03:00`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `/reminder/{KEY}/holidays`         | `GET`    | Sans `country`, liste chaque code de pays avec ses régions. Avec `country` (et `region` en option), liste ses jours fériés sur les 12 prochains mois, ou sur `year`. Chacun a une `date`, le `name` qu'un rappel de jour férié enregistre et un `label` dans la langue de la page. Un `country` ou une `region` inconnus renvoient `400`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `/reminder/{KEY}/limits`           | `GET`    | Renvoie les limites et leur utilisation : `reminders`, `reminders_used`, `attach_size` et `attach_used`. `custom` liste les limites fixées par l'administrateur ; les autres montrent les valeurs par défaut du serveur. Un objet `rules` liste les règles qu'un rappel doit suivre, pour qu'une application puisse le vérifier avant de l'enregistrer : `min_interval` (le plus petit écart en secondes entre deux répétitions permis à l'appelant, `0` sans limite), `drift_min` et `drift_max`, `holiday_last_year`, `timezone` (utilisé quand un rappel n'en précise aucun), `preview_max`, `urls_max` (le nombre maximal d'URL Apprise qu'un rappel peut contenir, `0` lorsqu'aucune nouvelle URL ne peut être donnée à un rappel), `nudges_max` (le nombre maximal de petits rappels qu'un rappel peut contenir), `nudge_min_interval` (le nombre minimal de secondes entre un rappel et ses petits rappels ; un rappel qui se répète plus souvent n'en envoie aucun), ainsi que `nudge_after_max` (le nombre maximal de secondes après son rappel auquel un petit rappel peut être envoyé).                                                                                                                                                                                                                                                        |
| `/reminder/{KEY}/limits`           | `POST`   | Définit `reminders` (le nombre maximal de rappels de cette configuration) et `attach_size` (octets de pièces jointes stockées au total, `0` pour désactiver les pièces jointes, adresses web comprises). `null` rétablit la valeur par défaut. Réservé à l'administrateur. Les limites s'appliquent à tous sauf à l'administrateur : l'utilisateur de la configuration, ou n'importe qui lorsque les connexions sont désactivées.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

```json
{
  "name": "Standup",
  "body": "Time to meet",
  "tag": "team",
  "when": { "tz": "America/Toronto", "cron": "0 0 9 * * Mon-Fri" }
}
```

Seul `body` (ou une pièce jointe) est nécessaire, par exemple `{"body": "Bonjour"}`. Un nouveau rappel sans planification (sans `when`, ou avec un `when` ne contenant que `tz`) est envoyé une fois à `start`, sinon à la prochaine heure pile à plus de 15 minutes : à `01:44`, il est envoyé à `02:00`, et à `01:45`, à `03:00`. Une modification (`PUT` ou `PATCH`) a toujours besoin d'une planification. Tous les autres champs, y compris ceux de `when`, peuvent être omis ou envoyés à `null` pour prendre leur valeur par défaut. Sans `tz`, les heures sont lues dans le `asset: timezone` de la configuration lorsque son YAML en définit un, sinon dans le fuseau horaire du serveur. Une liste vide, comme `"tag": []` ou `"urls": []`, compte comme omise.

Un formulaire (`application/x-www-form-urlencoded`, ou `multipart/form-data` sans champ `reminder`) peut envoyer les champs tels quels au lieu de JSON, par exemple `curl -d body=Bonjour -d "at=2026-12-25 09:00" ...`. La planification prend les mêmes champs que la requête de `/reminder/{KEY}/preview` : `at` (avec `every`, `interval`, `months` et `days`), `cron` (avec `isc`) ou `holiday` (avec `country` et `region`), ainsi que `tz` et `drift`. `urls` et `attach` peuvent être envoyés plusieurs fois, `template[name]` contient une valeur de modèle comme pour `/notify`, `enabled` et `isc` prennent `yes` ou `no` (ou `true`/`false`, `on`/`off`, `1`/`0` ; toute autre valeur renvoie `400`), et un champ vide compte comme omis.

`when` contient un fuseau horaire IANA (`tz`, celui du serveur par défaut) et l'un des éléments suivants :

- `at` : une date et une heure locales, comme `2026-12-25T09:00:00`. Ajoutez `every` pour répéter à partir de cette heure, comme `{"unit": "weeks", "interval": 2, "days": ["Mon", "Wed"]}`. `unit` vaut `seconds`, `minutes`, `hours`, `days`, `weeks`, `months` ou `years`, et `interval` (`1` par défaut) les compte depuis le début. `months` (`1` à `12`) et `days` (`Sun` à `Sat`) limitent les envois ; sans `days`, les semaines se répètent le jour de la semaine de la date de début.
- `cron` : un cron [dateblock](https://github.com/caronc/dateblock) répété qui commence par les secondes. Ajoutez `"isc": true` pour utiliser plutôt une entrée crontab à 5 champs.
- `holiday` : un jour férié, envoyé chaque année où il tombe, comme `{"country": "CA", "region": "ON", "name": "Christmas Day"}`. `region` est facultatif. Prenez le pays, la région et le `name` du jour férié dans `/reminder/{KEY}/holidays`. Seuls l'année et l'heure de `start` sont utilisées, lues dans le fuseau horaire du rappel (un `start` avec un décalage UTC est d'abord converti) : il est envoyé à cette heure (minuit sans `start`), à partir de cette année, et le jour férié fixe le mois et le jour. `start` peut aussi n'être qu'un `hh:mm` ou `hh:mm:ss`, par exemple `"start": "09:00"` ; il est enregistré à la prochaine date du jour férié. Ajoutez `"count": 1` pour ne l'envoyer qu'une fois.

`when` peut aussi contenir `drift` : un nombre de secondes (`-2147483647` à `2147483647`, la plage acceptée par [dateblock](https://github.com/caronc/dateblock)) ajouté à chaque heure calculée par le calendrier. Par exemple, `90` envoie un rappel de 09:00 à 09:01:30, et `-604800` l'envoie une semaine plus tôt.

`start` et `until` sont des dates et heures locales, toutes deux facultatives. Rien n'est envoyé après `until`. `count` y met fin après ce nombre d'envois, en comptant les heures ignorées pour retard et les envois échoués. Une règle `every` sans `at` commence à `start`, ou sinon au début de la minute de son enregistrement. Un `until` antérieur au début est refusé (pour un jour férié, antérieur à l'année du début). Une planification qui ne tombe à aucune date, comme le 30 février, est refusée.

Un rappel qui n'a plus rien à envoyer est tout de même enregistré, avec `next` à `null`. C'est le cas d'un rappel unique dont l'heure est passée et d'un rappel répété sans aucune heure avant son `until`. La réponse est `202` au lieu de `200`, avec un `warning` qui dit pourquoi et le `field` en cause. Un rappel unique dont l'heure est passée est marqué comme ignoré. Ses petits rappels encore à venir sont envoyés.

```json
{
  "reminder": { "id": "...", "next": null },
  "warning": "Cette heure est déjà passée, le rappel ne sera donc pas envoyé.",
  "field": "when"
}
```

Les dates et heures s'écrivent `YYYY-MM-DD` suivies d'un `hh`, `hh:mm` ou `hh:mm:ss` facultatif, séparés par une espace ou un `T`. Une heure absente vaut minuit. Lors du passage à l'heure d'été, une heure sautée (comme 02:30) est envoyée à 03:30 ; lors du retour à l'heure d'hiver, une heure qui revient deux fois n'est envoyée qu'une fois. Un rappel répété par secondes, minutes ou heures (ou un `cron` avec `*` pour l'heure) suit plutôt le temps réel. Elles sont renvoyées sous la forme `YYYY-MM-DDThh:mm:ss`.

Seul l'administrateur peut répéter un rappel plus souvent que toutes les `APPRISE_REMINDER_USER_MIN_INTERVAL` secondes. Les autres peuvent toutefois modifier un rappel que l'administrateur a réglé plus fréquent, tant qu'il ne se répète pas plus souvent qu'avant.

Pour ignorer le prochain envoi, copiez la valeur future de `next` dans `occurrence`. Par exemple, si `next` vaut `1893488400`, envoyez ce corps JSON à `POST /reminder/{KEY}/{ID}/skip`.

```json
{ "occurrence": 1893488400 }
```

Modifier directement le champ `skip` remplace toute la liste des envois à ignorer. Apprise retire les dates passées et conserve jusqu’à 200 dates futures.

Pour déplacer un seul envoi, créez un rappel ponctuel avec `series` (l’`id` du rappel récurrent) et `occurrence` (l’horodatage initial). Apprise ignore l’envoi initial. Ces remplacements ne comptent pas dans la limite de 200 dates.

`attach` (ou `attachment` ou `attachments`) accepte les mêmes pièces jointes que `/notify`. Les adresses web sont vérifiées à l'enregistrement et téléchargées à chaque envoi du rappel. Pour envoyer des fichiers, utilisez `multipart/form-data` avec le rappel en JSON dans un champ `reminder`, ou en champs de formulaire, et les fichiers dans `attach`. Les fichiers stockés apparaissent sous la forme `{"file", "filename", "size"}` ; renvoyez `{"file": "<nom>"}` pour en garder un lors d'une modification, ou pour réutiliser celui d'un autre rappel de la configuration, par exemple en le copiant. Les fichiers envoyés comptent dans la limite `attach_size` de la configuration, et un fichier utilisé par plusieurs rappels ne compte qu'une fois. Les fichiers qu'aucun rappel n'utilise sont supprimés par `prune` après une heure.

Un rappel est envoyé comme avec `/notify` et `/notify/{KEY}` :

- `tag` envoie aux URL de la configuration qu'il choisit ; sans `tag` ni `urls`, il envoie aux URL de la configuration sans étiquette.
- `urls` (une seule chaîne ou une liste d'URL Apprise) envoie à ces URL. Sans aucune clé `tag`, il n'est envoyé qu'à elles, comme avec `/notify`.
- `tag` avec `urls` envoie aux deux. Un `tag` à `null` ou `[]` à côté de `urls` ajoute les URL de la configuration sans étiquette, et est enregistré comme `""`.

Chaque URL doit être une URL que le serveur peut charger, et un rappel peut en contenir jusqu'à `APPRISE_REMINDER_URLS_MAX` ; à `0`, on ne peut pas en ajouter aux rappels et celles qu'ils contiennent déjà ne reçoivent rien. Les nouvelles sont refusées lorsque `APPRISE_STATELESS_MODE=disabled`. Les URL qu'un rappel contient déjà sont conservées et reçoivent toujours les envois. Un rappel qui n'atteindrait aucun service est refusé. Un rappel envoyé uniquement à ses propres `urls` n'a besoin d'aucune configuration enregistrée.

Un rappel enregistré comporte aussi `id`, `owner`, `runs`, `next` (un horodatage UNIX, ou `null` lorsqu'il ne reste rien à envoyer), `last`, `created` et `updated`. `last.at` indique quand son envoi s'est terminé, ou quand le scheduler l'a ignoré ou suspendu, et `last.due` quand il était prévu. `last.reason` vaut `late` lorsque le rappel avait plus de `APPRISE_REMINDER_GRACE` secondes de retard, ou `idle` lorsque la configuration n'a pas été utilisée pendant `APPRISE_REMINDER_IDLE_DAYS` jours. Dans ce cas, les services de la configuration reçoivent un avis unique. Un envoi qui n'a pas pu être fait donne `urls` (il n'envoie qu'à ses propres URL, que `APPRISE_REMINDER_URLS_MAX` n'autorise plus), `config` (sa configuration est introuvable), `attach` (ses pièces jointes n'ont pas pu être utilisées) ou `error` (Apprise n'a pas pu l'envoyer du tout). Un envoi refusé par certains services n'a pas de `reason` ; le journal du serveur indique lesquels.

- L'administrateur peut lister, ajouter, modifier, tester et supprimer des rappels quel que soit l'accès de la configuration, sauf `disabled`. L'utilisateur propre à la configuration ne le peut que tant que son accès est `user` ; les utilisateurs `locked` et `public` n'y ont pas accès. Sur une configuration `disabled`, personne ne le peut, pas même l'administrateur. C'est la règle que `/status` indique avec `reminders_enabled`, et l'interface web n'affiche ni onglet, ni champ, ni bouton de rappel lorsqu'elle vaut `false`.
- Les rappels des configurations `user`, `locked` et `public` sont envoyés. Une configuration `disabled` conserve ses rappels tels quels, mais aucun n'est envoyé, attendu ni modifié tant que son accès ne change pas. Ils reprennent ensuite comme après un arrêt du serveur : un rappel en retard de plus de `APPRISE_REMINDER_GRACE` est ignoré, et un rappel répété passe à sa prochaine échéance.
- Supprimer la connexion d'une configuration avec `DELETE /auth/{KEY}` supprime aussi les rappels ajoutés par son utilisateur. Ajoutez `?keep_reminders=yes` pour les confier plutôt à l'administrateur.
- Supprimer une configuration avec `/del/{KEY}` supprime aussi ses rappels.
- Utilisez `@` à la place de `{KEY}` pour prendre la clé dans `X-Apprise-Config-ID`, ou sinon dans la connexion du navigateur, par exemple `DELETE /reminder/@/{ID}`. `/reminder` avec l'en-tête liste et ajoute aussi des rappels.

### Petits Rappels

Un rappel peut contenir jusqu'à 10 `nudges` : de courts messages envoyés avant ou après lui. Chacun n'a besoin que d'un `offset`, le nombre de secondes à partir de l'envoi du rappel (son propre `drift` compris). Un `offset` négatif est avant, un `offset` positif est après :

```bash
# Dix jours avant, quatre heures avant, et le lendemain
curl -X POST -H "Content-Type: application/json" \
  -d '{
    "title": "Vacances",
    "body": "Le vol AC123 part à 9 h.",
    "when": {"at": "2027-03-01 09:00", "tz": "America/Toronto"},
    "nudges": [
      {"offset": -864000},
      {"offset": -14400, "title": "Départ pour l’aéroport", "tag": "famille"},
      {"offset": 86400, "body": "Envoyez les photos à tout le monde."}
    ]
  }' \
  http://localhost:8000/reminder/{KEY}
```

| Champ   | S'il est omis                                                                                                                                                                                                                                                                                |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title` | Le titre du rappel, précédé de l'écart avec celui-ci, par exemple `[Dans 10 jours] Vacances` ou `[Il y a 1 jour] Vacances`. Un `title` qui lui est propre est envoyé tel quel.                                                                                                               |
| `body`  | Le corps du rappel.                                                                                                                                                                                                                                                                          |
| `type`  | `info`, quel que soit le type du rappel.                                                                                                                                                                                                                                                     |
| `tag`   | Le `tag` et les `urls` du rappel, si le petit rappel n'a ni l'un ni l'autre. Avec son propre `tag` ou ses propres `urls`, il n'utilise que ceux-ci. `""` choisit les URL de la configuration sans étiquette. Seul, `null` compte comme omis.                                                 |
| `urls`  | Comme `tag`. Avec `urls` et sans clé `tag`, il n'est envoyé qu'à ces URL ; un `tag` à `null` ou `""` à côté ajoute les URL de la configuration sans étiquette. `@<id>` et `@<ref>` peuvent désigner une URL que contient l'un des rappels de cette configuration ou de leurs petits rappels. |

- Les petits rappels sont déplacés, mis en pause et supprimés avec leur rappel. Pour un rappel répété, chaque envoi a ses propres petits rappels, et une heure ignorée n'en a aucun.
- Un petit rappel dont l'heure est déjà passée est enregistré mais n'est pas envoyé. Ceux qui suivent le dernier envoi partent tout de même une fois que `count` ou `until` a mis fin au rappel.
- Deux petits rappels ne peuvent pas avoir le même `offset`, et `0` est refusé. Pour un rappel répété, un petit rappel convient quand son `offset` est plus court que le temps entre deux envois et qu'il ne rejoint pas un petit rappel de l'envoi suivant, y compris lors des mois courts et des changements d'heure.
- Les petits rappels doivent être à au moins 30 secondes du rappel et les uns des autres. Un rappel qui se répète plus souvent que cela n'envoie aucun petit rappel.
- Un petit rappel peut être envoyé au plus 10 ans après son rappel.
- Un petit rappel qui ne convient pas à la répétition du rappel est enregistré, mais n'est pas envoyé. Il affiche `ignored` à `true` et `next` à `null`, et il est de nouveau envoyé dès que lui-même ou la planification est modifié pour qu'il convienne. Quand deux petits rappels ne peuvent pas convenir ensemble, le plus proche du rappel est envoyé.
- Pour vérifier avant d'enregistrer, envoyez `nudges` (des `offset` séparés par des virgules) à `/reminder/{KEY}/preview`. La réponse liste dans `nudges_ignored` ceux qui ne seraient pas envoyés.
- Les pièces jointes ne sont jamais envoyées avec un petit rappel.
- Le titre est écrit dans la langue du rappel (`language`), un code comme `fr`. Une variante régionale comme `fr-CA` est lue comme sa langue, et une langue que le serveur n'a pas renvoie `400`. Sans `language`, un nouveau rappel utilise l'en-tête `Accept-Language` de la requête, ou l'anglais si aucune de ses langues n'est disponible. Un rappel enregistré garde sa langue jusqu'à ce qu'une autre soit envoyée.
- Un `PUT` ou un `PATCH` sans `nudges` conserve ceux enregistrés ; `null` ou `[]` les retire. Un rappel unique ajouté avec `series` reprend les petits rappels de ce rappel, sauf s'il reçoit les siens.
- Un petit rappel enregistré a aussi ses propres `next` et `last`, ainsi que `url_ids` lorsqu'il contient des `urls`.

## Observabilité

| Chemin     | Méthode | Description                                                                                                                                                                                                 |
| :--------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/details` | `GET`   | Ouvre une page qui construit des URL Apprise pour les services de ce serveur. Envoyez `Accept: application/json` pour récupérer à la place un objet JSON contenant toutes les URL Apprise prises en charge. |
| `/metrics` | `GET`   | Récupère les métriques Prometheus. Les identifiants globaux sont requis lorsque l'authentification est active.                                                                                              |

Les déploiements nginx fournis limitent les appels fréquents à `/status` et `/metrics`. Une requête limitée renvoie `429` avec `Retry-After: 60`.

## Codes de Réponse

Pour la liste complète, y compris les codes propres à l'interface Web et les réponses d'erreur courantes, consultez [Codes de réponse](./reference/response-codes/).
