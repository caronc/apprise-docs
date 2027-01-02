---
title: "Threema Gateway Notifications"
description: "Send Threema Gateway messages to Threema users by ID, email address or phone number, with optional end-to-end encryption, using your Gateway ID and its secret."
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

## Account Setup

You need to set up a [Threema Gateway](https://gateway.threema.ch/) account first, which will allow you to request and access one or more 8-character Gateway IDs (each starting with an asterisk (`*`), e.g., `*THREEMA`).

- Create your Threema Gateway account at [https://gateway.threema.ch/](https://gateway.threema.ch/), and confirm your e-mail address
- For credits:
  - Ask Threema Gateway support via e-mail (support-gateway at threema.ch) for test credits, and they will get you covered for some testing
  - OR acquire them after logging into your Gateway account.

Then request a Gateway ID for the mode you want to use. An ID only works with the mode it was requested for.

### Basic Mode

Threema encrypts your messages on its servers, so there are no keys to manage. You can send to Threema IDs, phone numbers and e-mail addresses.

[Request](https://gateway.threema.ch/en/id-request?type=simple) your Simple Gateway ID. After a short review, Threema will then create your ID, and you will find the corresponding ID secret on the ID overview page. This usually takes no more than one or two business days.

### End-to-End Encrypted Mode

Your messages are encrypted before they leave your machine, so Threema can not read them. You can only send to Threema IDs in this mode.

1. Install PyNaCl, which Apprise also needs to send in this mode:

   ```bash
   pip install PyNaCl
   ```

2. Generate your key pair with Python:

   ```python
   from nacl.public import PrivateKey

   key = PrivateKey.generate()
   print("private:" + key.encode().hex())
   print("public:" + key.public_key.encode().hex())
   ```

3. [Request](https://gateway.threema.ch/en/id-request?type=e2e) your End-to-End Gateway ID. Paste the 64 characters after `public:` as your public key.
4. Once Threema creates your ID, you will find its secret on the ID overview page.

:::caution
Keep the private key to yourself. Anyone who has both it and your ID secret can send messages as you.
:::

## Syntax

Valid syntax is as follows:

- `threema://{gateway_id}@{secret}/{user}`
- `threema://{gateway_id}@{secret}/{user1}/{user2}/{user3}/{userN}`
- `threema://{gateway_id}@{secret}/{email}`
- `threema://{gateway_id}@{secret}/{email1}/{email2}/{email3}/{emailN}`
- `threema://{gateway_id}@{secret}/{phone}`
- `threema://{gateway_id}@{secret}/{phone1}/{phone2}/{phone3}/{phoneN}`

You can also freely mix/match the variables:

- `threema://{gateway_id}@{secret}/{phone1}/{user1}/{email1}/...`

For end-to-end encrypted messages, add your private key:

- `threema://{gateway_id}@{secret}/{privkey}/{user}`
- `threema://{gateway_id}@{secret}/{privkey}/{user1}/{user2}/{userN}`
- `threema://{gateway_id}@{secret}/{user}?privkey={privkey}`

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                                                                                                             |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| gateway_id | Yes      | Your Gateway ID. It consists of 8 characters and usually starts with an asterisk (`*`), e.g., `*MYGWYID`. The asterisk may be left off. You may use `?from=` (or `gwid`) as an alias to this variable.                  |
| secret     | Yes      | The ID secret associated with your Gateway ID. You may use `?secret=` as an alias to this variable.                                                                                                                     |
| target     | No       | Specify the recipient Threema ID, e-mail address, or phone no. Only Threema IDs can be used in `e2e` mode. There is no limit to the number of targets you may specify. You may use `?to=` as an alias to this variable. |
| privkey    | No       | Your 64-character private key, with or without `private:` in front of it. Required in `e2e` mode. You may use `?privkey=` as an alias to this variable.                                                                 |
| mode       | No       | Either `basic` or `e2e`. The default is `e2e` when a private key is given, and `basic` otherwise.                                                                                                                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a Threema (Gateway) Simple Notification

```bash
# Assume:
#  - our {gateway_id} is *MYGWYID
#  - our {secret} is abc123-2345
#  - The {toPhoneNo} is 6135551234
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   threema://*MYGWYID@abc123-2345/6135551234
```

Send a Threema (Gateway) Simple Notification to a Threema User by specifying their ID:

```bash
# Assume:
#  - our {gateway_id} is *MYGWYID
#  - our {secret} is abc123-2345
#  - The {toThreemaID} is FRIENDID
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   threema://*MYGWYID@abc123-2345/FRIENDID
```

Send an end-to-end encrypted notification:

```bash
# Assume:
#  - our {gateway_id} is *MYGWYID
#  - our {secret} is abc123-2345
#  - our {privkey} is 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff
#  - The {toThreemaID} is FRIENDID
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   threema://*MYGWYID@abc123-2345/00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff/FRIENDID
```
