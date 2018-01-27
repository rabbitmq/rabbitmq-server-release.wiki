# Changes since RabbitMQ 3.7.3-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.3-rc.1`:

* rabbitmq-components.mk: Sort components alphabetically ([`f4abaa3`](https://github.com/rabbitmq/rabbitmq-common/commit/f4abaa39d934d007ebeba20139d5b6480b668ee4))
* mk/rabbitmq-components.mk: Add ra as a dependency ([`a2f0b95`](https://github.com/rabbitmq/rabbitmq-common/commit/a2f0b95daccf43c765363febcf8a83a923cde5b2))
* ssl_compat: Silence Dialyzer warning about ssl:connection_info/1 ([`c9f924c`](https://github.com/rabbitmq/rabbitmq-common/commit/c9f924c136facb755f0605cfdbb2f67407cf4933))
* rabbitmq-run.mk: Use plugins from `$(DEPS_DIR)` if `PLUGINS_FROM_DEPS_DIR` is defined ([`c703c78`](https://github.com/rabbitmq/rabbitmq-common/commit/c703c78dd233bf472f6d68fd816a96d7b1a9251a))
* Bump (c) year ([`0e74d2e`](https://github.com/rabbitmq/rabbitmq-common/commit/0e74d2e43584f20dd17315258bae1a1657c07a33))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.3-rc.1`:

* Quick typo fix ([`5b2c9bebf`](https://github.com/rabbitmq/rabbitmq-server/commit/5b2c9bebf06c877bc07656be18dfec85dcf68166))
* typo ([`d872adc9d`](https://github.com/rabbitmq/rabbitmq-server/commit/d872adc9d4adf63889574ce86685488db201695c))
* Revert "Change rabbit_nodes:all_running/0 behaviour." ([`3dee917b9`](https://github.com/rabbitmq/rabbitmq-server/commit/3dee917b941aa7db267b099e2fbd63267b6b77c0))
* Add a test to check channel interceptor hang. ([`5570b18f5`](https://github.com/rabbitmq/rabbitmq-server/commit/5570b18f5e26096927adffd0c6f2cbcc747ed346))
* Make sure rabbit_misc:pmap callbacks do not throw. ([`189a452d6`](https://github.com/rabbitmq/rabbitmq-server/commit/189a452d61eae952f86ae0c8a03857730d6b7f87))
* Change rabbit_nodes:all_running/0 behaviour. ([`85dcb4986`](https://github.com/rabbitmq/rabbitmq-server/commit/85dcb4986b855f381fdc3f6e106a4e8fd2a1bb11))
* Make it safier to call RPCs if a supervisor is not started yet. ([`b54e6018e`](https://github.com/rabbitmq/rabbitmq-server/commit/b54e6018eccc72dfa4eb1bb68bd65e64ed382e18))
* Update rabbitmq-components.mk ([`affb941c9`](https://github.com/rabbitmq/rabbitmq-server/commit/affb941c94de205c304b8e4ea2dc3270896fe9bc))
* Add a README for ./docs ([`132d2b0fd`](https://github.com/rabbitmq/rabbitmq-server/commit/132d2b0fd0e2d150a00e25c59b119fa35ab11de6))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`e1153cc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e1153cc908e9cd3c91e093cedca5b46b5a3ba8fc))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`0b61491`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0b6149176fe4b8e20d96f753536c8e256698cd62))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`839c6fe`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/839c6fe589f1184ab58ab809cd54df640f5602e4))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`d9e4231`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d9e423132749f3423097f24b63248834df6d1705))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`cf4b6f4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/cf4b6f4bb8c143192d592da0c51a5031f8920112))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.3-rc.1`:

* Update rabbitmq-components.mk ([`215bec2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/215bec28c011bff69afd326e6500b4ea2f1d900d))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`aed6895`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/aed6895a1df4fd3df125384a0e3c9aa3bf632687))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`c0575a9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c0575a9adf750b6f9d59e02a2b5eaea3c427f2b0))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`abe9e7d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/abe9e7dec44ff25b92023360dff9dfeaf04b2be4))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a1a9a2f`](https://github.com/rabbitmq/rabbitmq-federation/commit/a1a9a2fbe3f6c10e7586dacd48b181e9f835841e))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`cb6a24d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/cb6a24dae44cd3cb614d5d378eb8ef973adbfaea))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.3-rc.1`:

* Update rabbitmq-components.mk ([`e3c4278`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/e3c427896c97c7eb00a5f2282eee36a5256b11c6))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`ecd66a9`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ecd66a91079fc5759920b6bdc95f017c167118e2))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b6077df`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b6077df7608e283c28fe91fc78d1d9d060558948))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`4292c41`](https://github.com/rabbitmq/rabbitmq-sharding/commit/4292c41018a121c8976fbbf31fec18fb4d0bc88d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`d9bd552`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d9bd55271db97dd0de976d5ebb7c0ac7436bb83e))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`7dc9f79`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7dc9f79c52c92f223fd88f22fc1da8752ebd4f5a))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`ce5b058`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ce5b058d0c26987ae6f53f7e30434d0832e98b48))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`5fdb071`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5fdb071846f2bfc258894e10282991dbcb53a953))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`04fe877`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/04fe877a91c4af126d5e37ea350c885424a5614e))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.3-rc.1`:

* Update rabbitmq-components.mk ([`df352c10`](https://github.com/rabbitmq/rabbitmq-management/commit/df352c10ac95bf45042d83ffa3d1418cee642007))
* Set selected on the option we want to be the default ([`beb8a825`](https://github.com/rabbitmq/rabbitmq-management/commit/beb8a8253a8330a31cee21816e49b03192a9cc78))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`3d5238dd`](https://github.com/rabbitmq/rabbitmq-management/commit/3d5238dd6588d7bde6a6e2a255f5b76f986185e6))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`3fd11b1`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3fd11b122a00e1874ba2fc30ef72ed7b50a54ab1))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.3-rc.2`:

* Add API endpoint examples ([`20cdfb7`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/20cdfb79415edf6a46aa7afa41eefff9b97e5fd3))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.3-rc.1`:

* Update rabbitmq-components.mk ([`40de7d8`](https://github.com/rabbitmq/rabbitmq-top/commit/40de7d8fa07e31b3b05ca0062423a4ced840e77f))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a6c7bbf`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a6c7bbfe0b3638c14e39791723b7607bf35b6299))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a20049b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a20049b343e5c836814c088bb0720cf24733643b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b5c61cd`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b5c61cd8accfb6586d02db9e0ea83486fb53fce1))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`c684812`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c6848127c3d20ea8186deeabad2e16d68fa2a5f0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b00e3f9`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b00e3f94bb201fd259a2865a438828d4a66b2987))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`7ed2df0`](https://github.com/rabbitmq/rabbitmq-aws/commit/7ed2df0de97faa5d28766512007770f07c0c1b6e))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`86b9efb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/86b9efb81a1f5638118258a54288a707b68cbc48))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`70cf542`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/70cf542015dc703a58aaa58939494bf21ff18f76))
* Clarify what this plugin is and isn't [ci skip] ([`2a95c8b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/2a95c8b9e8a37f1eadacc07ba5d35fedb870fa6d))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`e0b37c2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e0b37c235bf7a866e50456f0957ed1c0da16c1a7))
* Clarify what this plugin is and isn't [ci skip] ([`82999ea`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/82999ea4e8245846eec19d33987d3802f2ba2630))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`e4be195`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/e4be195768722650a46f1780eae172e85150cd5c))
* Set initial health check status to Passing ([`d75524d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d75524dcd4db9b98ee86f58eaaa1a9796f8a7bd1))
* Clarify what this plugin is and isn't [ci skip] ([`5849e5c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5849e5ca5ebbee245da32baefd5bd75ca4e19f4d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`757a388`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/757a388477fd20f921807e52c3cf20be00337aa4))
* Clarify what this plugin is and isn't [ci skip] ([`c2bebb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c2bebb3b4dcc0bbb4a5e02e6c523b4a3a6911316))

# Changes since RabbitMQ 3.7.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.1`:

* rabbitmq-components.mk: Sort components alphabetically ([`f4abaa3`](https://github.com/rabbitmq/rabbitmq-common/commit/f4abaa39d934d007ebeba20139d5b6480b668ee4))
* mk/rabbitmq-components.mk: Add ra as a dependency ([`a2f0b95`](https://github.com/rabbitmq/rabbitmq-common/commit/a2f0b95daccf43c765363febcf8a83a923cde5b2))
* ssl_compat: Silence Dialyzer warning about ssl:connection_info/1 ([`c9f924c`](https://github.com/rabbitmq/rabbitmq-common/commit/c9f924c136facb755f0605cfdbb2f67407cf4933))
* rabbitmq-run.mk: Use plugins from `$(DEPS_DIR)` if `PLUGINS_FROM_DEPS_DIR` is defined ([`c703c78`](https://github.com/rabbitmq/rabbitmq-common/commit/c703c78dd233bf472f6d68fd816a96d7b1a9251a))
* Bump (c) year ([`41be090`](https://github.com/rabbitmq/rabbitmq-common/commit/41be090061b4ca3b7a8665784268d740584b689b))
* Bump (c) year ([`0e74d2e`](https://github.com/rabbitmq/rabbitmq-common/commit/0e74d2e43584f20dd17315258bae1a1657c07a33))
* rabbitmq-tools.mk: Add `commits-since-release` target ([`4ec7081`](https://github.com/rabbitmq/rabbitmq-common/commit/4ec70815c5a796493329b7804e6bb7ac38d104cb))
* Introduce rabbit_data_coercion:{to_map/1, to_proplist/1} ([`7317e4d`](https://github.com/rabbitmq/rabbitmq-common/commit/7317e4dad7fbb8e523833b0adf8e258c3b53711a))
* Travis CI: `stable` was renamed to `v3.6.x` ([`6a9c4c9`](https://github.com/rabbitmq/rabbitmq-common/commit/6a9c4c91e51162297be775c17149b2775c6ad624))
* rabbitmq-components.mk: Switch base branch to `v3.6.x` ([`1e68e43`](https://github.com/rabbitmq/rabbitmq-common/commit/1e68e437258d34169f462dd03258ca3f1685aa4c))
* rabbitmq-components.mk: Import changes from `master` ([`837e09b`](https://github.com/rabbitmq/rabbitmq-common/commit/837e09bbc732fbd27952d089025634e0a827ecdb))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.1`:

* Quick typo fix ([`5b2c9bebf`](https://github.com/rabbitmq/rabbitmq-server/commit/5b2c9bebf06c877bc07656be18dfec85dcf68166))
* typo ([`d872adc9d`](https://github.com/rabbitmq/rabbitmq-server/commit/d872adc9d4adf63889574ce86685488db201695c))
* Revert "Change rabbit_nodes:all_running/0 behaviour." ([`3dee917b9`](https://github.com/rabbitmq/rabbitmq-server/commit/3dee917b941aa7db267b099e2fbd63267b6b77c0))
* Add a test to check channel interceptor hang. ([`5570b18f5`](https://github.com/rabbitmq/rabbitmq-server/commit/5570b18f5e26096927adffd0c6f2cbcc747ed346))
* Make sure rabbit_misc:pmap callbacks do not throw. ([`189a452d6`](https://github.com/rabbitmq/rabbitmq-server/commit/189a452d61eae952f86ae0c8a03857730d6b7f87))
* Change rabbit_nodes:all_running/0 behaviour. ([`85dcb4986`](https://github.com/rabbitmq/rabbitmq-server/commit/85dcb4986b855f381fdc3f6e106a4e8fd2a1bb11))
* Make it safier to call RPCs if a supervisor is not started yet. ([`b54e6018e`](https://github.com/rabbitmq/rabbitmq-server/commit/b54e6018eccc72dfa4eb1bb68bd65e64ed382e18))
* Update rabbitmq-components.mk ([`affb941c9`](https://github.com/rabbitmq/rabbitmq-server/commit/affb941c94de205c304b8e4ea2dc3270896fe9bc))
* Add a README for ./docs ([`132d2b0fd`](https://github.com/rabbitmq/rabbitmq-server/commit/132d2b0fd0e2d150a00e25c59b119fa35ab11de6))
* Temporarily raise log high water mack when node boots ([`b33701345`](https://github.com/rabbitmq/rabbitmq-server/commit/b33701345218207454191afe2242107372a9cace))
* Make sure this user is actually passwordless ([`43c59a2f0`](https://github.com/rabbitmq/rabbitmq-server/commit/43c59a2f05b692e21d4ab6821b04ff6bfce79d23))
* Improve test coverage for rabbit_auth_backend_internal:set_tags/3 ([`8068b5cbc`](https://github.com/rabbitmq/rabbitmq-server/commit/8068b5cbcfe1d790abd2a0dc58f324736aa0df2f))
* rabbitmq.conf.example: 3.7.x uses 10 TLS acceptors by default ([`bef969eab`](https://github.com/rabbitmq/rabbitmq-server/commit/bef969eabcd44b5acf358bb67d78cea882fa5f3f))
* rabbitmq.conf.example: update MQTT keys related to anonymous connections ([`e47387cc1`](https://github.com/rabbitmq/rabbitmq-server/commit/e47387cc1d34ca9948dcffce8eff76aac15aa309))
* rabbitmq.conf.example: re-arrange and edit logging configuration ([`d3da65445`](https://github.com/rabbitmq/rabbitmq-server/commit/d3da6544595f953652f9765c2879fb1c2339ec5c))
* Log message typos ([`e091696e1`](https://github.com/rabbitmq/rabbitmq-server/commit/e091696e1e73b5d04efe4d71e0a29b5bd45a9f49))
* Cosmetics ([`0845abb5a`](https://github.com/rabbitmq/rabbitmq-server/commit/0845abb5ae95fc080bf29b10d91cd3027970749e))
* Prevent internal authN backend from accepting blank passwords ([`bd4047505`](https://github.com/rabbitmq/rabbitmq-server/commit/bd40475057446c841c9531515d452df532841ec0))
* Explain the heads in rabbit_auth_backend_internal:user_login_authentication/2. ([`82ed78914`](https://github.com/rabbitmq/rabbitmq-server/commit/82ed78914bf0c121f1ba367c15966b51219e142e))
* Do not quote RABBITMQ_CTL_ERL_ARGS and ignore shellcheck warning ([`eed0d3955`](https://github.com/rabbitmq/rabbitmq-server/commit/eed0d39554e78af942512f3027d259645ba6305e))
* Run escript and use RABBITMQ_CTL_ERL_ARGS env variable ([`f2960e445`](https://github.com/rabbitmq/rabbitmq-server/commit/f2960e4452b75cda5763d7b33ffb4013c04f815d))
* log.rabbit => log.exchange ([`6bd51a015`](https://github.com/rabbitmq/rabbitmq-server/commit/6bd51a0153660d21c1ed9d573ce40d58f7d90af4))
* Add lager backend that logs to amq.rabbitmq.log ([`946893151`](https://github.com/rabbitmq/rabbitmq-server/commit/9468931517d9e51fc9167d35432f37744c195908))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`e1153cc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e1153cc908e9cd3c91e093cedca5b46b5a3ba8fc))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`0b61491`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0b6149176fe4b8e20d96f753536c8e256698cd62))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`839c6fe`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/839c6fe589f1184ab58ab809cd54df640f5602e4))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`d9e4231`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d9e423132749f3423097f24b63248834df6d1705))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`cf4b6f4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/cf4b6f4bb8c143192d592da0c51a5031f8920112))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`215bec2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/215bec28c011bff69afd326e6500b4ea2f1d900d))
* Correct a merge done via GitHub UI ([`96c2670`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96c267001b400f496c884ffbbcfd935f191bbb0e))
* Add missing [single value] LDAP config properties to Cuttlefish schema ([`938130a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/938130ad95c98a308b77cd00c5eef4fec9549120))
* Travis CI: Update config from rabbitmq-common ([`283f833`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/283f8332ccef9f51e6d413e7d25eace89e086fd7))
* Update rabbitmq-components.mk ([`2a1fac2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a1fac2f05aa617d79d0152f30282737f45cb7bf))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`aed6895`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/aed6895a1df4fd3df125384a0e3c9aa3bf632687))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`c0575a9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c0575a9adf750b6f9d59e02a2b5eaea3c427f2b0))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`abe9e7d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/abe9e7dec44ff25b92023360dff9dfeaf04b2be4))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a1a9a2f`](https://github.com/rabbitmq/rabbitmq-federation/commit/a1a9a2fbe3f6c10e7586dacd48b181e9f835841e))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`cb6a24d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/cb6a24dae44cd3cb614d5d378eb8ef973adbfaea))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`e3c4278`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/e3c427896c97c7eb00a5f2282eee36a5256b11c6))
* Ignore debug/* ([`318a967`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/318a967b5d7bec5183c42e53599c28b60bb69a13))
* Support maps as well as proplists when fetching global runtime params ([`7577a31`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7577a312fd42b9a80964fef235b7b9150e6379b6))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`ecd66a9`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ecd66a91079fc5759920b6bdc95f017c167118e2))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b6077df`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b6077df7608e283c28fe91fc78d1d9d060558948))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`4292c41`](https://github.com/rabbitmq/rabbitmq-sharding/commit/4292c41018a121c8976fbbf31fec18fb4d0bc88d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`d9bd552`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d9bd55271db97dd0de976d5ebb7c0ac7436bb83e))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`7dc9f79`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7dc9f79c52c92f223fd88f22fc1da8752ebd4f5a))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`ce5b058`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ce5b058d0c26987ae6f53f7e30434d0832e98b48))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`5fdb071`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5fdb071846f2bfc258894e10282991dbcb53a953))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`04fe877`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/04fe877a91c4af126d5e37ea350c885424a5614e))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`df352c10`](https://github.com/rabbitmq/rabbitmq-management/commit/df352c10ac95bf45042d83ffa3d1418cee642007))
* Set selected on the option we want to be the default ([`beb8a825`](https://github.com/rabbitmq/rabbitmq-management/commit/beb8a8253a8330a31cee21816e49b03192a9cc78))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`3d5238dd`](https://github.com/rabbitmq/rabbitmq-management/commit/3d5238dd6588d7bde6a6e2a255f5b76f986185e6))
* Restore option order here ([`feaca0f8`](https://github.com/rabbitmq/rabbitmq-management/commit/feaca0f8f40c0ebbe5c91de12565c5786b2249aa))
* Set up password dropdown based on user password presence ([`41aa96c0`](https://github.com/rabbitmq/rabbitmq-management/commit/41aa96c007cff9e1c0176a3096e34f3e6925caff))
* Update user tags when password is cleared ([`e41d580a`](https://github.com/rabbitmq/rabbitmq-management/commit/e41d580a80586087d215244818d96bee62ef49a6))
* Definition import: coerce maps to proplists ([`ae3a3e61`](https://github.com/rabbitmq/rabbitmq-management/commit/ae3a3e6116eeeb104a6611f6ae451ae56b847cd2))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`844f8840`](https://github.com/rabbitmq/rabbitmq-management/commit/844f88408046e786a86b3c78cb558a742192b583))
* rabbit_mgmt_http_SUITE: compute number of pages here ([`103f8c1c`](https://github.com/rabbitmq/rabbitmq-management/commit/103f8c1c00441847d7871ea1c9c7e2fd36d48b69))
* More rabbit_mgmt_http_SUITE stability improvements ([`ae989792`](https://github.com/rabbitmq/rabbitmq-management/commit/ae989792e24c701d2cda13f93fa2639fd231f89e))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`03941207`](https://github.com/rabbitmq/rabbitmq-management/commit/03941207cde7067fe016d2283386b21c17808433))
* Give stats a chance to refresh in this test, too ([`538e01bb`](https://github.com/rabbitmq/rabbitmq-management/commit/538e01bb243b0cc042a7c08fbbdf31f8b3682580))
* Ensure content-type is only set once ([`95a86710`](https://github.com/rabbitmq/rabbitmq-management/commit/95a86710e93bbd5156393b3b2568ecc6ec35e282))
* adjust the dropdown width ([`86525f4b`](https://github.com/rabbitmq/rabbitmq-management/commit/86525f4b6bed978a7888f12bc21fbfc2bad78dbb))
* Travis CI: Update config from rabbitmq-common ([`e1ffddda`](https://github.com/rabbitmq/rabbitmq-management/commit/e1ffddda740a1fcf716ee0a4658509cc82ae4ffd))
* Update rabbitmq-components.mk ([`63abcd1a`](https://github.com/rabbitmq/rabbitmq-management/commit/63abcd1a9241b0cd0fe6b4ded9963590c9a4c92f))
* Update rabbitmq-components.mk ([`ce2b5187`](https://github.com/rabbitmq/rabbitmq-management/commit/ce2b5187e420e7d330d74a71c7e75a13d265e988))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`3fd11b1`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3fd11b122a00e1874ba2fc30ef72ed7b50a54ab1))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.1`:

* Add API endpoint examples ([`20cdfb7`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/20cdfb79415edf6a46aa7afa41eefff9b97e5fd3))
* Update rabbitmq-components.mk ([`a4ea9e9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/a4ea9e9c3290ef85fc7ac74a28eae7dd64f86958))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`40de7d8`](https://github.com/rabbitmq/rabbitmq-top/commit/40de7d8fa07e31b3b05ca0062423a4ced840e77f))
* Fix node & rows selector post jQuery 1.12 upgrade ([`8dffdad`](https://github.com/rabbitmq/rabbitmq-top/commit/8dffdadc75418c7a7cb21e1ffc5ac7dd8c5f82d6))
* Travis CI: Update config from rabbitmq-common ([`18e27a1`](https://github.com/rabbitmq/rabbitmq-top/commit/18e27a1c3b9bbc53ba387e56bbe6c6b06be3f173))
* Update rabbitmq-components.mk ([`b901d9d`](https://github.com/rabbitmq/rabbitmq-top/commit/b901d9d3f667631fd5407a19df1c68827bfb3e57))
* Update rabbitmq-components.mk ([`33a58d4`](https://github.com/rabbitmq/rabbitmq-top/commit/33a58d44657c157851149afb170164d1f9bf707c))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a6c7bbf`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a6c7bbfe0b3638c14e39791723b7607bf35b6299))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`a20049b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a20049b343e5c836814c088bb0720cf24733643b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b5c61cd`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b5c61cd8accfb6586d02db9e0ea83486fb53fce1))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`c684812`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c6848127c3d20ea8186deeabad2e16d68fa2a5f0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`b00e3f9`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b00e3f94bb201fd259a2865a438828d4a66b2987))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.1`:

* Update rabbitmq-components.mk ([`7ed2df0`](https://github.com/rabbitmq/rabbitmq-aws/commit/7ed2df0de97faa5d28766512007770f07c0c1b6e))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`86b9efb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/86b9efb81a1f5638118258a54288a707b68cbc48))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`70cf542`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/70cf542015dc703a58aaa58939494bf21ff18f76))
* Clarify what this plugin is and isn't [ci skip] ([`2a95c8b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/2a95c8b9e8a37f1eadacc07ba5d35fedb870fa6d))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`e0b37c2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e0b37c235bf7a866e50456f0957ed1c0da16c1a7))
* Clarify what this plugin is and isn't [ci skip] ([`82999ea`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/82999ea4e8245846eec19d33987d3802f2ba2630))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`e4be195`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/e4be195768722650a46f1780eae172e85150cd5c))
* Set initial health check status to Passing ([`d75524d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d75524dcd4db9b98ee86f58eaaa1a9796f8a7bd1))
* Clarify what this plugin is and isn't [ci skip] ([`5849e5c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5849e5ca5ebbee245da32baefd5bd75ca4e19f4d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.2`:

* Update rabbitmq-components.mk ([`757a388`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/757a388477fd20f921807e52c3cf20be00337aa4))
* Clarify what this plugin is and isn't [ci skip] ([`c2bebb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c2bebb3b4dcc0bbb4a5e02e6c523b4a3a6911316))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.2`:

* Add package changelog entries for 3.7.3-rc.2 ([`6458374`](https://github.com/rabbitmq/rabbitmq-server-release/commit/64583747b0f9721223ac7be54c3f7ec6ba782f28))
* Update rabbitmq-components.mk ([`dbdc632`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dbdc63263f089b0ad8d66c28d06d41373ee8bf00))
* Add package changelog entries for 3.7.3-rc.1 ([`f523c00`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f523c008fe502c61b4f0190009caeaf49156d9d6))
