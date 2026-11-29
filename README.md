# BillionSend PHP SDK

The official PHP client for the [BillionSend](https://billionsend.com) email API: send email, run inboxes for people and agents, stream inbox events, verify webhooks, and manage domains, contacts and broadcasts.

- Every API operation (266), generated from the BillionSend OpenAPI document.
- Errors as classes, all `BillionSendError`s with the status, the API's error name and the request id.
- Safe sends: every send carries an `Idempotency-Key`, so retries after a timeout never send twice.
- Generators for every list, and live inbox events with automatic resume.
- PHP 8.1 or later, no dependencies beyond `ext-curl` and `ext-json`.

Documentation: [billionsend.com/docs](https://billionsend.com/docs) · Source: [github.com/billionsend/billionsend-php](https://github.com/billionsend/billionsend-php)

## Install

Needs PHP 8.1 or later with the `curl` and `json` extensions, and nothing else.

```bash
composer require billionsend/billionsend-php
```

## Quick start

Create an API key on the dashboard (it starts with `bs_`) and pass it to the client, or set `BILLIONSEND_API_KEY`:

```php
use BillionSend\Client;

$client = new Client(); // reads BILLIONSEND_API_KEY
// or: new Client('bs_...')

$sent = $client->emails->send([
    'from' => 'Acme <hello@acme.dev>',
    'to' => ['ana@example.com'],
    'subject' => 'Welcome to Acme',
    'html' => '<p>Glad you are here.</p>',
]);
echo $sent['id'];
```

`BILLIONSEND_BASE_URL` (or `'base_url'` in the options) points the client at another API host. A key restricted to one inbox is what an agent should hold; see [API keys](https://billionsend.com/docs/api-keys).

## How the methods are named

Every operation is a method, named after its `operationId`: the dotted path is the chain of services. `emails.send` is `$client->emails->send()`, `emails.receiving.attachments.list` is `$client->emails->receiving->attachments->list()`, `inboxes.threads.labels.set` is `$client->inboxes->threads->labels->set()`. The one operation that also has sub-operations, `emails.metrics`, is `$client->emails->metrics->get()` beside `->links()`, `->countries()` and `->clients()`.

A method takes the path parameters in order, then the request body, then the query and header parameters (`$params`), then the call's options; each is there only when the operation has it. Bodies and answers are associative arrays: the JSON the [API reference](https://billionsend.com/docs) describes, field for field. List parameters can be PHP lists; they go comma-separated in one key. The client checks no body or parameter against a schema, so a field or parameter newer than this release can be passed as it is, and an answer shows every field the API sends. The two operations that take an `x-batch-validation` header (`emails->batch` and `contacts->batch->create`) read it from `$params`: `$client->emails->batch($emails, ['x-batch-validation' => 'permissive'])`.

```php
$page = $client->emails->list(['limit' => 50]);
foreach ($page['data'] as $email) {
    echo $email['id'], ' ', $email['subject'], "\n";
}
```

## Custom events and uploads

`events->send` records an event for a contact and starts the automations that wait for it; like a send, it always carries an `Idempotency-Key`:

```php
$client->events->send(['event' => 'user.signed_up', 'email' => 'ana@example.com', 'payload' => ['plan' => 'pro']]);
```

`contacts->imports->create` and the two logo uploads (`brand->logo->upload`, `domains->unsubscribePage->logo->upload`) send `multipart/form-data`. A file is its content as a string, an open stream, or a `BillionSend\FileUpload` (`new FileUpload($content, $filename, $contentType)`, `FileUpload::fromPath($path)`). Array fields such as `column_map` are encoded as JSON for you:

```php
use BillionSend\FileUpload;

$import = $client->contacts->imports->create([
    'file' => FileUpload::fromPath('contacts.csv'),
    'column_map' => ['email' => 'Email', 'first_name' => 'First Name'],
]);
$status = $client->contacts->imports->get($import['id'])['status'];

$client->brand->logo->upload(['file' => FileUpload::fromPath('logo.png')]); // PNG, JPEG or WebP, at most 2 MiB
```

## Receive mail in an agent loop

Open an inbox's event stream and act on each new message. The stream reconnects on its own with `Last-Event-ID`, replaying what happened while it was away; keep `$stream->lastEventId()` and pass it back as `'last_event_id'` to resume after a restart too. A `StreamGapEvent` means the stream resumed from a position older than the server keeps (24 hours): read the lists again.

```php
use BillionSend\InboxStreamEvent;
use BillionSend\StreamGapEvent;

$stream = $client->inboxes->events->streamInbox('support@acme.dev', ['types' => 'inbox.email.received']);
foreach ($stream as $event) {
    if ($event instanceof StreamGapEvent) {
        continue; // events may be missing: read the threads list again
    }
    if ($event->event !== 'inbox.email.received') {
        continue; // inbox.deleted and inbox.expired arrive whatever 'types' asks for
    }
    $data = $event->payload(); // thread_id, email_id, ...
    $client->inboxes->threads->emails->reply($event->inboxId(), $data['thread_id'], $data['email_id'], [
        'text' => 'Thanks, we are on it.',
    ]);
}
```

One inbox's stream ends after that inbox's `inbox.deleted` or `inbox.expired`; `$client->inboxes->events->stream()` follows every inbox the key can read. The options `'reconnect' => false`, `'max_reconnects'` (reconnects that may fail in a row, default 5; one that opens the stream resets the count) and `'reconnect_delay'` (seconds, default 1; the server's `retry` overrides it) tune the reconnects; a connection silent for a minute (the server sends a keep-alive every 15 seconds) counts as dropped; a reconnect the API refuses with a `Retry-After` waits that long (longer than 60 seconds: that error is thrown at once). After the last reconnect the loop throws its error: the API's answer as its own class (`RateLimitError`, `APIError`), or an `APIConnectionError` when the API could not be reached; an error a retry cannot fix (a revoked key) is thrown at once.

## Lists

Every cursor-paginated list has an `...All()` generator that fetches pages as you go: forward from `'after'`, or backward when `'before'` is set.

```php
foreach ($client->emails->listAll(['limit' => 100]) as $email) {
    echo $email['id'], "\n";
}
```

## An agent that pays from its own wallet

`$client->agent->wallet->topup()` needs no API key: the wallet that pays is the account. The first answer is a `402` whose `PAYMENT-REQUIRED` header is the [x402](https://x402.org) challenge; sign it with your x402 client and repeat the request with the signed payment in the `PAYMENT-SIGNATURE` header. The first top-up of a wallet opens its account and returns its key once; `$client->agent->wallet->get()` reads the balance after that.

```php
use BillionSend\Client;
use BillionSend\Exception\BillionSendError;

$client = new Client(); // no key yet
try {
    $paid = $client->agent->wallet->topup(['amount' => 5]); // whole US dollars: 5, 10, 20 or 50
} catch (BillionSendError $e) {
    if ($e->getStatusCode() !== 402) {
        throw $e;
    }
    $signed = sign($e->getResponseHeaders()['payment-required']); // your x402 client
    $paid = $client->agent->wallet->topup(['amount' => 5], ['headers' => ['PAYMENT-SIGNATURE' => $signed]]);
}

$agent = new Client($paid['api_key']); // returned once, by the wallet's first top-up
echo $agent->agent->wallet->get()['balance_micros'];
```

## Pods

A platform that gives its own customers email creates one pod per customer: its inboxes, domains, webhooks and keys are isolated from every other pod's. `client_id` is your id for the tenant, and a repeat create with it answers the live pod.

```php
$pod = $client->pods->create(['name' => 'Acme Inc.', 'client_id' => 'customer_12345']);
$key = $client->apiKeys->create(['name' => 'acme', 'pod_id' => $pod['id']]); // reaches only this pod
$inbox = $client->inboxes->create(['username' => 'support', 'pod_id' => $pod['id']]);
$usage = $client->pods->usage->get('customer_12345'); // a pod is read by its id or its client_id
```

## Calendar, AI editor and semantic search

Every inbox has a calendar: invitations that arrive by mail land in it and events you create can invite attendees. A write takes the etag you read as `'If-Match'` in `$params` and the API answers `412` when the resource changed since. `$client->templates->ai->draft()` drafts a template from a prompt or a page and `->review()` checks one before it is sent. Thread search takes `'mode'`: `'text'` (the default), `'semantic'` or `'hybrid'`, the last two on an inbox with `semantic_search` switched on.

```php
$event = $client->inboxes->calendar->createEvent('support@acme.dev', [
    'title' => 'Onboarding call',
    'start' => '2026-12-10T15:00:00',
    'end' => '2026-12-10T15:30:00',
    'timezone' => 'Europe/Paris',
    'attendees' => [['email' => 'ana@example.com']],
]);
$agenda = $client->inboxes->calendar->getAgenda('support@acme.dev', [
    'after' => '2026-12-10T00:00:00Z',
    'before' => '2026-12-17T00:00:00Z',
]);
$client->inboxes->calendar->respondToEvent('support@acme.dev', $event['event_id'], ['status' => 'accepted'], ['If-Match' => $event['etag']]);

$draft = $client->templates->ai->draft(['prompt' => 'A welcome email for new customers of a bike shop']);
$review = $client->templates->ai->review(['subject' => 'Welcome', 'html' => '<p>Hi {{{FIRST_NAME}}}</p>']);
$found = $client->inboxes->threads->search('support@acme.dev', ['query' => 'refund for a late parcel', 'mode' => 'hybrid']);
```

## Testing

`delivered@test.billionsend.com`, `bounced@test.billionsend.com`, `complained@test.billionsend.com` and `delayed@test.billionsend.com` answer the way a real mailbox would without sending anything, so your code and webhooks can be tested with no risk to your reputation (add `+label` to tell tests apart).

## Errors

A failed call throws one of `ValidationError` (400, 422), `AuthenticationError` (401, or no key configured), `PermissionDeniedError` (403), `NotFoundError` (404), `ConflictError` (409), `RateLimitError` (429, with `getRetryAfter()` in seconds), `APIError` (5xx, also with `getRetryAfter()`), `APIConnectionError` (no answer) or `APITimeoutError` (the attempt timed out), all in `BillionSend\Exception` and all `BillionSendError`s. Any other status (such as 402 or 413) is a plain `BillionSendError`, as are the SDK's own failures such as an answer that is not JSON or a list page that is not a list (`application_error`):

```php
use BillionSend\Exception\BillionSendError;
use BillionSend\Exception\NotFoundError;

try {
    $email = $client->emails->get($id);
} catch (NotFoundError) {
    // no such email
} catch (BillionSendError $e) {
    error_log(sprintf('%s %s: %s (request %s)', $e->getStatusCode(), $e->getErrorName(), $e->getMessage(), $e->getRequestId()));
}
```

Some mistakes are caught before anything is sent: an empty, `.` or `..` path parameter (`BillionSendError`), a header value with a non-ASCII or control character, such as an idempotency key (`BillionSendError` named `invalid_header`), and a control character in the API key or an upload field of the wrong type (`InvalidArgumentException`).

`getErrorName()` is the API's error name (such as `validation_error`); `getRequestId()` is the answer's `x-request-id`, the request on the dashboard's Logs page; `getResponseHeaders()` is the failed answer's headers with lower-case names (empty when there was no answer), such as the `payment-required` challenge of a 402.

## Importing a message

`inboxes->messages->import($inbox, $message, ['received_at' => ...])` moves one historic message into an inbox. `$message` is the RFC 5322 text as a string; it is sent as `message/rfc822`, as it is, and like an upload it is not repeated after a 5xx or a lost answer (a 429 is still retried). `received_at` is required, `thread_key` groups messages into one thread and `read` marks it read. Sending the same bytes to the same inbox again answers `status: duplicate` and changes nothing.

```php
$client->inboxes->messages->import('support@acme.dev', (string) file_get_contents('old-1.eml'), ['received_at' => '2024-05-01T10:00:00Z']);
```

## Retries and idempotency

A 429 is retried for every request (the API answers it before it writes anything). 5xx, timeouts and network failures are retried only for requests safe to repeat: `GET`, `PUT` and `DELETE`, the eight sending operations and `events->send`, which always carry an `Idempotency-Key`, and any request you give a key. An upload without a key is not repeated after them, whatever its method. `'max_retries'` (default 2) bounds the retries of one call. A sending operation's retries reuse one key, so a retry after a timeout never sends twice; a `409 concurrent_idempotent_requests` (the first attempt still in progress) is retried too. The wait is the server's `Retry-After` when it sends one (longer than 60 seconds: the error is thrown instead), otherwise an exponential backoff with jitter from 0.5 s, at most 8 seconds. Each attempt is bounded by `'timeout'` (seconds, default 60).

Pass your own key to make a send safe across calls and processes too:

```php
$client->emails->send($email, ['idempotency_key' => "welcome/$userId"]);
```

The last argument of every method takes these options: `'idempotency_key'`, `'headers'`, `'timeout'`, `'max_retries'`, and `'response_headers' => &$headers` to get the answer's headers back. The client's own options are `'base_url'`, `'timeout'`, `'max_retries'`, `'headers'` and `'transport'` (any `BillionSend\Transport`, to send through your own HTTP stack).

## Verify webhooks

Pass the raw body, the request headers and the endpoint's `whsec_` secret. The signature (HMAC-SHA256, any of the signatures a secret rotation sends) and the timestamp (within 5 minutes) are checked before the event is parsed:

```php
use BillionSend\Exception\WebhookVerificationError;
use BillionSend\Webhook;

try {
    $event = Webhook::verify(file_get_contents('php://input'), getallheaders(), getenv('BILLIONSEND_WEBHOOK_SECRET'));
} catch (WebhookVerificationError) {
    http_response_code(400);
    exit;
}
if ($event['type'] === 'inbox.email.received') {
    // ...
}
```

The `whsec_` secret is returned when you create the endpoint, and again by `$client->webhooks->get($id)`. Rotate it with `$client->webhooks->rotateSigningSecret($id, ['overlap_hours' => 24])`: while two secrets are live, a delivery carries a signature for each and either verifies it.

## Development

The service classes are generated from `openapi/api.openapi.json`, a snapshot of the published API document:

```bash
composer install
php bin/sync-openapi.php     # refresh the snapshot (or --from <path>)
php bin/generate.php         # regenerate src/Service, src/ClientServices.php and the coverage calls
vendor/bin/phpunit
```

The coverage test calls every operation of the snapshot through the SDK against a transport that knows only the snapshot's operations: a new operation without a method, or a method that reaches anything else, fails it.

## Releasing

Packagist reads versions from this repository's tags. It learns of a new tag from the repository's Packagist webhook (Settings → Webhooks: payload URL `https://packagist.org/api/github?username=<Packagist user>`, content type `application/json`, secret: that user's Packagist API token, push events), or from the update API when no webhook is set:

```bash
curl -X POST "https://packagist.org/api/update-package?username=<Packagist user>&apiToken=<API token>" \
  -H "Content-Type: application/json" \
  -d '{"repository":{"url":"https://github.com/billionsend/billionsend-php"}}'
```

1. Set `VERSION` in `src/Version.php`, add the version to `CHANGELOG.md`, and commit.
2. Tag the commit `v<VERSION>` (for example `v0.1.0`) and push the tag.
3. Run the `release` workflow (Actions → release → Run workflow) on that tag. It refuses a tag that does not name `src/Version.php`'s version, runs the checks and creates the GitHub release. With the webhook, Packagist has the version within a minute of the tag's push (otherwise run the update call above); `composer require billionsend/billionsend-php:^<VERSION>` installs it.

## License

MIT
