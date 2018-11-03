# Changes since RabbitMQ 3.7.9-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.8`:

* Update socket stats after running handler ([`4569465`](https://github.com/rabbitmq/rabbitmq-common/commit/4569465068092cffce7637321cec3d7b54584197))
* Increase queue churn metrics when queues are deleted in bulk by node down ([`0cd44b1`](https://github.com/rabbitmq/rabbitmq-common/commit/0cd44b10873274c930751fb734c0b6360489f845))
* New connection churn metrics table ([`9badbf6`](https://github.com/rabbitmq/rabbitmq-common/commit/9badbf616bf6a99af36c8223b9751c980edf8be7))
* Remove dependency on erlang-src ([`1b76c60`](https://github.com/rabbitmq/rabbitmq-common/commit/1b76c6038486a4e19135c0ddef58afce3fe63737))
* rabbitmq-components.mk: Bump Ranch to 1.6.2 ([`65ed3b1`](https://github.com/rabbitmq/rabbitmq-common/commit/65ed3b1d630856dfca81e92ea68dbe2f2918eeae))
* rabbitmq-components.mk: Bump 3rd-party dependencies' pinning ([`c530c2b`](https://github.com/rabbitmq/rabbitmq-common/commit/c530c2b72f87c5b13febb9b3874cf6c941795893))
* rabbitmq-components.mk: Switch back to Ranch 1.5.0 ([`83ea2f6`](https://github.com/rabbitmq/rabbitmq-common/commit/83ea2f6bb6c9242926cbd6c92029452584bd746e))
* rabbitmq-components.mk: Bump 3rd-party dependencies' pinning ([`51f0613`](https://github.com/rabbitmq/rabbitmq-common/commit/51f0613d1c3a48e4e3397dfb08a7c06a4eb2fa80))
* rabbitmq-components.mk: Update other third-party dependencies ([`5a3505a`](https://github.com/rabbitmq/rabbitmq-common/commit/5a3505a7bbd74d014c28de022ef07b425f90f479))
* rabbit_pbe: re-format NotSupportedByUs list ([`d98ad97`](https://github.com/rabbitmq/rabbitmq-common/commit/d98ad97a7e05a04b49891a19c3f470856dca9a37))
* rabbit_pbe: add function clauses to match sha3 hashes ([`613bef5`](https://github.com/rabbitmq/rabbitmq-common/commit/613bef5e4479c54f58e708b1ea1234e07df67cfe))
* Merge pull request #275 from rabbitmq/rabbitmq-server-1654-add-error-message ([`c0189d9`](https://github.com/rabbitmq/rabbitmq-common/commit/c0189d9c91aa411c0f472c91f24c87a7603cf4d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.8`:

* Make rabbit_vhost:add/2 idempotent ([`819d49a9e`](https://github.com/rabbitmq/rabbitmq-server/commit/819d49a9e359b074eaefb69e2511cbbeb149bb30))
* Use --no-table-headers with list_* CLI commands ([`20539a03c`](https://github.com/rabbitmq/rabbitmq-server/commit/20539a03c6302a71477de66d54982d31b3c2913e))
* Merge pull request #1745 from rabbitmq/rabbitmq-server-1712 ([`6c00f6088`](https://github.com/rabbitmq/rabbitmq-server/commit/6c00f60889ae38bbf938eb94dee56d9e1d59af7e))
* Report connection/channel/queue churn ([`c64adb7d9`](https://github.com/rabbitmq/rabbitmq-server/commit/c64adb7d9e7c194aff10eda95f7b0614a81ef053))
* Improve error reporting in rabbitmq-server.bat ([`544be3eb3`](https://github.com/rabbitmq/rabbitmq-server/commit/544be3eb34fbe6a0c243d0e3b44406fa777c3043))
* Cleanup EXIT case-style ([`d644255fb`](https://github.com/rabbitmq/rabbitmq-server/commit/d644255fb82c6b3bc4f29fc6b8268247e8f1a7c4))
* Improve error reporting in rabbitmq-diagnostics.bat ([`9546773c3`](https://github.com/rabbitmq/rabbitmq-server/commit/9546773c36a38c0da01887e224a27dea1efaa3fc))
* Improve error reporting in rabbitmq-plugins.bat ([`c9e60e4d1`](https://github.com/rabbitmq/rabbitmq-server/commit/c9e60e4d10bf08641a7ce6ada972bf70cef06529))
* Fixes #1735: Improve error reporting in rabbitmqctl.bat ([`e573a8e9d`](https://github.com/rabbitmq/rabbitmq-server/commit/e573a8e9dd65c030b6b4a5286e76dd91816f94f5))
* Catch one more error when disabling default logger ([`07f2c77c9`](https://github.com/rabbitmq/rabbitmq-server/commit/07f2c77c96686b242febe1f2590083b08f379c10))
* Merge pull request #1728 from rabbitmq/rabbitmq-server-1718-syslog-localhost ([`b1baecd33`](https://github.com/rabbitmq/rabbitmq-server/commit/b1baecd335d69d97c53bcc7a7af8a53f10aecd05))
* Merge pull request #1731 from rabbitmq/rabbitmq-server-1709 ([`0e03fa464`](https://github.com/rabbitmq/rabbitmq-server/commit/0e03fa464278bb010dd699c5b28564bb0a9d2422))
* Merge pull request #1730 from rabbitmq/rabbitmq-server-1711 ([`609c301df`](https://github.com/rabbitmq/rabbitmq-server/commit/609c301df7eb21a3bbd787c4009b9af0e8ffe29a))
* Replace match_object with dirty_match_object for binding cleanup. ([`6271a58b7`](https://github.com/rabbitmq/rabbitmq-server/commit/6271a58b7b90dd12fbc28eed8eec55b92dc5ca10))
* Use delete instead of delete_object and read instead of match_object in bindings where possible. ([`68a3f3044`](https://github.com/rabbitmq/rabbitmq-server/commit/68a3f3044505e500926fb8676edb519f4f3e2ac2))
* Update rabbitmq-components.mk ([`c0ee2c527`](https://github.com/rabbitmq/rabbitmq-server/commit/c0ee2c527663744e4a519e05aac499c3997b27fc))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`f056b2b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f056b2b3fa7a5b3e8c5da28332b822e13e0498f2))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`6bda5f6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6bda5f65fe24671bfd3f8ded6f003ba21522d892))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`9728d3a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9728d3a963975b343a729b9dc1b5f23acb720258))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`7fa0b13`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/7fa0b13d91cdc55053a2df758190f25eb148d4a9))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.9-rc.2`:

* Rather than crash return error if search results in referrals ([`215dfd3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/215dfd388e9c4cd92994b3e2e0ec6501ce29f701))
* Merge pull request #101 from Mutisk/patch-1 ([`188bc54`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/188bc5448ca2f7380ae73a25c337e5b2c5d4cd77))
* Add user_bind_pattern ([`692c7d5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/692c7d5e1c530c9af2e9a6c78d60c2da6259a9c5))
* Merge pull request #99 from rabbitmq/lrb-tokenize-netbios-usernames ([`da3dbaf`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/da3dbafb83ced9297e45a01c409735ec5785b5f6))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`88fe80d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/88fe80d47dd5911159936ee0f2580ff6d3573ee7))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`d5f1d10`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d5f1d1050cc307066a9c64649c2440d40848a22b))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.9-rc.2`:

* Naming ([`7c4c555`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7c4c555b67a19848e8b8fef871d4959155f730e2))
* Use an exchange decorator to drop all events when no binding is present ([`bd67fdd`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bd67fddfb0178cec9b5ca834fab1c15d1290ce26))
* Unroll fmt/1 into fmt/2 for performance enhancement ([`af5c3f8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/af5c3f80d6d8f8de736958805885aeb0aee60ee5))
* Update test cases ([`e780013`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e780013de5445a143525f3cbf9a47e586e743241))
* Optimisation: store vhost in gen_event state ([`eae5f0a`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eae5f0ab08a6860ec7f537b5ac7e999de1998b6a))
* Optimise rabbit_exchange_type_event:key/1 ([`5f5862d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5f5862def3c6c232602e5da5e0dfa2734894d26e))
* Optimise fmt_proplist performance ([`de221ea`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/de221ea6a7d3c5a8a837d241c081eb4f34225381))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`3f2ae5f`](https://github.com/rabbitmq/rabbitmq-federation/commit/3f2ae5f7eb63f4d7d090b71a1fdc9641a6d2fc0d))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`d57b856`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d57b856e0157bda1ad285a1a9509152a9663afbd))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.8`:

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

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`b2dbd75`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b2dbd750284a3e3eda5872d02b22a664461a37ff))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.8`:

* Merge pull request #126 from rabbitmq/rabbitmq-server-1729 ([`617df1e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/617df1e5e33db3fda9a98453feebac41336b2203))
* Use Pika 0.12.0 for Python 3.7 compatibility ([`73e49bb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/73e49bbcb3673649f1ebd2cb5595d2278fef8bb2))
* Update rabbitmq-components.mk ([`690e258`](https://github.com/rabbitmq/rabbitmq-stomp/commit/690e2581100a8b632ff11055a0ace1399471fdb7))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`b37c817`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b37c81753a2af239ca30108e738cd932f7ab75a1))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.9-rc.2`:

* Wording ([`9c5caca`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9c5caca602e9a015103a918ae4eeec1b45bc2100))
* Make dispatch context removal idempotent. ([`81fd9e7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/81fd9e7b87e0881195a5f56b55c860ce6eaee32c))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.9-rc.2`:

* Serialise decimal arguments ([`83475ef`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/83475efcb9542ffe9244e0d0cc79063d3b2f8770))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9-rc.2`:

* Set CSP and HSTS response headers if configured ([`06490459`](https://github.com/rabbitmq/rabbitmq-management/commit/06490459f049755fd147b92f09b05eec5397f516))
* Configuration schema keys for CSP and HSTS ([`03d77217`](https://github.com/rabbitmq/rabbitmq-management/commit/03d77217819bc92466fe73499c2fb4f3d1f3b984))
* Modal description for churn rates ([`098fdcd1`](https://github.com/rabbitmq/rabbitmq-management/commit/098fdcd18205fe2e4396c0305dc7b8353051688a))
* (c) year ([`0469b729`](https://github.com/rabbitmq/rabbitmq-management/commit/0469b72947686e9dfc5673bbd40422a016a3310c))
* Wording ([`b919aa5a`](https://github.com/rabbitmq/rabbitmq-management/commit/b919aa5aec4d2adef26aedd02e73f7438f6ee1d8))
* Fix context restart and use two contexts (TLS and TCP) in rabbitmq-management web dispatch. ([`c401a51d`](https://github.com/rabbitmq/rabbitmq-management/commit/c401a51d2e25d0cebbd2244b690170a5d2dbe393))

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

Commits since `v3.7.8`:

* Merge pull request #92 from rabbitmq/rabbitmq-server-1729 ([`f1e0be4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f1e0be4e99bf572a86e2888c0f1b0618e84963e4))
* Merge pull request #91 from rabbitmq/rabbitmq-web-stomp-90 ([`ab872a5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ab872a50114ba2c5f871086a0bf7582e00e9d9fe))
* Update rabbitmq-components.mk ([`441d6e8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/441d6e82d4eff2008e1e5c801c53c5396cd9ba41))
* Makefile: Add ranch to the `BUILD_DEPS` ([`379e7c4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/379e7c4a519be274a58354275b6d9f20a8720dd1))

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

# Changes since RabbitMQ 3.7.8

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.8`:

* Update socket stats after running handler ([`4569465`](https://github.com/rabbitmq/rabbitmq-common/commit/4569465068092cffce7637321cec3d7b54584197))
* Increase queue churn metrics when queues are deleted in bulk by node down ([`0cd44b1`](https://github.com/rabbitmq/rabbitmq-common/commit/0cd44b10873274c930751fb734c0b6360489f845))
* New connection churn metrics table ([`9badbf6`](https://github.com/rabbitmq/rabbitmq-common/commit/9badbf616bf6a99af36c8223b9751c980edf8be7))
* Remove dependency on erlang-src ([`1b76c60`](https://github.com/rabbitmq/rabbitmq-common/commit/1b76c6038486a4e19135c0ddef58afce3fe63737))
* rabbitmq-components.mk: Bump Ranch to 1.6.2 ([`65ed3b1`](https://github.com/rabbitmq/rabbitmq-common/commit/65ed3b1d630856dfca81e92ea68dbe2f2918eeae))
* rabbitmq-components.mk: Bump 3rd-party dependencies' pinning ([`c530c2b`](https://github.com/rabbitmq/rabbitmq-common/commit/c530c2b72f87c5b13febb9b3874cf6c941795893))
* rabbitmq-components.mk: Switch back to Ranch 1.5.0 ([`83ea2f6`](https://github.com/rabbitmq/rabbitmq-common/commit/83ea2f6bb6c9242926cbd6c92029452584bd746e))
* rabbitmq-components.mk: Bump 3rd-party dependencies' pinning ([`51f0613`](https://github.com/rabbitmq/rabbitmq-common/commit/51f0613d1c3a48e4e3397dfb08a7c06a4eb2fa80))
* rabbitmq-components.mk: Update other third-party dependencies ([`5a3505a`](https://github.com/rabbitmq/rabbitmq-common/commit/5a3505a7bbd74d014c28de022ef07b425f90f479))
* rabbit_pbe: re-format NotSupportedByUs list ([`d98ad97`](https://github.com/rabbitmq/rabbitmq-common/commit/d98ad97a7e05a04b49891a19c3f470856dca9a37))
* rabbit_pbe: add function clauses to match sha3 hashes ([`613bef5`](https://github.com/rabbitmq/rabbitmq-common/commit/613bef5e4479c54f58e708b1ea1234e07df67cfe))
* Merge pull request #275 from rabbitmq/rabbitmq-server-1654-add-error-message ([`c0189d9`](https://github.com/rabbitmq/rabbitmq-common/commit/c0189d9c91aa411c0f472c91f24c87a7603cf4d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.8`:

* Make rabbit_vhost:add/2 idempotent ([`819d49a9e`](https://github.com/rabbitmq/rabbitmq-server/commit/819d49a9e359b074eaefb69e2511cbbeb149bb30))
* Use --no-table-headers with list_* CLI commands ([`20539a03c`](https://github.com/rabbitmq/rabbitmq-server/commit/20539a03c6302a71477de66d54982d31b3c2913e))
* Merge pull request #1745 from rabbitmq/rabbitmq-server-1712 ([`6c00f6088`](https://github.com/rabbitmq/rabbitmq-server/commit/6c00f60889ae38bbf938eb94dee56d9e1d59af7e))
* Report connection/channel/queue churn ([`c64adb7d9`](https://github.com/rabbitmq/rabbitmq-server/commit/c64adb7d9e7c194aff10eda95f7b0614a81ef053))
* Improve error reporting in rabbitmq-server.bat ([`544be3eb3`](https://github.com/rabbitmq/rabbitmq-server/commit/544be3eb34fbe6a0c243d0e3b44406fa777c3043))
* Cleanup EXIT case-style ([`d644255fb`](https://github.com/rabbitmq/rabbitmq-server/commit/d644255fb82c6b3bc4f29fc6b8268247e8f1a7c4))
* Improve error reporting in rabbitmq-diagnostics.bat ([`9546773c3`](https://github.com/rabbitmq/rabbitmq-server/commit/9546773c36a38c0da01887e224a27dea1efaa3fc))
* Improve error reporting in rabbitmq-plugins.bat ([`c9e60e4d1`](https://github.com/rabbitmq/rabbitmq-server/commit/c9e60e4d10bf08641a7ce6ada972bf70cef06529))
* Fixes #1735: Improve error reporting in rabbitmqctl.bat ([`e573a8e9d`](https://github.com/rabbitmq/rabbitmq-server/commit/e573a8e9dd65c030b6b4a5286e76dd91816f94f5))
* Catch one more error when disabling default logger ([`07f2c77c9`](https://github.com/rabbitmq/rabbitmq-server/commit/07f2c77c96686b242febe1f2590083b08f379c10))
* Merge pull request #1728 from rabbitmq/rabbitmq-server-1718-syslog-localhost ([`b1baecd33`](https://github.com/rabbitmq/rabbitmq-server/commit/b1baecd335d69d97c53bcc7a7af8a53f10aecd05))
* Merge pull request #1731 from rabbitmq/rabbitmq-server-1709 ([`0e03fa464`](https://github.com/rabbitmq/rabbitmq-server/commit/0e03fa464278bb010dd699c5b28564bb0a9d2422))
* Merge pull request #1730 from rabbitmq/rabbitmq-server-1711 ([`609c301df`](https://github.com/rabbitmq/rabbitmq-server/commit/609c301df7eb21a3bbd787c4009b9af0e8ffe29a))
* Replace match_object with dirty_match_object for binding cleanup. ([`6271a58b7`](https://github.com/rabbitmq/rabbitmq-server/commit/6271a58b7b90dd12fbc28eed8eec55b92dc5ca10))
* Use delete instead of delete_object and read instead of match_object in bindings where possible. ([`68a3f3044`](https://github.com/rabbitmq/rabbitmq-server/commit/68a3f3044505e500926fb8676edb519f4f3e2ac2))
* Update rabbitmq-components.mk ([`c0ee2c527`](https://github.com/rabbitmq/rabbitmq-server/commit/c0ee2c527663744e4a519e05aac499c3997b27fc))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`ebd69a8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ebd69a8d9de849017940cbf906dd40ecb99d48e8))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`f056b2b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f056b2b3fa7a5b3e8c5da28332b822e13e0498f2))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`6bda5f6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6bda5f65fe24671bfd3f8ded6f003ba21522d892))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`9728d3a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9728d3a963975b343a729b9dc1b5f23acb720258))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.8`:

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

Commits since `v3.7.8`:

* Update rabbitmq-components.mk ([`b2dbd75`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b2dbd750284a3e3eda5872d02b22a664461a37ff))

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

Commits since `v3.7.8`:

* Set CSP and HSTS response headers if configured ([`06490459`](https://github.com/rabbitmq/rabbitmq-management/commit/06490459f049755fd147b92f09b05eec5397f516))
* Configuration schema keys for CSP and HSTS ([`03d77217`](https://github.com/rabbitmq/rabbitmq-management/commit/03d77217819bc92466fe73499c2fb4f3d1f3b984))
* Modal description for churn rates ([`098fdcd1`](https://github.com/rabbitmq/rabbitmq-management/commit/098fdcd18205fe2e4396c0305dc7b8353051688a))
* (c) year ([`0469b729`](https://github.com/rabbitmq/rabbitmq-management/commit/0469b72947686e9dfc5673bbd40422a016a3310c))
* Wording ([`b919aa5a`](https://github.com/rabbitmq/rabbitmq-management/commit/b919aa5aec4d2adef26aedd02e73f7438f6ee1d8))
* Fix context restart and use two contexts (TLS and TCP) in rabbitmq-management web dispatch. ([`c401a51d`](https://github.com/rabbitmq/rabbitmq-management/commit/c401a51d2e25d0cebbd2244b690170a5d2dbe393))
* Merge pull request #620 from rabbitmq/rabbitmq-management-604 ([`786f15d0`](https://github.com/rabbitmq/rabbitmq-management/commit/786f15d0ed87506d819af9412939df1fdcdb8553))
* Revert change of range in vhost stats introduced in 56009bec ([`d769f32d`](https://github.com/rabbitmq/rabbitmq-management/commit/d769f32d8514c7927db3d8de900873a4c98e1864))
* Compile ([`b96c9fae`](https://github.com/rabbitmq/rabbitmq-management/commit/b96c9faea04525f3f449e5c729c56796cb46fef4))
* Add connection/queue/channel churn rates tests ([`1d284614`](https://github.com/rabbitmq/rabbitmq-management/commit/1d284614911b5685f042131bc6018469b740d477))
* Report connection/channel/queue churn in node/overview pages ([`befb4637`](https://github.com/rabbitmq/rabbitmq-management/commit/befb463700ebe3691d7b4ccd5c590c595c74dccf))
* Support advanced Cowboy options via management.{tcp,ssl}.* ([`a70e8227`](https://github.com/rabbitmq/rabbitmq-management/commit/a70e8227ef135cb56be8fa85fd6ccf09888aa130))
* Merge pull request #618 from rabbitmq/rabbitmq-management-563 ([`17880162`](https://github.com/rabbitmq/rabbitmq-management/commit/1788016229fd2e4ebc5bce93fe2bbda8b9ecee4a))
* Merge pull request #616 from rabbitmq/rabbitmq-management-615 ([`3b77dca8`](https://github.com/rabbitmq/rabbitmq-management/commit/3b77dca868eac3967ba193413f258848d302697c))
* Update rabbitmq-components.mk ([`235e12f0`](https://github.com/rabbitmq/rabbitmq-management/commit/235e12f0e9fa323ae1325ac2b0eff6381e5bd0f9))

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

Commits since `v3.7.8`:

* Merge pull request #92 from rabbitmq/rabbitmq-server-1729 ([`f1e0be4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f1e0be4e99bf572a86e2888c0f1b0618e84963e4))
* Merge pull request #91 from rabbitmq/rabbitmq-web-stomp-90 ([`ab872a5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ab872a50114ba2c5f871086a0bf7582e00e9d9fe))
* Update rabbitmq-components.mk ([`441d6e8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/441d6e82d4eff2008e1e5c801c53c5396cd9ba41))
* Makefile: Add ranch to the `BUILD_DEPS` ([`379e7c4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/379e7c4a519be274a58354275b6d9f20a8720dd1))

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

Commits since `v3.7.8`:

* Add package changelog entries for 3.7.9-rc.2 ([`5a20def`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5a20def5a75210da667d3eb014c24e2ee43e9ccf))
* Do not rename existing rabbitmq.conf file ([`0c31c18`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0c31c1894d8a7b6f498abccd21b99aa9d4c5e993))
* Makefile: Stop producing the source archive compressed using Zip ([`fda8447`](https://github.com/rabbitmq/rabbitmq-server-release/commit/fda84474371c38e2bb0fde32e13d7a48954846a5))
* packageing: Consider older releases in `update-changelog.sh` ([`9bb57dc`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9bb57dccf3b24691c2663ded7ad5d450470c6928))
* Revert "Add package changelog entries for 3.7.7-beta.2" ([`db067b8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/db067b88e785a2df37519114f43310f487492c53))
* Add package changelog entries for 3.7.7-beta.2 ([`ab7de54`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ab7de54b423b67f2b7d132fb32f17deee6a4ccea))
* Update rabbitmq-components.mk ([`af77100`](https://github.com/rabbitmq/rabbitmq-server-release/commit/af77100d16d92e80d735300e9ffbc88b29c5c44a))
