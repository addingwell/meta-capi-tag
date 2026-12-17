# Meta Conversions API Tag for Google Tag Manager (server-side)

A server-side GTM tag by [Addingwell](https://www.addingwell.com/) that sends web events to the **Meta Conversions API (CAPI)** and can also fire the **Meta Pixel** from the same tag, with automatic event deduplication.

![Overview: the website's GA4 hits reach the GA4 client on the GTM server, which passes the event data to the Meta CAPI tag; the tag sends the event server-to-server to the Meta Conversions API and, when Meta accepts it and Send pixel request is checked, tells the browser to send the Meta Pixel request with the same event_id so Meta counts the event once](./overview.svg)

With one tag you get:

- Server-to-server events to Meta, which ad blockers and browser restrictions can't stop.
- An optional Pixel call sent back through the browser, so you can remove the Facebook SDK (`fbevents.js`) from your site.
- A shared `event_id` for both calls, so Meta counts each event once.
- Optional enrichment from the **Firestore Visitor Context** templates: a conversion sent later, even offline from a CRM, can carry the visitor's Meta click (`fbc`), device and user data.

## Table of contents

- [Why use Meta CAPI](#why-use-meta-capi)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Event mapping](#event-mapping)
- [Data sent to Meta](#data-sent-to-meta)
- [Deduplication and cookies](#deduplication-and-cookies)
- [Firestore Visitor Context](#firestore-visitor-context)
- [Testing and debugging](#testing-and-debugging)
- [Support](#support)
- [License](#license)

## Why use Meta CAPI

The Meta Pixel alone loses data to ad blockers, Intelligent Tracking Prevention and the decline of third-party cookies. Meta recommends sending events through both the Conversions API and the Pixel. This tag does both from your tagging server.

Read the full guide: [Benefits of Meta CAPI](https://docs.addingwell.com/meta-capi/benefits).

## How it works

The tag reads the event data that the **GA4 client** builds on your tagging server. It turns that data into a Meta event and sends it to the Conversions API. If **Send pixel request** is checked and Meta accepts the event, the tag also asks the browser to call the Meta Pixel with the same `event_id`.

> The tag works with the **GA4 client** only.

## Requirements

- A server-side GTM container that receives GA4 hits (for example hosted by [Addingwell](https://www.addingwell.com/)).
- A Meta **Pixel ID** and a **Conversions API access token**, both found in Meta Events Manager.
- If you check **Send pixel request**, remove every other Meta Pixel setup (code on the site or a tag in GTM web). Otherwise events are sent twice.

## Installation

1. Download [`template.tpl`](template.tpl).
2. In your server container, go to **Templates → Tag Templates → New**.
3. Open the menu (⋮), choose **Import**, and select `template.tpl`.
4. Save the template, then create a tag from it.

Step-by-step guide: [Meta CAPI tag setup](https://docs.addingwell.com/en/meta-capi/tag-setup).

## Configuration

| Field | Required | Description |
| --- | --- | --- |
| **Event Name Setup Method** | Yes | **Inherit from client** maps GA4 event names to Meta standard events (see [Event mapping](#event-mapping)). **Override** lets you choose a standard event or type a custom event name. |
| **Access Token** | Yes | Conversions API access token from Events Manager. [How to find it](https://docs.addingwell.com/en/meta-capi/find-meta-conversion-api-access-token) |
| **Pixel ID** | Yes | Meta Pixel ID from Events Manager. [How to find it](https://docs.addingwell.com/en/meta-capi/find-meta-pixel-id) |
| **Test ID** | No | Test event code for the **Test Events** tab in Events Manager. A `test_event_code` in the event data takes priority. [Learn more](https://docs.addingwell.com/en/meta-capi/test-events) |
| **Send pixel request** | No | Also sends the event to the Meta Pixel through the browser, with deduplication handled for you. |
| **Server Event Data Override** | No | Sets or replaces top-level event fields (for example `action_source`, `event_id`). |
| **User Data Override** | No | Sets or replaces fields in `user_data` (for example `em`, `ph`, `external_id`). Personal data is hashed automatically. |
| **Custom Data Override** | No | Sets or replaces fields in `custom_data` (for example `value`, `currency`, `contents`). These values are also sent to the Pixel. |
| **Items Data Override** | No | Tells the tag which item keys to read for the product ID, price and quantity when your `items` don't use the GA4 names (`item_id`, `price`, `quantity`). |

## Event mapping

With **Inherit from client**, GA4 event names become these Meta standard events. Any other name is sent unchanged as a custom event.

| GA4 event | Meta event |
| --- | --- |
| `page_view`, `gtm.dom` | `PageView` |
| `view_item` | `ViewContent` |
| `search` | `Search` |
| `add_to_cart` | `AddToCart` |
| `add_to_wishlist` | `AddToWishlist` |
| `begin_checkout` | `InitiateCheckout` |
| `add_payment_info` | `AddPaymentInfo` |
| `purchase` | `Purchase` |
| `generate_lead` | `Lead` |
| `sign_up` | `CompleteRegistration` |
| `contact` | `Contact` |
| `customize_product` | `CustomizeProduct` |
| `donate` | `Donate` |
| `find_location` | `FindLocation` |
| `schedule` | `Schedule` |
| `start_trial` | `StartTrial` |
| `submit_application` | `SubmitApplication` |
| `subscribe` | `Subscribe` |

Full reference: [GA4 to Meta event mapping](https://docs.addingwell.com/en/meta-capi/ga4-meta-event-mapping-capi).

## Data sent to Meta

### Event

| Meta field | Taken from |
| --- | --- |
| `event_time` | `event_time`, or the current time |
| `event_id` | `event_id`, or a generated ID when **Send pixel request** is checked |
| `event_source_url` | `page_location` |
| `referrer_url` | `page_referrer` |
| `action_source` | `action_source`, or `website` |

### User data

| Meta field | Taken from | Hashed |
| --- | --- | --- |
| `em` | `user_data.email_address`, `user_data.sha256_email_address` or `user_data.email` | Yes |
| `ph` | `user_data.phone_number` or `user_data.sha256_phone_number` (digits only before hashing) | Yes |
| `fn`, `ln` | `user_data.address.first_name`, `last_name` (or their `sha256_` versions) | Yes |
| `ct`, `st`, `zp`, `country` | `user_data.address.city`, `region`, `postal_code`, `country` | Yes |
| `ge` | `user_data.address.gender` | Yes |
| `external_id` | `user_id` | No |
| `client_ip_address` | `ip_override` (first IP) | No |
| `client_user_agent` | `user_agent` | No |
| `fbp`, `fbc` | `_fbp` / `_fbc` cookies or event data (see below) | No |
| `fb_login_id`, `subscription_id`, `lead_id` | Fields of the same name | No |

Values are trimmed, lowercased and hashed with SHA-256. Values that already look like a SHA-256 hash are sent as they are. When `user_data.address` is an array, the first address is used.

### Custom data

| Meta field | Taken from |
| --- | --- |
| `value` | `value`, or the sum of `price × quantity` over `items` |
| `currency` | `currency`, or the first item's `currency`, or `EUR` when a value or contents is present |
| `order_id` | `transaction_id` |
| `predicted_ltv` | `customer_lifetime_value` |
| `contents` | `items` as `{id, item_price, quantity}` |
| `content_ids` | IDs of all `items` |
| `content_type` | `product` when `items` is present |
| `content_name`, `content_category` | `item_name`, `item_category`, only when there is a single item |
| `num_items` | Number of items (`InitiateCheckout` only) |
| `search_string` | `search_term` (`Search` only) |

Empty values (`''`, `null`, `undefined`, `"null"`, `"undefined"`) are removed before sending.

## Deduplication and cookies

- **`_fbp`** is read from the cookie or event data. If it's missing, the tag creates one.
- **`_fbc`** is read from the cookie or event data. If the page URL has an `fbclid` that doesn't match the current value, the tag creates a new `_fbc`.
- Both are set as first-party cookies on your domain, valid for 90 days.
- With **Send pixel request** checked, the CAPI call and the Pixel call share the same `event_id`, so Meta keeps only one of them.

## Firestore Visitor Context

The tag can complete an event with what the [Firestore Visitor Context](https://docs.addingwell.com/en/firestore-visitor-context) templates captured earlier on your website. This is most useful for conversions that don't come from the browser, such as a lead qualified in your CRM days after the ad click.

1. The [Firestore Visitor Context Writer](https://github.com/addingwell/firestore-visitor-context-writer-tag) tag stores one document per visitor, including their last Meta click (`fbclid`).
2. The [Firestore Visitor Context Reader](https://github.com/addingwell/firestore-visitor-context-reader-variable) variable, used in an **Augment event** transformation, adds that document to the event as `aw_visitor_context`.
3. This tag reads `aw_visitor_context` automatically. There is nothing to configure in the tag.

The visitor context is always the last fallback: tag overrides first, then event data, then `aw_visitor_context`.

| Meta field | Taken from `aw_visitor_context` |
| --- | --- |
| `fbc` | `ad_click.meta`: built as `fb.<subdomain index>.<clicked_at>.<fbclid>`, only when the browser has no `_fbc` cookie and the event has no `fbc` |
| `client_ip_address`, `client_user_agent` | `ad_click.meta.landing_device` (the Google Ads click's device is not used) |
| `external_id` | `identity.user_id` |
| `em` | `identity.user_data.email_address`, `sha256_email_address`, else `identity.email_sha256` |
| `ph` | `identity.user_data.phone_number` (raw only, see below) |
| `fn`, `ln` | `identity.user_data.address.first_name`, `last_name` or their `sha256_` versions |
| `ct`, `st`, `zp`, `country` | `identity.user_data.address.city`, `region`, `postal_code`, `country` |

Good to know:

- **Consent and the 7-day click window are handled by the Reader.** It leaves out what consent doesn't allow and drops Meta clicks older than 7 days, so the tag sends whatever it receives.
- **A `fbc` built from the visitor context is never written as a `_fbc` cookie.** The click may come from another device of the same person.
- **Hashed phone numbers from the visitor context are not sent.** The Writer hashes phone numbers with their leading `+` (Google's format), while Meta expects digits only, so the hash would never match. Raw phone numbers (Writer setting *Hash user data before storing* off) are sent, normalized and hashed the Meta way.
- **Gmail addresses:** the Writer removes dots from Gmail addresses before hashing (Google's normalization). Meta doesn't, so a stored hash of a Gmail address that contains dots won't match on Meta's side. Other addresses match.
- **`fbp` is not stored** in the visitor context, so it can't be restored for offline events.

## Testing and debugging

1. After importing, open the template and run its tests in the **Tests** tab.
2. Add a **Test ID** in the tag (or send `test_event_code` in the event data).
3. Open **Preview** in your server container and trigger events on your site.
4. Check the **Test Events** tab in Meta Events Manager.

In Preview and debug mode, the tag logs each request and response to the console (see the **Console** tab).

Guide: [How to check the received data](https://docs.addingwell.com/en/meta-capi/data-check).

## Support

Open an issue on GitHub or contact us at support@addingwell.com.

## License

Developed and maintained by [Addingwell](https://www.addingwell.com/) under the [Apache 2.0 license](LICENSE).
