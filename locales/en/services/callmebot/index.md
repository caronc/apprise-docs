---
title: "CallMeBot Notifications"
description: "Send free notifications to yourself on WhatsApp, Signal, Facebook Messenger or Telegram, including Telegram voice calls, through CallMeBot."
sidebar:
  label: "CallMeBot"

source: https://www.callmebot.com

schemas:
  - callmebot

has_chat: true

sample_urls:
  - callmebot://{apikey}/{phone_no}
  - callmebot://{apikey}/{uuid}?mode=signal
  - callmebot://{apikey}
  - callmebot://@{user}
  - callmebot://@{user}?mode=call

limits:
  max_chars: 1000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
CallMeBot is a free service for personal use. It can only send messages to you, never to other people, so you set it up once from your own account. It sends text only.
:::

## Account Setup

Pick the app you want to be notified on and follow its setup below. Each app is set up on its own.

### WhatsApp

1. Follow the steps on the [CallMeBot WhatsApp page](https://www.callmebot.com/blog/free-api-whatsapp-messages/): add the CallMeBot phone number shown there to your contacts.
2. Send it the message `I allow callmebot to send me messages` on WhatsApp.
3. CallMeBot replies with your API key. This is your `{apikey}`, and your own phone number is your `{phone_no}`.

### Signal

1. Follow the steps on the [CallMeBot Signal page](https://www.callmebot.com/blog/free-api-signal-send-messages/): send `I allow callmebot to send me messages` to the CallMeBot Signal number shown there.
2. CallMeBot replies with your API key. This is your `{apikey}`.
3. Use your own phone number as `{phone_no}`, or the UUID of your Signal account as `{uuid}` if you hide your number.

### Facebook Messenger

1. Follow the steps on the [CallMeBot Messenger page](https://www.callmebot.com/blog/free-api-facebook-messenger/): send `create apikey` to CallMeBot on Messenger.
2. CallMeBot replies with your API key. This is your `{apikey}`. Nothing else is needed.

### Telegram Messages and Voice Calls

1. Make sure your Telegram account has a username (**Settings** > **Username**). This is your `{user}`.
2. Follow the steps on the [CallMeBot Telegram page](https://www.callmebot.com/blog/telegram-text-messages/) to allow CallMeBot to contact you. No API key is needed.
3. Voice calls are set up the same way. See the [CallMeBot Telegram call page](https://www.callmebot.com/telegram-call-api/).

## Syntax

Valid syntax is as follows:

- `callmebot://{apikey}/{phone_no}` (WhatsApp)
- `callmebot://{apikey}/{phone_no}?mode=signal` (Signal)
- `callmebot://{apikey}/{uuid}` (Signal)
- `callmebot://{apikey}` (Facebook Messenger)
- `callmebot://@{user}` (Telegram)
- `callmebot://@{user1}/@{user2}/@{userN}` (Telegram)
- `callmebot://{user}?mode=telegram` (Telegram)
- `callmebot://@{user}?mode=call` (Telegram voice call)
- `callmebot://{phone_no}?mode=call` (Telegram voice call)

Apprise works out which app to use from the URL:

- No API key, just a Telegram `@user`, means Telegram.
- An API key with nothing after it means Facebook Messenger.
- An API key followed by Signal UUIDs means Signal.
- An API key followed by phone numbers means WhatsApp. Add `?mode=signal` to send phone numbers through Signal instead.

The web addresses CallMeBot gives you can also be used as they are, for example `https://api.callmebot.com/whatsapp.php?phone=+15551234567&apikey=123456&text=`.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                    |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Yes\*    | The API key CallMeBot sent you. It is not used for Telegram. It can also be given with `?apikey=`.                                                                                                                             |
| phone_no | No       | Your phone number, including the country code. Used by WhatsApp, Signal and voice calls.                                                                                                                                       |
| uuid     | No       | The UUID of your Signal account, used instead of a phone number.                                                                                                                                                               |
| user     | No       | Your Telegram username, with or without the `@`. Several users can be listed for Telegram messages.                                                                                                                            |
| mode     | No       | The app to send through: `whatsapp`, `signal`, `messenger`, `telegram` or `call`. Apprise picks one from the URL when it is left out.                                                                                          |
| preview  | No       | Telegram only. Set to `yes` to show a preview of the first link in the message. The default is `no`.                                                                                                                           |
| lang     | No       | Voice calls only. The voice the message is read out in, for example `en-GB-Standard-B`. Pick a **Standard** voice from the [list of voice names](https://cloud.google.com/text-to-speech/docs/voices). The default is English. |
| repeat   | No       | Voice calls only. How many times the message is read out, from `1` to `3`. CallMeBot reads it twice unless told otherwise.                                                                                                     |
| cc       | No       | Voice calls only. When to also send the message as a text: `yes` (always, the default), `no`, `missed` (only when the call is missed or rejected) or `only` (send the text without calling, dedicated bots only).              |
| timeout  | No       | Voice calls only. How many seconds the call rings before it is ended. Dedicated bots only.                                                                                                                                     |

\*An API key is needed for WhatsApp, Signal and Facebook Messenger.

CallMeBot turns away requests that come too quickly, so Apprise waits 10 seconds between messages and 65 seconds between voice calls. A voice call reads out at most 256 characters.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WhatsApp message to yourself:

```bash
# Replace 123456 with your API key and 15551234567 with your phone number
apprise -vv -t "Alert" -b "Backup complete." \
    callmebot://123456/15551234567
```

Send a Signal message to yourself:

```bash
apprise -vv -b "Backup complete." \
    "callmebot://123456/15551234567?mode=signal"
```

Send a Telegram message to yourself:

```bash
# Replace johndoe with your Telegram username
apprise -vv -b "Backup complete." \
    callmebot://@johndoe
```

Get a Telegram voice call that reads the message out three times in a British English voice, with a text only if you miss the call:

```bash
apprise -vv -b "The server is not responding." \
    "callmebot://@johndoe?mode=call&lang=en-GB-Standard-B&repeat=3&cc=missed"
```
