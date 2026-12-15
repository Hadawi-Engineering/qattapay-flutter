# QattaPay Flutter SDK

Official [QattaPay](https://qatta.sa) SDK for Flutter — add group contribution checkout to your app.

```yaml
dependencies:
  qattapay_flutter: ^1.0.4
```

QattaPay lets groups of people split the cost of a purchase. This package handles:

- **Server-side (Dart)**: creating checkout intents and managing orders with your merchant API key
- **Webhooks**: verifying and parsing events when a session is funded
- **Flutter UI**: official branded `QattaPayButton` + hosted checkout opener

Parity with [`@hadawi/sdk`](https://www.npmjs.com/package/@hadawi/sdk) and [`qattapay/laravel`](https://packagist.org/packages/qattapay/laravel).

---

## Requirements

- Dart ^3.5 / Flutter ≥ 3.24
- A QattaPay merchant account ([qatta.sa](https://qatta.sa))

---

## Architecture (important)

```
Flutter app                         Your backend                      QattaPay
───────────                         ────────────                      ────────
QattaPayButton ──POST /intent──►  QattaPayClient.intents.create ──► POST /intents
     │                                  │
     │◄────────── intentId ─────────────┘
     │
     └── opens hosted checkout ──────────────────────────────────► /checkout/{id}
```

**Never put your merchant API key or webhook secret in the mobile app.** Create intents on your server (Node, Laravel, Dart Frog, etc.), then pass only the `intentId` to Flutter.

Checkout is the **hosted web flow**. Do **not** embed it in an HTML iframe —
framing is blocked. Loading checkout as a **full-page in-app WebView** (or
external browser / Custom Tabs / SFSafariViewController) is supported.

---

## Installation

```yaml
dependencies:
  qattapay_flutter: ^1.0.4
```

```bash
flutter pub get
```

Platform setup for `url_launcher` follows the [official docs](https://pub.dev/packages/url_launcher) (Android queries / iOS LSApplicationQueriesSchemes as needed).

---

## Quick start

### 1 — Create an intent (server)

Using this package on a Dart backend:

```dart
import 'package:qattapay_flutter/qattapay_flutter.dart';

final qattapay = QattaPayClient(
  apiKey: Platform.environment['QATTAPAY_API_KEY']!,
  mode: QattaPayMode.dev, // or live
  webhookSecret: Platform.environment['QATTAPAY_WEBHOOK_SECRET'],
);

final result = await qattapay.intents.create(
  CreateIntentParams(
    itemSnapshot: [
      ItemSnapshot(
        name: 'Luxury Watch',
        price: 150000, // 1500.00 SAR in halalas
        reference: 'watch-001',
      ),
    ],
    totalAmount: 150000,
    currency: 'SAR',
    metadata: {'cart_id': 'abc'},
  ),
);

return {'intentId': result.intent.id};
```

#### Known organizer and total-only orders

Use these when the shopper is already signed in on your side, or when the basket shouldn't be shown to the group:

- `customer`: the organizer's mobile in E.164 (`+9665XXXXXXXX` for SAR, `+9715XXXXXXXX` for AED). Checkout opens straight on code entry and sends the code to that number on arrival. Only that number can start the group payment, and the browser only ever sees it masked.
- `display` with `IntentItemsDisplay.hidden`: shoppers see one line with the order total instead of the items. Pay-by-product is turned off. `itemSnapshot` becomes optional. If you send it, your items still appear in your dashboard and in the `order.funded` webhook.

```dart
final result = await qattapay.intents.create(
  const CreateIntentParams(
    totalAmount: 24500, // SAR 245.00
    currency: 'SAR',
    customer: IntentCustomer(phone: '+966512345678'),
    display: IntentDisplay(
      items: IntentItemsDisplay.hidden,
      summaryLabel: 'Order #881', // optional
      summaryLabelAr: 'طلب رقم 881', // optional
    ),
    metadata: {'orderId': '881'},
  ),
);
```

Or use Node (`@hadawi/sdk`) / Laravel (`qattapay/laravel`) — same API.

Amounts are integers in the **smallest currency unit** (halalas for SAR — e.g. `15000` = 150.00 SAR).

### 2 — Mount the branded button (Flutter)

```dart
import 'package:qattapay_flutter/qattapay_flutter.dart';

QattaPayButton(
  mode: QattaPayMode.live,
  variant: QattaPayButtonVariant.primary,
  label: QattaPayButtonLabel.split,
  locale: QattaPayLocale.en,
  openMode: CheckoutOpenMode.inAppWebView, // or externalBrowser
  getIntentId: () async {
    final res = await http.post(Uri.parse('https://api.my-store.com/qattapay/intent'));
    final data = jsonDecode(res.body) as Map<String, dynamic>;
    return data['intentId'] as String;
  },
  returnUrl: Uri.parse('myapp://thank-you'),
  onSuccess: (data) => debugPrint('done ${data.intentId}'),
  onError: (err) => debugPrint('QattaPay error: $err'),
)
```

### 3 — Verify webhooks (server)

```dart
final event = qattapay.webhooks.constructEvent(
  requestBodyBytes,
  request.headers['x-qattapay-signature']!,
);

if (event.type == WebhookEventType.orderFunded) {
  final orderId = event.payload.orderId;
  if (orderId != null) {
    await qattapay.orders.fulfill(orderId);
  }
}
```

Event types: `order.funded`, `order.partially_funded`, `order.cancelled`, `order.expired`.

---

## API surface

### `QattaPayClient` (server)

| API | Methods |
| --- | --- |
| `intents` | `create`, `get` |
| `orders` | `list`, `get`, `fulfill`, `deliver` |
| `webhooks` | `verifySignature`, `constructEvent` |

Config: `apiKey`, `mode` (`dev` \| `live`), optional `baseUrl` (disables host fallback), optional `webhookSecret`.

Host fallback when using `mode`: `qatta.sa` → `hadawi.sa` (same as the Node / Laravel SDKs).

### Split modes

The organizer picks how the group splits the total on the hosted checkout (shown in the in-app WebView) — nothing extra to pass when creating the intent. `SplitMode` is `equal`, `flexible` or `byProduct`:

- **`byProduct`** — the organizer assigns each item to one person; each pays for their items plus an equal share of anything beyond the items. Offered for carts with 2+ items; sessions are invite-only.

On an order from `client.orders.get(...)`, `detail.order.session?.splitMode == SplitMode.byProduct` and each contribution's `invitation.assignedItems` lists the indexes into `session.itemSnapshot` that person paid for:

```dart
final detail = await client.orders.get(orderId);
final session = detail.order.session;
if (session?.splitMode == SplitMode.byProduct) {
  for (final c in detail.contributions) {
    final names = (c.invitation.assignedItems ?? [])
        .map((i) => session!.itemSnapshot[i].name);
    print('${c.invitation.inviteePhone} paid for ${names.join(', ')}');
  }
}
```

### `QattaPayButton` / `QattaPayCheckout` (mobile)

| Option | Values |
| --- | --- |
| `variant` | `primary`, `dark`, `light`, `outline` |
| `size` | `sm`, `md`, `lg` |
| `label` | `split`, `splitCart`, `pay` (or `labelText`) |
| `locale` | `en`, `ar` |
| `showBadge` / `showIcon` | booleans |
| `openMode` | `inAppWebView` (default) or `externalBrowser` |
| `returnUrl` | deep link / https URL — hosted checkout redirects here after success with `intentId`, `sessionId`, `status` (required for in-app WebView completion) |

Imperative open:

```dart
final checkout = QattaPayCheckout(mode: QattaPayMode.live);
await checkout.open(
  intentId,
  context: context, // required for inAppWebView
  mode: CheckoutOpenMode.inAppWebView,
  returnUrl: Uri.parse('myapp://thank-you'),
  onSuccess: (data) {},
);
```

After payment, hosted checkout navigates to your `returnUrl` with
`intentId`, `sessionId`, and `status=success|cancel|failed`. The in-app
WebView intercepts that navigation (and a `qattapay:success` bridge backup)
and closes, calling `onSuccess` / `onCancel`.

---

## Exceptions

- `QattaPayApiException` — HTTP / API errors (`status`, `code`)
- `QattaPayWebhookException` — invalid signature or payload

---

## Links

- Docs: https://qatta.sa/docs/sdk
- Node SDK: https://www.npmjs.com/package/@hadawi/sdk
- Laravel SDK: https://packagist.org/packages/qattapay/laravel
- Issues: https://github.com/Hadawi-Engineering/qattapay-flutter/issues

## License

MIT © Hadawi Engineering
