# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.9-rc.3`:

* Use Maven wrapper for Java test suite ([`ec5c17d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ec5c17d683b0c403fadc3aa7bedd91cd4d87d8fd))
* Fix Maven tests for CI environment ([`593bbdd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/593bbdd9e011b7e7242bd21631237fe18e71d560))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.9-rc.3`:

* Use Maven wrapper for Java test suite ([`0850061`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/0850061213f7aa3156ef365b671a66fa512373a9))
* Fix Maven tests for CI environment ([`7e2f765`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7e2f765e65094220364af2d1760ef7b6b24d6e74))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))

# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.8`:

* Use Maven wrapper for Java test suite ([`ec5c17d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ec5c17d683b0c403fadc3aa7bedd91cd4d87d8fd))
* Fix Maven tests for CI environment ([`593bbdd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/593bbdd9e011b7e7242bd21631237fe18e71d560))
* Update rabbitmq-components.mk ([`6bda5f6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6bda5f65fe24671bfd3f8ded6f003ba21522d892))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`9728d3a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9728d3a963975b343a729b9dc1b5f23acb720258))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.8`:

* Upgrade Spring Boot example to Spring Boot 2.1.0 ([`1fb68a4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/1fb68a4be5af7b34d52012b6761682e4b62cb302))
* Update rabbitmq-components.mk ([`7fa0b13`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/7fa0b13d91cdc55053a2df758190f25eb148d4a9))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.8`:

* Rather than crash return error if search results in referrals ([`215dfd3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/215dfd388e9c4cd92994b3e2e0ec6501ce29f701))
* Merge pull request #101 from Mutisk/patch-1 ([`188bc54`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/188bc5448ca2f7380ae73a25c337e5b2c5d4cd77))
* Add user_bind_pattern ([`692c7d5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/692c7d5e1c530c9af2e9a6c78d60c2da6259a9c5))
* Merge pull request #99 from rabbitmq/lrb-tokenize-netbios-usernames ([`da3dbaf`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/da3dbafb83ced9297e45a01c409735ec5785b5f6))
* Update rabbitmq-components.mk ([`f32f852`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/f32f85299ca02240d2e81ef6a6804bfecd0af43c))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`88fe80d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/88fe80d47dd5911159936ee0f2580ff6d3573ee7))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`d5f1d10`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d5f1d1050cc307066a9c64649c2440d40848a22b))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.8`:

* Naming ([`7c4c555`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7c4c555b67a19848e8b8fef871d4959155f730e2))
* Use an exchange decorator to drop all events when no binding is present ([`bd67fdd`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bd67fddfb0178cec9b5ca834fab1c15d1290ce26))
* Unroll fmt/1 into fmt/2 for performance enhancement ([`af5c3f8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/af5c3f80d6d8f8de736958805885aeb0aee60ee5))
* Update test cases ([`e780013`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e780013de5445a143525f3cbf9a47e586e743241))
* Optimisation: store vhost in gen_event state ([`eae5f0a`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eae5f0ab08a6860ec7f537b5ac7e999de1998b6a))
* Optimise rabbit_exchange_type_event:key/1 ([`5f5862d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5f5862def3c6c232602e5da5e0dfa2734894d26e))
* Optimise fmt_proplist performance ([`de221ea`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/de221ea6a7d3c5a8a837d241c081eb4f34225381))
* Update rabbitmq-components.mk ([`9811f35`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9811f353b0c91030a8b65fb8eddad16ebdb67fcd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`3f2ae5f`](https://github.com/rabbitmq/rabbitmq-federation/commit/3f2ae5f7eb63f4d7d090b71a1fdc9641a6d2fc0d))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`d57b856`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d57b856e0157bda1ad285a1a9509152a9663afbd))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.8`:

* Use Maven wrapper for Java test suite ([`0850061`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/0850061213f7aa3156ef365b671a66fa512373a9))
* Fix Maven tests for CI environment ([`7e2f765`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7e2f765e65094220364af2d1760ef7b6b24d6e74))
* Merge pull request #166 from rabbitmq/rabbitmq-server-1729 ([`a2f09ed`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a2f09ed683c2fe077f69b35803579eb6d5617160))
* Update rabbitmq-components.mk ([`5bbb3bf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5bbb3bfb08847377967fc0f306785afcf82f572d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`a35ef9d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/a35ef9de96c5d8ab0e5231c3fc552bfd4244d367))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`1b95613`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/1b95613ae7b43f6c6b34cfdb198e43f9497b74c4))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`e64f2f6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/e64f2f6b9b08761d7751dd23b6f2f22cbdfc1341))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.8`:

