# Changes since RabbitMQ 3.7.24

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.24`:

* Bump minimum requirement to Erlang/OTP 21.3 ([`ef77a9b`](https://github.com/rabbitmq/rabbitmq-common/commit/ef77a9b7287c30565e181389a5e7f79b36ca25c5))
* Travis CI: Set $base_rmq_ref to `v3.7.x` ([`8c78d5b`](https://github.com/rabbitmq/rabbitmq-common/commit/8c78d5bf0cca771fde93de34fc3881fb04dfdc0b))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`f11d6cc`](https://github.com/rabbitmq/rabbitmq-common/commit/f11d6cc9b0858fe5d7632ca8f2ce6dc20f8dadae))
* Travis CI: Ensure Elixir is installed ([`e9c5c67`](https://github.com/rabbitmq/rabbitmq-common/commit/e9c5c6738440d4c40c19dae4a362b36654ca6c56))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`e02f982`](https://github.com/rabbitmq/rabbitmq-common/commit/e02f982fb0c3d3bb8e39d78aa47d7f6794ffd0fb))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`e10f9dd`](https://github.com/rabbitmq/rabbitmq-common/commit/e10f9dda54924c239355e39ccb22b02df6539f21))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.24`:

* feature_flags_SUITE: Make sure `rabbit` is not recompiled ([`a28432706`](https://github.com/rabbitmq/rabbitmq-server/commit/a2843270632f1982da305cc01dfd467ff0f80bc7))
* feature_flags_SUITE: Adapt `registry` test ([`fde30a0aa`](https://github.com/rabbitmq/rabbitmq-server/commit/fde30a0aaf78f1c52bdc1bf94592b8238b094f05))
* rabbit_feature_flags: Wait for old registry to be purged ([`fc0c2a135`](https://github.com/rabbitmq/rabbitmq-server/commit/fc0c2a1354e95f67b430877a4b4cb7b5c29646aa))
* rabbit_feature_flags: Add an API for testsuites to add their own feature flags ([`fca7492bb`](https://github.com/rabbitmq/rabbitmq-server/commit/fca7492bbe86ac7e3ec38f178d62f24bdb675870))
* Merge pull request #2273 from luos/fix_crashed_queues_on_startup ([`44e854d34`](https://github.com/rabbitmq/rabbitmq-server/commit/44e854d34ee62bd36347929ebf1b3478ea5921a2))
* rabbit_feature_flags: Use the new try Class:Reason:Stacktrace syntax ([`86b67a155`](https://github.com/rabbitmq/rabbitmq-server/commit/86b67a1551a3b2f0261a3b7d920cbf5ef2118724))
* Revert "OTP 21 compatibility" ([`e268c2dab`](https://github.com/rabbitmq/rabbitmq-server/commit/e268c2daba6885aaddac04e757a37d4fe11ac0a7))
* Revert "Pre Erlang 21 stacktrace" ([`720afd2f9`](https://github.com/rabbitmq/rabbitmq-server/commit/720afd2f9ad186b57e262bc59754f46fa9317985))
* Use the new try/catch syntax to get the stacktrace in several testsuites ([`2eef1f1ef`](https://github.com/rabbitmq/rabbitmq-server/commit/2eef1f1ef4fc720e171e0bc176f74956cd475c6e))
* Travis CI: Update config from rabbitmq-common ([`b8b034cd6`](https://github.com/rabbitmq/rabbitmq-server/commit/b8b034cd6b5b1fa8a00d01c4e0acdb06b47159b3))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`cbf147537`](https://github.com/rabbitmq/rabbitmq-server/commit/cbf147537ebfa057ce111b8fac95beb69b7e04c0))
* Travis CI: Update config from rabbitmq-common ([`edd1a1e3e`](https://github.com/rabbitmq/rabbitmq-server/commit/edd1a1e3ef6249fe777a9bea7e2a551cd7b7664e))
* Travis CI: Refresh config patch ([`f07707ada`](https://github.com/rabbitmq/rabbitmq-server/commit/f07707ada55a4e5d8c3cb52b29318a5c208808e6))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`18bd6f2fe`](https://github.com/rabbitmq/rabbitmq-server/commit/18bd6f2fe8bed75e8ccb0736e5645118c7fbd853))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`d6ce67fa1`](https://github.com/rabbitmq/rabbitmq-server/commit/d6ce67fa1e30822e1bf7667ef81ff347ecc31efd))
* Conditionally start rabbit_os_signal_handler ([`79d0b942e`](https://github.com/rabbitmq/rabbitmq-server/commit/79d0b942e94b561dd8d19118c7ab1bdaa4d679d5))
* rabbit_os_signal_handler: Change which signals are handled ([`b8589ded5`](https://github.com/rabbitmq/rabbitmq-server/commit/b8589ded568239229788873c0d8b988f64a9ad35))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`3fe442fd7`](https://github.com/rabbitmq/rabbitmq-server/commit/3fe442fd7cb08632db8f16f82b90c24de4aca495))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.24`:

* Update erlang.mk ([`2c2740b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/2c2740bc0c617e7b9bc960520ad35526109c14f6))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`4689445`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/4689445e5b4219ffa52a8136f0756e54c8d57f96))
* Makefile: Include Erlang.mk plugins ([`ee4d85c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ee4d85c3e834d2ef267ba0db7eb5f4f3b25c5b6c))
* Makefile: Remove all useless bits ([`94d7f62`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/94d7f62e52f264c3d2b89faccb27e39c81202e65))
* Travis CI: Update config from rabbitmq-common ([`0bf869d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/0bf869db609b61946b64bfbd9b4daf6e40990008))
* Travis CI: Update config from rabbitmq-common ([`f1f4a13`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f1f4a1381a9d4d4a1eb9496db3cd45e0fb2c0ca0))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.24`:

* Make it possible for connection starter to opt out of failure notifications ([`fe97487`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fe97487bbcb0dd74c0d37540f992a6b13d9afb81))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`89e4cbb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/89e4cbb86dfda1aef6357a1d5ed5385d0fb0d4c3))
* Travis CI: Update config from rabbitmq-common ([`cf440bb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cf440bb732f782076733550c0a3a02d057832257))
* Travis CI: Refresh config patch ([`648a816`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/648a816ddca8daa8fe035b6075d2d722153ebea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2051abd`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/2051abd3c36c69d3f32edc80e39078c36fa8eda1))
* Travis CI: Update config from rabbitmq-common ([`cff5e48`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cff5e487c50e9521a9cdfc06f465d9dfa5395702))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a45d811`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a45d811cfd4f7aba8884ac09e5c661bb670be1ff))
* Travis CI: Update config from rabbitmq-common ([`038ba0b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/038ba0b304ae32a5f4e1f23e149f82545a8f5c27))
* Add some essential debug logging of requests issued ([`746f620`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/746f620e07d2907e8c949d01ba4e717dc80c1bde))
* Manually apply #68 with reduced duplication ([`a800a89`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a800a89ffb3a71e5dfc20b14c560ead219df386c))
* Django example: white list localhost ([`637d3fc`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/637d3fc06b7840743d12f8d0f5afc3cdcd61056d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7e64787`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7e647873c138bd166f4a4342f2c17fb652341529))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`87b68e2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/87b68e29fd85459665581bc65c2b58f8e2115f79))
* example/README.md: Record the source of those LDIF files ([`4aeb60a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/4aeb60a46a546482630b9b978619b7ce141a130a))
* rabbit_ldap_seed: Remove trailing whitespace ([`f36da5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/f36da5c3f7bcdec8b67c194da543b74c3554a778))
* Travis CI: Update config from rabbitmq-common ([`6701548`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6701548f76810e6ec3d69d6111bdb5843d74056d))
* Travis CI: Update config from rabbitmq-common ([`2a979d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a979d29eb9eac405e1b3a451cbb054a6feae26d))
* Travis CI: Refresh config patch ([`c1389d0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1389d0c3eae135ee65090311db1258eeb0ccabb))
* Travis CI: Refresh config patch ([`82ffc64`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/82ffc641e1d145555ba19e7a4a1654b020e9d0a2))
* Correct unused variable ([`7eb1b5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7eb1b5c1a125895fe5de2d1404ae9fec880ffcce))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`5789cfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5789cfd708eeae1ae87152edff5d18932be3fcd7))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`09bc726`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/09bc7264dad33dcba4d7f02493ec8926d30ebfbf))
* Travis CI: Update config from rabbitmq-common ([`239ed65`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/239ed65d40f60408bb06f3047f336dc93c505bac))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a9338f5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a9338f559ae31a2c79bf562ba6c19771b15454f8))
* Travis CI: Update config from rabbitmq-common ([`096266b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/096266b02bb33986884118bc272110fa4838eb61))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`24f83d8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/24f83d8c5b64d1863d64b4a431bd22b63d119edf))
* Travis CI: Update config from rabbitmq-common ([`fac80a1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fac80a1f35e0b9f4a499d579b60c85c3d9da7305))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.24`:

* Merge pull request #106 from rabbitmq/rabbitmq-federation-105 ([`2ce981c`](https://github.com/rabbitmq/rabbitmq-federation/commit/2ce981cd88146966d30fba09facb08ee6203d31c))
* README.md: Add Travis CI badge ([`317d161`](https://github.com/rabbitmq/rabbitmq-federation/commit/317d161205be0be362098900c5320b006c3bc2fe))
* exchange_SUITE: Remove the `binding_recovery` testcase ([`366ab3f`](https://github.com/rabbitmq/rabbitmq-federation/commit/366ab3f6ecd0f9011064d378954252b2919575b2))
* queue_SUITE: Wait for federation in `dynamic_plugin_stop_start` ([`9d8ebb6`](https://github.com/rabbitmq/rabbitmq-federation/commit/9d8ebb685bcaa260578d3611f48971f601d03ede))
* exchange_SUITE: Bump wait in several testcases ([`8bfc4de`](https://github.com/rabbitmq/rabbitmq-federation/commit/8bfc4de2837b3ae5f8c9e08810426759778d727c))
* exchange_SUITE: Add a wait condition in `dynamic_plugin_stop_start` ([`d2a674f`](https://github.com/rabbitmq/rabbitmq-federation/commit/d2a674f0ec9dba74c825f761b746b2a0b1e8370d))
* exchange_SUITE: Review all wait conditions ([`1250600`](https://github.com/rabbitmq/rabbitmq-federation/commit/1250600bf699f9d4d8edbeab95ca0f1bf1b00800))
* exchange_SUITE: Improve wait condition in `binding_recovery` ([`8e54ac3`](https://github.com/rabbitmq/rabbitmq-federation/commit/8e54ac3d67e4c6b0b27b3eda332b7eda18def3ff))
* exchange_SUITE: Wait for federation on the correct node ([`153b017`](https://github.com/rabbitmq/rabbitmq-federation/commit/153b0177760fdcab983de1823897d51ff938ef56))
* exchange_SUITE: Bump a few more timeouts ([`235891b`](https://github.com/rabbitmq/rabbitmq-federation/commit/235891b905d653dca17898336381ffdf050fff68))
* exchange_SUITE: Throw an exception if wait_for_federation() times out ([`f855911`](https://github.com/rabbitmq/rabbitmq-federation/commit/f8559116fea9069641051312f48e259d4161dd1e))
* Travis CI: Update config from rabbitmq-common ([`4b393e3`](https://github.com/rabbitmq/rabbitmq-federation/commit/4b393e3188e3e87c077b6b72b62a0aa27cd57641))
* Travis CI: Update config from rabbitmq-common ([`5602b18`](https://github.com/rabbitmq/rabbitmq-federation/commit/5602b188ce510df5e140ee59f51c36eeac76d2bc))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`19367bb`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/19367bb76c2951d0451eb5cbe00821a2bd0bbb03))
* Travis CI: Update config from rabbitmq-common ([`26fccfa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/26fccfaf1c12d32b05147115fba5c254ff8c0c6c))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`e7a1672`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/e7a1672293012c092424cd7b6e5658a56e041a4e))
* Travis CI: Update config from rabbitmq-common ([`3c88e82`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3c88e82ee6ac4c52262b04503222b2a484170df5))
* Travis CI: Refresh config patch ([`3ba1d69`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3ba1d69c61ec4802676b6907a6b7ac02ca19500d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`df851be`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df851bea63d89c0ee2f743c5167593eb9d62689d))
* Travis CI: Update config from rabbitmq-common ([`5f49577`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5f49577a652a9c1adc73a8fa175dc0057348c222))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f8a3da1`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f8a3da101ee6a3c3497d377c59eb430a8e1a4354))
* Travis CI: Update config from rabbitmq-common ([`2c10e0d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c10e0d0e8bac469a2bd770153bac2926e4d45ac))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`823c878`](https://github.com/rabbitmq/rabbitmq-sharding/commit/823c8786c7188eb0003bdc82150cdfb7706513ff))
* Travis CI: Update config from rabbitmq-common ([`18ee63d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/18ee63d1ebfb8d51c46091dca1a747b9e78afe90))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.24`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`ddbd7f4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/ddbd7f43a1b7e1cf8283902c1d380a2d6762a04f))
* Travis CI: Update config from rabbitmq-common ([`3e0b0ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3e0b0ab94c34ab9980273fc54fcec12bb8acce4a))
* Travis CI: Update config from rabbitmq-common ([`63f7ebf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/63f7ebf152d5b9c3e293e2463ec84d691c4dd7bf))
* (c) year ([`9b3a3c0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9b3a3c020115e8cfc83fca41ee6ab5d59bfc80c8))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.24`:

* Cuttlefish schema: comment edits ([`1a3dc9c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/1a3dc9ca7d816ffcb24a2ff31da9be13e74d7e50))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`b4501fd`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4501fd93fb49fb077475c3604be2e5bb696a8df))
* Travis CI: Update config from rabbitmq-common ([`9a8ed9a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9a8ed9a0eff080557038b8614b1f59ad3cadc9bf))
* Travis CI: Update config from rabbitmq-common ([`89c5759`](https://github.com/rabbitmq/rabbitmq-stomp/commit/89c57590c6948ff3a67f322ccf0614cb84ef57ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a76b606`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a76b6068f5d472a6f813e0920246d7a608a77022))
* Travis CI: Update config from rabbitmq-common ([`3adba64`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3adba64c509a321ded6ad33cabc3e66c0bc68861))
* Merge pull request #74 from rabbitmq/rabbitmq-trust-store-73 ([`719f965`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/719f9658a0da10476915dee40b405134a9d25367))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`035cc50`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/035cc5015c68d93e7ed03ed3ae1b35dfc9e050d5))
* Travis CI: Update config from rabbitmq-common ([`594cad9`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/594cad9f6a34cc3e5f897c59b47759aa9ae927b7))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`e6c181f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e6c181fe4621b5262110647ce922ea7e9d8deb0d))
* Travis CI: Update config from rabbitmq-common ([`3ca126b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3ca126bf990a09748c3e9d821e0e5f327888662b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.24`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`4b310d4c`](https://github.com/rabbitmq/rabbitmq-management/commit/4b310d4c75a0b94256dff52b471ac01e720d8fa6))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`cd080669`](https://github.com/rabbitmq/rabbitmq-management/commit/cd08066948abc2e87eaaf82229ef2ebecf9f88b0))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`f8625844`](https://github.com/rabbitmq/rabbitmq-management/commit/f8625844ceb9ee648cb404eb0810968a90f96366))
* Travis CI: Update config from rabbitmq-common ([`4c629316`](https://github.com/rabbitmq/rabbitmq-management/commit/4c629316f5ccc289d56045f211ed6c3321daabc8))
* Travis CI: Update config from rabbitmq-common ([`bc5ab337`](https://github.com/rabbitmq/rabbitmq-management/commit/bc5ab337b3d6009d8558c288317940be5505b078))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`4a038cf6`](https://github.com/rabbitmq/rabbitmq-management/commit/4a038cf6126ca8a6d90e920d62db48626e883ef8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7eec42c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7eec42c948a64e3364dc81309dd6b367457920c9))
* Travis CI: Update config from rabbitmq-common ([`7ea606e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7ea606eee06546acbf1dce8ce4b8f157bcafe1cf))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.24`:

* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`299a7e5`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/299a7e5f2436aad1a7ea51cd68b7da8d39aa5880))
* Travis CI: Update config from rabbitmq-common ([`c85e068`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c85e0689905d5ca474a491c727a5c8985dd0c737))
* Travis CI: Update config from rabbitmq-common ([`54e7e31`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/54e7e31c3114233269c78e07fa0cdfd4dfdf9a50))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`66e76c3`](https://github.com/rabbitmq/rabbitmq-top/commit/66e76c3ad5507fa28a4035801d58a8eab1fe9423))
* Travis CI: Update config from rabbitmq-common ([`67523f1`](https://github.com/rabbitmq/rabbitmq-top/commit/67523f1935c76f63acc4ffdcb57a09e82eadbd0b))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1ef0111`](https://github.com/rabbitmq/rabbitmq-tracing/commit/1ef0111e26d34142f671ae5b73e8891a69826fc9))
* Travis CI: Update config from rabbitmq-common ([`72b4e90`](https://github.com/rabbitmq/rabbitmq-tracing/commit/72b4e900f804d6624789816e88082ff836343666))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1eccfd`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f1eccfd1fd97ddad1abfaee289da11c2cd7e8120))
* Travis CI: Update config from rabbitmq-common ([`5a18000`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5a18000acc980c8f27ee659ed5354bead5c0e52e))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`8f8b04f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8f8b04ff425c38e7e3b7528c7b160a1896085771))
* Travis CI: Update config from rabbitmq-common ([`69838c8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/69838c8f087e6cf1edb9d4d5d55f6a5c485310c4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1ae58a0`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1ae58a02aa26f92bb0fd6c7d5409f5eab3e53c2d))
* Travis CI: Update config from rabbitmq-common ([`eaad669`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eaad669504c34e7617892cec25c1229af3db5193))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`d440546`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d4405460fd65a13c9512da7deca9fb6ddc37ddc8))
* Travis CI: Update config from rabbitmq-common ([`eefc568`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/eefc5687e905db10a8f76fcbf021b68d56fa2162))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`445d095`](https://github.com/rabbitmq/rabbitmq-aws/commit/445d095826dfd2d99aa51ada3801ab77069e2e3e))
* Travis CI: Update config from rabbitmq-common ([`4ae7270`](https://github.com/rabbitmq/rabbitmq-aws/commit/4ae7270d2d03faeab02eee8719591bab28177480))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`507eefb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/507eefb6268a454e0f83cb59bb89e7304e044d05))
* Travis CI: Update config from rabbitmq-common ([`40c6eef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/40c6eef9b956dd1a009067a5e7610fcfdf37f293))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`21217d3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/21217d38d84ac964ff238a3ae021d26d7ab23292))
* Travis CI: Update config from rabbitmq-common ([`7f92cd4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7f92cd4a6a4b30bfefe12603ee58f5fa1d86ca5b))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1dad877`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1dad877cefc3eaf09ec98b7a131b3a5b0ae2b24e))
* Travis CI: Update config from rabbitmq-common ([`f1ec2cd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f1ec2cd2d32ae50e72eaf1dcf7586b29bef2c4f9))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`8ffd264`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8ffd264775be0960f6530ec6e15333da425b3068))
* Travis CI: Update config from rabbitmq-common ([`ed28e6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ed28e6f29908f91ff8bd2a53fead9c2c2dd7d3ce))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`71aaa74`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/71aaa74d301066b41fac10d73fae2e59d5a5c1db))
* Travis CI: Update config from rabbitmq-common ([`1768f20`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1768f202bfa18f1a26bc275285bfae907f060681))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.24`:

* Travis CI: Restore correct configuration (3.7.x) ([`9440a47`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9440a473a286a235e0ff3164d3d4649c014a5d1f))
* Debian, RPM: Require Erlang 21.3 ([`596bae2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/596bae2dac3982788222bcbac4fb3db61594a859))
* Travis CI: Update config from rabbitmq-common ([`a835fc9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a835fc9af0b111ec29401ef653ac8780957233f8))
* Travis CI: Update config from rabbitmq-common ([`7705977`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7705977c87a9b50a2daef7144424b69e698f90e9))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`71f864e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/71f864e5ec7d0db3299c7228293ed084ad5a8b98))
* packaging: Cleanup of Debian and RPM packages ([`b182643`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b182643bb06c507f1ea27c0fa54e4394f89d46ce))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`291d56b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/291d56bcde9dfa5ee31131bb7ef899b492f78470))

# Changes since RabbitMQ 3.7.24

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.24`:

* Bump minimum requirement to Erlang/OTP 21.3 ([`ef77a9b`](https://github.com/rabbitmq/rabbitmq-common/commit/ef77a9b7287c30565e181389a5e7f79b36ca25c5))
* Travis CI: Set $base_rmq_ref to `v3.7.x` ([`8c78d5b`](https://github.com/rabbitmq/rabbitmq-common/commit/8c78d5bf0cca771fde93de34fc3881fb04dfdc0b))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`f11d6cc`](https://github.com/rabbitmq/rabbitmq-common/commit/f11d6cc9b0858fe5d7632ca8f2ce6dc20f8dadae))
* Travis CI: Ensure Elixir is installed ([`e9c5c67`](https://github.com/rabbitmq/rabbitmq-common/commit/e9c5c6738440d4c40c19dae4a362b36654ca6c56))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`e02f982`](https://github.com/rabbitmq/rabbitmq-common/commit/e02f982fb0c3d3bb8e39d78aa47d7f6794ffd0fb))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`e10f9dd`](https://github.com/rabbitmq/rabbitmq-common/commit/e10f9dda54924c239355e39ccb22b02df6539f21))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.24`:

* feature_flags_SUITE: Make sure `rabbit` is not recompiled ([`a28432706`](https://github.com/rabbitmq/rabbitmq-server/commit/a2843270632f1982da305cc01dfd467ff0f80bc7))
* feature_flags_SUITE: Adapt `registry` test ([`fde30a0aa`](https://github.com/rabbitmq/rabbitmq-server/commit/fde30a0aaf78f1c52bdc1bf94592b8238b094f05))
* rabbit_feature_flags: Wait for old registry to be purged ([`fc0c2a135`](https://github.com/rabbitmq/rabbitmq-server/commit/fc0c2a1354e95f67b430877a4b4cb7b5c29646aa))
* rabbit_feature_flags: Add an API for testsuites to add their own feature flags ([`fca7492bb`](https://github.com/rabbitmq/rabbitmq-server/commit/fca7492bbe86ac7e3ec38f178d62f24bdb675870))
* Merge pull request #2273 from luos/fix_crashed_queues_on_startup ([`44e854d34`](https://github.com/rabbitmq/rabbitmq-server/commit/44e854d34ee62bd36347929ebf1b3478ea5921a2))
* rabbit_feature_flags: Use the new try Class:Reason:Stacktrace syntax ([`86b67a155`](https://github.com/rabbitmq/rabbitmq-server/commit/86b67a1551a3b2f0261a3b7d920cbf5ef2118724))
* Revert "OTP 21 compatibility" ([`e268c2dab`](https://github.com/rabbitmq/rabbitmq-server/commit/e268c2daba6885aaddac04e757a37d4fe11ac0a7))
* Revert "Pre Erlang 21 stacktrace" ([`720afd2f9`](https://github.com/rabbitmq/rabbitmq-server/commit/720afd2f9ad186b57e262bc59754f46fa9317985))
* Use the new try/catch syntax to get the stacktrace in several testsuites ([`2eef1f1ef`](https://github.com/rabbitmq/rabbitmq-server/commit/2eef1f1ef4fc720e171e0bc176f74956cd475c6e))
* Travis CI: Update config from rabbitmq-common ([`b8b034cd6`](https://github.com/rabbitmq/rabbitmq-server/commit/b8b034cd6b5b1fa8a00d01c4e0acdb06b47159b3))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`cbf147537`](https://github.com/rabbitmq/rabbitmq-server/commit/cbf147537ebfa057ce111b8fac95beb69b7e04c0))
* Travis CI: Update config from rabbitmq-common ([`edd1a1e3e`](https://github.com/rabbitmq/rabbitmq-server/commit/edd1a1e3ef6249fe777a9bea7e2a551cd7b7664e))
* Travis CI: Refresh config patch ([`f07707ada`](https://github.com/rabbitmq/rabbitmq-server/commit/f07707ada55a4e5d8c3cb52b29318a5c208808e6))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`18bd6f2fe`](https://github.com/rabbitmq/rabbitmq-server/commit/18bd6f2fe8bed75e8ccb0736e5645118c7fbd853))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`d6ce67fa1`](https://github.com/rabbitmq/rabbitmq-server/commit/d6ce67fa1e30822e1bf7667ef81ff347ecc31efd))
* Conditionally start rabbit_os_signal_handler ([`79d0b942e`](https://github.com/rabbitmq/rabbitmq-server/commit/79d0b942e94b561dd8d19118c7ab1bdaa4d679d5))
* rabbit_os_signal_handler: Change which signals are handled ([`b8589ded5`](https://github.com/rabbitmq/rabbitmq-server/commit/b8589ded568239229788873c0d8b988f64a9ad35))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`3fe442fd7`](https://github.com/rabbitmq/rabbitmq-server/commit/3fe442fd7cb08632db8f16f82b90c24de4aca495))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.24`:

* Update erlang.mk ([`2c2740b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/2c2740bc0c617e7b9bc960520ad35526109c14f6))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`4689445`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/4689445e5b4219ffa52a8136f0756e54c8d57f96))
* Makefile: Include Erlang.mk plugins ([`ee4d85c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ee4d85c3e834d2ef267ba0db7eb5f4f3b25c5b6c))
* Makefile: Remove all useless bits ([`94d7f62`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/94d7f62e52f264c3d2b89faccb27e39c81202e65))
* Travis CI: Update config from rabbitmq-common ([`0bf869d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/0bf869db609b61946b64bfbd9b4daf6e40990008))
* Travis CI: Update config from rabbitmq-common ([`f1f4a13`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f1f4a1381a9d4d4a1eb9496db3cd45e0fb2c0ca0))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.24`:

* Make it possible for connection starter to opt out of failure notifications ([`fe97487`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fe97487bbcb0dd74c0d37540f992a6b13d9afb81))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`89e4cbb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/89e4cbb86dfda1aef6357a1d5ed5385d0fb0d4c3))
* Travis CI: Update config from rabbitmq-common ([`cf440bb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cf440bb732f782076733550c0a3a02d057832257))
* Travis CI: Refresh config patch ([`648a816`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/648a816ddca8daa8fe035b6075d2d722153ebea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2051abd`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/2051abd3c36c69d3f32edc80e39078c36fa8eda1))
* Travis CI: Update config from rabbitmq-common ([`cff5e48`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cff5e487c50e9521a9cdfc06f465d9dfa5395702))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a45d811`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a45d811cfd4f7aba8884ac09e5c661bb670be1ff))
* Travis CI: Update config from rabbitmq-common ([`038ba0b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/038ba0b304ae32a5f4e1f23e149f82545a8f5c27))
* Add some essential debug logging of requests issued ([`746f620`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/746f620e07d2907e8c949d01ba4e717dc80c1bde))
* Manually apply #68 with reduced duplication ([`a800a89`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a800a89ffb3a71e5dfc20b14c560ead219df386c))
* Django example: white list localhost ([`637d3fc`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/637d3fc06b7840743d12f8d0f5afc3cdcd61056d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7e64787`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7e647873c138bd166f4a4342f2c17fb652341529))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`87b68e2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/87b68e29fd85459665581bc65c2b58f8e2115f79))
* example/README.md: Record the source of those LDIF files ([`4aeb60a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/4aeb60a46a546482630b9b978619b7ce141a130a))
* rabbit_ldap_seed: Remove trailing whitespace ([`f36da5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/f36da5c3f7bcdec8b67c194da543b74c3554a778))
* Travis CI: Update config from rabbitmq-common ([`6701548`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6701548f76810e6ec3d69d6111bdb5843d74056d))
* Travis CI: Update config from rabbitmq-common ([`2a979d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a979d29eb9eac405e1b3a451cbb054a6feae26d))
* Travis CI: Refresh config patch ([`c1389d0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1389d0c3eae135ee65090311db1258eeb0ccabb))
* Travis CI: Refresh config patch ([`82ffc64`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/82ffc641e1d145555ba19e7a4a1654b020e9d0a2))
* Correct unused variable ([`7eb1b5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7eb1b5c1a125895fe5de2d1404ae9fec880ffcce))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`5789cfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5789cfd708eeae1ae87152edff5d18932be3fcd7))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`09bc726`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/09bc7264dad33dcba4d7f02493ec8926d30ebfbf))
* Travis CI: Update config from rabbitmq-common ([`239ed65`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/239ed65d40f60408bb06f3047f336dc93c505bac))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a9338f5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a9338f559ae31a2c79bf562ba6c19771b15454f8))
* Travis CI: Update config from rabbitmq-common ([`096266b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/096266b02bb33986884118bc272110fa4838eb61))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`24f83d8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/24f83d8c5b64d1863d64b4a431bd22b63d119edf))
* Travis CI: Update config from rabbitmq-common ([`fac80a1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fac80a1f35e0b9f4a499d579b60c85c3d9da7305))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.24`:

* Merge pull request #106 from rabbitmq/rabbitmq-federation-105 ([`2ce981c`](https://github.com/rabbitmq/rabbitmq-federation/commit/2ce981cd88146966d30fba09facb08ee6203d31c))
* README.md: Add Travis CI badge ([`317d161`](https://github.com/rabbitmq/rabbitmq-federation/commit/317d161205be0be362098900c5320b006c3bc2fe))
* exchange_SUITE: Remove the `binding_recovery` testcase ([`366ab3f`](https://github.com/rabbitmq/rabbitmq-federation/commit/366ab3f6ecd0f9011064d378954252b2919575b2))
* queue_SUITE: Wait for federation in `dynamic_plugin_stop_start` ([`9d8ebb6`](https://github.com/rabbitmq/rabbitmq-federation/commit/9d8ebb685bcaa260578d3611f48971f601d03ede))
* exchange_SUITE: Bump wait in several testcases ([`8bfc4de`](https://github.com/rabbitmq/rabbitmq-federation/commit/8bfc4de2837b3ae5f8c9e08810426759778d727c))
* exchange_SUITE: Add a wait condition in `dynamic_plugin_stop_start` ([`d2a674f`](https://github.com/rabbitmq/rabbitmq-federation/commit/d2a674f0ec9dba74c825f761b746b2a0b1e8370d))
* exchange_SUITE: Review all wait conditions ([`1250600`](https://github.com/rabbitmq/rabbitmq-federation/commit/1250600bf699f9d4d8edbeab95ca0f1bf1b00800))
* exchange_SUITE: Improve wait condition in `binding_recovery` ([`8e54ac3`](https://github.com/rabbitmq/rabbitmq-federation/commit/8e54ac3d67e4c6b0b27b3eda332b7eda18def3ff))
* exchange_SUITE: Wait for federation on the correct node ([`153b017`](https://github.com/rabbitmq/rabbitmq-federation/commit/153b0177760fdcab983de1823897d51ff938ef56))
* exchange_SUITE: Bump a few more timeouts ([`235891b`](https://github.com/rabbitmq/rabbitmq-federation/commit/235891b905d653dca17898336381ffdf050fff68))
* exchange_SUITE: Throw an exception if wait_for_federation() times out ([`f855911`](https://github.com/rabbitmq/rabbitmq-federation/commit/f8559116fea9069641051312f48e259d4161dd1e))
* Travis CI: Update config from rabbitmq-common ([`4b393e3`](https://github.com/rabbitmq/rabbitmq-federation/commit/4b393e3188e3e87c077b6b72b62a0aa27cd57641))
* Travis CI: Update config from rabbitmq-common ([`5602b18`](https://github.com/rabbitmq/rabbitmq-federation/commit/5602b188ce510df5e140ee59f51c36eeac76d2bc))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`19367bb`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/19367bb76c2951d0451eb5cbe00821a2bd0bbb03))
* Travis CI: Update config from rabbitmq-common ([`26fccfa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/26fccfaf1c12d32b05147115fba5c254ff8c0c6c))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`e7a1672`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/e7a1672293012c092424cd7b6e5658a56e041a4e))
* Travis CI: Update config from rabbitmq-common ([`3c88e82`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3c88e82ee6ac4c52262b04503222b2a484170df5))
* Travis CI: Refresh config patch ([`3ba1d69`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3ba1d69c61ec4802676b6907a6b7ac02ca19500d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`df851be`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df851bea63d89c0ee2f743c5167593eb9d62689d))
* Travis CI: Update config from rabbitmq-common ([`5f49577`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5f49577a652a9c1adc73a8fa175dc0057348c222))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f8a3da1`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f8a3da101ee6a3c3497d377c59eb430a8e1a4354))
* Travis CI: Update config from rabbitmq-common ([`2c10e0d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c10e0d0e8bac469a2bd770153bac2926e4d45ac))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`823c878`](https://github.com/rabbitmq/rabbitmq-sharding/commit/823c8786c7188eb0003bdc82150cdfb7706513ff))
* Travis CI: Update config from rabbitmq-common ([`18ee63d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/18ee63d1ebfb8d51c46091dca1a747b9e78afe90))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.24`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`ddbd7f4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/ddbd7f43a1b7e1cf8283902c1d380a2d6762a04f))
* Travis CI: Update config from rabbitmq-common ([`3e0b0ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3e0b0ab94c34ab9980273fc54fcec12bb8acce4a))
* Travis CI: Update config from rabbitmq-common ([`63f7ebf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/63f7ebf152d5b9c3e293e2463ec84d691c4dd7bf))
* (c) year ([`9b3a3c0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9b3a3c020115e8cfc83fca41ee6ab5d59bfc80c8))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.24`:

* Cuttlefish schema: comment edits ([`1a3dc9c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/1a3dc9ca7d816ffcb24a2ff31da9be13e74d7e50))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`b4501fd`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4501fd93fb49fb077475c3604be2e5bb696a8df))
* Travis CI: Update config from rabbitmq-common ([`9a8ed9a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9a8ed9a0eff080557038b8614b1f59ad3cadc9bf))
* Travis CI: Update config from rabbitmq-common ([`89c5759`](https://github.com/rabbitmq/rabbitmq-stomp/commit/89c57590c6948ff3a67f322ccf0614cb84ef57ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a76b606`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a76b6068f5d472a6f813e0920246d7a608a77022))
* Travis CI: Update config from rabbitmq-common ([`3adba64`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3adba64c509a321ded6ad33cabc3e66c0bc68861))
* Merge pull request #74 from rabbitmq/rabbitmq-trust-store-73 ([`719f965`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/719f9658a0da10476915dee40b405134a9d25367))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`035cc50`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/035cc5015c68d93e7ed03ed3ae1b35dfc9e050d5))
* Travis CI: Update config from rabbitmq-common ([`594cad9`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/594cad9f6a34cc3e5f897c59b47759aa9ae927b7))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`e6c181f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e6c181fe4621b5262110647ce922ea7e9d8deb0d))
* Travis CI: Update config from rabbitmq-common ([`3ca126b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3ca126bf990a09748c3e9d821e0e5f327888662b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.24`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`4b310d4c`](https://github.com/rabbitmq/rabbitmq-management/commit/4b310d4c75a0b94256dff52b471ac01e720d8fa6))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`cd080669`](https://github.com/rabbitmq/rabbitmq-management/commit/cd08066948abc2e87eaaf82229ef2ebecf9f88b0))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`f8625844`](https://github.com/rabbitmq/rabbitmq-management/commit/f8625844ceb9ee648cb404eb0810968a90f96366))
* Travis CI: Update config from rabbitmq-common ([`4c629316`](https://github.com/rabbitmq/rabbitmq-management/commit/4c629316f5ccc289d56045f211ed6c3321daabc8))
* Travis CI: Update config from rabbitmq-common ([`bc5ab337`](https://github.com/rabbitmq/rabbitmq-management/commit/bc5ab337b3d6009d8558c288317940be5505b078))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`4a038cf6`](https://github.com/rabbitmq/rabbitmq-management/commit/4a038cf6126ca8a6d90e920d62db48626e883ef8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7eec42c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7eec42c948a64e3364dc81309dd6b367457920c9))
* Travis CI: Update config from rabbitmq-common ([`7ea606e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7ea606eee06546acbf1dce8ce4b8f157bcafe1cf))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.24`:

* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`299a7e5`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/299a7e5f2436aad1a7ea51cd68b7da8d39aa5880))
* Travis CI: Update config from rabbitmq-common ([`c85e068`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c85e0689905d5ca474a491c727a5c8985dd0c737))
* Travis CI: Update config from rabbitmq-common ([`54e7e31`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/54e7e31c3114233269c78e07fa0cdfd4dfdf9a50))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`66e76c3`](https://github.com/rabbitmq/rabbitmq-top/commit/66e76c3ad5507fa28a4035801d58a8eab1fe9423))
* Travis CI: Update config from rabbitmq-common ([`67523f1`](https://github.com/rabbitmq/rabbitmq-top/commit/67523f1935c76f63acc4ffdcb57a09e82eadbd0b))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1ef0111`](https://github.com/rabbitmq/rabbitmq-tracing/commit/1ef0111e26d34142f671ae5b73e8891a69826fc9))
* Travis CI: Update config from rabbitmq-common ([`72b4e90`](https://github.com/rabbitmq/rabbitmq-tracing/commit/72b4e900f804d6624789816e88082ff836343666))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1eccfd`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f1eccfd1fd97ddad1abfaee289da11c2cd7e8120))
* Travis CI: Update config from rabbitmq-common ([`5a18000`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5a18000acc980c8f27ee659ed5354bead5c0e52e))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`8f8b04f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8f8b04ff425c38e7e3b7528c7b160a1896085771))
* Travis CI: Update config from rabbitmq-common ([`69838c8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/69838c8f087e6cf1edb9d4d5d55f6a5c485310c4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1ae58a0`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1ae58a02aa26f92bb0fd6c7d5409f5eab3e53c2d))
* Travis CI: Update config from rabbitmq-common ([`eaad669`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eaad669504c34e7617892cec25c1229af3db5193))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`d440546`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d4405460fd65a13c9512da7deca9fb6ddc37ddc8))
* Travis CI: Update config from rabbitmq-common ([`eefc568`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/eefc5687e905db10a8f76fcbf021b68d56fa2162))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`445d095`](https://github.com/rabbitmq/rabbitmq-aws/commit/445d095826dfd2d99aa51ada3801ab77069e2e3e))
* Travis CI: Update config from rabbitmq-common ([`4ae7270`](https://github.com/rabbitmq/rabbitmq-aws/commit/4ae7270d2d03faeab02eee8719591bab28177480))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`507eefb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/507eefb6268a454e0f83cb59bb89e7304e044d05))
* Travis CI: Update config from rabbitmq-common ([`40c6eef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/40c6eef9b956dd1a009067a5e7610fcfdf37f293))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`21217d3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/21217d38d84ac964ff238a3ae021d26d7ab23292))
* Travis CI: Update config from rabbitmq-common ([`7f92cd4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7f92cd4a6a4b30bfefe12603ee58f5fa1d86ca5b))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1dad877`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1dad877cefc3eaf09ec98b7a131b3a5b0ae2b24e))
* Travis CI: Update config from rabbitmq-common ([`f1ec2cd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f1ec2cd2d32ae50e72eaf1dcf7586b29bef2c4f9))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`8ffd264`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8ffd264775be0960f6530ec6e15333da425b3068))
* Travis CI: Update config from rabbitmq-common ([`ed28e6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ed28e6f29908f91ff8bd2a53fead9c2c2dd7d3ce))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`71aaa74`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/71aaa74d301066b41fac10d73fae2e59d5a5c1db))
* Travis CI: Update config from rabbitmq-common ([`1768f20`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1768f202bfa18f1a26bc275285bfae907f060681))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.24`:

* Travis CI: Restore correct configuration (3.7.x) ([`9440a47`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9440a473a286a235e0ff3164d3d4649c014a5d1f))
* Debian, RPM: Require Erlang 21.3 ([`596bae2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/596bae2dac3982788222bcbac4fb3db61594a859))
* Travis CI: Update config from rabbitmq-common ([`a835fc9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a835fc9af0b111ec29401ef653ac8780957233f8))
* Travis CI: Update config from rabbitmq-common ([`7705977`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7705977c87a9b50a2daef7144424b69e698f90e9))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`71f864e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/71f864e5ec7d0db3299c7228293ed084ad5a8b98))
* packaging: Cleanup of Debian and RPM packages ([`b182643`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b182643bb06c507f1ea27c0fa54e4394f89d46ce))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`291d56b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/291d56bcde9dfa5ee31131bb7ef899b492f78470))
