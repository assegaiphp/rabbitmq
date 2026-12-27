<div align="center" style="padding-bottom: 48px">
    <a href="https://assegaiphp.com/" target="blank"><img src="https://assegaiphp.com/images/logos/logo-cropped.png" width="200" alt="Assegai Logo"></a>
</div>

<p align="center">
  <a href="https://github.com/assegaiphp/rabbitmq/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/assegaiphp/rabbitmq?display_name=tag&sort=semver&style=flat-square"></a>
  <a href="https://github.com/assegaiphp/rabbitmq/actions/workflows/php.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/assegaiphp/rabbitmq/php.yml?branch=main&label=tests&style=flat-square"></a>
  <img alt="PHP 8.4+" src="https://img.shields.io/badge/PHP-8.4%2B-777BB4?style=flat-square&logo=php&logoColor=white">
  <a href="https://github.com/assegaiphp/rabbitmq/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/assegaiphp/rabbitmq?style=flat-square"></a>
  <img alt="Status active" src="https://img.shields.io/badge/status-active-10b981?style=flat-square">
</p>

<p align="center">RabbitMQ queue support for AssegaiPHP applications.</p>

## Description

This package integrates [RabbitMQ](https://www.rabbitmq.com/) with AssegaiPHP through [PhpAmqpLib](https://github.com/php-amqplib/php-amqplib). It serializes queued domain jobs, hydrates them for typed processors, and settles deliveries according to the processor outcome.

## Contribution workflow

For commit and pull request conventions in this repo, see:

- [docs/commit-and-pr-guidelines.md](./docs/commit-and-pr-guidelines.md)

## Installation

RabbitMQ 1.2.1 requires AssegaiPHP Common 0.11.4 or a later 0.11 patch. Install it with Composer:

```bash
$ composer require "assegaiphp/rabbitmq:~1.2.1" --with-all-dependencies
```

## Compatibility

| RabbitMQ package | AssegaiPHP Common |
| --- | --- |
| `1.2.1` | `~0.11.4` |
| `1.2.0` | `^0.10.1 \|\| ~0.11.0` |
| `1.1.2` | `^0.10.1` |
| `1.1.1` | `^0.10.1` |
| `1.1.0` | `^0.10.0` |
| `1.0.1` | `^0.9.0` |
| `1.0.0` | `^0.4` |

Upgrade this package and its coordinated first-party dependencies together when moving between AssegaiPHP release lines.

Adapter `1.2.1` requires Common `~0.11.4` and phpseclib `^3.0.60` so consumer dependency resolution selects the patched dependency lines. Common 0.10 and Common 0.11.0–0.11.3 are no longer supported. See the [1.2.1 upgrade notes](docs/releases/1.2.1.md).

## Configuration

Register the driver and its connections in `config/queues.php`:

```php
<?php

use Assegai\Rabbitmq\RabbitMQQueue;

return [
  'drivers' => [
    'rabbitmq' => RabbitMQQueue::class,
  ],
  'connections' => [
    'rabbitmq' => [
      'notifications' => [
        'host' => 'localhost',
        'port' => 5672,
        'username' => 'guest',
        'password' => 'guest',
        'vhost' => '/',
        'exchange_name' => 'notifications',
        'exchange_type' => 'direct',
        'exchange_durable' => true,
        'exchange_auto_delete' => false,
        'routing_key' => 'notifications',
        'passive' => false,
        'durable' => true,
        'exclusive' => false,
        'auto_delete' => false,
        'no_acknowledgement' => false,
        'requeue_on_failure' => true,
      ],
    ],
  ],
];
```

Queue references use the `driver.connection` format, such as `rabbitmq.notifications`.

Creating or injecting a queue is configuration-only. The driver opens the AMQP connection, declares the queue, and configures its exchange binding on the first broker operation. This allows an HTTP application to boot while RabbitMQ is temporarily unavailable; the operation that needs RabbitMQ receives the connection error and a later operation can retry.

Manual acknowledgement is the safe default. A successful processor call acknowledges the delivery. A decoding or processor failure nacks it and requeues it unless `requeue_on_failure` is `false`.

When `exchange_name` is non-empty, the driver declares that exchange and binds the queue using `routing_key`. With an empty exchange name, it publishes directly to the queue name.

## Producing jobs

Inject a configured queue using `#[InjectQueue]` and add a domain job:

```php
<?php

use Assegai\Common\Interfaces\Queues\QueueInterface;
use Assegai\Core\Attributes\Injectable;
use Assegai\Core\Queues\Attributes\InjectQueue;

final readonly class NotificationJob
{
  public function __construct(
    public string $recipient,
    public string $message,
  ) {
  }
}

#[Injectable]
readonly class NotificationsService
{
  public function __construct(
    #[InjectQueue('rabbitmq.notifications')] private QueueInterface $queue,
  ) {
  }

  public function send(NotificationJob $job): void
  {
    $this->queue->add($job);
  }
}
```

The driver writes a versioned JSON envelope containing the job class and payload.

## Consuming jobs

Define an injectable processor whose method declares the job type it accepts:

```php
<?php

use Assegai\Core\Attributes\Injectable;
use Assegai\Core\Queues\Attributes\QueueProcessor;

#[Injectable]
#[QueueProcessor('rabbitmq.notifications')]
final class NotificationsProcessor
{
  public function process(NotificationJob $job): void
  {
    // Handle the notification.
  }
}
```

Register the processor in its module's provider list so the Console can discover it. The worker validates the envelope class against the processor parameter and hydrates the domain object before invocation. Legacy JSON messages are hydrated when the processor declares a concrete class; a processor typed only as `object` receives `stdClass`.

Generate a processor with the Console when you want a starter class:

```bash
$ assegai g qp notifications --queue=rabbitmq.notifications
$ assegai g qp notifications --queue=rabbitmq.notifications --job=Jobs/NotificationJob
```

## Running workers

Discover and run queue processors with the Assegai Console:

```bash
$ assegai queue:list
$ assegai queue:work rabbitmq.notifications
```

Process at most one available job and exit with `--once`:

```bash
$ assegai queue:work rabbitmq.notifications --once
```

If multiple processors target the same queue, use `--processor` to select one. See the [AssegaiPHP queue guide](https://assegaiphp.com/guide/advanced-topics/queues-and-background-jobs) for application-level worker guidance.

## Subclassing the driver

Override the protected `getChannel()` method to supply an AMQP channel. It connects lazily and reuses the active transport. Override `createConnection()` when only connection creation needs customization.

Since 1.2.1, `channel()` is deprecated in favor of `getChannel()`. Existing calls and subclass overrides of `channel()` remain supported through 1.3.x; removal is scheduled for 1.4.0. Migrate overrides and `parent::channel()` calls together to `getChannel()` and `parent::getChannel()`.

## Testing

Run the package test suite with Composer:

```bash
$ composer test
```

## Resources

- [RabbitMQ documentation](https://www.rabbitmq.com/documentation.html)
- [PhpAmqpLib](https://github.com/php-amqplib/php-amqplib)
- [AssegaiPHP framework](https://github.com/assegaiphp/framework)

## Support

Assegai is an MIT-licensed open source project. It can grow thanks to sponsors and support by the amazing backers. If you'd like to join them, please [read more here](https://assegaiphp.com/support).

## Stay in touch

- Author - [Andrew Masiye](https://twitter.com/feenix11)
- Website - [https://assegaiphp.com](https://assegaiphp.com/)
- Twitter - [@assegaiphp](https://twitter.com/assegaiphp)

## License

Assegai is [MIT licensed](LICENSE).
