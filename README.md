# Piwik PRO Tag for Google Tag Manager Server-Side

The **Piwik PRO** tag sends events from a server Google Tag Manager container to the [Piwik PRO Tracking API](https://developers.piwik.pro/reference/get_ppms-php). It reads the event data claimed by the GA4 client, Stape's [Data Client](https://github.com/stape-io/data-client) or a Piwik PRO client, and sends it to Piwik PRO as page views, custom events and ecommerce events.

## How to use the Piwik PRO tag

1. Add the **Piwik PRO** tag to your server container.
2. Enter the **Tracking URL**, which is your Piwik PRO account address (for example `https://example.piwik.pro/`) or your custom tracking domain. The tag adds `ppms.php` when it is missing.
3. Enter your **Site ID** (App ID). The field is required.
4. Choose the **Event Name Setup Method** and, if needed, turn on **Enable Ecommerce Tracking**.
5. Add a trigger, for example on the events your GA4 client claims.

## Event name setup method

- **Inherit from Client**: the tag sends `page_view` events, `Data` events and events without a name as page views. It sends any other event as a custom event, using `event_category`, `event_action` and `event_name` as the event category, action and name.
- **Custom**: the tag sends every event it fires on as a **Page View**, or as an **Event** with the category, action and name you enter.

## Ecommerce

When **Enable Ecommerce Tracking** is on and the event name is inherited, the tag sends GA4 ecommerce events as Piwik PRO ecommerce events:

| GA4 event | Piwik PRO ecommerce event |
|---|---|
| `view_item` | `product-detail-view` |
| `add_to_cart` | `add-to-cart` |
| `remove_from_cart` | `remove-from-cart` |
| `view_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info` | `cart-update` |
| `purchase` | `order` |

- The tag converts GA4 `items` to Piwik PRO products, up to 100 per hit. `item_id` becomes the SKU (`item_name` when there is no `item_id`), and `item_category` to `item_category5` become the product categories.
- On order and cart-update events, the tag takes the totals from the event. `value` becomes both the revenue and the sub-total, and `tax`, `shipping` and `discount_amount` fill the matching fields. On order events, `transaction_id` becomes the order ID.
- When the event name has no match, the tag uses the `e_t` value sent by a Piwik PRO client.
- In the **Ecommerce** section you can set the event type, order ID, totals and products yourself. Filled fields take priority over the event data.
- With a **Custom** event name setup, choose an **Ecommerce Event Type** to send an ecommerce event. Without one, the tag uses Piwik PRO's legacy ecommerce tracking (`idgoal=0`).

## Custom dimensions and custom variables

- **Custom Dimensions**: the tag sends each row as `dimension{Index}`. A row replaces an inherited dimension with the same index.
- **Custom Variables (Event)** and **Custom Variables (Session)**: the tag sends them as `cvar` and `_cvar`. A table with rows replaces the whole inherited value.

## User configuration

- **Visitor ID**: a 16-character hexadecimal string. The tag cuts a longer value that starts with 16 hex characters down to those characters, and hashes any other value into that format. When the field is empty, the tag uses the `_pk_.{Site ID}` cookie, then the visitor or client ID from the event, and generates a new ID when there is none. The tag stores the ID in the `_pk_.{Site ID}` cookie, which you can configure under **Cookie Settings**.
- **User ID**: an ID for the logged-in user. When the field is empty, the tag uses the event's `user_id`.
- **User IP Address**: the IP address the tag reports to Piwik PRO. When the field is empty, the tag uses the event's `ip_override`. The GA4 client sets `ip_override` to the visitor's IP, so Piwik PRO receives the real visitor IP on every hit.
- **Anonymous Tracking**: with **Anonymous user (uia)**, Piwik PRO masks the IP and keeps location data only down to country level. With **Erase IP (rmip)**, Piwik PRO deletes the IP before it processes the hit. **Inherit from Client** uses the `uia` and `rmip` values from the event data, if there are any.

## Cookie settings

These settings apply to the `_pk_.{Site ID}` cookie that holds the Visitor ID. Existing tags get the defaults below.

- **Cookie Domain**: `auto` by default. With `auto`, the tag uses the top-level domain of the event's `page_location`, then of the `Referer` header. When neither is available, GTM takes the domain from the `Forwarded`, `X-Forwarded-Host` or `Host` header. Enter your top-level domain (for example `example.com`) to set it yourself.
- **Cookie Expiration**: 400 days by default. If the value isn't a number or is 0 or less, the tag uses 400 days.
- **Cookie SameSite**: `Lax` by default.
- **Use HttpOnly cookies**: `false` by default. With `true`, JavaScript on the page can't read the cookie.

The cookie is always set with the `/` path and the `Secure` flag.

## Event parameters and request headers

- **Event Parameters**: add any parameter of the [Piwik PRO Tracking API](https://developers.piwik.pro/reference/get_ppms-php). A row replaces the value the tag would otherwise send. The tag sends objects and arrays as JSON.
- **Request Headers**: extra HTTP headers for the request to Piwik PRO. A `Content-Type` header, in any casing, replaces the default one on `GET` requests and is ignored on `POST` requests.

The tag forwards event data keys that start with `x-pp-` (for example `x-pp-e_c`) to Piwik PRO without the prefix.

## Request format

The tag sends each hit as a `GET` request to `ppms.php`. When the query string is longer than 2048 characters, it sends a `POST` request with a JSON body instead, in the format the [Piwik PRO Tracking API](https://developers.piwik.pro/reference/post_ppms-php) describes.

The tag doesn't send an Auth Token (`token_auth`). The Piwik PRO Tracking API doesn't need one, including for the visitor IP.

## Consent

Under **Tag Execution Consent Settings**, choose **Send data in case analytics consent given** to stop the tag when `analytics_storage` consent is not granted, either through Google Consent Mode or the Data Tag's consent parameter.

## Useful resources

- [How to set up Piwik PRO Tag using server Google Tag Manager](https://stape.io/blog/how-to-set-up-piwik-pro-tag-using-server-google-tag-manager)
- [Piwik PRO Tracking API reference](https://developers.piwik.pro/reference/get_ppms-php)

## Open Source

The **Piwik PRO Tag for GTM Server-Side** is developed and maintained by the [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🟢 [Listed](https://tagmanager.google.com/gallery/#/owners/stape-io/templates/piwik-pro-tag)
