# Changes since RabbitMQ 3.7.12

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12`:

* Revert error handling removal for backwards compatibility. ([`42dcc9557`](https://github.com/rabbitmq/rabbitmq-server/commit/42dcc9557e86021f504096b6c72b5fc20301dfbf))
* Do not fail on bind/unbind operations if the binding records are inconsistent. ([`e653f5007`](https://github.com/rabbitmq/rabbitmq-server/commit/e653f5007768760f0ddd45f610e3b34466b3a1c9))
* Cosmetics, reduce delta with master ([`a38d77187`](https://github.com/rabbitmq/rabbitmq-server/commit/a38d77187ded3055c2ba46f6f9cb1d733849b641))
* Filter duplicate default exchange binding in `rabbit_binding:list_for_destination/1` ([`f4a893e28`](https://github.com/rabbitmq/rabbitmq-server/commit/f4a893e281c53b40d7133cf783ddd40456403fe3))
* Recover bindings for all durable queues including failed to recover ([`02d88dfd4`](https://github.com/rabbitmq/rabbitmq-server/commit/02d88dfd4e0641e7e8b5e00f4dbc903c589bc32e))
* Backport implicit bindings for forward-compatibility with 3.8. ([`501027a0d`](https://github.com/rabbitmq/rabbitmq-server/commit/501027a0d74e6c63914e49efa84e1c0ea65d17a9))

# Changes since RabbitMQ 3.7.12

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12`:

* Revert error handling removal for backwards compatibility. ([`42dcc9557`](https://github.com/rabbitmq/rabbitmq-server/commit/42dcc9557e86021f504096b6c72b5fc20301dfbf))
* Do not fail on bind/unbind operations if the binding records are inconsistent. ([`e653f5007`](https://github.com/rabbitmq/rabbitmq-server/commit/e653f5007768760f0ddd45f610e3b34466b3a1c9))
* Cosmetics, reduce delta with master ([`a38d77187`](https://github.com/rabbitmq/rabbitmq-server/commit/a38d77187ded3055c2ba46f6f9cb1d733849b641))
* Filter duplicate default exchange binding in `rabbit_binding:list_for_destination/1` ([`f4a893e28`](https://github.com/rabbitmq/rabbitmq-server/commit/f4a893e281c53b40d7133cf783ddd40456403fe3))
* Recover bindings for all durable queues including failed to recover ([`02d88dfd4`](https://github.com/rabbitmq/rabbitmq-server/commit/02d88dfd4e0641e7e8b5e00f4dbc903c589bc32e))
* Backport implicit bindings for forward-compatibility with 3.8. ([`501027a0d`](https://github.com/rabbitmq/rabbitmq-server/commit/501027a0d74e6c63914e49efa84e1c0ea65d17a9))
