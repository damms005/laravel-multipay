# Laravel Multipay 💸

![Art image for laravel-multipay](https://banners.beyondco.de/Laravel%20Multipay.png?theme=light&packageManager=composer+require&packageName=damms005%2Flaravel-multipay&pattern=glamorous&style=style_1&description=An+opinionated+Laravel+package+for+handling+payments%2C+complete+with+blade+views&md=1&showWatermark=1&fontSize=100px&images=cash&widths=350)

![GitHub](https://img.shields.io/github/license/damms005/laravel-multipay)
![GitHub tag (with filter)](https://img.shields.io/github/v/tag/damms005/laravel-multipay)
[![Total Downloads](https://img.shields.io/packagist/dt/damms005/laravel-multipay.svg)](https://packagist.org/packages/damms005/laravel-multipay)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/damms005/laravel-multipay/run-tests.yml)

An opinionated Laravel package to handle payments, complete with blade views, routing, and everything in-between.

Whether you want to quickly bootstrap payment processing for your Laravel applications, or you want a way to test supported payment processors, this package's got you!

> Although opinionated, this package allows you to "theme" the views. It achieves this theming by
> `@extend()`ing whatever view you specify in `config('laravel-multipay.extended_layout')` (defaults to `layout.app`).

## Requirements:

This package is [tested against:](https://github.com/damms005/laravel-multipay/blob/d1a15bf762ba2adabc97714f1565c6c0f0fcd58d/.github/workflows/run-tests.yml#L16-17)

- PHP ^8.2
- Laravel 11/12

## Currently supported payment handlers

Currently, this package supports the following online payment processors/handlers

- [Paystack](https://paystack.com)
- [Remita](http://remita.net)
- [Bachs](https://bachs.io)
- [Polar](https://polar.sh)
- [Moniepoint (Monnify)](https://monnify.com)
- [Flutterwave](https://flutterwave.com)\*\*
- [Interswitch](https://www.interswitchgroup.com)\*\*
- [UnifiedPayments](https://unifiedpayments.com)\*\*

> [!NOTE]
> _key_:
> \*\* for the indicated providers, a few features may be missing. PRs welcomed if you cannot afford the wait 😉

> [!TIP]
> Your preferred payment handler is not yet supported? Please consider [opening the appropriate issue type](https://github.com/damms005/laravel-multipay/issues/new?assignees=&labels=&template=addition-of-new-payment-handler.md&title=Addition+of+new+payment+handler+-+%5Bpayment+handler+name+here%5D).

> [!TIP]
> Adding a new payment handler is straight-forward. Simply add a class that extends `Damms005\LaravelMultipay\Services\PaymentHandlers\BasePaymentHandler` and implement `Damms005\LaravelMultipay\Contracts\PaymentHandlerInterface`

> [!NOTE]
> Payment providers that you so register as described above are resolvable from the [Laravel Container](https://laravel.com/docs/9.x/container) to improve the flexibility of this package and improve DX.

## Installation

```bash
composer require damms005/laravel-multipay
```

### Publish the config file.

```bash
php artisan vendor:publish --tag=laravel-multipay-config
```

### Run migrations.

```bash
php artisan migrate
```

#### Demo Repo

I [published an open source app](https://github.com/damms005/nft-marketplace) that uses this payment package. It is also an excellent example of a Laravel app that uses [Laravel Vite](https://laravel.com/docs/9.x/vite#main-content) and leverages on [Laravel Echo](https://laravel.com/docs/9.x/broadcasting#client-side-installation) to provide realtime experience via public and private channels using [Laravel Websocket](https://beyondco.de/docs/laravel-websockets), powered by [Livewire](https://laravel-livewire.com/docs).

### Test drive 🚀

Want to take things for a spin? Visit `/payment/test-drive` (`route('payment.test-drive')` provided by this package) .
For [Paystack](https://paystack.com), ensure to set `paystack_secret_key` key in the `laravel-multipay.php` config file that you published previously at installation. You can get your key from your [settings page](https://dashboard.paystack.co/#/settings/developer).

> **Warning** <br />
> Ensure you have [TailwindCSS installed](https://tailwindcss.com/docs/installation), then add this package's views to the `content` key of your `tailwind.config.js` configuration file, like below:

```js
    content: [
        ...,
        './vendor/damms005/laravel-multipay/views/**/*.blade.php',
    ],
    ...
```

### Needed Third-party Integrations:

- Flutterwave: If you want to use Flutterwave, ensure to get your API details [from the dashboard](https://dashboard.flutterwave.com/dashboard/settings/apis), and use it to set the following variables in your `.env` file:

```env
FLW_PUBLIC_KEY=FLWPUBK-xxxxxxxxxxxxxxxxxxxxx-X
FLW_SECRET_KEY=FLWSECK-xxxxxxxxxxxxxxxxxxxxx-X
FLW_SECRET_HASH=hash-123xxxxxxxxxxxxxxxxxxx-X
```

- Paystack: Paystack requires a secret key. Go to [the Paystack dashboard](https://dashboard.paystack.co/#/settings/developer) to obtain one, and use it to set the following variable:

```env
PAYSTACK_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxxx
PAYSTACK_TERMINAL_ID=xxxxxxxxxxxxxxxxxxxxx
PAYSTACK_RECURRING_CHANNELS=card,bank
```

> The `PAYSTACK_TERMINAL_ID` is only required if you intend to use [Paystack Terminal](https://paystack.com/terminal/) for payment processing.

> `PAYSTACK_RECURRING_CHANNELS` (default `card,bank`) sets the channels offered on checkouts that must stay chargeable. See [Channels that can be charged again](#channels-that-can-be-charged-again).

- Remita: Ensure to set the following environment variables:

```env
REMITA_MERCHANT_ID=xxxxxxxxxxxxxxxxxxxxx
REMITA_API_KEY=xxxxxxxxxxxxxxxxxxxxx
```

- Bachs: Ensure to set the following environment variables:

```env
BACHS_SECRET_KEY=sk_sandbox_xxxxxxxxxxxxxxxxxxxxx
BACHS_BASE_URL=https://sandbox-api.bachs.io          # use https://api.bachs.io in production
BACHS_WEBHOOK_SIGNING_SECRET=whsec_xxxxxxxxxxxxxxxxx # the signing secret of your Bachs webhook endpoint
```

See the [Bachs](#bachs) section below for the required API-key scopes and product-cache options.

- Polar: Ensure to set the following environment variables:

```env
POLAR_ACCESS_TOKEN=polar_oat_xxxxxxxxxxxxxxxxx    # your Organization Access Token
POLAR_SERVER=sandbox                              # use "production" for live
POLAR_WEBHOOK_SECRET=polar_whs_xxxxxxxxxxxxxxxxx  # your Polar webhook endpoint secret
# POLAR_BASE_URL=                                 # optional explicit override; derived from POLAR_SERVER otherwise
```

See the [Polar](#polar) section below for auth, amount format, and webhook verification.

- Moniepoint (Monnify): Ensure to set the following environment variables:

```env
MONNIFY_API_KEY=MK_TEST_xxxxxxxxxxxxxxxxx
MONNIFY_SECRET_KEY=xxxxxxxxxxxxxxxxxxxxxxx
MONNIFY_CONTRACT_CODE=xxxxxxxxxxx
MONNIFY_BASE_URL=https://sandbox.monnify.com  # use https://api.monnify.com in production
MONNIFY_WALLET_ACCOUNT_NUMBER=xxxxxxxxxx     # required for direct debit settlement
```

See the [Moniepoint (Monnify)](#moniepoint-monnify) section below for recurring collection, mandates, and webhook verification.

> For most of the above environment variables, you should rather use the (published) config file to set the corresponding values.

## Usage

### Typical process-flow

#### Step 1

Send a `POST` request to `/payment/details/confirm` (`route('payment.show_transaction_details_for_user_confirmation')` provided by this package).

Check the [InitiatePaymentRequest](src/Http/Requests/InitiatePaymentRequest.php#L28) form request class to know the values you are to post to this endpoint. (tip: you can also check [test-drive/pay.blade.php](views/test-drive/pay.blade.php)).

This `POST` request will typically be made by submitting a form from your frontend to the route described above.

> [!NOTE]
> if you need to store additional/contextual data with this payment, you can include such data in the request, in a field named `metadata`. The value must be a valid JSON string.

#### Step 2

Upon user confirmation of transaction, user is redirected to the appropriate payment handler's gateway.

#### Step 3

When user is done with the transaction on the payment handler's end (either successfully paid, or declined transaction), user is redirected
back to `/payment/completed` (`route('payment.finished.callback_url')` provided by this package) .

### Metadata Usage

In the payment initiation request in [Step 1](#step-1), you can provide a `metadata` field. This field is stored in the `metadata` column of the `payments` table, and available as `AsArrayObject::class` property of the `Payment` model and it provides powerful customization options for individual payments.

The metadata should be a valid JSON string containing key-value pairs that modify payment behavior.

#### Available Metadata Keys

**`completion_url`**

- After successful payment, the user will be redirected to the URL specified by this key instead of the default payment completion page
- When user is redirected to the specified URL, the transaction reference will be included as `transaction_reference` in the URL query string

**`payment_processor`**

- Use this key to dynamically set the payment handler for the specific transaction
- Valid values are any of [the providers listed above](#currently-supported-payment-handlers)
- This will override the default payment processor configuration

**`split_code`** (Paystack only)

- When using Paystack, you can use this key to specify a split code to process the transaction as a [Paystack Multi-split Transaction](https://paystack.com/docs/payments/multi-split-payments)
- This feature is only available when using Paystack as the payment handler

**`additional_payment_payload`** (Paystack only)

- When using Paystack, you can use this key to specify additional parameters for transaction initialization. For example, you can set `channels` to restrict payment methods: `{ "channels": ["card", "bank", "ussd", "qr", "mobile_money"] }`
- Keys given here are merged into the initialization payload last, so they override the payload the package built
- See [Paystack transaction initialization documentation](https://paystack.com/docs/api/transaction/#initialize) for all available parameters
- This feature is only available when using Paystack as the payment handler

**`channels`** (Paystack only)

- Shorthand for the `channels` key of `additional_payment_payload`

**`requires_reusable_authorization`**

- Set this key to `true` when the payment instrument must stay chargeable after the transaction: a first subscription charge, a card you intend to tokenise, or any later merchant-initiated debit
- The handler then offers only the channels the provider can charge again. See [Channels that can be charged again](#channels-that-can-be-charged-again)
- Use the `Payment::METADATA_REQUIRES_REUSABLE_AUTHORIZATION` constant instead of the literal string
- Honoured by Paystack and Monnify; other handlers ignore it

## Subscriptions (Recurring Payments)

This package provides built-in support for subscription-based recurring payments via the `SubscriptionService` class.

### Supported Handlers

| Handler     | Create plan | Subscribe | Pause / Cancel / Resume  |
| ----------- | :---------: | :-------: | :----------------------: |
| Paystack    | ✅          | ✅        | ✅                       |
| Bachs       | ✅          | ✅        | Cancel only (no resume)  |
| Polar       | ✅          | ✅        | ✅                       |
| Flutterwave | ✅          | ✅        | —                        |
| Monnify     | —           | —         | —                        |

Pause/cancel/resume requires the handler to implement the `ManagesSubscriptions` contract. Paystack, Bachs, and Polar do; calling the management methods with an unsupported handler throws a `SubscriptionManagementException`.

Monnify has no server-side plans or subscriptions, so `SubscriptionService` does not apply to it — `createPaymentPlan()` and `subscribeToPlan()` throw with a message pointing at the right API. Recurring collection on Monnify is **merchant-scheduled**: your application owns the renewal clock and charges a mandate or a stored card token when a period falls due. See [Moniepoint (Monnify)](#moniepoint-monnify).

### Channels that can be charged again

A subscription is only as good as the instrument behind it. Paystack renews a subscription from a **card authorization** or a **Nigerian direct debit mandate** only; a first payment made by transfer, USSD or a wallet channel succeeds but leaves nothing the provider can charge when the next period falls due. Monnify can only charge again from a **stored card token**.

The package applies that rule for you:

| Situation                                                                 | Paystack channels offered            | Monnify methods offered |
| ------------------------------------------------------------------------- | ------------------------------------ | ----------------------- |
| `SubscriptionService::subscribeToPlan()` (a plan is always recurring)      | `card`, `bank` + direct debit filter | —                       |
| Payment metadata carries `requires_reusable_authorization`                 | `card`, `bank` + direct debit filter | `CARD`                  |
| Ordinary one-off payment                                                   | Every channel enabled on the account | Every method            |

When `bank` is among the channels, Paystack is also sent `metadata.custom_filters.recurring = true`, so the payer only sees banks that support Direct Debit and the checkout creates a mandate rather than a one-off debit.

Flag a non-plan payment like this:

```php
use Damms005\LaravelMultipay\Models\Payment;

(new CreateNewPayment())->execute(
    $handler->getUniquePaymentHandlerName(),
    $user->id,
    route('dashboard'),
    $transactionReference,
    'NGN',
    'First month',
    '1170',
    [Payment::METADATA_REQUIRES_REUSABLE_AUTHORIZATION => true],
);
```

Channels you request yourself are narrowed, never widened: asking for `['card', 'ussd']` on such a payment yields `['card']`. Change the allow-list with the `PAYSTACK_RECURRING_CHANNELS` environment variable, or the `paystack_recurring_channels` config key:

```php
'paystack_recurring_channels' => ['card'],
```

Direct debit is a Nigeria-only Paystack feature, so accounts outside Nigeria should set the list to `card`.

### Creating a Payment Plan

Before subscribing users, create a payment plan:

```php
use Damms005\LaravelMultipay\Services\SubscriptionService;
use Damms005\LaravelMultipay\Contracts\PaymentHandlerInterface;

$handler = app(PaymentHandlerInterface::class);

$plan = SubscriptionService::createPaymentPlan(
    handler: $handler,
    name: 'Pro Monthly',
    amount: '5000',        // in minor currency unit (e.g., kobo, cents)
    interval: 'monthly',   // 'monthly', 'quarterly', 'biannually', or 'yearly'
    description: 'Pro plan - billed monthly',
    currency: 'NGN'
);
```

This registers the plan with the payment provider and stores it locally in the `payment_plans` table.

If a plan with the same amount, interval, and currency already exists for the handler, use `findOrCreatePaymentPlan` to avoid duplicates:

```php
$plan = SubscriptionService::findOrCreatePaymentPlan(
    handler: $handler,
    amount: '5000',
    interval: 'monthly',
    description: 'Pro plan - billed monthly',
    currency: 'NGN'
);
```

The provider shows the plan name to the payer. Paystack puts it in its charge emails. A new plan gets a name with the amount in major units, for example `Acme monthly (NGN 50)` for 5000 kobo (`Acme` is `config('app.name')`). To use your own name, pass `name:`. If an active plan already has that name, the package adds ` #2`, ` #3` and so on.

### Subscribing a User to a Plan

```php
use Damms005\LaravelMultipay\Services\SubscriptionService;
use Damms005\LaravelMultipay\Contracts\PaymentHandlerInterface;

$handler = app(PaymentHandlerInterface::class);

return SubscriptionService::subscribeToPlan(
    handler: $handler,
    user: $user,
    plan: $plan,
    completionUrl: route('dashboard')
);
```

This redirects the user to the payment gateway. Upon successful payment, a `Subscription` record is created automatically with the appropriate `next_payment_due_date`.

You can optionally provide a custom transaction reference and additional metadata:

```php
return SubscriptionService::subscribeToPlan(
    handler: $handler,
    user: $user,
    plan: $plan,
    completionUrl: route('dashboard'),
    transactionReference: 'MY-CUSTOM-REF-001',
    metadata: ['order_id' => 123],
    displayAmount: '50.00'  // human-readable amount (e.g., naira) — defaults to plan amount if omitted
);
```

### Checking Active Subscriptions

```php
use Damms005\LaravelMultipay\Services\SubscriptionService;

$subscription = SubscriptionService::getActiveSubscriptionFor($user, $plan);

if ($subscription) {
    // User has an active subscription
    // $subscription->next_payment_due_date
}
```

A subscription is considered active if its `status` is `active` **and** its `next_payment_due_date` is in the future. Paused and cancelled subscriptions are excluded.

### Managing Subscriptions (Pause, Cancel, Resume)

Subscriptions can be paused (temporarily suspended, intended to be resumed later), cancelled (permanently stopped), or resumed. Under the hood, both pause and cancel call the provider's "disable" endpoint so the subscription stops renewing; the difference between them is intent, tracked locally via the `status` column. Resume calls the provider's "enable" endpoint.

#### Capturing the provider's subscription code and token

To manage a subscription you need the provider's **subscription code** and **email token**. For Paystack these are delivered on the `subscription.create` webhook (`data.subscription_code` and `data.email_token`) shortly after the first successful charge on a plan. Persist them onto the local `Subscription` with `recordProviderSubscriptionData()`:

```php
use Damms005\LaravelMultipay\Services\SubscriptionService;

// inside your subscription.create webhook handling
SubscriptionService::recordProviderSubscriptionData(
    $subscription,
    subscriptionCode: $request->input('data.subscription_code'),
    emailToken: $request->input('data.email_token'),
);
```

If you did not capture them at creation time, you can retrieve them from the provider (Paystack) via the handler:

```php
$details = $handler->getSubscriptionDetails('SUB_xxxxxxxx');
// ['subscription_code' => ..., 'email_token' => ..., 'status' => ..., 'next_payment_date' => ...]
```

#### Pause, cancel, resume

```php
use Damms005\LaravelMultipay\Services\SubscriptionService;
use Damms005\LaravelMultipay\Contracts\PaymentHandlerInterface;

$handler = app(PaymentHandlerInterface::class); // must implement ManagesSubscriptions (Paystack does)

// Pause — subscription stops renewing, status becomes "paused"
SubscriptionService::pauseSubscription($handler, $subscription);

// Resume — only valid for a paused subscription, status becomes "active"
SubscriptionService::resumeSubscription($handler, $subscription);

// Cancel — subscription stops renewing permanently, status becomes "cancelled"
SubscriptionService::cancelSubscription($handler, $subscription);
```

Each method calls the provider, updates the local `status`, and returns the refreshed `Subscription`. They throw `SubscriptionManagementException` when:

- the handler does not implement `ManagesSubscriptions`,
- the subscription is missing its provider subscription code or email token, or
- you attempt to resume a subscription that is not paused.

Provider-side failures (e.g. an invalid subscription code) bubble up as an `Exception` carrying the provider's message.

### Changing Subscription Seat Count (Quantity)

Handlers that can change the seat count (line-item quantity) on an active subscription implement the `SupportsSubscriptionQuantity` capability contract. Feature-check before you call, so unsupported providers degrade gracefully rather than throw:

```php
use Damms005\LaravelMultipay\Contracts\SupportsSubscriptionQuantity;

if ($handler->supports(SupportsSubscriptionQuantity::CAPABILITY)) {
    /** @var SupportsSubscriptionQuantity $handler */
    $change = $handler->changeSubscriptionQuantity(
        subscriptionCode: $subscription->payment_handler_subscription_code,
        newQuantity: 3,
        emailToken: $subscription->payment_handler_email_token,
        prorationBehavior: SupportsSubscriptionQuantity::PRORATION_CREATE, // or ::PRORATION_NONE
    );

    if ($change->replacedPreviousCode) {
        $subscription->update([
            'payment_handler_subscription_code' => $change->newSubscriptionCode,
            'quantity' => 3,
        ]);
    } else {
        $subscription->update(['quantity' => 3]);
    }
}
```

Provider matrix:

| Provider | `supports()` | Mechanism                                                                                                                                                                                                                             |
| -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Polar    | true         | Native. `PATCH /v1/subscriptions/{id}` with a `seats` field; the subscription code stays the same. Generic proration maps to Polar values (`create_prorations` → `prorate`, `none` → `next_period`).                                  |
| Paystack | true         | Shim. Disables the current subscription, creates a new Plan at `unit_amount × newQuantity`, and creates a fresh subscription on the same customer authorization. Returns `replacedPreviousCode=true` and dispatches `SubscriptionCodeReplaced` — listen for it to migrate any local FK. Paystack cannot prorate; the new subscription's first charge is a full period. |
| Bachs    | false        | Not supported. Bachs exposes no quantity-change endpoint and cancellation is irreversible. `changeSubscriptionQuantity()` throws `UnsupportedOperationException`; fall back to a fresh checkout for the additional seat.              |

The local `Subscription` model has a nullable `quantity` column that consumers should keep in sync with the provider (Polar's `subscription.updated` webhook is wired to do this automatically when it carries a `seats` value).

### Models

**`PaymentPlan`** — represents a recurring billing plan:

| Column                    | Description                       |
| ------------------------- | --------------------------------- |
| `name`                    | Unique plan name                  |
| `amount`                  | Billing amount                    |
| `interval`                | `monthly` or `yearly`             |
| `description`             | Human-readable description        |
| `currency`                | Currency code (e.g., NGN)         |
| `payment_handler_fqcn`    | Payment handler class name        |
| `payment_handler_plan_id` | Plan ID from the payment provider |

**`Subscription`** — represents a user's subscription to a plan:

| Column                              | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| `user_id`                           | The subscribed user                                          |
| `payment_plan_id`                   | FK to `payment_plans`                                        |
| `next_payment_due_date`             | When the next payment is due                                 |
| `metadata`                          | Optional JSON metadata                                       |
| `payment_handler_subscription_code` | Provider's subscription code (required to manage it)         |
| `payment_handler_email_token`       | Provider's email token (required to manage it)               |
| `status`                            | `active`, `paused`, or `cancelled`                           |

On successful payment, `SuccessfulLaravelMultipayPaymentEvent` is fired — listen for this to run any domain-specific logic.

## Payment Conflict Resolution (PCR)

If for any reason, your user/customer claims that the payment they made was successful but that your platform did not reflect such successful payment, this PCR feature enables you to resolve such claims by simply calling:

```php
/**
 * @var Damms005\LaravelMultipay\ValueObjects\ReQuery $outcome
 */
$outcome = LaravelMultipay::reQueryUnsuccessfulPayment($payment)
```

The payment will be re-resolved and the payment will be updated in the database. If the payment is successful, the `SuccessfulLaravelMultipayPaymentEvent` event will be fired, so you can run any domain/application-specific procedures.

## Webhook Payment Notifications (optional)

One of the benefits of this package is to remove the need for you to have to deal with payment webhooks. Depending on your needs, the event handling may suffice for your use case.

If you need webhook notifications from payment providers, use the webhook endpoint provided by this package: `route('payment.external-webhook-endpoint')`.

> If you use this payment notification URL feature, ensure that in the handler for `SuccessfulLaravelMultipayPaymentEvent`, you have not previously handled the event for that same payment.

### Webhook origin verification

The endpoint is public, so every handler that receives provider webhooks verifies that the payload really came from that provider before acting on it. Verification uses the credential you already configured for the provider — there is nothing extra to set up.

| Provider | Header | Digest |
| --- | --- | --- |
| Paystack | `x-paystack-signature` | HMAC SHA512 of the raw body, keyed with `PAYSTACK_SECRET_KEY` |
| Moniepoint (Monnify) | `monnify-signature` | HMAC SHA512 of the raw body, keyed with `MONNIFY_SECRET_KEY` |
| Bachs | `X-Bachs-Signature` (with `X-Bachs-Timestamp`) | keyed with `BACHS_WEBHOOK_SIGNING_SECRET` |
| Polar | `webhook-signature` (with `webhook-id`, `webhook-timestamp`) | keyed with `POLAR_WEBHOOK_SECRET` |

Bachs and Polar also send a timestamp and are rejected outside a five-minute window. Paystack and Monnify sign the body only, so their signatures carry no replay window.

A single endpoint serves every provider, so the handlers distinguish two failure modes:

- **No signature header** raises `UnknownWebhookException`, which the dispatch loop swallows so the next handler gets a turn. This is how a Monnify webhook passes harmlessly through the Paystack handler.
- **A signature header that does not match** raises a plain exception and fails the request loudly. The payload claims to be from that provider but is not signed with your key, so it is either forged or signed by a different integration.

That second case is what catches a stale or swapped key: after you move to a new provider account, webhooks still in flight from the old one no longer verify and are refused rather than silently applied.

Because the digest is taken over the **raw request body**, any middleware that re-encodes the body before the handler sees it will break verification.

## Events

### SuccessfulLaravelMultipayPaymentEvent

If there are additional steps you want to take upon successful payment, listen for `SuccessfulLaravelMultipayPaymentEvent`. This event will be fired whenever a successful payment occurs, with its corresponding `Payment` model.

## Webhook Push Notifications

When a payment succeeds, this package can automatically send a webhook to an external system (e.g. a financial tracking service). This uses [spatie/laravel-webhook-server](https://github.com/spatie/laravel-webhook-server) under the hood.

### Setup

1. Install the webhook server package:

```bash
composer require spatie/laravel-webhook-server
```

2. Set the webhook URL and signing secret in your `.env`:

```env
LARAVEL_MULTIPAY_WEBHOOK_URL=https://your-receiving-app.com/api/webhooks/payments
LARAVEL_MULTIPAY_WEBHOOK_SIGNING_SECRET=your-shared-secret
```

3. Create a class that implements `Damms005\LaravelMultipay\Contracts\WebhookPayloadPackager`:

```php
use Damms005\LaravelMultipay\Models\Payment;
use Damms005\LaravelMultipay\Contracts\WebhookPayloadPackager;

class MyWebhookPayloadPackager implements WebhookPayloadPackager
{
    public function getWebhookPayload(Payment $payment): array
    {
        return [
            'transaction_reference' => $payment->transaction_reference,
            'amount_paid' => $payment->original_amount_displayed_to_user,
            'payment_processor_name' => $payment->payment_processor_name,
            // ...add any app-specific data you need
        ];
    }
}
```

4. Register your packager in a service provider:

```php
config()->set(
    'laravel-multipay.webhook.payload_packager',
    \App\Services\MyWebhookPayloadPackager::class,
);
```

Once configured, every `SuccessfulLaravelMultipayPaymentEvent` will trigger a signed webhook POST to the configured URL with the payload returned by your packager.

### Backfilling Existing Payments

To send existing successful payments to the webhook endpoint:

```bash
php artisan multipay:send-payments-webhook
```

Options:

- `--from=YYYY-MM-DD` — only payments created on or after this date
- `--to=YYYY-MM-DD` — only payments created on or before this date
- `--chunk=100` — number of payments per batch (default: 100)

The command fail-fast aborts after 3 consecutive batch failures.

## Provider-specific notes

The sections below cover setup and behavior specific to individual providers. See the [Currently supported payment handlers](#currently-supported-payment-handlers) list for the full set.

## Bachs

[Bachs](https://bachs.io) supports one-off payments, subscriptions, subscription management, and webhooks.

### Environment / config

```env
BACHS_SECRET_KEY=sk_sandbox_xxxxx
BACHS_BASE_URL=https://sandbox-api.bachs.io  # https://api.bachs.io in production
BACHS_WEBHOOK_SIGNING_SECRET=whsec_xxxxx     # your Bachs webhook endpoint's signing secret
BACHS_PRODUCT_CACHE_ENABLED=true             # cache resolved product ids (default: true)
BACHS_PRODUCT_CACHE_TTL=3600                 # product-cache TTL in seconds (default: 3600)
```

All of the above are also exposed under the `bachs` key of the published config file.

### Required API-key scopes

The secret key must have these scopes:

- `payments:read`, `payments:write`
- `products:read`, `products:write`
- `subscriptions:read`, `subscriptions:write`
- `webhooks:read`, `webhooks:write`

### Amounts

Bachs amounts are **decimal strings** with an ISO currency (e.g. `"75000.00"` / `"USD"`). Do not pass minor units.

### Products

Bachs bills a checkout against a fixed-price product. You can supply a `bachs_product_id` in the payment metadata to bill against a specific product, or omit it to have the handler find-or-create one from the transaction details. Resolved product ids are cached per `BACHS_PRODUCT_CACHE_*`.

### Webhooks

Point your Bachs webhook endpoint at `route('payment.external-webhook-endpoint')`. Requests are verified via the `X-Bachs-Timestamp` and `X-Bachs-Signature` (HMAC-SHA256) headers with a 300s timestamp tolerance. Handled events: `collection.succeeded`, `collection.failed`, `customer.subscription.created`, and `invoice.paid`.

### Subscriptions

Bachs supports create, subscribe, and cancel, but not resume. To reactivate a customer, create a new subscription. See [Managing Subscriptions](#managing-subscriptions-pause-cancel-resume).

## Polar

[Polar](https://polar.sh) supports one-off payments, subscriptions, subscription management, and webhooks.

### Environment / config

```env
POLAR_ACCESS_TOKEN=polar_oat_xxxxx   # Organization Access Token
POLAR_SERVER=sandbox                 # or "production"
POLAR_WEBHOOK_SECRET=polar_whs_xxxxx # your webhook endpoint secret
# POLAR_BASE_URL=                    # optional; else derived from POLAR_SERVER
POLAR_PRODUCT_CACHE_ENABLED=true     # cache resolved product ids (default: true)
POLAR_PRODUCT_CACHE_TTL=3600         # product-cache TTL in seconds (default: 3600)
```

All of the above are also exposed under the `polar` key of the published config file.

The base URL is derived from `POLAR_SERVER`: `sandbox` → `https://sandbox-api.polar.sh`, `production` → `https://api.polar.sh`. Set `POLAR_BASE_URL` to override.

### Authentication

Auth uses a Bearer **Organization Access Token** (`Authorization: Bearer polar_oat_…`), set via `POLAR_ACCESS_TOKEN`.

### Amounts

Polar amounts are **integer minor units (cents)** with a **lowercase** ISO currency (`"usd"`). Do not pass decimal amounts.

### Products

Polar bills a checkout against a fixed-price product. You can supply a `polar_product_id` in the payment metadata to bill against a specific product, or omit it to have the handler find-or-create one from the transaction details. Resolved product ids are cached per `POLAR_PRODUCT_CACHE_*`.

### Webhooks

Point your Polar webhook endpoint at `route('payment.external-webhook-endpoint')`. Requests are verified per the [Standard Webhooks](https://www.standardwebhooks.com) spec using the `webhook-id`, `webhook-timestamp`, and `webhook-signature` headers with a 300s timestamp tolerance. Handled events: `order.paid`, `order.refunded`, `subscription.created`/`active`/`uncanceled`/`resumed`, and `subscription.canceled`/`revoked`/`paused`.

### Subscriptions

Polar supports create, subscribe, cancel, and resume. See [Managing Subscriptions](#managing-subscriptions-pause-cancel-resume).

## Moniepoint (Monnify)

[Moniepoint](https://moniepoint.com) collects online payments through its gateway, [Monnify](https://monnify.com). The handler supports one-off payments, direct debit mandates, stored card tokens, and webhooks. It does **not** support server-side payment plans or subscriptions — see [Recurring collection](#recurring-collection) below.

### Environment / config

```env
MONNIFY_API_KEY=MK_TEST_xxxxx
MONNIFY_SECRET_KEY=xxxxx
MONNIFY_CONTRACT_CODE=xxxxx
MONNIFY_BASE_URL=https://sandbox.monnify.com # https://api.monnify.com in production
MONNIFY_WALLET_ACCOUNT_NUMBER=xxxxxxxxxx     # settlement wallet, required for direct debit
MONNIFY_TOKEN_CACHE_ENABLED=true             # cache the OAuth access token (default: true)
MONNIFY_TOKEN_CACHE_SAFETY_MARGIN=60         # seconds to expire the cached token early (default: 60)
```

All of the above are also exposed under the `monnify` key of the published config file.

### Authentication

Monnify uses OAuth2 client credentials: the API key and secret key are Basic-auth'd against `api/v1/auth/login` to obtain a bearer token, which is then sent on every request. The handler caches that token per `MONNIFY_TOKEN_CACHE_*` (keyed by base URL and API key, so sandbox and production tokens never collide) and re-authenticates once automatically if a call comes back unauthorised.

Monnify replies `200 OK` on business failures, so the client checks the `requestSuccessful` flag in the body as well as the HTTP status.

### Amounts

Monnify amounts are **decimal strings** in the major unit (e.g. `"3900.00"` / `"NGN"`). Do not pass minor units (kobo).

### Recurring collection

Monnify does not own a renewal clock. Unlike Paystack, there is no provider-side plan that charges the customer every month — **your application decides when a period is due and initiates the charge**. Two rails are available:

| Rail                | Contract                   | First charge | Notes                                             |
| ------------------- | -------------------------- | :----------: | ------------------------------------------------- |
| Stored card token   | `ChargesStoredInstruments` | ✅           | Tokenised from a completed card payment           |
| Direct debit mandate| `ManagesMandates`          | ❌           | Renewals only; needs bank activation before use   |

A mandate can **never** collect the first payment: after the payer authorises it, the bank takes anywhere from five minutes to 48 hours to activate it. Collect the first payment through an ordinary checkout (card or bank transfer) and use the mandate for subsequent periods.

Because only a card can be tokenised, a checkout whose payment carries the `requires_reusable_authorization` metadata key is offered `CARD` alone — any `monnify_payment_methods` value on the same payment is ignored. See [Channels that can be charged again](#channels-that-can-be-charged-again).

### Stored card tokens

After a successful card payment, pull the reusable token off the transaction and charge it later:

```php
use Damms005\LaravelMultipay\Contracts\ChargesStoredInstruments;

$handler = app(PaymentHandlerInterface::class); // must implement ChargesStoredInstruments

$token = $handler->extractStoredInstrumentToken($transactionReference);

$result = $handler->chargeStoredInstrument(
    token: $token,
    payerEmailAtTokenization: $user->email,
    amount: '3900.00',
    paymentReference: $newReference,
    narration: 'Monthly subscription',
);
```

The token and the email it was created with are a pair — Monnify rejects the charge if you send the token with a different email.

### Direct debit mandates

```php
use Damms005\LaravelMultipay\Contracts\ManagesMandates;
use Damms005\LaravelMultipay\ValueObjects\MandateRequest;

$handler = app(PaymentHandlerInterface::class); // must implement ManagesMandates

$mandate = $handler->createMandate(new MandateRequest(...));
// send $mandate->authorizationUrl to the payer, then poll:
$mandate = $handler->getMandateStatus($mandate->reference);

if ($mandate->status->isDebitable()) {
    $result = $handler->debitMandate($mandate->reference, '3900.00', $reference, 'Monthly subscription');
}
```

Mandate authorisation is fully digital — the payer either follows an authorisation link and enters an OTP, or sends a small token transfer from the account being mandated, depending on their bank. Create the mandate as open-ended so it has no end date; the authorisation window is a **one-time setup deadline**, not a recurring re-approval.

`MandateStatus` and `DebitOutcome` classify what came back. `DebitOutcome::isRetryable()`, `retryAfterHours()`, and `requiresNewInstrument()` let you drive dunning without pattern-matching provider strings yourself.

### Webhooks

Point your Monnify webhook endpoint at `route('payment.external-webhook-endpoint')`. Requests are verified with the `monnify-signature` header (HMAC-SHA512 of the raw body, keyed by `MONNIFY_SECRET_KEY`). Handled event: `SUCCESSFUL_TRANSACTION`.

Monnify only sends webhooks for **successful** transactions. Failures are never pushed, so poll `getDebitStatus()` for any debit you initiated and did not hear back about.

## Paystack Terminal

[Paystack Terminal](https://paystack.com/terminal/) allows you to process payments on physical payment terminals. This feature is useful for point-of-sale (POS) systems and retail environments.

### Prerequisites

1. Ensure you have `PAYSTACK_SECRET_KEY` configured in your `.env` file
2. Obtain your Terminal ID from [Paystack Dashboard](https://dashboard.paystack.co/#/settings/terminals)
3. Set the `PAYSTACK_TERMINAL_ID` in your `.env` file:

```env
PAYSTACK_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxxx
PAYSTACK_TERMINAL_ID=xxxxxxxxxxxxxxxxxxxxx
```

Alternatively, you can set the Terminal ID dynamically in your session:

```php
session(['multipay::paystack_terminal_id' => 'your_terminal_id']);
```

### Usage

The Paystack Terminal functionality is provided via the `Terminal` class:

```php
use Damms005\LaravelMultipay\Services\PaymentHandlers\PaystackTerminal\Terminal;

$terminal = app(Terminal::class);
```

### Creating a Payment Request

Create a payment request that can be pushed to a terminal:

```php
$payment = $terminal->createPaymentRequest(
    model: 'App\Models\User',
    modelId: 123,
    email: 'customer@example.com',
    description: 'Product purchase',
    amount: 50000  // Amount in kobo (50,000 kobo = 500 NGN)
);
```

This creates a payment record and returns a `Payment` model instance with the payment details stored in metadata.

### Checking Terminal Status

Verify that the terminal hardware is online and ready before pushing payments:

```php
try {
    $status = $terminal->waitForTerminalHardware();
    // Terminal is online
} catch (\Exception $e) {
    // Terminal is offline or not configured
}
```

### Pushing Payment to Terminal

Send a payment request to the terminal for processing:

```php
try {
    $eventId = $terminal->pushToTerminal($payment);
    // Payment has been pushed to terminal
} catch (\Exception $e) {
    // Failed to push to terminal
}
```

The returned `$eventId` can be used to track the payment request delivery status.

### Verifying Terminal Receipt

Confirm that the terminal received the payment request (within 48 hours of creation):

```php
try {
    $result = $terminal->terminalReceivedPaymentRequest($eventId);
    // Terminal has received the payment request
} catch (\Exception $e) {
    // Could not verify receipt
}
```

### Error Handling

The Terminal class throws `\Exception` on failures. Common scenarios include:

- Terminal ID not configured
- Terminal hardware offline
- Invalid payment request data
- Network errors communicating with Paystack API

Always wrap Terminal method calls in try-catch blocks for proper error handling.

## Testing

```bash
composer test
```

## Credits

This package is made possible by the nice works done by the following awesome projects:

- [yabacon/paystack-php](https://github.com/yabacon/paystack-php)
- [kingflamez/laravelrave](https://github.com/kingflamez/laravelrave)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
