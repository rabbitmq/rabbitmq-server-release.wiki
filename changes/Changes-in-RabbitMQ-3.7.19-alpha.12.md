# Changes since RabbitMQ 3.7.18

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.18`:

* Minor README updates ([`c83e056a2`](https://github.com/rabbitmq/rabbitmq-server/commit/c83e056a22a536a4003a573dc1be01a54be76098))
* Sync with master/v3.8.x ([`3e8bc506c`](https://github.com/rabbitmq/rabbitmq-server/commit/3e8bc506c070d54fc4fcafaff868ebb1472f37ef))
* README-for-packages: update for 3.7.x ([`ed0f0f6c3`](https://github.com/rabbitmq/rabbitmq-server/commit/ed0f0f6c3f4a47c3a06f201b417a95c09b32da19))
* Merge pull request #2127 from luos/fix_healthcheck_partition_result ([`108d2ac29`](https://github.com/rabbitmq/rabbitmq-server/commit/108d2ac290ac48d94e8c942eeacff26843dbaf48))
* Wording ([`9c74f5a9d`](https://github.com/rabbitmq/rabbitmq-server/commit/9c74f5a9d7d032f240ea9626b2b31216c2b8780e))
* Wording ([`d519a06a0`](https://github.com/rabbitmq/rabbitmq-server/commit/d519a06a02cd8fc57e9a4f8478b2a73565bbd081))
* rabbitmq.config.example: a soft deprecation warning ([`8fbc97b0b`](https://github.com/rabbitmq/rabbitmq-server/commit/8fbc97b0bb0e68b293ec540039d49b7be23f3891))
* Merge pull request #2117 from jeckersb/binary_refs_race ([`b3df85f4e`](https://github.com/rabbitmq/rabbitmq-server/commit/b3df85f4e7a9ce38f830c3de4d06379cd30792ec))
* Merge pull request #2116 from rabbitmq/rabbitmq-server-2084 ([`dd84aea50`](https://github.com/rabbitmq/rabbitmq-server/commit/dd84aea50a6a9b927739ce3feaaa4b37ef658bdb))
* Merge pull request #2113 from Whitespirit0/patch-1 ([`0522fe4b1`](https://github.com/rabbitmq/rabbitmq-server/commit/0522fe4b1245ef57d57f691be7898c590f64a589))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.18`:

* Merge pull request #42 from rabbitmq/rabbitmq-event-exchange-41 ([`d2518a6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d2518a66ced5db5404e8d1da69ca36ec4b0db206))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.18`:

