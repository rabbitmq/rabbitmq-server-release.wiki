# Changes since RabbitMQ 3.7.22-rc.2

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.22`:

* rabbit_channel: Restore start_link/11 for backward compatibility ([`5d3700584`](https://github.com/rabbitmq/rabbitmq-server/commit/5d37005847387475a4ddd2a366a515887c65379b))
* Adapt authn/authz context propagation test to 3.7.x ([`16c02bf76`](https://github.com/rabbitmq/rabbitmq-server/commit/16c02bf7644d887eb489a688c8485b1487ea400e))
* Add test for authn/authz context propagation ([`fcc458d0d`](https://github.com/rabbitmq/rabbitmq-server/commit/fcc458d0daaf7e9da9510dc6a4295299142b4b41))
* Remove log statement ([`bf9ac909f`](https://github.com/rabbitmq/rabbitmq-server/commit/bf9ac909fda2379d6676c7f3156d7595079f6cf3))
* Drop channel source, correct optional variable extraction ([`2344cd19d`](https://github.com/rabbitmq/rabbitmq-server/commit/2344cd19d92b9b580ccfe11537fa584abe5670ea))
* avoid synchronous call to a connection process from a channel process ([`54986c20a`](https://github.com/rabbitmq/rabbitmq-server/commit/54986c20a6325027bf2e00994146eefcfb22aa6d))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.22`:

* Run down queue queries immediately after forcing vhost failure ([`62df694b`](https://github.com/rabbitmq/rabbitmq-management/commit/62df694bbb0a1424008f8d52349ae64eccaaac4b))
* pass authorisation context instead of channel source ([`76e2b373`](https://github.com/rabbitmq/rabbitmq-management/commit/76e2b373321da26e071f07b7d85dff370c037996))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.22-rc.2`:

* Add package changelog entries for 3.7.22 ([`0fcc8a2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0fcc8a2e90bf6cb521f1de0697800d07eddf8325))

# Changes since RabbitMQ 3.7.21

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.22`:

* rabbit_channel: Restore start_link/11 for backward compatibility ([`5d3700584`](https://github.com/rabbitmq/rabbitmq-server/commit/5d37005847387475a4ddd2a366a515887c65379b))
* Adapt authn/authz context propagation test to 3.7.x ([`16c02bf76`](https://github.com/rabbitmq/rabbitmq-server/commit/16c02bf7644d887eb489a688c8485b1487ea400e))
* Add test for authn/authz context propagation ([`fcc458d0d`](https://github.com/rabbitmq/rabbitmq-server/commit/fcc458d0daaf7e9da9510dc6a4295299142b4b41))
* Remove log statement ([`bf9ac909f`](https://github.com/rabbitmq/rabbitmq-server/commit/bf9ac909fda2379d6676c7f3156d7595079f6cf3))
* Drop channel source, correct optional variable extraction ([`2344cd19d`](https://github.com/rabbitmq/rabbitmq-server/commit/2344cd19d92b9b580ccfe11537fa584abe5670ea))
* avoid synchronous call to a connection process from a channel process ([`54986c20a`](https://github.com/rabbitmq/rabbitmq-server/commit/54986c20a6325027bf2e00994146eefcfb22aa6d))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.21`:

* Remove an accidentally committed conflict marker ([`d602b74`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d602b74ac6bc6babe6368dd2770a642825f6729e))
* Merge pull request #217 from velimir/cache-topic-access ([`bb3bd56`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/bb3bd56bd0a5a5cf7e67d2446e70d33727e1a439))
* Merge pull request #216 from velimir/convert-cache ([`d3ee921`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d3ee921888ced5545023bc8ac07fcfdf03a8383b))
* Merge pull request #215 from rabbitmq/rabbitmq-mqtt-214 Downgrade QoS 2 to QoS 1 when sending Last Will (cherry picked from commit 77f92781d7067f5662f0327e0b29b285960c69ab) ([`a92e3dd`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a92e3dd4d8aa18b7a80a7099eef738374f0873a7))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.21`:

* Use protocol specific name for listener listing i.e. Prometheus ([`13743f4`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/13743f4fa010bec3cff448e0d4eff48ed1329604))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.21`:

* Merge pull request #87 from rabbitmq/rabbitmq-management-agent-86 ([`1316a6f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1316a6fd13aaaced538f7e681aebd7e001fef344))
* Merge pull request #84 from rabbitmq/exometer-slide-remove-orddict ([`f029950`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f029950132e2647437943f2c30adc1fe59ae01d0))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.22`:

* Run down queue queries immediately after forcing vhost failure ([`62df694b`](https://github.com/rabbitmq/rabbitmq-management/commit/62df694bbb0a1424008f8d52349ae64eccaaac4b))
* pass authorisation context instead of channel source ([`76e2b373`](https://github.com/rabbitmq/rabbitmq-management/commit/76e2b373321da26e071f07b7d85dff370c037996))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.21`:

* Add package changelog entries for 3.7.22 ([`0fcc8a2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0fcc8a2e90bf6cb521f1de0697800d07eddf8325))
* Add package changelog entries for 3.7.22-rc.2 ([`49f2828`](https://github.com/rabbitmq/rabbitmq-server-release/commit/49f2828cd752dae3f623b31331692fc1ff095a6e))
* Add package changelog entries for 3.7.22-rc.1 ([`ba577ce`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ba577ce84ba735beb54b20676e9e078629cf7724))
