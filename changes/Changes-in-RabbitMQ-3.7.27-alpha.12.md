# Changes since RabbitMQ 3.7.26

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.26`:

* Revert switch to sys:get_log/1 ([`8146339`](https://github.com/rabbitmq/rabbitmq-common/commit/8146339a8fbdd65b83d1dec53c25ceaf5a635ca7))
* Address deprecation of erlang:get_stacktrace/0 and sys:get_debug/3 ([`4288ee3`](https://github.com/rabbitmq/rabbitmq-common/commit/4288ee3884bf43d3211da0f4e5767c85f3cbcb79))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`518b2d1`](https://github.com/rabbitmq/rabbitmq-common/commit/518b2d1a65e6a85ebd4f514e19532467a18bdf3f))
* include/rabbit.hrl: Add type spec for #amqqueue{} record ([`c1a231e`](https://github.com/rabbitmq/rabbitmq-common/commit/c1a231e6e7bf243719803641200eff8e97660093))
* Add OAuth 2 plugin to rabbitmq-components.mk ([`f4a5624`](https://github.com/rabbitmq/rabbitmq-common/commit/f4a56249e34b024dc99d430d2a8328076cd29a85))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.26`:

* Merge pull request #2365 from rabbitmq/simple_ha-test-stability ([`c700ff899`](https://github.com/rabbitmq/rabbitmq-server/commit/c700ff899d12d6b2c9ca9e7257266a2522948538))
* rabbit: Take stacktrace from try/catch instead of erlang:get_stacktrace() ([`dda1be45a`](https://github.com/rabbitmq/rabbitmq-server/commit/dda1be45a73b1622076d202e3f668116e897b958))
* amqqueue_backward_compatibility_SUITE: Fix initial queue state ([`d6777ac85`](https://github.com/rabbitmq/rabbitmq-server/commit/d6777ac8542b9114885048f6cd21b9df3b0bb6b6))
* Fix several type specs ([`d66538885`](https://github.com/rabbitmq/rabbitmq-server/commit/d6653888550e5fae9f19bd204b0d4f40dc086f4c))
* rabbit_connection_tracking: Disable `race_conditions` check for register_connection/1 ([`18e02f288`](https://github.com/rabbitmq/rabbitmq-server/commit/18e02f2889c5af640744cb122a349c588c973eee))
* rabbit_feature_flags: Fix type specs ([`a71f73b57`](https://github.com/rabbitmq/rabbitmq-server/commit/a71f73b57cabbdde8e2828b4f61c3515fbefb8a7))
* Type fixes to keep dialyzer happy ([`dc178e3df`](https://github.com/rabbitmq/rabbitmq-server/commit/dc178e3df57ec64e5f1296c999addff18b07513a))
* Remove all ct-partition test flakes ([`e7cc9c090`](https://github.com/rabbitmq/rabbitmq-server/commit/e7cc9c0902022e449536b5b2af353acb89cbb6cd))
* Update rabbitmq-components.mk ([`33c08bff1`](https://github.com/rabbitmq/rabbitmq-server/commit/33c08bff176441769ab18916cce27540df323d43))
* rabbit_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`3ad5c993a`](https://github.com/rabbitmq/rabbitmq-server/commit/3ad5c993a1f57c3c26ae5967db2eb8a13e424751))
* *_SUITE: Don't setup dist module when not needed ([`3209c9daa`](https://github.com/rabbitmq/rabbitmq-server/commit/3209c9daa05e320c4fd4025f98c42a96d0a028c0))
* *_SUITE: Use the new API for inet_tcp_proxy_dist ([`6213b7e28`](https://github.com/rabbitmq/rabbitmq-server/commit/6213b7e289bc6a56717797fcb0fd586e99bee544))
* rabbit_feature_flags: Improve timeout computation in `mark_as_enabled_remotely()` ([`a5db972ac`](https://github.com/rabbitmq/rabbitmq-server/commit/a5db972acad98531bb9e0a61ba5b819d4336a5f8))
* rabbit_feature_flags: Add a FIXME to try_to_write_enabled_feature_flags_list() ([`a29bd4e9d`](https://github.com/rabbitmq/rabbitmq-server/commit/a29bd4e9df189e5ec857b0048802a57aa840a476))
* rabbit_feature_flags: Restart registry regen if it changed meanwhile ([`adbd6d402`](https://github.com/rabbitmq/rabbitmq-server/commit/adbd6d40290576b9897e3fc78ed2d117f9cfd58a))
* rabbit_feature_flags: Fix concurrent registry module reload ([`665c9b32c`](https://github.com/rabbitmq/rabbitmq-server/commit/665c9b32c7ad425f041c044fcd4e71ea66cffe0a))
* rabbit_feature_flags: Log more details during registry reloading ([`9af1b5325`](https://github.com/rabbitmq/rabbitmq-server/commit/9af1b53250348203b427cd4abf8b3aa003a30b69))
* feature_flags_SUITE: Fix Lager configuration ([`f48506e11`](https://github.com/rabbitmq/rabbitmq-server/commit/f48506e117bcecc50082bd3955e8c8714e7e6f1e))
* feature_flags_SUITE: New testcase to test concurrent registry loading ([`1596cd1e1`](https://github.com/rabbitmq/rabbitmq-server/commit/1596cd1e17033eaf1b0da1bd251d643962cd3c71))
* rabbit_feature_flags: Translate a comment to English ([`a55feed24`](https://github.com/rabbitmq/rabbitmq-server/commit/a55feed24f85264b8171a10a0ece793b3ec12676))
* rabbit_feature_flags: Don't re-initiliaze registry if no feature flags ([`3e3c194bc`](https://github.com/rabbitmq/rabbitmq-server/commit/3e3c194bc6a3733611af7bd8f146090bd4346ea3))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f6cd558`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f6cd5585adad53443636c7093b81f6e5a1bcb791))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f7b50fd`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f7b50fdcbd2ed0c061e2c93bd7f07ee1eb3cb178))
* Revert "Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader" ([`01d8311`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/01d83116b1b93ecaa12ad778ad32787c781eab66))
* Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader ([`826cbb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/826cbb45eaba1ca3069217364e8ce45f343e414c))
* Merge pull request #48 from bougueil/sasl_outcome_failure_codes ([`591147a`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/591147acf572a68826c8dd865042b9c4ae309732))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`4125003`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4125003ab6365788eeeffb3403a81c4eb577630d))
* rabbit_amqp1_0_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`6b2c803`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6b2c803dcd30ffa41bea873e18bc72d0ec8a88d9))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`ede7f28`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ede7f2874d210ee8b35ed6a8008b98ae06680353))
* Merge pull request #30 from skbenraven/patch-1 ([`026f702`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/026f702744347183e9d36d5567cf5701bd838557))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`48e2bb9`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/48e2bb973a3d6c1282822764a336353a05fdacea))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`455e241`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/455e241ed7b98e33cb686add3d9bb0a16acfff2a))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`86dc7ac`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/86dc7acfc81c3c8c05d71e83b922e6abb818a96b))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`045a970`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/045a970f1601b230b6ca904ff1ab5d96941c03af))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`b5f30ec`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b5f30ecd4b1d22cddb5c69f23cf0e273a60c2c60))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.26`:

* Merge pull request #107 from rabbitmq/mk-handle-internal-exchange-check-timeouts ([`b4ce9ba`](https://github.com/rabbitmq/rabbitmq-federation/commit/b4ce9badfc394f3efa030d95a5c0be6d58a69652))
* Error handling around command channel ([`468b4ff`](https://github.com/rabbitmq/rabbitmq-federation/commit/468b4ffbfed8ecb8e5730d0367c4aa159376d53d))
* Update rabbitmq-components.mk ([`55b04cd`](https://github.com/rabbitmq/rabbitmq-federation/commit/55b04cd5237f11d8df8a6d6a535590b0f85ed222))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`c503859`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c5038595d921eed174aa8053cc39c40b4a8537d0))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`3bdb2bb`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3bdb2bb42941cf11795074335cb15e75f610f7e2))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`52e22cf`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/52e22cfba70e6bec234865992d520b45d5c7b4a0))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`189ec7f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/189ec7f8c0ddd58b0a45671b5caa62c0a4d1090a))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`9561765`](https://github.com/rabbitmq/rabbitmq-sharding/commit/9561765ee207c66be89c0ee0b0295073c2a4ce0d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`a689a48`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a689a4805da539bbaddf18b68f7c71065c61425b))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`20c17b9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/20c17b9fb9b8ac2dccb26f8efc7b2d9b6059bf48))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`0556d3f`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/0556d3f601957dc3740ea006218c9cb2db8ff74c))
* Merge pull request #76 from mgrafl/patch-2 ([`0318b27`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/0318b27ea40f1853cc32e340a429fcfcfc83317a))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`16b73c4`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/16b73c43cf92325c05af88e4c9c9806b2c89794b))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`63955bc`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/63955bcea569a721a5609bdcc61fd12be85a86a3))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.26`:

* Merge pull request #816 from rabbitmq/rabbitmq-management-815 ([`dd45ceb9`](https://github.com/rabbitmq/rabbitmq-management/commit/dd45ceb9946fdd0d9d6ca637dd493f8ccff24818))
* rabbit_mgmt_rabbitmqadmin_SUITE: Reset $HOME in end_per_testcase ([`407eb991`](https://github.com/rabbitmq/rabbitmq-management/commit/407eb991d18fc556d423822ca292d47aaab135a8))
* Update rabbitmq-components.mk ([`937c6ca9`](https://github.com/rabbitmq/rabbitmq-management/commit/937c6ca959498af94723c7627f73a3325afcaed9))
* Drive by change: reduce cyclomatic complexity highlighted by linter ([`04adac4a`](https://github.com/rabbitmq/rabbitmq-management/commit/04adac4a8d7ce33a6818f9ccfabbf314d9ca1a04))
* rabbitmqadmin: make --cli-switches take precedence over config file values ([`23013c9d`](https://github.com/rabbitmq/rabbitmq-management/commit/23013c9dd360d7860e44a57f6bc26e19fe547624))
* Fix export using python 3 ([`c43478b9`](https://github.com/rabbitmq/rabbitmq-management/commit/c43478b9784b19539f9c93fc2474ed4b88790acd))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`32bace4`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/32bace43c03f3469e95e19d578e782432709904e))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f38f393`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f38f393d9840f0d5de22ab22b74a4662c297b278))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`112b4cd`](https://github.com/rabbitmq/rabbitmq-top/commit/112b4cd9d7128ea7dcfae1b8616e441ae952ecea))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`6666817`](https://github.com/rabbitmq/rabbitmq-tracing/commit/666681727d94c3c033cecffba7638328e9bd9f92))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`395c2b4`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/395c2b43e7d4bd2d07004a4222d9f2a200c745d8))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`4c75494`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/4c754946ca74f36dc22c334c3433e6ffc36a156d))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`6d9674d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/6d9674d2ef7dfe2f5e174f01848475a98987d222))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`7e1e6af`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/7e1e6af83588f9d7acf4f4372d89316914b41ee2))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`c60db08`](https://github.com/rabbitmq/rabbitmq-aws/commit/c60db08767f07fe9edd1f74c3527bdc477b6fe1b))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`9fc1cbc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9fc1cbcce6e0d29c960f9ac8ad3dab83f866e370))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`347b9e9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/347b9e970030cd9b4928f0eb6ac8025443e31132))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`19cf8bc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/19cf8bc629d4739f0d75d638bf0e70767cf3b0f8))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`152382c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/152382c0e069d14522c6546a3d013fc09cf2b484))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`a19b3b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a19b3b2a6aab72e666097d22ee85008665ba9176))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`bebb403`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bebb40387d77eba131cdbb230c3200e8248205b8))
* Merge pull request #130 from nicolasbock/watch ([`d75683b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d75683b854948f5f206563d794bfa88d6269f97a))

# Changes since RabbitMQ 3.7.26

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.26`:

* Revert switch to sys:get_log/1 ([`8146339`](https://github.com/rabbitmq/rabbitmq-common/commit/8146339a8fbdd65b83d1dec53c25ceaf5a635ca7))
* Address deprecation of erlang:get_stacktrace/0 and sys:get_debug/3 ([`4288ee3`](https://github.com/rabbitmq/rabbitmq-common/commit/4288ee3884bf43d3211da0f4e5767c85f3cbcb79))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`518b2d1`](https://github.com/rabbitmq/rabbitmq-common/commit/518b2d1a65e6a85ebd4f514e19532467a18bdf3f))
* include/rabbit.hrl: Add type spec for #amqqueue{} record ([`c1a231e`](https://github.com/rabbitmq/rabbitmq-common/commit/c1a231e6e7bf243719803641200eff8e97660093))
* Add OAuth 2 plugin to rabbitmq-components.mk ([`f4a5624`](https://github.com/rabbitmq/rabbitmq-common/commit/f4a56249e34b024dc99d430d2a8328076cd29a85))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.26`:

* Merge pull request #2365 from rabbitmq/simple_ha-test-stability ([`c700ff899`](https://github.com/rabbitmq/rabbitmq-server/commit/c700ff899d12d6b2c9ca9e7257266a2522948538))
* rabbit: Take stacktrace from try/catch instead of erlang:get_stacktrace() ([`dda1be45a`](https://github.com/rabbitmq/rabbitmq-server/commit/dda1be45a73b1622076d202e3f668116e897b958))
* amqqueue_backward_compatibility_SUITE: Fix initial queue state ([`d6777ac85`](https://github.com/rabbitmq/rabbitmq-server/commit/d6777ac8542b9114885048f6cd21b9df3b0bb6b6))
* Fix several type specs ([`d66538885`](https://github.com/rabbitmq/rabbitmq-server/commit/d6653888550e5fae9f19bd204b0d4f40dc086f4c))
* rabbit_connection_tracking: Disable `race_conditions` check for register_connection/1 ([`18e02f288`](https://github.com/rabbitmq/rabbitmq-server/commit/18e02f2889c5af640744cb122a349c588c973eee))
* rabbit_feature_flags: Fix type specs ([`a71f73b57`](https://github.com/rabbitmq/rabbitmq-server/commit/a71f73b57cabbdde8e2828b4f61c3515fbefb8a7))
* Type fixes to keep dialyzer happy ([`dc178e3df`](https://github.com/rabbitmq/rabbitmq-server/commit/dc178e3df57ec64e5f1296c999addff18b07513a))
* Remove all ct-partition test flakes ([`e7cc9c090`](https://github.com/rabbitmq/rabbitmq-server/commit/e7cc9c0902022e449536b5b2af353acb89cbb6cd))
* Update rabbitmq-components.mk ([`33c08bff1`](https://github.com/rabbitmq/rabbitmq-server/commit/33c08bff176441769ab18916cce27540df323d43))
* rabbit_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`3ad5c993a`](https://github.com/rabbitmq/rabbitmq-server/commit/3ad5c993a1f57c3c26ae5967db2eb8a13e424751))
* *_SUITE: Don't setup dist module when not needed ([`3209c9daa`](https://github.com/rabbitmq/rabbitmq-server/commit/3209c9daa05e320c4fd4025f98c42a96d0a028c0))
* *_SUITE: Use the new API for inet_tcp_proxy_dist ([`6213b7e28`](https://github.com/rabbitmq/rabbitmq-server/commit/6213b7e289bc6a56717797fcb0fd586e99bee544))
* rabbit_feature_flags: Improve timeout computation in `mark_as_enabled_remotely()` ([`a5db972ac`](https://github.com/rabbitmq/rabbitmq-server/commit/a5db972acad98531bb9e0a61ba5b819d4336a5f8))
* rabbit_feature_flags: Add a FIXME to try_to_write_enabled_feature_flags_list() ([`a29bd4e9d`](https://github.com/rabbitmq/rabbitmq-server/commit/a29bd4e9df189e5ec857b0048802a57aa840a476))
* rabbit_feature_flags: Restart registry regen if it changed meanwhile ([`adbd6d402`](https://github.com/rabbitmq/rabbitmq-server/commit/adbd6d40290576b9897e3fc78ed2d117f9cfd58a))
* rabbit_feature_flags: Fix concurrent registry module reload ([`665c9b32c`](https://github.com/rabbitmq/rabbitmq-server/commit/665c9b32c7ad425f041c044fcd4e71ea66cffe0a))
* rabbit_feature_flags: Log more details during registry reloading ([`9af1b5325`](https://github.com/rabbitmq/rabbitmq-server/commit/9af1b53250348203b427cd4abf8b3aa003a30b69))
* feature_flags_SUITE: Fix Lager configuration ([`f48506e11`](https://github.com/rabbitmq/rabbitmq-server/commit/f48506e117bcecc50082bd3955e8c8714e7e6f1e))
* feature_flags_SUITE: New testcase to test concurrent registry loading ([`1596cd1e1`](https://github.com/rabbitmq/rabbitmq-server/commit/1596cd1e17033eaf1b0da1bd251d643962cd3c71))
* rabbit_feature_flags: Translate a comment to English ([`a55feed24`](https://github.com/rabbitmq/rabbitmq-server/commit/a55feed24f85264b8171a10a0ece793b3ec12676))
* rabbit_feature_flags: Don't re-initiliaze registry if no feature flags ([`3e3c194bc`](https://github.com/rabbitmq/rabbitmq-server/commit/3e3c194bc6a3733611af7bd8f146090bd4346ea3))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f6cd558`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f6cd5585adad53443636c7093b81f6e5a1bcb791))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f7b50fd`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f7b50fdcbd2ed0c061e2c93bd7f07ee1eb3cb178))
* Revert "Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader" ([`01d8311`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/01d83116b1b93ecaa12ad778ad32787c781eab66))
* Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader ([`826cbb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/826cbb45eaba1ca3069217364e8ce45f343e414c))
* Merge pull request #48 from bougueil/sasl_outcome_failure_codes ([`591147a`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/591147acf572a68826c8dd865042b9c4ae309732))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`4125003`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4125003ab6365788eeeffb3403a81c4eb577630d))
* rabbit_amqp1_0_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`6b2c803`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6b2c803dcd30ffa41bea873e18bc72d0ec8a88d9))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`ede7f28`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ede7f2874d210ee8b35ed6a8008b98ae06680353))
* Merge pull request #30 from skbenraven/patch-1 ([`026f702`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/026f702744347183e9d36d5567cf5701bd838557))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`48e2bb9`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/48e2bb973a3d6c1282822764a336353a05fdacea))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`455e241`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/455e241ed7b98e33cb686add3d9bb0a16acfff2a))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`86dc7ac`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/86dc7acfc81c3c8c05d71e83b922e6abb818a96b))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`045a970`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/045a970f1601b230b6ca904ff1ab5d96941c03af))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`b5f30ec`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b5f30ecd4b1d22cddb5c69f23cf0e273a60c2c60))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.26`:

* Merge pull request #107 from rabbitmq/mk-handle-internal-exchange-check-timeouts ([`b4ce9ba`](https://github.com/rabbitmq/rabbitmq-federation/commit/b4ce9badfc394f3efa030d95a5c0be6d58a69652))
* Error handling around command channel ([`468b4ff`](https://github.com/rabbitmq/rabbitmq-federation/commit/468b4ffbfed8ecb8e5730d0367c4aa159376d53d))
* Update rabbitmq-components.mk ([`55b04cd`](https://github.com/rabbitmq/rabbitmq-federation/commit/55b04cd5237f11d8df8a6d6a535590b0f85ed222))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`c503859`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c5038595d921eed174aa8053cc39c40b4a8537d0))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`3bdb2bb`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3bdb2bb42941cf11795074335cb15e75f610f7e2))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`52e22cf`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/52e22cfba70e6bec234865992d520b45d5c7b4a0))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`189ec7f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/189ec7f8c0ddd58b0a45671b5caa62c0a4d1090a))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`9561765`](https://github.com/rabbitmq/rabbitmq-sharding/commit/9561765ee207c66be89c0ee0b0295073c2a4ce0d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`a689a48`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a689a4805da539bbaddf18b68f7c71065c61425b))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`20c17b9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/20c17b9fb9b8ac2dccb26f8efc7b2d9b6059bf48))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`0556d3f`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/0556d3f601957dc3740ea006218c9cb2db8ff74c))
* Merge pull request #76 from mgrafl/patch-2 ([`0318b27`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/0318b27ea40f1853cc32e340a429fcfcfc83317a))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`16b73c4`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/16b73c43cf92325c05af88e4c9c9806b2c89794b))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`63955bc`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/63955bcea569a721a5609bdcc61fd12be85a86a3))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.26`:

* Merge pull request #816 from rabbitmq/rabbitmq-management-815 ([`dd45ceb9`](https://github.com/rabbitmq/rabbitmq-management/commit/dd45ceb9946fdd0d9d6ca637dd493f8ccff24818))
* rabbit_mgmt_rabbitmqadmin_SUITE: Reset $HOME in end_per_testcase ([`407eb991`](https://github.com/rabbitmq/rabbitmq-management/commit/407eb991d18fc556d423822ca292d47aaab135a8))
* Update rabbitmq-components.mk ([`937c6ca9`](https://github.com/rabbitmq/rabbitmq-management/commit/937c6ca959498af94723c7627f73a3325afcaed9))
* Drive by change: reduce cyclomatic complexity highlighted by linter ([`04adac4a`](https://github.com/rabbitmq/rabbitmq-management/commit/04adac4a8d7ce33a6818f9ccfabbf314d9ca1a04))
* rabbitmqadmin: make --cli-switches take precedence over config file values ([`23013c9d`](https://github.com/rabbitmq/rabbitmq-management/commit/23013c9dd360d7860e44a57f6bc26e19fe547624))
* Fix export using python 3 ([`c43478b9`](https://github.com/rabbitmq/rabbitmq-management/commit/c43478b9784b19539f9c93fc2474ed4b88790acd))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`32bace4`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/32bace43c03f3469e95e19d578e782432709904e))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`f38f393`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f38f393d9840f0d5de22ab22b74a4662c297b278))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`112b4cd`](https://github.com/rabbitmq/rabbitmq-top/commit/112b4cd9d7128ea7dcfae1b8616e441ae952ecea))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`6666817`](https://github.com/rabbitmq/rabbitmq-tracing/commit/666681727d94c3c033cecffba7638328e9bd9f92))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`395c2b4`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/395c2b43e7d4bd2d07004a4222d9f2a200c745d8))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`4c75494`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/4c754946ca74f36dc22c334c3433e6ffc36a156d))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`6d9674d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/6d9674d2ef7dfe2f5e174f01848475a98987d222))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`7e1e6af`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/7e1e6af83588f9d7acf4f4372d89316914b41ee2))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`c60db08`](https://github.com/rabbitmq/rabbitmq-aws/commit/c60db08767f07fe9edd1f74c3527bdc477b6fe1b))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`9fc1cbc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9fc1cbcce6e0d29c960f9ac8ad3dab83f866e370))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`347b9e9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/347b9e970030cd9b4928f0eb6ac8025443e31132))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`19cf8bc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/19cf8bc629d4739f0d75d638bf0e70767cf3b0f8))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`152382c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/152382c0e069d14522c6546a3d013fc09cf2b484))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`a19b3b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a19b3b2a6aab72e666097d22ee85008665ba9176))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.26`:

* Update rabbitmq-components.mk ([`bebb403`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bebb40387d77eba131cdbb230c3200e8248205b8))
* Merge pull request #130 from nicolasbock/watch ([`d75683b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d75683b854948f5f206563d794bfa88d6269f97a))
