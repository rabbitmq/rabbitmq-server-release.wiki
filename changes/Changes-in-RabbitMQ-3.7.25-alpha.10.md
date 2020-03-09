# Changes since RabbitMQ 3.7.24

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.24`:

* Travis CI: Set $base_rmq_ref to `v3.7.x` ([`8c78d5b`](https://github.com/rabbitmq/rabbitmq-common/commit/8c78d5bf0cca771fde93de34fc3881fb04dfdc0b))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`f11d6cc`](https://github.com/rabbitmq/rabbitmq-common/commit/f11d6cc9b0858fe5d7632ca8f2ce6dc20f8dadae))
* Travis CI: Ensure Elixir is installed ([`e9c5c67`](https://github.com/rabbitmq/rabbitmq-common/commit/e9c5c6738440d4c40c19dae4a362b36654ca6c56))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`e02f982`](https://github.com/rabbitmq/rabbitmq-common/commit/e02f982fb0c3d3bb8e39d78aa47d7f6794ffd0fb))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`e10f9dd`](https://github.com/rabbitmq/rabbitmq-common/commit/e10f9dda54924c239355e39ccb22b02df6539f21))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`edd1a1e3e`](https://github.com/rabbitmq/rabbitmq-server/commit/edd1a1e3ef6249fe777a9bea7e2a551cd7b7664e))
* Travis CI: Refresh config patch ([`f07707ada`](https://github.com/rabbitmq/rabbitmq-server/commit/f07707ada55a4e5d8c3cb52b29318a5c208808e6))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`18bd6f2fe`](https://github.com/rabbitmq/rabbitmq-server/commit/18bd6f2fe8bed75e8ccb0736e5645118c7fbd853))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`d6ce67fa1`](https://github.com/rabbitmq/rabbitmq-server/commit/d6ce67fa1e30822e1bf7667ef81ff347ecc31efd))
* Conditionally start rabbit_os_signal_handler ([`79d0b942e`](https://github.com/rabbitmq/rabbitmq-server/commit/79d0b942e94b561dd8d19118c7ab1bdaa4d679d5))
* rabbit_os_signal_handler: Change which signals are handled ([`b8589ded5`](https://github.com/rabbitmq/rabbitmq-server/commit/b8589ded568239229788873c0d8b988f64a9ad35))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`3fe442fd7`](https://github.com/rabbitmq/rabbitmq-server/commit/3fe442fd7cb08632db8f16f82b90c24de4aca495))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1f4a13`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f1f4a1381a9d4d4a1eb9496db3cd45e0fb2c0ca0))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.24`:

* Make it possible for connection starter to opt out of failure notifications ([`fe97487`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fe97487bbcb0dd74c0d37540f992a6b13d9afb81))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`cf440bb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cf440bb732f782076733550c0a3a02d057832257))
* Travis CI: Refresh config patch ([`648a816`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/648a816ddca8daa8fe035b6075d2d722153ebea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`cff5e48`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cff5e487c50e9521a9cdfc06f465d9dfa5395702))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`038ba0b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/038ba0b304ae32a5f4e1f23e149f82545a8f5c27))
* Add some essential debug logging of requests issued ([`746f620`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/746f620e07d2907e8c949d01ba4e717dc80c1bde))
* Manually apply #68 with reduced duplication ([`a800a89`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a800a89ffb3a71e5dfc20b14c560ead219df386c))
* Django example: white list localhost ([`637d3fc`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/637d3fc06b7840743d12f8d0f5afc3cdcd61056d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2a979d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a979d29eb9eac405e1b3a451cbb054a6feae26d))
* Travis CI: Refresh config patch ([`c1389d0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1389d0c3eae135ee65090311db1258eeb0ccabb))
* Travis CI: Refresh config patch ([`82ffc64`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/82ffc641e1d145555ba19e7a4a1654b020e9d0a2))
* Correct unused variable ([`7eb1b5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7eb1b5c1a125895fe5de2d1404ae9fec880ffcce))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`5789cfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5789cfd708eeae1ae87152edff5d18932be3fcd7))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`239ed65`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/239ed65d40f60408bb06f3047f336dc93c505bac))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`096266b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/096266b02bb33986884118bc272110fa4838eb61))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`fac80a1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fac80a1f35e0b9f4a499d579b60c85c3d9da7305))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5602b18`](https://github.com/rabbitmq/rabbitmq-federation/commit/5602b188ce510df5e140ee59f51c36eeac76d2bc))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`26fccfa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/26fccfaf1c12d32b05147115fba5c254ff8c0c6c))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3c88e82`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3c88e82ee6ac4c52262b04503222b2a484170df5))
* Travis CI: Refresh config patch ([`3ba1d69`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3ba1d69c61ec4802676b6907a6b7ac02ca19500d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5f49577`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5f49577a652a9c1adc73a8fa175dc0057348c222))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2c10e0d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c10e0d0e8bac469a2bd770153bac2926e4d45ac))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`18ee63d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/18ee63d1ebfb8d51c46091dca1a747b9e78afe90))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`63f7ebf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/63f7ebf152d5b9c3e293e2463ec84d691c4dd7bf))
* (c) year ([`9b3a3c0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9b3a3c020115e8cfc83fca41ee6ab5d59bfc80c8))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`89c5759`](https://github.com/rabbitmq/rabbitmq-stomp/commit/89c57590c6948ff3a67f322ccf0614cb84ef57ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3adba64`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3adba64c509a321ded6ad33cabc3e66c0bc68861))
* Merge pull request #74 from rabbitmq/rabbitmq-trust-store-73 ([`719f965`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/719f9658a0da10476915dee40b405134a9d25367))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`594cad9`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/594cad9f6a34cc3e5f897c59b47759aa9ae927b7))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3ca126b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3ca126bf990a09748c3e9d821e0e5f327888662b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`bc5ab337`](https://github.com/rabbitmq/rabbitmq-management/commit/bc5ab337b3d6009d8558c288317940be5505b078))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`4a038cf6`](https://github.com/rabbitmq/rabbitmq-management/commit/4a038cf6126ca8a6d90e920d62db48626e883ef8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7ea606e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7ea606eee06546acbf1dce8ce4b8f157bcafe1cf))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`54e7e31`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/54e7e31c3114233269c78e07fa0cdfd4dfdf9a50))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`67523f1`](https://github.com/rabbitmq/rabbitmq-top/commit/67523f1935c76f63acc4ffdcb57a09e82eadbd0b))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`72b4e90`](https://github.com/rabbitmq/rabbitmq-tracing/commit/72b4e900f804d6624789816e88082ff836343666))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5a18000`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5a18000acc980c8f27ee659ed5354bead5c0e52e))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`69838c8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/69838c8f087e6cf1edb9d4d5d55f6a5c485310c4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`eaad669`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eaad669504c34e7617892cec25c1229af3db5193))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`eefc568`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/eefc5687e905db10a8f76fcbf021b68d56fa2162))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`4ae7270`](https://github.com/rabbitmq/rabbitmq-aws/commit/4ae7270d2d03faeab02eee8719591bab28177480))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`40c6eef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/40c6eef9b956dd1a009067a5e7610fcfdf37f293))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7f92cd4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7f92cd4a6a4b30bfefe12603ee58f5fa1d86ca5b))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1ec2cd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f1ec2cd2d32ae50e72eaf1dcf7586b29bef2c4f9))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`ed28e6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ed28e6f29908f91ff8bd2a53fead9c2c2dd7d3ce))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1768f20`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1768f202bfa18f1a26bc275285bfae907f060681))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a835fc9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a835fc9af0b111ec29401ef653ac8780957233f8))
* Travis CI: Update config from rabbitmq-common ([`7705977`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7705977c87a9b50a2daef7144424b69e698f90e9))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`71f864e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/71f864e5ec7d0db3299c7228293ed084ad5a8b98))
* packaging: Cleanup of Debian and RPM packages ([`b182643`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b182643bb06c507f1ea27c0fa54e4394f89d46ce))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`291d56b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/291d56bcde9dfa5ee31131bb7ef899b492f78470))

