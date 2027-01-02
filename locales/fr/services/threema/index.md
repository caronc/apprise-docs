---
title: "Notifications Threema Gateway"
description: "Envoyer des messages Threema Gateway à des utilisateurs Threema par identifiant, e-mail ou numéro de téléphone, avec chiffrement de bout en bout en option."
sidebar:
  label: "Threema Gateway"

source: https://gateway.threema.ch/

schemas:
  - threema

has_chat: true

sample_urls:
  - threema://{gateway_id}@{secret}/{user}
  - threema://{gateway_id}@{secret}/{email}
  - threema://{gateway_id}@{secret}/{phone}
  - threema://{gateway_id}@{secret}/{privkey}/{user}

limits:
  max_chars: 3500
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Configuration du Compte

Vous devez d'abord configurer un compte [Threema Gateway](https://gateway.threema.ch/), ce qui vous permettra de demander et d'utiliser un ou plusieurs identifiants Gateway de 8 caractères, chacun commençant par un astérisque (`*`), par exemple `*THREEMA`.

- Créez votre compte Threema Gateway sur [https://gateway.threema.ch/](https://gateway.threema.ch/), puis confirmez votre adresse e-mail.
- Pour les crédits :
  - contactez l'assistance Threema Gateway par e-mail (support-gateway chez threema.ch) pour obtenir des crédits de test ;
  - OU achetez-les après vous être connecté à votre compte Gateway.

Demandez ensuite un identifiant Gateway pour le mode que vous voulez utiliser. Un identifiant ne fonctionne qu'avec le mode pour lequel il a été demandé.

### Mode de Base

Threema chiffre vos messages sur ses serveurs, vous n'avez donc aucune clé à gérer. Vous pouvez écrire à des identifiants Threema, des numéros de téléphone et des adresses e-mail.

[Demandez](https://gateway.threema.ch/en/id-request?type=simple) votre identifiant Simple Gateway. Après une brève vérification, Threema créera votre identifiant et vous trouverez le secret associé sur la page de présentation des identifiants. Cela prend en général un ou deux jours ouvrables au maximum.

### Mode Chiffré de Bout en Bout

Vos messages sont chiffrés avant de quitter votre machine, Threema ne peut donc pas les lire. Ce mode permet uniquement d'écrire à des identifiants Threema.

1. Installez PyNaCl, dont Apprise a aussi besoin pour envoyer dans ce mode :

   ```bash
   pip install PyNaCl
   ```

2. Générez votre paire de clés avec Python :

   ```python
   from nacl.public import PrivateKey

   key = PrivateKey.generate()
   print("private:" + key.encode().hex())
   print("public:" + key.public_key.encode().hex())
   ```

3. [Demandez](https://gateway.threema.ch/en/id-request?type=e2e) votre identifiant Gateway de bout en bout. Collez les 64 caractères qui suivent `public:` comme clé publique.
4. Une fois votre identifiant créé par Threema, vous trouverez son secret sur la page de présentation des identifiants.

:::caution
Gardez la clé privée pour vous. Toute personne qui possède cette clé et le secret de votre identifiant peut envoyer des messages en votre nom.
:::

## Syntaxe

La syntaxe valide est la suivante :

- `threema://{gateway_id}@{secret}/{user}`
- `threema://{gateway_id}@{secret}/{user1}/{user2}/{user3}/{userN}`
- `threema://{gateway_id}@{secret}/{email}`
- `threema://{gateway_id}@{secret}/{email1}/{email2}/{email3}/{emailN}`
- `threema://{gateway_id}@{secret}/{phone}`
- `threema://{gateway_id}@{secret}/{phone1}/{phone2}/{phone3}/{phoneN}`

Vous pouvez aussi mélanger librement les différentes cibles :

- `threema://{gateway_id}@{secret}/{phone1}/{user1}/{email1}/...`

Pour des messages chiffrés de bout en bout, ajoutez votre clé privée :

- `threema://{gateway_id}@{secret}/{privkey}/{user}`
- `threema://{gateway_id}@{secret}/{privkey}/{user1}/{user2}/{userN}`
- `threema://{gateway_id}@{secret}/{user}?privkey={privkey}`

## Détail des Paramètres

| Variable   | Obligatoire | Description                                                                                                                                                                                                                      |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| gateway_id | Oui         | Votre identifiant Gateway. Il se compose de 8 caractères et commence généralement par un astérisque (`*`), par exemple `*MYGWYID`. L'astérisque peut être omis. Vous pouvez utiliser `?from=` (ou `gwid`) comme alias.           |
| secret     | Oui         | Le secret associé à votre identifiant Gateway. Vous pouvez utiliser `?secret=` comme alias.                                                                                                                                      |
| target     | Non         | L'identifiant Threema, l'adresse e-mail ou le numéro de téléphone du destinataire. Seuls les identifiants Threema sont utilisables en mode `e2e`. Le nombre de cibles n'est pas limité. Vous pouvez utiliser `?to=` comme alias. |
| privkey    | Non         | Votre clé privée de 64 caractères, précédée ou non de `private:`. Obligatoire en mode `e2e`. Vous pouvez utiliser `?privkey=` comme alias.                                                                                       |
| mode       | Non         | Soit `basic`, soit `e2e`. La valeur par défaut est `e2e` lorsqu'une clé privée est fournie, et `basic` sinon.                                                                                                                    |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Exemples

Envoyer une notification simple Threema (Gateway) :

```bash
# Supposons que :
#  - notre {gateway_id} soit *MYGWYID
#  - notre {secret} soit abc123-2345
#  - le {toPhoneNo} soit 6135551234
apprise -vv -t "Titre du message de test" -b "Corps du message de test" \
   threema://*MYGWYID@abc123-2345/6135551234
```

Envoyer une notification simple Threema (Gateway) à un utilisateur Threema en précisant son identifiant :

```bash
# Supposons que :
#  - notre {gateway_id} soit *MYGWYID
#  - notre {secret} soit abc123-2345
#  - le {toThreemaID} soit FRIENDID
apprise -vv -t "Titre du message de test" -b "Corps du message de test" \
   threema://*MYGWYID@abc123-2345/FRIENDID
```

Envoyer une notification chiffrée de bout en bout :

```bash
# Supposons que :
#  - notre {gateway_id} soit *MYGWYID
#  - notre {secret} soit abc123-2345
#  - notre {privkey} soit 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff
#  - le {toThreemaID} soit FRIENDID
apprise -vv -t "Titre du message de test" -b "Corps du message de test" \
   threema://*MYGWYID@abc123-2345/00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff/FRIENDID
```