* Merge pull request #126 from rabbitmq/rabbitmq-server-1729 ([`617df1e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/617df1e5e33db3fda9a98453feebac41336b2203))
* Use Pika 0.12.0 for Python 3.7 compatibility ([`73e49bb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/73e49bbcb3673649f1ebd2cb5595d2278fef8bb2))
* Update rabbitmq-components.mk ([`690e258`](https://github.com/rabbitmq/rabbitmq-stomp/commit/690e2581100a8b632ff11055a0ace1399471fdb7))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`b37c817`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b37c81753a2af239ca30108e738cd932f7ab75a1))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.8`:

* Wording ([`9c5caca`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9c5caca602e9a015103a918ae4eeec1b45bc2100))
* Make dispatch context removal idempotent. ([`81fd9e7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/81fd9e7b87e0881195a5f56b55c860ce6eaee32c))
* Update rabbitmq-components.mk ([`4ca050f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/4ca050f70f0965aeb69960f390b070d9465292ca))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.8`:

* Serialise decimal arguments ([`83475ef`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/83475efcb9542ffe9244e0d0cc79063d3b2f8770))
* Report connection/channel/queue churn ([`1aa17c0`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1aa17c0fa2e98f55f88603663edc62a982fb1357))
* Make warning a bit more verbose ([`efd9aba`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/efd9aba3c2ba8bdf6d9d5522c5ce2ac3cebe72a7))
* Update rabbitmq-components.mk ([`0a9e0ec`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/0a9e0ec6169f5e15f22beea09646767b7e4b4f87))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`e7bae54`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/e7bae54f0e2eb22f3e7c3ac33543d33b63729a1a))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`7463c52`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7463c528986e7b1950bc2d69f6547f7386e1b9c3))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`b8bc65c`](https://github.com/rabbitmq/rabbitmq-top/commit/b8bc65c73c54486f16e1d778546eb03d58434b46))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`ab3e10a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ab3e10a0c20541749aa1affb852b40aa5a56ad44))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.8`:

* Merge pull request #36 from rabbitmq/rabbitmq-server-1729 ([`a907334`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a907334281bcbf0dc25b12ee7b77451f09f84449))
* Merge pull request #35 from rabbitmq/rabbitmq-web-mqtt-34 ([`9381b77`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/9381b77a7ce3b3e1bd5e40a0f8ba0571df31cb09))
* Update rabbitmq-components.mk ([`7d46287`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/7d46287222b944004ab5936b96d52bc2eed27934))
* Ignore ping/pong Websocket frames ([`93bc3bb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/93bc3bb3053cc459200b9c7702c4e40ced5a5e22))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`de8d03f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/de8d03f4401cb25d39a7bdd778bc0c6d17edbf7e))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`3c78e34`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3c78e3452a7e400b654e45658c3390de34afb973))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.8`:

* Correct a typo ([`700e3d0`](https://github.com/rabbitmq/rabbitmq-aws/commit/700e3d0ea927e61d834d73dd5d038ab754d1cf47))
* README updates ([`6df9832`](https://github.com/rabbitmq/rabbitmq-aws/commit/6df9832198e9c6c8a25f2f8839461c2f9d5b8c8e))
* Bump EC2 API endpoint request timeout to 10s ([`c98620d`](https://github.com/rabbitmq/rabbitmq-aws/commit/c98620d1a7c667aeb10706d0abb97237cb966e02))
* Update rabbitmq-components.mk ([`b7bd194`](https://github.com/rabbitmq/rabbitmq-aws/commit/b7bd1945a07bde5bde0fe84c3cf9274aaba5fd7d))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`dd5edfe`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/dd5edfe56db2f03d20e27b02d4e42993c811032e))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.8`:

* README updates ([`794a3c2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/794a3c26a175409e3d98e1cc1263a00a81e5a7d6))
* Update rabbitmq-components.mk ([`d51692d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d51692df2c2e683aed95335b8000415bac0c67d6))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`9db7fc4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/9db7fc4be2a252733398d98bb7b0aa2d4d20a8c8))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.8`:

* Add tests from c8c0459 ([`95947f3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/95947f3615d61344aa51a99e60b47c5282226d93))
* Merge pull request #20 from rabbitmq/cuttlefish-lock-timeout-alias ([`35850ae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/35850ae786a67525232f6129b4137b1d20fb2614))
* Add tests from 8a365fd ([`ff708b3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ff708b33332392bdba4e7c191bf35110fcea4e08))
* Merge pull request #19 from rabbitmq/rabbitmq-peer-discovery-consul-18 ([`b01f23e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b01f23e206f04880a013e10755700c7d3a21d796))
* Update rabbitmq-components.mk ([`71dd667`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/71dd667a0fdaa6a1275a91fedef8d72bb7a32225))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.8`:

* Merge pull request #16 from rabbitmq/cuttlefish-lock-timeout-alias ([`9672c5a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/9672c5a5b853dd17c742c718431983138ce45a24))
* Update rabbitmq-components.mk ([`179e007`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/179e00723d35d8d7ecf994e514036c1b149dd22b))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))