# Changes since RabbitMQ 3.7.24

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.24`:

* Travis CI: Set $base_rmq_ref to `v3.7.x` ([`8c78d5b`](https://github.com/rabbitmq/rabbitmq-common/commit/8c78d5bf0cca771fde93de34fc3881fb04dfdc0b))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`f11d6cc`](https://github.com/rabbitmq/rabbitmq-common/commit/f11d6cc9b0858fe5d7632ca8f2ce6dc20f8dadae))
* Travis CI: Ensure Elixir is installed ([`e9c5c67`](https://github.com/rabbitmq/rabbitmq-common/commit/e9c5c6738440d4c40c19dae4a362b36654ca6c56))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`e02f982`](https://github.com/rabbitmq/rabbitmq-common/commit/e02f982fb0c3d3bb8e39d78aa47d7f6794ffd0fb))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`e10f9dd`](https://github.com/rabbitmq/rabbitmq-common/commit/e10f9dda54924c239355e39ccb22b02df6539f21))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`edd1a1e3e`](https://github.com/rabbitmq/rabbitmq-server/commit/edd1a1e3ef6249fe777a9bea7e2a551cd7b7664e))
* Travis CI: Refresh config patch ([`f07707ada`](https://github.com/rabbitmq/rabbitmq-server/commit/f07707ada55a4e5d8c3cb52b29318a5c208808e6))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`18bd6f2fe`](https://github.com/rabbitmq/rabbitmq-server/commit/18bd6f2fe8bed75e8ccb0736e5645118c7fbd853))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`d6ce67fa1`](https://github.com/rabbitmq/rabbitmq-server/commit/d6ce67fa1e30822e1bf7667ef81ff347ecc31efd))
* Conditionally start rabbit_os_signal_handler ([`79d0b942e`](https://github.com/rabbitmq/rabbitmq-server/commit/79d0b942e94b561dd8d19118c7ab1bdaa4d679d5))
* rabbit_os_signal_handler: Change which signals are handled ([`b8589ded5`](https://github.com/rabbitmq/rabbitmq-server/commit/b8589ded568239229788873c0d8b988f64a9ad35))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`3fe442fd7`](https://github.com/rabbitmq/rabbitmq-server/commit/3fe442fd7cb08632db8f16f82b90c24de4aca495))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1f4a13`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f1f4a1381a9d4d4a1eb9496db3cd45e0fb2c0ca0))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.24`:

* Make it possible for connection starter to opt out of failure notifications ([`fe97487`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fe97487bbcb0dd74c0d37540f992a6b13d9afb81))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`cf440bb`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cf440bb732f782076733550c0a3a02d057832257))
* Travis CI: Refresh config patch ([`648a816`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/648a816ddca8daa8fe035b6075d2d722153ebea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`cff5e48`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cff5e487c50e9521a9cdfc06f465d9dfa5395702))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`038ba0b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/038ba0b304ae32a5f4e1f23e149f82545a8f5c27))
* Add some essential debug logging of requests issued ([`746f620`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/746f620e07d2907e8c949d01ba4e717dc80c1bde))
* Manually apply #68 with reduced duplication ([`a800a89`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a800a89ffb3a71e5dfc20b14c560ead219df386c))
* Django example: white list localhost ([`637d3fc`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/637d3fc06b7840743d12f8d0f5afc3cdcd61056d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2a979d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a979d29eb9eac405e1b3a451cbb054a6feae26d))
* Travis CI: Refresh config patch ([`c1389d0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1389d0c3eae135ee65090311db1258eeb0ccabb))
* Travis CI: Refresh config patch ([`82ffc64`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/82ffc641e1d145555ba19e7a4a1654b020e9d0a2))
* Correct unused variable ([`7eb1b5c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7eb1b5c1a125895fe5de2d1404ae9fec880ffcce))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`5789cfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5789cfd708eeae1ae87152edff5d18932be3fcd7))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`239ed65`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/239ed65d40f60408bb06f3047f336dc93c505bac))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`096266b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/096266b02bb33986884118bc272110fa4838eb61))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`fac80a1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fac80a1f35e0b9f4a499d579b60c85c3d9da7305))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5602b18`](https://github.com/rabbitmq/rabbitmq-federation/commit/5602b188ce510df5e140ee59f51c36eeac76d2bc))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`26fccfa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/26fccfaf1c12d32b05147115fba5c254ff8c0c6c))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3c88e82`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3c88e82ee6ac4c52262b04503222b2a484170df5))
* Travis CI: Refresh config patch ([`3ba1d69`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3ba1d69c61ec4802676b6907a6b7ac02ca19500d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5f49577`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5f49577a652a9c1adc73a8fa175dc0057348c222))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`2c10e0d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c10e0d0e8bac469a2bd770153bac2926e4d45ac))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`18ee63d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/18ee63d1ebfb8d51c46091dca1a747b9e78afe90))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`63f7ebf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/63f7ebf152d5b9c3e293e2463ec84d691c4dd7bf))
* (c) year ([`9b3a3c0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9b3a3c020115e8cfc83fca41ee6ab5d59bfc80c8))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`89c5759`](https://github.com/rabbitmq/rabbitmq-stomp/commit/89c57590c6948ff3a67f322ccf0614cb84ef57ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3adba64`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3adba64c509a321ded6ad33cabc3e66c0bc68861))
* Merge pull request #74 from rabbitmq/rabbitmq-trust-store-73 ([`719f965`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/719f9658a0da10476915dee40b405134a9d25367))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`594cad9`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/594cad9f6a34cc3e5f897c59b47759aa9ae927b7))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`3ca126b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3ca126bf990a09748c3e9d821e0e5f327888662b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`bc5ab337`](https://github.com/rabbitmq/rabbitmq-management/commit/bc5ab337b3d6009d8558c288317940be5505b078))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`4a038cf6`](https://github.com/rabbitmq/rabbitmq-management/commit/4a038cf6126ca8a6d90e920d62db48626e883ef8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7ea606e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7ea606eee06546acbf1dce8ce4b8f157bcafe1cf))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`54e7e31`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/54e7e31c3114233269c78e07fa0cdfd4dfdf9a50))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`67523f1`](https://github.com/rabbitmq/rabbitmq-top/commit/67523f1935c76f63acc4ffdcb57a09e82eadbd0b))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`72b4e90`](https://github.com/rabbitmq/rabbitmq-tracing/commit/72b4e900f804d6624789816e88082ff836343666))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`5a18000`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5a18000acc980c8f27ee659ed5354bead5c0e52e))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`69838c8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/69838c8f087e6cf1edb9d4d5d55f6a5c485310c4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`eaad669`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eaad669504c34e7617892cec25c1229af3db5193))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`eefc568`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/eefc5687e905db10a8f76fcbf021b68d56fa2162))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`4ae7270`](https://github.com/rabbitmq/rabbitmq-aws/commit/4ae7270d2d03faeab02eee8719591bab28177480))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`40c6eef`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/40c6eef9b956dd1a009067a5e7610fcfdf37f293))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`7f92cd4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7f92cd4a6a4b30bfefe12603ee58f5fa1d86ca5b))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`f1ec2cd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f1ec2cd2d32ae50e72eaf1dcf7586b29bef2c4f9))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`ed28e6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ed28e6f29908f91ff8bd2a53fead9c2c2dd7d3ce))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`1768f20`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1768f202bfa18f1a26bc275285bfae907f060681))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.24`:

* Travis CI: Update config from rabbitmq-common ([`a835fc9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a835fc9af0b111ec29401ef653ac8780957233f8))
* Travis CI: Update config from rabbitmq-common ([`7705977`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7705977c87a9b50a2daef7144424b69e698f90e9))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`71f864e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/71f864e5ec7d0db3299c7228293ed084ad5a8b98))
* packaging: Cleanup of Debian and RPM packages ([`b182643`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b182643bb06c507f1ea27c0fa54e4394f89d46ce))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`291d56b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/291d56bcde9dfa5ee31131bb7ef899b492f78470))