* Merge pull request #210 from rabbitmq/rabbitmq-mqtt-java-test-suite-dependency-upgrades ([`db26e20`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db26e20e6decf7cc6730fcd8087eae9c96b32a67))
* Remove two unnecessary class variables ([`198d580`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/198d580d2b37fe4299ecbfc1f484138ed015994e))
* Ensure each test has a meaningful client id ([`fedf7f3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/fedf7f34c4d5079636a23c7148b7a1fe550ea7fd))
* Remove another snowflake topic ([`32d7764`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/32d7764b45a8f0bf9bbf7f1f1774c7e2666761ce))
* Remove another snowflake topic ([`7c40bfe`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7c40bfee01ebf79e689658c702289378fe18f591))
* Remove "mid" topic and replace with test-topic ([`c657792`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c6577922eef28db15427e0abe67cb390a606831c))
* Use per-testcase instance of TestMqttConnectOptions ([`91476b6`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/91476b63d0b2f5f3ebebade02b345767539fb7c5))
* Formatting ([`afad9c1`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/afad9c14670fb8e91a33192a5ea70fff4a8e133e))
* Fix willIsRetained test ([`d1056dc`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d1056dc602844f893fbd2cce90e153eaf3b95dde))
* Increase debug level ([`3f42ade`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3f42ade21e643e4f361841f01d152f2315aff2e8))
* Java integration suite: reduce use of shared mutable state Per discussion with @acogoluegnes. (cherry picked from commit b5ed0654af3e8119408a03dd1ead5033757eeaa9) ([`237ee51`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/237ee51eb3b266d9698e7d2dea727327cf84ded8))
* An attempt to avoid Paho Java state exceptions ([`6ad304e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/6ad304eeb039d9427edcbc49c92e9974630a68d6))
* New Paho version does not handle null passwords ([`2f07f98`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/2f07f98efa543c807aaf9b22d00b4b9b6442ff05))
* Bump RabbitMQ and Paho clients used in tests ([`70f3154`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/70f31543d0fc831597ea6b2e0b0b3006d5362181))
* Revert "Bump RabbitMQ and Paho clients used in tests" ([`58cb88f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/58cb88f88f0e0ce451c55e2309af58325168ca4c))
* Revert "New Paho version does not handle null passwords" ([`eef94d0`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/eef94d0b3c92afea8b68f33dde87c2e625b8b4c9))
* Ignore IDEA project files ([`7cd8095`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7cd80958a8930d97dcd5133200b2befeff1a56a5))
* New Paho version does not handle null passwords ([`8b99f11`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/8b99f11a9707cd1d3924ce273fe68855e6e008ac))
* Bump RabbitMQ and Paho clients used in tests ([`4609076`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/46090761c9f3c278799bca19e3af76cb3069ca0c))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.18`:

* amqp10_SUITE: Don't ack in `no_ack` mode ([`858ca0e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/858ca0e51f21e494af11f9d496bdceedff43af9d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.18`:

* Merge pull request #137 from rabbitmq/rabbitmq-stomp-136 ([`000226a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/000226a067e9397a7dedcc871c15572f37bf8562))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.18`:

* Merge pull request #740 from rabbitmq/rabbitmq-management-739 ([`a19a0594`](https://github.com/rabbitmq/rabbitmq-management/commit/a19a05943c75195ed4bb8825e4b9535413ccdea2))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.18`:

* Revert "Remove rabbitmq.config.example from packages" ([`b566777`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b5667778becd4e810da0902f6341bfcd29db9515))
* Remove rabbitmq.config.example from packages ([`a45f096`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a45f096eefba4511e72dfd9fd81ec54d2e1b05c2))
* debian/changelog: Release 3.7.18-2 ([`03d71c5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/03d71c5aebeae254335f381fb6d51812bf9eab67))
* Correct a merge conflict artifact ([`70fbf47`](https://github.com/rabbitmq/rabbitmq-server-release/commit/70fbf470c421514a51b49726c8d4b2948a1fb8db))
* Debian: support Erlang 22.x ([`27e08e4`](https://github.com/rabbitmq/rabbitmq-server-release/commit/27e08e45f2b14b7c397d566e70bda73c4afc9df4))

# Changes since RabbitMQ 3.7.18

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.18`:

* Minor README updates ([`c83e056a2`](https://github.com/rabbitmq/rabbitmq-server/commit/c83e056a22a536a4003a573dc1be01a54be76098))
* Sync with master/v3.8.x ([`3e8bc506c`](https://github.com/rabbitmq/rabbitmq-server/commit/3e8bc506c070d54fc4fcafaff868ebb1472f37ef))
* README-for-packages: update for 3.7.x ([`ed0f0f6c3`](https://github.com/rabbitmq/rabbitmq-server/commit/ed0f0f6c3f4a47c3a06f201b417a95c09b32da19))
* Merge pull request #2127 from luos/fix_healthcheck_partition_result ([`108d2ac29`](https://github.com/rabbitmq/rabbitmq-server/commit/108d2ac290ac48d94e8c942eeacff26843dbaf48))
* Wording ([`9c74f5a9d`](https://github.com/rabbitmq/rabbitmq-server/commit/9c74f5a9d7d032f240ea9626b2b31216c2b8780e))
* Wording ([`d519a06a0`](https://github.com/rabbitmq/rabbitmq-server/commit/d519a06a02cd8fc57e9a4f8478b2a73565bbd081))
* rabbitmq.config.example: a soft deprecation warning ([`8fbc97b0b`](https://github.com/rabbitmq/rabbitmq-server/commit/8fbc97b0bb0e68b293ec540039d49b7be23f3891))
* Merge pull request #2117 from jeckersb/binary_refs_race ([`b3df85f4e`](https://github.com/rabbitmq/rabbitmq-server/commit/b3df85f4e7a9ce38f830c3de4d06379cd30792ec))
* Merge pull request #2116 from rabbitmq/rabbitmq-server-2084 ([`dd84aea50`](https://github.com/rabbitmq/rabbitmq-server/commit/dd84aea50a6a9b927739ce3feaaa4b37ef658bdb))
* Merge pull request #2113 from Whitespirit0/patch-1 ([`0522fe4b1`](https://github.com/rabbitmq/rabbitmq-server/commit/0522fe4b1245ef57d57f691be7898c590f64a589))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.18`:

* Merge pull request #42 from rabbitmq/rabbitmq-event-exchange-41 ([`d2518a6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d2518a66ced5db5404e8d1da69ca36ec4b0db206))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.18`:

* Merge pull request #210 from rabbitmq/rabbitmq-mqtt-java-test-suite-dependency-upgrades ([`db26e20`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db26e20e6decf7cc6730fcd8087eae9c96b32a67))
* Remove two unnecessary class variables ([`198d580`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/198d580d2b37fe4299ecbfc1f484138ed015994e))
* Ensure each test has a meaningful client id ([`fedf7f3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/fedf7f34c4d5079636a23c7148b7a1fe550ea7fd))
* Remove another snowflake topic ([`32d7764`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/32d7764b45a8f0bf9bbf7f1f1774c7e2666761ce))
* Remove another snowflake topic ([`7c40bfe`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7c40bfee01ebf79e689658c702289378fe18f591))
* Remove "mid" topic and replace with test-topic ([`c657792`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c6577922eef28db15427e0abe67cb390a606831c))
* Use per-testcase instance of TestMqttConnectOptions ([`91476b6`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/91476b63d0b2f5f3ebebade02b345767539fb7c5))
* Formatting ([`afad9c1`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/afad9c14670fb8e91a33192a5ea70fff4a8e133e))
* Fix willIsRetained test ([`d1056dc`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d1056dc602844f893fbd2cce90e153eaf3b95dde))
* Increase debug level ([`3f42ade`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3f42ade21e643e4f361841f01d152f2315aff2e8))
* Java integration suite: reduce use of shared mutable state Per discussion with @acogoluegnes. (cherry picked from commit b5ed0654af3e8119408a03dd1ead5033757eeaa9) ([`237ee51`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/237ee51eb3b266d9698e7d2dea727327cf84ded8))
* An attempt to avoid Paho Java state exceptions ([`6ad304e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/6ad304eeb039d9427edcbc49c92e9974630a68d6))
* New Paho version does not handle null passwords ([`2f07f98`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/2f07f98efa543c807aaf9b22d00b4b9b6442ff05))
* Bump RabbitMQ and Paho clients used in tests ([`70f3154`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/70f31543d0fc831597ea6b2e0b0b3006d5362181))
* Revert "Bump RabbitMQ and Paho clients used in tests" ([`58cb88f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/58cb88f88f0e0ce451c55e2309af58325168ca4c))
* Revert "New Paho version does not handle null passwords" ([`eef94d0`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/eef94d0b3c92afea8b68f33dde87c2e625b8b4c9))
* Ignore IDEA project files ([`7cd8095`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7cd80958a8930d97dcd5133200b2befeff1a56a5))
* New Paho version does not handle null passwords ([`8b99f11`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/8b99f11a9707cd1d3924ce273fe68855e6e008ac))
* Bump RabbitMQ and Paho clients used in tests ([`4609076`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/46090761c9f3c278799bca19e3af76cb3069ca0c))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.18`:

* amqp10_SUITE: Don't ack in `no_ack` mode ([`858ca0e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/858ca0e51f21e494af11f9d496bdceedff43af9d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.18`:

* Merge pull request #137 from rabbitmq/rabbitmq-stomp-136 ([`000226a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/000226a067e9397a7dedcc871c15572f37bf8562))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.18`:

* Merge pull request #740 from rabbitmq/rabbitmq-management-739 ([`a19a0594`](https://github.com/rabbitmq/rabbitmq-management/commit/a19a05943c75195ed4bb8825e4b9535413ccdea2))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.18`:

* Revert "Remove rabbitmq.config.example from packages" ([`b566777`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b5667778becd4e810da0902f6341bfcd29db9515))
* Remove rabbitmq.config.example from packages ([`a45f096`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a45f096eefba4511e72dfd9fd81ec54d2e1b05c2))
* debian/changelog: Release 3.7.18-2 ([`03d71c5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/03d71c5aebeae254335f381fb6d51812bf9eab67))
* Correct a merge conflict artifact ([`70fbf47`](https://github.com/rabbitmq/rabbitmq-server-release/commit/70fbf470c421514a51b49726c8d4b2948a1fb8db))
* Debian: support Erlang 22.x ([`27e08e4`](https://github.com/rabbitmq/rabbitmq-server-release/commit/27e08e45f2b14b7c397d566e70bda73c4afc9df4))
