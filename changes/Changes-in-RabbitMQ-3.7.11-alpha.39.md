# Changes since RabbitMQ 3.7.11-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.10`:

* Travis: test on Erlang 20.3 as well ([`8d1bcb6`](https://github.com/rabbitmq/rabbitmq-common/commit/8d1bcb668fc65572372a0785232c4cffac394501))
* Use heartbeat_timeout/0 in more places ([`35770a0`](https://github.com/rabbitmq/rabbitmq-common/commit/35770a02697898f32646a1dace8627b111eb1d74))
* Introduce a new type, heartbeat_timeout, for documentation purposes ([`332eb2b`](https://github.com/rabbitmq/rabbitmq-common/commit/332eb2bb8a174b8f0e65b8a5c35041ee49a28c54))
* Merge pull request #293 from rabbitmq/lrb-heartbeat-debugging ([`cd39c66`](https://github.com/rabbitmq/rabbitmq-common/commit/cd39c665f53ff6904c715a91c609bd2758316dd0))
* rabbitmq-components.mk: Add sysmon_handler 1.1.0 ([`311385c`](https://github.com/rabbitmq/rabbitmq-common/commit/311385c5da5a3316245d292802fa816a1782b0f9))
* include/rabbit.hrl: Bump the required Erlang/OTP version to 20.3 ([`fff43ce`](https://github.com/rabbitmq/rabbitmq-common/commit/fff43ceb6a67fc88b24f0185babd9b7f782e9c52))
* Travis CI: Erlang 20.3 seems to be unavailable on Ubuntu Xenial image... ([`60686cb`](https://github.com/rabbitmq/rabbitmq-common/commit/60686cb720487ebc63ef55121e3bd0404a955eea))
* Travis CI: Use Ubuntu Xenial image ([`7c6d7b2`](https://github.com/rabbitmq/rabbitmq-common/commit/7c6d7b22ad3715db443715690e6ad3800c8b170b))
* Travis CI: Test against Erlang 20.3 and 21.2 ([`84c05f7`](https://github.com/rabbitmq/rabbitmq-common/commit/84c05f7d1ae10bde7e1b13f22c00b9dac7d05079))
* Travis CI: Use Elixir 1.6.6 ([`cb4c8b6`](https://github.com/rabbitmq/rabbitmq-common/commit/cb4c8b6d01f66fb0d8eec2e8972d0b2bacb49b81))
* Makefile: Remove the Hex.pm `maintainers` field from .app ([`de2eca8`](https://github.com/rabbitmq/rabbitmq-common/commit/de2eca859bbbae6182fa7673b07e65c2ff6bfe7a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.11-rc.2`:

* Adapt man page styling for recent website CSS changes ([`e1b0cd5fd`](https://github.com/rabbitmq/rabbitmq-server/commit/e1b0cd5fd8bd6bc35c929d498f1a514a2a859537))
* rabbitmqctl(8): correct a reference ([`c87fb9d87`](https://github.com/rabbitmq/rabbitmq-server/commit/c87fb9d87ab18ca353396538406abb14617cc985))
* Disable large heap sysmon messages ([`e8ab0f0aa`](https://github.com/rabbitmq/rabbitmq-server/commit/e8ab0f0aa022e956dfd54bb30d7485ccb91e2ac8))
* Remove code that sets syslog listen IP ([`7d1165839`](https://github.com/rabbitmq/rabbitmq-server/commit/7d1165839bc5b391f835cf2b7ed09e56ca14b017))
* Remove a duplicate spec ([`6c1fd29b2`](https://github.com/rabbitmq/rabbitmq-server/commit/6c1fd29b2264532b7547f51d5bf23eec7784a2b7))
* Spacing ([`1d78c243f`](https://github.com/rabbitmq/rabbitmq-server/commit/1d78c243f026baa96fee96c1b5ab0f47b19d6184))
* Reintroduce the comment added in b0dd88351314cb4e0afca79cafa6bf315b42cbee ([`33dfc15b7`](https://github.com/rabbitmq/rabbitmq-server/commit/33dfc15b7bb03765dfb6cd65d9fec2597a0c2449))
* rabbit:await_startup: progress reporting ([`8e427b3bc`](https://github.com/rabbitmq/rabbitmq-server/commit/8e427b3bcee2d9ad2bf0856aa245acccc17568ea))
* await_startup: use default timeouts in ms, naming Per #1848 review. Pair @gerhard. (cherry picked from commit 44dabcf6c2bbfb79caaf83ac341bb3f2338be3be) ([`86bc6d95d`](https://github.com/rabbitmq/rabbitmq-server/commit/86bc6d95df715a69b3ce356e502d22bb8453b9b6))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`50b3c44`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/50b3c44c0e8f8aafaeec7231354443bfc25685b2))
* Update rabbitmq-components.mk ([`257b741`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/257b7416c2d4c92c81216e23953945cc4fa984b5))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.10`:

* Update rabbitmq-components.mk ([`5325271`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5325271053bc2b43b129a4a897ebed35e53d10a5))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`5069dfe`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5069dfea2fb0cfb5dc951ca28ae56024f733a43d))
* Update rabbitmq-components.mk ([`2ca24f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2ca24f337dbb374ac6357fb6886f4601a6c3dec2))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.10`:

* Merge pull request #18 from rabbitmq/rabbitmq-auth-backend-cache-17 ([`39757ba`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/39757ba0d40d3fc26542368a2f93dedb26edc6a2))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`a266521`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a266521a1ebacd581899d16acb38fd38ca110dd7))
* Update rabbitmq-components.mk ([`9e85a23`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9e85a237b6fc8f33006a42b704e3578a04b9839c))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`41ca966`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/41ca966f86b81ce9b868c9e74c6a9edf688d818a))
* Update rabbitmq-components.mk ([`05f3cae`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/05f3cae53823c8733c670d29dd54e8549c144fd7))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`cdda353`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cdda35359988997bddaea8a5fd722eb438032d5b))
* Update rabbitmq-components.mk ([`d413ec3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d413ec388529f07de22cd3c57563c432b2948de1))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`e988864`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e988864c43d4090f467dfcdf4e0a464b1904136a))
* Update rabbitmq-components.mk ([`503582e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/503582eaf8b5382ff0e0f929d52a3b8b6d974b89))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`bb3182b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bb3182b8490e2555fdafb678792abe5e411a56b0))
* Update rabbitmq-components.mk ([`38b9ad0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/38b9ad07066d93ae4efbf5d1ba664de1e0e8f8f3))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`ccc7587`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/ccc75874e95177267600c3fd43f19023ef0f4b46))
* Update rabbitmq-components.mk ([`36eb170`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/36eb170fd60e408f904673ff4269c6a834c1445e))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`b094293`](https://github.com/rabbitmq/rabbitmq-federation/commit/b09429354293bf679f059ea6e21c1cb5a0d08081))
* Update rabbitmq-components.mk ([`c348d60`](https://github.com/rabbitmq/rabbitmq-federation/commit/c348d60d4e5d730f09db3d6d4f7c3c8f278ba4f6))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`040f68f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/040f68f65f7bca66f52a1b4297af0ac38159d264))
* Update rabbitmq-components.mk ([`fc3d9d1`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fc3d9d17c905b67676df030fe5521c3f1d4c071e))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.11-rc.1`:

* Add client ID to connection metadata ([`a250e50`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a250e5043f8c03328a4b51de2d282c6755b18bcf))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`8d42c5c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/8d42c5ccf020e99c92d4f2571fedc22097dfd612))
* Update rabbitmq-components.mk ([`6c68c9a`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/6c68c9a2f8c9834a3ec668c2268038d3ac4aac97))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`0100082`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/0100082768c226235757845cc8953f2dc89960ef))
* Update rabbitmq-components.mk ([`fe63a74`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/fe63a740861c7f254337f9ec39294608de6a40d6))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`edd3257`](https://github.com/rabbitmq/rabbitmq-sharding/commit/edd3257a51f032fa8e52b8b562e76459924c15f4))
* Update rabbitmq-components.mk ([`f6e5881`](https://github.com/rabbitmq/rabbitmq-sharding/commit/f6e5881e0ace7849d825e9917b8aa39f5ee20899))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.11-rc.2`:

* Merge pull request #49 from rabbitmq/mk-idempotent-rabbit_shovel_dyn_worker_sup_sup-start-link ([`e5371ef`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e5371ef33957381fd69947ce20df084a07e005a3))
* Update (c) year ([`99a8476`](https://github.com/rabbitmq/rabbitmq-shovel/commit/99a847628a9ec271e7685643a42f3b5d59778687))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.11-rc.1`:

* Add test for default_topic_exchange, fixup parse_routing ([`5166874`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5166874ae30daa85be50bceeb47a9128a1ae5c75))
* Add cuttlefish config and test ([`25dbebd`](https://github.com/rabbitmq/rabbitmq-stomp/commit/25dbebda54841f659dbba4bd61b51e9ea4a69006))
* Add rabbitmq_stomp.default_topic_exchange configuration parameter ([`5ac71b8`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5ac71b85907ba1f235195ae89ada92f6d6ea0b47))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`baffe91`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/baffe919aa595e62de27c36a2864815bddbc1fd6))
* Update rabbitmq-components.mk ([`15d9479`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/15d947975a82587d7102aeacf60685f2c9d07943))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`08106f7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/08106f77c803135d76d0a121bd7f855349bde8fd))
* Update rabbitmq-components.mk ([`05be227`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/05be22780945308e1880353e000a134baf6f3fe6))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`caf1c23`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/caf1c23323274a1be2cfd88dc29b613ccbed0433))
* Update rabbitmq-components.mk ([`addd757`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/addd7575aa11c7b98af8e770bbffa7f2ef7df71f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.11-rc.2`:

* Merge pull request #655 from rabbitmq/rabbitmqadmin-pycodestyle ([`0de2a24b`](https://github.com/rabbitmq/rabbitmq-management/commit/0de2a24bf8b1c617215849499a6f4b951f68b32d))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`dcbf705`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/dcbf705fdadf187fb14e5044fbf25123ead9f0ce))
* Update rabbitmq-components.mk ([`9e9fe6e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/9e9fe6e32ceadea6dfdb23e0088d642769916d97))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`cac5d87`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/cac5d87d1de4db1f2e90bc35200c69d939cfa78d))
* Update rabbitmq-components.mk ([`a261165`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/a261165bf75a1fa815d9e3bd66d4c4d14b990b09))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`beab3a4`](https://github.com/rabbitmq/rabbitmq-top/commit/beab3a41be629f5b1582f0bb5454f5771b5abcb8))
* Update rabbitmq-components.mk ([`bf58269`](https://github.com/rabbitmq/rabbitmq-top/commit/bf5826902e77132b0e8d0f4b0613ad339905440e))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`890de67`](https://github.com/rabbitmq/rabbitmq-tracing/commit/890de6724f8dfcb55acf20eeccdf587ebe477e18))
* Update rabbitmq-components.mk ([`9c4c454`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9c4c454fe5e77ac1b278a0c704ca58e809dbc2a0))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`19f7294`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/19f7294caf5f57653ae7a2d599d65ef3750f29db))
* Update rabbitmq-components.mk ([`5302dc8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5302dc875e972638944e332cde5aac686bf14d01))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`3808b5c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3808b5c9a5c2214e9df0db7994798cb1484062b6))
* Update rabbitmq-components.mk ([`c98c034`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c98c034da741a81106ed02864e1bb9871cb15d22))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`53216e0`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/53216e0b8602dbe26a7d745a9db612209c7a611f))
* Update rabbitmq-components.mk ([`dcbef04`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/dcbef04f58fabe004c79463ab5069105dddf3a23))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`989fd62`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/989fd621d3bd494cf17f1841e07852a49b7c6d8c))
* Update rabbitmq-components.mk ([`1375e8c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/1375e8c3fe70da96df4a646864e6eb5db98383a1))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`757584e`](https://github.com/rabbitmq/rabbitmq-aws/commit/757584e9ec5b741b0c62111efc8e14cdd0e7be33))
* Update rabbitmq-components.mk ([`b708486`](https://github.com/rabbitmq/rabbitmq-aws/commit/b7084862827e7b54f1f8dda36f906776ed34a8c5))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`00c530b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/00c530b6011a39f7e010fe3e3b8729a21ddbfc73))
* Set connect and request timeouts ([`35948f3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/35948f3ba0b0fce2643b9aea07ba53b47044a632))
* Update rabbitmq-components.mk ([`fc223ad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/fc223ad1720c8b9b7c433875fee61901a0f6645c))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`9250636`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/92506362b08cee7b301d1e29d90c7473aa272779))
* Update rabbitmq-components.mk ([`36f11ef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/36f11ef9ac3841f61de629cd5de214188af18762))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`5c77c3f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5c77c3f072f7dafa7acf540c860a645b68ce4b68))
* Update rabbitmq-components.mk ([`0c43701`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0c43701d3c12fe3065c8126271b069685af334eb))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`c9724b8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c9724b80cfa1858fedf628d3a4df6c353bb5cd14))
* Update rabbitmq-components.mk ([`2fa5e17`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2fa5e17f597e75c1b9d94874a47ad7a13097ef4e))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`86f846a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/86f846a46bea2d5c731b8c6087b609a35b78886d))
* Update rabbitmq-components.mk ([`a680faf`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a680fafdb0e75f6eddb53921947fdddef1dd3872))

# Changes since RabbitMQ 3.7.10

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.10`:

* Travis: test on Erlang 20.3 as well ([`8d1bcb6`](https://github.com/rabbitmq/rabbitmq-common/commit/8d1bcb668fc65572372a0785232c4cffac394501))
* Use heartbeat_timeout/0 in more places ([`35770a0`](https://github.com/rabbitmq/rabbitmq-common/commit/35770a02697898f32646a1dace8627b111eb1d74))
* Introduce a new type, heartbeat_timeout, for documentation purposes ([`332eb2b`](https://github.com/rabbitmq/rabbitmq-common/commit/332eb2bb8a174b8f0e65b8a5c35041ee49a28c54))
* Merge pull request #293 from rabbitmq/lrb-heartbeat-debugging ([`cd39c66`](https://github.com/rabbitmq/rabbitmq-common/commit/cd39c665f53ff6904c715a91c609bd2758316dd0))
* rabbitmq-components.mk: Add sysmon_handler 1.1.0 ([`311385c`](https://github.com/rabbitmq/rabbitmq-common/commit/311385c5da5a3316245d292802fa816a1782b0f9))
* include/rabbit.hrl: Bump the required Erlang/OTP version to 20.3 ([`fff43ce`](https://github.com/rabbitmq/rabbitmq-common/commit/fff43ceb6a67fc88b24f0185babd9b7f782e9c52))
* Travis CI: Erlang 20.3 seems to be unavailable on Ubuntu Xenial image... ([`60686cb`](https://github.com/rabbitmq/rabbitmq-common/commit/60686cb720487ebc63ef55121e3bd0404a955eea))
* Travis CI: Use Ubuntu Xenial image ([`7c6d7b2`](https://github.com/rabbitmq/rabbitmq-common/commit/7c6d7b22ad3715db443715690e6ad3800c8b170b))
* Travis CI: Test against Erlang 20.3 and 21.2 ([`84c05f7`](https://github.com/rabbitmq/rabbitmq-common/commit/84c05f7d1ae10bde7e1b13f22c00b9dac7d05079))
* Travis CI: Use Elixir 1.6.6 ([`cb4c8b6`](https://github.com/rabbitmq/rabbitmq-common/commit/cb4c8b6d01f66fb0d8eec2e8972d0b2bacb49b81))
* Makefile: Remove the Hex.pm `maintainers` field from .app ([`de2eca8`](https://github.com/rabbitmq/rabbitmq-common/commit/de2eca859bbbae6182fa7673b07e65c2ff6bfe7a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.10`:

* Adapt man page styling for recent website CSS changes ([`e1b0cd5fd`](https://github.com/rabbitmq/rabbitmq-server/commit/e1b0cd5fd8bd6bc35c929d498f1a514a2a859537))
* rabbitmqctl(8): correct a reference ([`c87fb9d87`](https://github.com/rabbitmq/rabbitmq-server/commit/c87fb9d87ab18ca353396538406abb14617cc985))
* Disable large heap sysmon messages ([`e8ab0f0aa`](https://github.com/rabbitmq/rabbitmq-server/commit/e8ab0f0aa022e956dfd54bb30d7485ccb91e2ac8))
* Remove code that sets syslog listen IP ([`7d1165839`](https://github.com/rabbitmq/rabbitmq-server/commit/7d1165839bc5b391f835cf2b7ed09e56ca14b017))
* Remove a duplicate spec ([`6c1fd29b2`](https://github.com/rabbitmq/rabbitmq-server/commit/6c1fd29b2264532b7547f51d5bf23eec7784a2b7))
* Spacing ([`1d78c243f`](https://github.com/rabbitmq/rabbitmq-server/commit/1d78c243f026baa96fee96c1b5ab0f47b19d6184))
* Reintroduce the comment added in b0dd88351314cb4e0afca79cafa6bf315b42cbee ([`33dfc15b7`](https://github.com/rabbitmq/rabbitmq-server/commit/33dfc15b7bb03765dfb6cd65d9fec2597a0c2449))
* rabbit:await_startup: progress reporting ([`8e427b3bc`](https://github.com/rabbitmq/rabbitmq-server/commit/8e427b3bcee2d9ad2bf0856aa245acccc17568ea))
* await_startup: use default timeouts in ms, naming Per #1848 review. Pair @gerhard. (cherry picked from commit 44dabcf6c2bbfb79caaf83ac341bb3f2338be3be) ([`86bc6d95d`](https://github.com/rabbitmq/rabbitmq-server/commit/86bc6d95df715a69b3ce356e502d22bb8453b9b6))
* rabbitmq-plugins.8: document more flags, link to the relevant doc guide ([`cbd9ec203`](https://github.com/rabbitmq/rabbitmq-server/commit/cbd9ec203ef6a9ce36e925b398e7af26d0a3780f))
* Man page edits and updates ([`68f487cc3`](https://github.com/rabbitmq/rabbitmq-server/commit/68f487cc35d9265bfc914d1b1229616449661eab))
* Man pages: update dates ([`a41e1bcc9`](https://github.com/rabbitmq/rabbitmq-server/commit/a41e1bcc9b162a18d55577267baccd75dbd19586))
* Always copy rabbit.schema file ([`22f207593`](https://github.com/rabbitmq/rabbitmq-server/commit/22f20759359e8d61d3deabf7af5b4fbaed1b86f1))
* Introduce rabbit:is_booted/0, is_booting/0 ([`2ba9e19a0`](https://github.com/rabbitmq/rabbitmq-server/commit/2ba9e19a08cd79e09090414ad28996a11e806492))
* Export rabbit:is_booting/1 ([`d107329ec`](https://github.com/rabbitmq/rabbitmq-server/commit/d107329ec014d66330e4e0aca6f0937fbc0115f2))
* Merge pull request #1836 from rabbitmq/rabbitmq-server-1835 ([`d512eee58`](https://github.com/rabbitmq/rabbitmq-server/commit/d512eee58b43d6f7e853d92490ba4a1ae8512108))
* Update (c) year ([`66705ebb2`](https://github.com/rabbitmq/rabbitmq-server/commit/66705ebb2c08e4836d3c6debbdaf53772a376e66))
* OTP 21 compatibility ([`c723f91c8`](https://github.com/rabbitmq/rabbitmq-server/commit/c723f91c835b2aed3ca3a551b7c2d9b4a45973d2))
* Pre Erlang 21 stacktrace ([`62e267ff8`](https://github.com/rabbitmq/rabbitmq-server/commit/62e267ff868619b188a93238112facf18ada6be9))
* Merge pull request #1821 from rabbitmq/lrb-update-sysmon_handler ([`ec7a8c284`](https://github.com/rabbitmq/rabbitmq-server/commit/ec7a8c284f41f640f13e89c6a3c0ef007a93edc0))
* Merge pull request #1816 from rabbitmq/rabbitmq-server-952 ([`1475256a2`](https://github.com/rabbitmq/rabbitmq-server/commit/1475256a275d0fded72df8e512b99625a0d6274e))
* Update rabbitmq-components.mk ([`2be5a23ff`](https://github.com/rabbitmq/rabbitmq-server/commit/2be5a23ff37db78f5cfd9bec044ef04ed845d782))
* Travis CI: Update config from rabbitmq-common ([`efd2206e5`](https://github.com/rabbitmq/rabbitmq-server/commit/efd2206e56a90b6d96db929f1b42e24eb31e8869))
* Makefile: Add verbose testsuites to slow testsuites ([`185a202c7`](https://github.com/rabbitmq/rabbitmq-server/commit/185a202c75cd01468c1a4d34e5816844b2dbe1e1))
* Makefile: Update the list of slow testsuites ([`f78b48e73`](https://github.com/rabbitmq/rabbitmq-server/commit/f78b48e73b55863e827883d556bfc1da61ba4c29))
* per_vhost_connection_limit_partitions: Check connections count in a loop ([`308f6900e`](https://github.com/rabbitmq/rabbitmq-server/commit/308f6900e0f87771fd772ab6b0d74195fd55b329))
* Travis CI: Update config from rabbitmq-common ([`592ca479d`](https://github.com/rabbitmq/rabbitmq-server/commit/592ca479daa13400d9217d89e53b0ea1c87d1037))
* Travis CI: Update config from rabbitmq-common ([`333d8467a`](https://github.com/rabbitmq/rabbitmq-server/commit/333d8467a225ed9a8bde199f80843d2e05dcdc6d))
* New style config file example: list settings added in 3.7.9 and 3.7.10 ([`924916132`](https://github.com/rabbitmq/rabbitmq-server/commit/9249161323e30384c85ac3e5d395b8b0d5277eab))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`50b3c44`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/50b3c44c0e8f8aafaeec7231354443bfc25685b2))
* Update rabbitmq-components.mk ([`257b741`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/257b7416c2d4c92c81216e23953945cc4fa984b5))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.10`:

* Update rabbitmq-components.mk ([`5325271`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5325271053bc2b43b129a4a897ebed35e53d10a5))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`5069dfe`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5069dfea2fb0cfb5dc951ca28ae56024f733a43d))
* Update rabbitmq-components.mk ([`2ca24f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2ca24f337dbb374ac6357fb6886f4601a6c3dec2))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.10`:

* Merge pull request #18 from rabbitmq/rabbitmq-auth-backend-cache-17 ([`39757ba`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/39757ba0d40d3fc26542368a2f93dedb26edc6a2))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`a266521`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a266521a1ebacd581899d16acb38fd38ca110dd7))
* Update rabbitmq-components.mk ([`9e85a23`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9e85a237b6fc8f33006a42b704e3578a04b9839c))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`41ca966`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/41ca966f86b81ce9b868c9e74c6a9edf688d818a))
* Update rabbitmq-components.mk ([`05f3cae`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/05f3cae53823c8733c670d29dd54e8549c144fd7))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`cdda353`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cdda35359988997bddaea8a5fd722eb438032d5b))
* Update rabbitmq-components.mk ([`d413ec3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d413ec388529f07de22cd3c57563c432b2948de1))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`e988864`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e988864c43d4090f467dfcdf4e0a464b1904136a))
* Update rabbitmq-components.mk ([`503582e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/503582eaf8b5382ff0e0f929d52a3b8b6d974b89))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`bb3182b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bb3182b8490e2555fdafb678792abe5e411a56b0))
* Update rabbitmq-components.mk ([`38b9ad0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/38b9ad07066d93ae4efbf5d1ba664de1e0e8f8f3))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`ccc7587`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/ccc75874e95177267600c3fd43f19023ef0f4b46))
* Update rabbitmq-components.mk ([`36eb170`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/36eb170fd60e408f904673ff4269c6a834c1445e))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`b094293`](https://github.com/rabbitmq/rabbitmq-federation/commit/b09429354293bf679f059ea6e21c1cb5a0d08081))
* Update rabbitmq-components.mk ([`c348d60`](https://github.com/rabbitmq/rabbitmq-federation/commit/c348d60d4e5d730f09db3d6d4f7c3c8f278ba4f6))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`040f68f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/040f68f65f7bca66f52a1b4297af0ac38159d264))
* Update rabbitmq-components.mk ([`fc3d9d1`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fc3d9d17c905b67676df030fe5521c3f1d4c071e))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.10`:

* Add client ID to connection metadata ([`a250e50`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a250e5043f8c03328a4b51de2d282c6755b18bcf))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`16870c4`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/16870c41cd4f4509bca1aaa9eefe277e7f529cb5))
* Update rabbitmq-components.mk ([`943b0f3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/943b0f3ccb31ff94ea716436a38735f1dca300a8))
* Use {active,once} instead of async_recv ([`b1dbf17`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b1dbf17a68b780fe037eb92892c5bca591ad4d4b))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`8d42c5c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/8d42c5ccf020e99c92d4f2571fedc22097dfd612))
* Update rabbitmq-components.mk ([`6c68c9a`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/6c68c9a2f8c9834a3ec668c2268038d3ac4aac97))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`0100082`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/0100082768c226235757845cc8953f2dc89960ef))
* Update rabbitmq-components.mk ([`fe63a74`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/fe63a740861c7f254337f9ec39294608de6a40d6))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`edd3257`](https://github.com/rabbitmq/rabbitmq-sharding/commit/edd3257a51f032fa8e52b8b562e76459924c15f4))
* Update rabbitmq-components.mk ([`f6e5881`](https://github.com/rabbitmq/rabbitmq-sharding/commit/f6e5881e0ace7849d825e9917b8aa39f5ee20899))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.10`:

* Merge pull request #49 from rabbitmq/mk-idempotent-rabbit_shovel_dyn_worker_sup_sup-start-link ([`e5371ef`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e5371ef33957381fd69947ce20df084a07e005a3))
* Update (c) year ([`99a8476`](https://github.com/rabbitmq/rabbitmq-shovel/commit/99a847628a9ec271e7685643a42f3b5d59778687))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`6135fa4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6135fa42d1b6752e74b13ce989d0313124dacf43))
* Update rabbitmq-components.mk ([`a9af39a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a9af39a2e7198638a22ca4b27b9f434bb5dbbaa4))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.10`:

* Add test for default_topic_exchange, fixup parse_routing ([`5166874`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5166874ae30daa85be50bceeb47a9128a1ae5c75))
* Add cuttlefish config and test ([`25dbebd`](https://github.com/rabbitmq/rabbitmq-stomp/commit/25dbebda54841f659dbba4bd61b51e9ea4a69006))
* Add rabbitmq_stomp.default_topic_exchange configuration parameter ([`5ac71b8`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5ac71b85907ba1f235195ae89ada92f6d6ea0b47))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`de73b0d`](https://github.com/rabbitmq/rabbitmq-stomp/commit/de73b0da3bee6a91945d34495723120b700546c6))
* Update rabbitmq-components.mk ([`20cbaae`](https://github.com/rabbitmq/rabbitmq-stomp/commit/20cbaaec5514ed7848780def8457d2c8a8bc49b7))
* Use {active,once} instead of async_recv ([`827638c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/827638ccde3d056cfded8d49c0c268d8284e22e6))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`baffe91`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/baffe919aa595e62de27c36a2864815bddbc1fd6))
* Update rabbitmq-components.mk ([`15d9479`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/15d947975a82587d7102aeacf60685f2c9d07943))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`08106f7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/08106f77c803135d76d0a121bd7f855349bde8fd))
* Update rabbitmq-components.mk ([`05be227`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/05be22780945308e1880353e000a134baf6f3fe6))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`caf1c23`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/caf1c23323274a1be2cfd88dc29b613ccbed0433))
* Update rabbitmq-components.mk ([`addd757`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/addd7575aa11c7b98af8e770bbffa7f2ef7df71f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.10`:

* Merge pull request #655 from rabbitmq/rabbitmqadmin-pycodestyle ([`0de2a24b`](https://github.com/rabbitmq/rabbitmq-management/commit/0de2a24bf8b1c617215849499a6f4b951f68b32d))
* Truncate client ID, product and platform info at 120 characters ([`c68bd9a8`](https://github.com/rabbitmq/rabbitmq-management/commit/c68bd9a8035cb385482c9f77939c311da22ce7a5))
* Display client ID in connection list ([`fb664b32`](https://github.com/rabbitmq/rabbitmq-management/commit/fb664b3211c6d0dcb66be861643561c4e0085033))
* Define ConnectionRefusedError on Python 2.x ([`8dd204a7`](https://github.com/rabbitmq/rabbitmq-management/commit/8dd204a73575b818f6a8fdd1c5ea3a7f76d024b6))
* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`0d43bc82`](https://github.com/rabbitmq/rabbitmq-management/commit/0d43bc827fc6eb5fe446460f43245da7b8748555))
* Update rabbitmq-components.mk ([`c3094e2b`](https://github.com/rabbitmq/rabbitmq-management/commit/c3094e2badbc7de0d8cd7c1e3020996e07f3b194))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`dcbf705`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/dcbf705fdadf187fb14e5044fbf25123ead9f0ce))
* Update rabbitmq-components.mk ([`9e9fe6e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/9e9fe6e32ceadea6dfdb23e0088d642769916d97))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`cac5d87`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/cac5d87d1de4db1f2e90bc35200c69d939cfa78d))
* Update rabbitmq-components.mk ([`a261165`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/a261165bf75a1fa815d9e3bd66d4c4d14b990b09))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`beab3a4`](https://github.com/rabbitmq/rabbitmq-top/commit/beab3a41be629f5b1582f0bb5454f5771b5abcb8))
* Update rabbitmq-components.mk ([`bf58269`](https://github.com/rabbitmq/rabbitmq-top/commit/bf5826902e77132b0e8d0f4b0613ad339905440e))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`890de67`](https://github.com/rabbitmq/rabbitmq-tracing/commit/890de6724f8dfcb55acf20eeccdf587ebe477e18))
* Update rabbitmq-components.mk ([`9c4c454`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9c4c454fe5e77ac1b278a0c704ca58e809dbc2a0))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`19f7294`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/19f7294caf5f57653ae7a2d599d65ef3750f29db))
* Update rabbitmq-components.mk ([`5302dc8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5302dc875e972638944e332cde5aac686bf14d01))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`3808b5c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3808b5c9a5c2214e9df0db7994798cb1484062b6))
* Update rabbitmq-components.mk ([`c98c034`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c98c034da741a81106ed02864e1bb9871cb15d22))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`53216e0`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/53216e0b8602dbe26a7d745a9db612209c7a611f))
* Update rabbitmq-components.mk ([`dcbef04`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/dcbef04f58fabe004c79463ab5069105dddf3a23))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`989fd62`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/989fd621d3bd494cf17f1841e07852a49b7c6d8c))
* Update rabbitmq-components.mk ([`1375e8c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/1375e8c3fe70da96df4a646864e6eb5db98383a1))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`757584e`](https://github.com/rabbitmq/rabbitmq-aws/commit/757584e9ec5b741b0c62111efc8e14cdd0e7be33))
* Update rabbitmq-components.mk ([`b708486`](https://github.com/rabbitmq/rabbitmq-aws/commit/b7084862827e7b54f1f8dda36f906776ed34a8c5))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`00c530b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/00c530b6011a39f7e010fe3e3b8729a21ddbfc73))
* Set connect and request timeouts ([`35948f3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/35948f3ba0b0fce2643b9aea07ba53b47044a632))
* Update rabbitmq-components.mk ([`fc223ad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/fc223ad1720c8b9b7c433875fee61901a0f6645c))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`9250636`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/92506362b08cee7b301d1e29d90c7473aa272779))
* Update rabbitmq-components.mk ([`36f11ef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/36f11ef9ac3841f61de629cd5de214188af18762))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`5c77c3f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5c77c3f072f7dafa7acf540c860a645b68ce4b68))
* Update rabbitmq-components.mk ([`0c43701`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0c43701d3c12fe3065c8126271b069685af334eb))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`c9724b8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c9724b80cfa1858fedf628d3a4df6c353bb5cd14))
* Update rabbitmq-components.mk ([`2fa5e17`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2fa5e17f597e75c1b9d94874a47ad7a13097ef4e))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.10`:

* .travis.yml: sync Erlang and Elixir versions, require Erlang/OTP 20.3 ([`86f846a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/86f846a46bea2d5c731b8c6087b609a35b78886d))
* Update rabbitmq-components.mk ([`a680faf`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a680fafdb0e75f6eddb53921947fdddef1dd3872))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.10`:

* Add package changelog entries for 3.7.11-rc.2 ([`b9a1168`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b9a1168d403b1de6990d213ac9b14b96b6e5fcbe))
* Fedora/RPM: update service description ([`6cca993`](https://github.com/rabbitmq/rabbitmq-server-release/commit/6cca9932032f2134501144c0f8a75aff8e1d6f02))
* Add package changelog entries for 3.7.11-rc.1 ([`d55615f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d55615fdfdecbbbdb8f3339e1af1fe85eedb2039))
* Update rabbitmq-components.mk ([`6facea6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/6facea67dca6fddea1eb7fed149d06a0ab25e774))
* packaging: Bump the required Erlang/OTP version to 20.3 for 3.7.x ([`0cad9e5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0cad9e5b0f44a4ea59bd3af40ee76e4b23ba97a7))
