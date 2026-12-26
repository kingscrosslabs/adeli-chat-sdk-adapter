# @adeli/chat-sdk-adapter

## 1.0.3

### Patch Changes

- 33cfdf1: Facebook button taps (`message.postback` from a Page's persistent menu, ice breakers or buttons sent outside the adapter) now reach `onAction` in the Facebook conversation. Before, `@adeli/sdk` 0.3 ignored them, and a newer SDK routed them to an Instagram thread. DMs with a shared reel, post, link or a sticker no longer get a `400`: the adapter now depends on `@adeli/sdk` ^0.19.1, which accepts the attachment types Adeli has sent since 7 December 2026. A sticker arrives as an `image` attachment and a reel, post or share as a `file` with its URL. `message.raw.attachments` keeps Adeli's own type. Facebook comments are still ignored.

## 1.0.2

### Patch Changes

- 03e6b63: README: the Buttons example uses `CardText` (the body text was dropped with `Text`), and the webhook, mention-routing, error-mapping and limitations notes are corrected.

## 1.0.1

### Patch Changes

- 74d0684: README: swap the downloads badge for license and npm provenance badges, and tighten the wording.

## 1.0.0

### Major Changes

- 8292484: First stable release: Instagram, Facebook and WhatsApp DMs, Instagram postback buttons, and Instagram and TikTok comments through one Adeli API key.
