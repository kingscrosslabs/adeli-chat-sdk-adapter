---
"@adeli/chat-sdk-adapter": patch
---

Facebook button taps (`message.postback` from a Page's persistent menu, ice breakers or buttons sent outside the adapter) now reach `onAction` in the Facebook conversation. Before, `@adeli/sdk` 0.3 ignored them, and a newer SDK routed them to an Instagram thread. DMs with a shared reel, post, link or a sticker no longer get a `400`: the adapter now depends on `@adeli/sdk` ^0.19.1, which accepts the attachment types Adeli has sent since 7 December 2026. A sticker arrives as an `image` attachment and a reel, post or share as a `file` with its URL. `message.raw.attachments` keeps Adeli's own type. Facebook comments are still ignored.
