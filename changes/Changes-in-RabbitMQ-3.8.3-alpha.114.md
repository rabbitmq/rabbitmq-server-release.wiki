# Changes since RabbitMQ 3.8.3-rc.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3-rc.1`:

* Travis CI: Set $base_rmq_ref to `v3.8.x` ([`10a9337`](https://github.com/rabbitmq/rabbitmq-common/commit/10a9337bbd44eb125b435e562376613cdf4d6435))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`5c4aaca`](https://github.com/rabbitmq/rabbitmq-common/commit/5c4aacaf37b2cbd01ed6117164ddcbec6c6901c7))
* Travis CI: Ensure Elixir is installed ([`39b5464`](https://github.com/rabbitmq/rabbitmq-common/commit/39b5464f721ec683334ff0b0285363280f1ff4ac))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`6afeb7c`](https://github.com/rabbitmq/rabbitmq-common/commit/6afeb7c28567bbc4d9101e7528823354cbf64fb1))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`96b9661`](https://github.com/rabbitmq/rabbitmq-common/commit/96b966136b806ac3b54935de99adc4e044e8cc18))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`4539d06`](https://github.com/rabbitmq/rabbitmq-common/commit/4539d06680275b20391dc544aa90ad491d83d78f))
* Ra 1.0.8 ([`8e54173`](https://github.com/rabbitmq/rabbitmq-common/commit/8e5417370ff72ac4047d576414a147a3bc8c4e20))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3-rc.1`:

* README.md: Add Travis CI build status (v3.8.x branch) ([`d3ca25bfe`](https://github.com/rabbitmq/rabbitmq-server/commit/d3ca25bfec0e307b19167bac5f27824b95cbbbbc))
* Travis CI: Update config from rabbitmq-common ([`d94b4208a`](https://github.com/rabbitmq/rabbitmq-server/commit/d94b4208a5b61ef658d901ad4de76337b67d6e0b))
* Travis CI: Refresh config patch ([`164f785e7`](https://github.com/rabbitmq/rabbitmq-server/commit/164f785e76ba31bf8ea504b55571d710beadff7b))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`1e3c1aacd`](https://github.com/rabbitmq/rabbitmq-server/commit/1e3c1aacd7055e6f976559583865cb54515d7089))
* Conditionally start rabbit_os_signal_handler ([`1f0c952a8`](https://github.com/rabbitmq/rabbitmq-server/commit/1f0c952a835289a9cd8126f77331dfde6159cc89))
* product_info_SUITE: New testsuite to check product name & version overrides ([`58deeb254`](https://github.com/rabbitmq/rabbitmq-server/commit/58deeb2541573f6ac779f34ebe6e106dc9e3a434))
* Add ability to customize product name, version & banner ([`e5a4e9bef`](https://github.com/rabbitmq/rabbitmq-server/commit/e5a4e9bef47cb6e81c215ffa99145d126e4b0d61))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`8053db65c`](https://github.com/rabbitmq/rabbitmq-server/commit/8053db65c6927f23e710e70efd4d6b47cd4b1a0d))
* lower size of property test ([`7620c545c`](https://github.com/rabbitmq/rabbitmq-server/commit/7620c545cd4c60c1068f75cbee0d28b4348b62b0))
* rabbit_fifo: release cursor effect ordering ([`bddcc26d2`](https://github.com/rabbitmq/rabbitmq-server/commit/bddcc26d2a407ba49140916a27e570c6eeb5fc56))
* quorum_queue suite: remove a couple of stray comments ([`3098d0655`](https://github.com/rabbitmq/rabbitmq-server/commit/3098d0655febb0d62b7ac2c176087ee19c015d3d))
* Split QQ remove member into two operations ([`977eb3045`](https://github.com/rabbitmq/rabbitmq-server/commit/977eb30455ef3fdfd77c91987f19691cc196c5d0))
* Take snapshots when messages are returned ([`1ecf6cc45`](https://github.com/rabbitmq/rabbitmq-server/commit/1ecf6cc45c0dacc4b9d454954b4576a2bbc5ab83))
* min length validator: handle passwordless users gracefully ([`cb02717ed`](https://github.com/rabbitmq/rabbitmq-server/commit/cb02717ed24e36fe5dc743e68c9e96bfb2336e7e))
* Fix QQ dead letter crash ([`4bc649e77`](https://github.com/rabbitmq/rabbitmq-server/commit/4bc649e77fd92b796e44955ddf49d5f76b9b06e8))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`a96471640`](https://github.com/rabbitmq/rabbitmq-server/commit/a964716402c7668c781f60c9e2ab8340ff05f968))
* Update rabbitmq-components.mk ([`59d5800a2`](https://github.com/rabbitmq/rabbitmq-server/commit/59d5800a2e3ae067c6c632d5a86712f1b1831aa5))
* Merge pull request #2260 from rabbitmq/optimise-qq-recovery ([`c68b28fd2`](https://github.com/rabbitmq/rabbitmq-server/commit/c68b28fd29424be54d43049b9607e199423d7204))
* Fix QQ crash recovery bug ([`1d229ea08`](https://github.com/rabbitmq/rabbitmq-server/commit/1d229ea0837864aa7d109c1b6ccb631ddfc75846))
* rabbit_os_signal_handler: Change which signals are handled ([`9348d84e8`](https://github.com/rabbitmq/rabbitmq-server/commit/9348d84e8589747fc40788787738b827a217e197))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`bdad2b3dc`](https://github.com/rabbitmq/rabbitmq-server/commit/bdad2b3dc5d1c26802ea655b5770a523b04cf033))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.3-rc.1`:

* Update rabbitmq-components.mk ([`45508dc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/45508dc389872806caae6bba0286fcd33d8d14cc))
* Support lists of endpoints ([`7691886`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/7691886f63c161fd913227bfa8f90b5de7edd769))
* Make it possible for connection starter to opt out of failure notifications ([`34dd9e8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/34dd9e863cd9c309d792bae6cac1882ecd5ed04a))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`b370e97`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b370e97b2a6304fbef3c2ad21b69ac7a409fe42f))
* Travis CI: Refresh config patch ([`dd2c488`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/dd2c48880ba99c359b097d005cb5a99c44b6ec81))
* Update rabbitmq-components.mk ([`159b4da`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/159b4da1c6693dbf8faef5c9f6ad34777053698f))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`ff08e62`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ff08e6230da8918b8f781d22a9065c9e1b2a6af8))
* Update rabbitmq-components.mk ([`422ad77`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/422ad77ccf4d62eaa3e00e42f4e4f472f5dcc667))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`f58cc12`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f58cc12e0e8a645b0e5a337ca62e5a258a45cc27))
* Add some essential debug logging of requests issued ([`10491ca`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/10491ca4dff90282b3079e226df4dbfa6268ab05))
* Django example: white list localhost ([`64127f9`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/64127f9905067b97164a65f3a5ffc1acbf6a061a))
* Update rabbitmq-components.mk ([`a709116`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a709116756ae7126673998178dab361d302e7ce9))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`7e93f31`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7e93f316fe2b90d2d340697678b58a92e03e7dc7))
* Travis CI: Refresh config patch ([`52e0409`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/52e0409bbe073169c854659648cd458155485c5d))
* Travis CI: Refresh config patch ([`a8e7a8b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a8e7a8bbcf2e566076f1c90e80ba00c3bd3bd210))
* Remove unused variable ([`780b4c8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/780b4c8129158371e2e41648fe29f4963e5a0eff))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`d21c0d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d21c0d286d78a1607b36e07470327f81e8e0fb14))
* Update rabbitmq-components.mk ([`8ae1c30`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8ae1c30e8091041bcdcf7774b83220deae9a7317))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`c457f67`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/c457f670fd3bbf8acb966508a26cfbd0cee83187))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`7771ce5`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/7771ce5a14c9662629fdd3959cd7c726fd490763))
* Update rabbitmq-components.mk ([`8000460`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8000460be3a9985deb1b6354cdbdbafe50276797))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`16d047b`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/16d047b1de91b277c94b2df4a8aa3cffd432fb7c))
* Update rabbitmq-components.mk ([`af85d30`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/af85d304501f522e38e40c7103a06ac84e237444))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`4a044f0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/4a044f0889fc8292b926e794a0285fea1cef3b2b))
* Update rabbitmq-components.mk ([`6eff773`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/6eff77324efa390cc65438f32d8f2e6f04df79d0))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`f6ddec1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f6ddec1a95cbf6c0410b648fce00cdc4e9c6cf30))
* Update rabbitmq-components.mk ([`dae2bea`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/dae2bea8eed5f3131f868e6b5c737a6c7f7f78aa))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`b7df935`](https://github.com/rabbitmq/rabbitmq-federation/commit/b7df935614d212d7b2bc3de7e37ab14ef6b7c918))
* Update rabbitmq-components.mk ([`e3eb9d9`](https://github.com/rabbitmq/rabbitmq-federation/commit/e3eb9d9e65d5a02134e780f955e471ba18604c7f))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`ed6859e`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/ed6859e63c95124e608fc95f1eaa118c7c729bd5))
* Update rabbitmq-components.mk ([`3637976`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3637976cf486538c78b717a2a26b99764c16638a))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`1b2256b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/1b2256b9c9e497481626482d2f682ad529aa8f86))
* Travis CI: Refresh config patch ([`650f31d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/650f31dda85621ce6001b23374ba7fa0cb4397be))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`d2e8864`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d2e88645047ceb797d1e996120315ef5c7d5889f))
* Update rabbitmq-components.mk ([`9cfa7df`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9cfa7df7f2d5e6c5925c84e5d642a2a4bff2d6e3))
* Randomized Raft node startup delay ([`b1a84df`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b1a84df201c27f352be7401b9b3393f3a7836e8a))
* Synchronise plugin start with that of Raft node ([`ed6bcf2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ed6bcf291c6b4fc2d2b43a549552c1d18c77bdff))
* Inject a delay before joining client ID tracking cluster ([`168fd15`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/168fd15e5f0bcd9d0c908eb57ba3f9fc63561905))
* Ignore client ID tracker timeouts on connection closure ([`d75bee3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d75bee3f1bb76854cc575bb997f3445986fcf1b7))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`afe1ad2`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/afe1ad280a41a7ca25b7978ae2dbb018f2de43d3))
* Update rabbitmq-components.mk ([`d69efd0`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d69efd04aa353eb4fea071aca492d442938e7217))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`2c4f635`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c4f63569693c80f605d88a6c6f09519552e44b0))
* Update rabbitmq-components.mk ([`8f07d9d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/8f07d9d84f9b0ff6d564a570cbcfe35c90216b18))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`b0d79a6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b0d79a6e5f01e051b8418accfedf225318adc9fb))
* Update rabbitmq-components.mk ([`0a448f9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/0a448f9f8fd9aa233fb8bbf4ffb812d50a27ad4c))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`bb87c30`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bb87c309f5c9638581da43ae7c40ac9ef8e0e48d))
* (c) year ([`668e52e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/668e52e0c88a0ba816f14311727902c20e964abd))
* Update rabbitmq-components.mk ([`44e4578`](https://github.com/rabbitmq/rabbitmq-shovel/commit/44e4578c29ace0f006db2ee1a8fd20517b84d690))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`7ae304a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7ae304ab049d2b74961d3ccb575a5a2cf27b3e86))
* python_SUITE: Use Pika 1.1.0 ([`dcede3b`](https://github.com/rabbitmq/rabbitmq-stomp/commit/dcede3b607df92d13bfe67fcabbe7087cdee917c))
* Update rabbitmq-components.mk ([`e61255f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e61255f6f627896ffb73f084b4db96877b73f614))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`9171451`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9171451264cbd325db5208453eb1988d41292efa))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`e5de23d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e5de23da4e941e98c404669542dbcd00f020e65a))
* Update rabbitmq-components.mk ([`f3f55d7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f3f55d78ab898fd3b7a7aa0805f4abba48761115))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`c555117`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c555117dcf50752a45626605d5dc8c6cb2fc1346))
* Update rabbitmq-components.mk ([`06bb29c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/06bb29ce4fe57402bc041c96f6f0bfaea587ecfa))
* Remove RabbitMQ from HTTP listener registry log warning ([`59d2ef3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/59d2ef36067fb7543e4edab6f5d788fc8c46d1b9))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`6eaf8ff`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6eaf8ff7885b4b5f03e68c27d1c18ea12e754b2e))
* Update rabbitmq-components.mk ([`ced5837`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ced583713374a9d585d1750dd984788f9f62d3bc))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`315e58bf`](https://github.com/rabbitmq/rabbitmq-management/commit/315e58bf6ddce241a9d2b279c4dd1d287ad5cc6a))
* rabbitmqlogo.svg: Convert text to path ([`8f7b7cdb`](https://github.com/rabbitmq/rabbitmq-management/commit/8f7b7cdbf56e2dbc14bdba9cd88deda546f245ee))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`454041a3`](https://github.com/rabbitmq/rabbitmq-management/commit/454041a3f533adadbd67ee3c1971b85af319d1af))
* Update rabbitmq-components.mk ([`dc0b2a50`](https://github.com/rabbitmq/rabbitmq-management/commit/dc0b2a5049da046b56c3a0e8ce911e1d5656716e))
* Replace RabbitMQ logo and favicon by higher definition versions ([`8880476c`](https://github.com/rabbitmq/rabbitmq-management/commit/8880476c9b76d8dc6b8611ee11fb488929391143))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3-rc.1`:

* Update rabbitmq-components.mk ([`74bb4d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/74bb4d1c54c84e5ff5f0d339c32472f8586819bd))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`16ca837`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/16ca837cfadc92a1056644e2b10acd2d7e303230))
* Update rabbitmq-components.mk ([`74e4143`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/74e41432e9e1ea23154c17f2eda359d23f24678a))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`89e2311`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/89e2311efade5e0186516c705cbd43e82f512a3c))
* Update rabbitmq-components.mk ([`d225c42`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d225c4220ceeed983ccda9163ad53521420285e3))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`a5f1c12`](https://github.com/rabbitmq/rabbitmq-top/commit/a5f1c128426becf925fe6ab0091ec49a1aa846e5))
* Update rabbitmq-components.mk ([`bd64593`](https://github.com/rabbitmq/rabbitmq-top/commit/bd645937f4c42bea66d6db2093224b986e27dc3e))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`3cb1ff4`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3cb1ff44b447dcc8460b39d0ad3936715bb7dac2))
* Update rabbitmq-components.mk ([`b7bcc0b`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b7bcc0b4ba73363ca489b72bdff553255b8634ae))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`0537f4f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/0537f4fa7e97a424d0eec24abd49a2a2c7d4ee6a))
* Update rabbitmq-components.mk ([`94f0ea4`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/94f0ea418a1bc7dd994b3a81aca28007f122f1a0))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3-rc.1`:

* Update rabbitmq-components.mk ([`edee639`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/edee6393d7968ddb3553a7a8b9a56e5e9139ddec))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`76ec0a1`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/76ec0a1b7585738aaf6396b7df1b4a29e10fa5f8))
* Update rabbitmq-components.mk ([`b05cea5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b05cea5d185ad890514695a08385d12900e704ef))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3-rc.1`:

* Update rabbitmq-components.mk ([`30f215e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/30f215ebf9982a14f3216079db3682a182f53ff2))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`1ef342d`](https://github.com/rabbitmq/rabbitmq-aws/commit/1ef342dec965c62b900422ae54ef8a544f292a20))
* Update rabbitmq-components.mk ([`40bd060`](https://github.com/rabbitmq/rabbitmq-aws/commit/40bd060090294dfc68e4416dd9368685cc2e56e9))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`6406e80`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/6406e80196817c551d659121bd84d40bdcb05c22))
* Update rabbitmq-components.mk ([`37c728e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/37c728e2c11440f0eddabc708ebf4a7b244dde6f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`e815b9a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e815b9a3557782886c2d19eec3897ac3d316f049))
* Update rabbitmq-components.mk ([`0d79e53`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0d79e53e16daa3fbaab997b3b41422cb56192477))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`1566e49`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1566e49a60d313c2bbfb22883885efa5a93c82af))
* Update rabbitmq-components.mk ([`0b0fc55`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0b0fc55731091002dee4b7ca84454fdd417da0d4))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`412c092`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/412c092316317243ba627179aada7dfc19f052f4))
* rabbit_peer_discovery_consul: Remove unused header ([`6bbadd9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/6bbadd97a6de4cbd03988f85764bbe9be4e2eb60))
* Update rabbitmq-components.mk ([`c34a603`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c34a60368e249e553bc576f312ad91ecdc472b35))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`b4a9b21`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b4a9b21704fc0a7e68bddf212dcbdd37b8c03a48))
* Update rabbitmq-components.mk ([`18f757b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/18f757b345af215c6be7edd09831bff91f50b865))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3-rc.1`:

* Add package changelog entries for 3.8.3-rc.2 ([`672d1b2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/672d1b2d1fda5d3f6ff88b09cd8a87d02101d3a3))
* Travis CI: Update config from rabbitmq-common ([`4dd56c9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4dd56c989f74c481a78e049f219bbfc6d241b7e3))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`4df4c2e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4df4c2efbf8979b86bcb77337c68508776b9840b))
* packaging: Cleanup of Debian and RPM packages ([`2aa9e53`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2aa9e5335fdab0177a19d13b315870c86d8c2db4))
* Update rabbitmq-components.mk ([`8bb9f54`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8bb9f54f0e3db220586c8b68efcd326ddc5439c1))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`e1f8749`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e1f87493be9f2901c3dfa25b7ca3026b9d0db7cd))

# Changes since RabbitMQ 3.8.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.2`:

* Travis CI: Set $base_rmq_ref to `v3.8.x` ([`10a9337`](https://github.com/rabbitmq/rabbitmq-common/commit/10a9337bbd44eb125b435e562376613cdf4d6435))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`5c4aaca`](https://github.com/rabbitmq/rabbitmq-common/commit/5c4aacaf37b2cbd01ed6117164ddcbec6c6901c7))
* Travis CI: Ensure Elixir is installed ([`39b5464`](https://github.com/rabbitmq/rabbitmq-common/commit/39b5464f721ec683334ff0b0285363280f1ff4ac))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`6afeb7c`](https://github.com/rabbitmq/rabbitmq-common/commit/6afeb7c28567bbc4d9101e7528823354cbf64fb1))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`96b9661`](https://github.com/rabbitmq/rabbitmq-common/commit/96b966136b806ac3b54935de99adc4e044e8cc18))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`4539d06`](https://github.com/rabbitmq/rabbitmq-common/commit/4539d06680275b20391dc544aa90ad491d83d78f))
* Ra 1.0.8 ([`8e54173`](https://github.com/rabbitmq/rabbitmq-common/commit/8e5417370ff72ac4047d576414a147a3bc8c4e20))
* Bump prometheus.erl & observer_cli to latest ([`2409600`](https://github.com/rabbitmq/rabbitmq-common/commit/240960075624d315d7b0e45ede1181175a19a83a))
* Depend on Ra 1.0.7 ([`848692b`](https://github.com/rabbitmq/rabbitmq-common/commit/848692b446a0a0de860fcc09367218ea1df24ceb))
* Transitonal step for OTP 23 [master] compat ([`e73b091`](https://github.com/rabbitmq/rabbitmq-common/commit/e73b09166c9ad0c4e9b8ae619aac580fee226953))
* rabbit_misc:sort_field_table/1: support map arguments ([`f968b20`](https://github.com/rabbitmq/rabbitmq-common/commit/f968b20a6d238525ccc0f79e558d2c99e3e823a5))
* Ra: 1.0.6 ([`724031b`](https://github.com/rabbitmq/rabbitmq-common/commit/724031b849f4602655cd97df324eacd7099bbc6e))
* (c) bump ([`216bfce`](https://github.com/rabbitmq/rabbitmq-common/commit/216bfcebf62bbed9dc88e913beee873f40c7ce05))
* rabbit_writer state: gc_threshold => writer_gc_threshold, references #343 ([`de6a468`](https://github.com/rabbitmq/rabbitmq-common/commit/de6a4680d68f1af145e2b08497a0b53acf026f6d))
* Merge branch 'nyczol-configurable_gc_threshold' ([`8bae766`](https://github.com/rabbitmq/rabbitmq-common/commit/8bae766f470473bb56acb661feceb8ecd9788383))
* Git: Sync .gitignore from master ([`1d1d401`](https://github.com/rabbitmq/rabbitmq-common/commit/1d1d401a34b9e9ac03a077505f8f5cee6a441c1d))
* rabbitmq-tools.mk: Add `sync-gitignore-from-master` helper ([`7b30384`](https://github.com/rabbitmq/rabbitmq-common/commit/7b30384c17b017d1d1a0a7d8201e38c74c69503d))
* rabbitmq-components.mk: Locate Umbrella relative to $(APPS_DIR)/my_app as well ([`47e72b1`](https://github.com/rabbitmq/rabbitmq-common/commit/47e72b1b1b1f6f589b8387e06c37891bfa5815af))
* rabbit_misc:append_rpc_all_nodes/4: wrap non-list return values ([`01c313a`](https://github.com/rabbitmq/rabbitmq-common/commit/01c313ad0865376c933f1916f27a5029c5eb4880))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.2`:

* README.md: Add Travis CI build status (v3.8.x branch) ([`d3ca25bfe`](https://github.com/rabbitmq/rabbitmq-server/commit/d3ca25bfec0e307b19167bac5f27824b95cbbbbc))
* Travis CI: Update config from rabbitmq-common ([`d94b4208a`](https://github.com/rabbitmq/rabbitmq-server/commit/d94b4208a5b61ef658d901ad4de76337b67d6e0b))
* Travis CI: Refresh config patch ([`164f785e7`](https://github.com/rabbitmq/rabbitmq-server/commit/164f785e76ba31bf8ea504b55571d710beadff7b))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`1e3c1aacd`](https://github.com/rabbitmq/rabbitmq-server/commit/1e3c1aacd7055e6f976559583865cb54515d7089))
* Conditionally start rabbit_os_signal_handler ([`1f0c952a8`](https://github.com/rabbitmq/rabbitmq-server/commit/1f0c952a835289a9cd8126f77331dfde6159cc89))
* product_info_SUITE: New testsuite to check product name & version overrides ([`58deeb254`](https://github.com/rabbitmq/rabbitmq-server/commit/58deeb2541573f6ac779f34ebe6e106dc9e3a434))
* Add ability to customize product name, version & banner ([`e5a4e9bef`](https://github.com/rabbitmq/rabbitmq-server/commit/e5a4e9bef47cb6e81c215ffa99145d126e4b0d61))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`8053db65c`](https://github.com/rabbitmq/rabbitmq-server/commit/8053db65c6927f23e710e70efd4d6b47cd4b1a0d))
* lower size of property test ([`7620c545c`](https://github.com/rabbitmq/rabbitmq-server/commit/7620c545cd4c60c1068f75cbee0d28b4348b62b0))
* rabbit_fifo: release cursor effect ordering ([`bddcc26d2`](https://github.com/rabbitmq/rabbitmq-server/commit/bddcc26d2a407ba49140916a27e570c6eeb5fc56))
* quorum_queue suite: remove a couple of stray comments ([`3098d0655`](https://github.com/rabbitmq/rabbitmq-server/commit/3098d0655febb0d62b7ac2c176087ee19c015d3d))
* Split QQ remove member into two operations ([`977eb3045`](https://github.com/rabbitmq/rabbitmq-server/commit/977eb30455ef3fdfd77c91987f19691cc196c5d0))
* Take snapshots when messages are returned ([`1ecf6cc45`](https://github.com/rabbitmq/rabbitmq-server/commit/1ecf6cc45c0dacc4b9d454954b4576a2bbc5ab83))
* min length validator: handle passwordless users gracefully ([`cb02717ed`](https://github.com/rabbitmq/rabbitmq-server/commit/cb02717ed24e36fe5dc743e68c9e96bfb2336e7e))
* Fix QQ dead letter crash ([`4bc649e77`](https://github.com/rabbitmq/rabbitmq-server/commit/4bc649e77fd92b796e44955ddf49d5f76b9b06e8))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`a96471640`](https://github.com/rabbitmq/rabbitmq-server/commit/a964716402c7668c781f60c9e2ab8340ff05f968))
* Update rabbitmq-components.mk ([`59d5800a2`](https://github.com/rabbitmq/rabbitmq-server/commit/59d5800a2e3ae067c6c632d5a86712f1b1831aa5))
* Merge pull request #2260 from rabbitmq/optimise-qq-recovery ([`c68b28fd2`](https://github.com/rabbitmq/rabbitmq-server/commit/c68b28fd29424be54d43049b9607e199423d7204))
* Fix QQ crash recovery bug ([`1d229ea08`](https://github.com/rabbitmq/rabbitmq-server/commit/1d229ea0837864aa7d109c1b6ccb631ddfc75846))
* rabbit_os_signal_handler: Change which signals are handled ([`9348d84e8`](https://github.com/rabbitmq/rabbitmq-server/commit/9348d84e8589747fc40788787738b827a217e197))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`bdad2b3dc`](https://github.com/rabbitmq/rabbitmq-server/commit/bdad2b3dc5d1c26802ea655b5770a523b04cf033))
* Update rabbitmq-components.mk ([`6b1eb59b4`](https://github.com/rabbitmq/rabbitmq-server/commit/6b1eb59b425d1286bd3d3e7d729382bbadf7bc40))
* Delist internal stats mode from rabbitmq.conf.example ([`d29be28df`](https://github.com/rabbitmq/rabbitmq-server/commit/d29be28dfbbce3922fe4db65df252abff2603bbd))
* rabbitmq.conf.example: this should be a comment line ([`205b6bbdb`](https://github.com/rabbitmq/rabbitmq-server/commit/205b6bbdbbade273d68aea0d35bbdb97d665757e))
* Add management.path_prefix to rabbitmq.conf.example ([`c03f4bfbd`](https://github.com/rabbitmq/rabbitmq-server/commit/c03f4bfbd65701d8f96b5dc08a1a7cb4d32359a7))
* Update rabbitmq-components.mk ([`771bff2ec`](https://github.com/rabbitmq/rabbitmq-server/commit/771bff2eced2a40e0c4c91a8cf63fa6679033550))
* Merge pull request #2233 from Ayanda-D/handle-absent-alive-queues ([`a3556d90e`](https://github.com/rabbitmq/rabbitmq-server/commit/a3556d90e9d79ddd23eb627653428ca159490833))
* Wording ([`accf6f40a`](https://github.com/rabbitmq/rabbitmq-server/commit/accf6f40a3fb44d2340c0803535ca37e73f0e79e))
* improve handling of absent queues assumed to be alive ([`fd9ddaa74`](https://github.com/rabbitmq/rabbitmq-server/commit/fd9ddaa7488bbb3d06cea8a88dd0e5559d145751))
* rabbit_binding: a few helpers to make it easier to delete bindings ([`7eddadbee`](https://github.com/rabbitmq/rabbitmq-server/commit/7eddadbee3ecc10143e1320a411d7cbf4ee0f5d0))
* Fix rabbit_fifo tests after aux eval/tick changes ([`9f82ac8bd`](https://github.com/rabbitmq/rabbitmq-server/commit/9f82ac8bdf4d603c55514204ee9633ca10e17352))
* Update rabbit_fifo with Ra aux changes ([`7c3a1b7ca`](https://github.com/rabbitmq/rabbitmq-server/commit/7c3a1b7cadcdccaa57ea4fa1edee84652c47891e))
* Update rabbitmq-components.mk ([`f30361822`](https://github.com/rabbitmq/rabbitmq-server/commit/f3036182239b4fd2ec575bc1719d950b54891c57))
* quorum_queue_SUITE: squash a warning ([`2b110dcaf`](https://github.com/rabbitmq/rabbitmq-server/commit/2b110dcaf352b645fed93156988f700375e05088))
* Refactor definition import functions to log less ([`05716adbf`](https://github.com/rabbitmq/rabbitmq-server/commit/05716adbf38294331115639b65ec570954ec2b85))
* Introduce rabbit_{exchange,amqqueue}:lookup_many/1 ([`c45b4d758`](https://github.com/rabbitmq/rabbitmq-server/commit/c45b4d758d6072761d0e22b5d875c6f892564ac5))
* rabbit_exchange:lookup/1: support lists of keys ([`b0751511d`](https://github.com/rabbitmq/rabbitmq-server/commit/b0751511d9c28323b240a064ba9207d044206cb8))
* Skip persistent cluster ID test for mixed version clusters ([`0bb9f734d`](https://github.com/rabbitmq/rabbitmq-server/commit/0bb9f734dbc047e7a436e90d5e1a72fbe655d374))
* rabbit_guide:string/2: support binary prefixes ([`6150fc721`](https://github.com/rabbitmq/rabbitmq-server/commit/6150fc7213b25fc1cdd033f758628543ab4d58f6))
* Merge pull request #2228 from rabbitmq/rabbitmq-server-2222-2 ([`8c19bed93`](https://github.com/rabbitmq/rabbitmq-server/commit/8c19bed93c713cf55a186b2fdace6113ee2dad00))
* Merge pull request #2227 from rabbitmq/rabbitmq-server-2222 ([`5038f93b3`](https://github.com/rabbitmq/rabbitmq-server/commit/5038f93b386faf2a6c8798981cc8da12a487241c))
* Merge pull request #2226 from rabbitmq/mk-persistent-internal-cluster-id ([`da8a6e217`](https://github.com/rabbitmq/rabbitmq-server/commit/da8a6e2171de24f1d1ef5ae37f1f2e8d8cff8c0e))
* rabbit_definitions: introduce a few types ([`4c2647621`](https://github.com/rabbitmq/rabbitmq-server/commit/4c264762142e281f5457a0f627cd66a385f92f89))
* Makefile: Expand the list of slow testsuites ([`c962a6c26`](https://github.com/rabbitmq/rabbitmq-server/commit/c962a6c2686d2f3bd897e98ffa117cdf88263aaa))
* Merge pull request #2221 from loguntsov/patch-1 ([`6c24398fc`](https://github.com/rabbitmq/rabbitmq-server/commit/6c24398fc657a6bda8d74e8129a236c68f4de4cb))
* fix decrypt_start_app_wrong_passphrase in unit_SUITE ([`45406a59f`](https://github.com/rabbitmq/rabbitmq-server/commit/45406a59fbca0cec0fdc41fe497f5f2463666fe9))
* unit_SUITE: Declare test plugins' dependencies ([`7295cf9c4`](https://github.com/rabbitmq/rabbitmq-server/commit/7295cf9c41fb514b5de3dcf9a1afa432d65831af))
* unit_SUITE: Fix test plugin's dependencies ([`705dccfcc`](https://github.com/rabbitmq/rabbitmq-server/commit/705dccfcc4f4ac6fcfe51335e83f71b19de69734))
* rabbit_plugins: Filter non-plugins out ([`c4352f42f`](https://github.com/rabbitmq/rabbitmq-server/commit/c4352f42f8fa62d4593f958c050f6cbee9f6154e))
* Merge pull request #2218 from Gsantomaggio/rabbitmq_server_2214 ([`1a58f8abf`](https://github.com/rabbitmq/rabbitmq-server/commit/1a58f8abfaa535a1e2863ec63506d2e30c451095))
* Acting user not used in qq queue.delete with flags ([`13c146331`](https://github.com/rabbitmq/rabbitmq-server/commit/13c146331d2067c6afe03693e5ccf8d3efc8a90e))
* Unsupported if_empty and if_unused flags for delete quorum queues ([`1e22fbd3d`](https://github.com/rabbitmq/rabbitmq-server/commit/1e22fbd3d6fdb215fb6e01cebda0efa84e559556))
* Merge pull request #2210 from rabbitmq/filter-applicable-policies ([`e3ae38650`](https://github.com/rabbitmq/rabbitmq-server/commit/e3ae38650754a4b1fe9ca3c932913ffe472e202c))
* Merge pull request #2209 from rabbitmq/tomyouyou-tomyouyou-autoheal-l ([`715c65bdf`](https://github.com/rabbitmq/rabbitmq-server/commit/715c65bdfcd0b3ab86ab205acc90bf6ac6e32b07))
* rabbit_definitions: ditto for global parameters ([`007fc9d90`](https://github.com/rabbitmq/rabbitmq-server/commit/007fc9d90e9d82e7afe37a8a2e37a8f4e0d73c0c))
* rabbit_definitions: ditto for permissions ([`f4b434618`](https://github.com/rabbitmq/rabbitmq-server/commit/f4b434618206a09c0addf180ee3a2e6c83743207))
* rabbit_definitions:list_users/0: make key type match other similar fns ([`e162d6dfd`](https://github.com/rabbitmq/rabbitmq-server/commit/e162d6dfdd269ea8fef24ac0fd3663902855a31a))
* rabbit_feature_flags: Remove module part in local function calls ([`71a7e192b`](https://github.com/rabbitmq/rabbitmq-server/commit/71a7e192b05e53c4a6d4c641ba6770605f290c0a))
* This feature flag log message should be a debug one ([`08650d1ff`](https://github.com/rabbitmq/rabbitmq-server/commit/08650d1ff1afcffd3ab8bd032b664434e5835723))
* rabbit_definitions: export more functions ([`c61f3fd73`](https://github.com/rabbitmq/rabbitmq-server/commit/c61f3fd73a8ef5e13ecb484339d689c98709046d))
* Merge pull request #2204 from rabbitmq/vesc-959-change-msg-to-debug ([`7c139b3e3`](https://github.com/rabbitmq/rabbitmq-server/commit/7c139b3e35c1cea66b943526d778409ceb6ae28f))
* rabbit_variable_queue: Adapt to new rabbit_recovery_terms:open_table/1 ([`ace740da2`](https://github.com/rabbitmq/rabbitmq-server/commit/ace740da2d5f49043fa771b01b61f371946cce2b))
* rabbit_variable_queue: Normalize indentation ([`27c85e19f`](https://github.com/rabbitmq/rabbitmq-server/commit/27c85e19fb8823fae80b04c4c06c583a03474101))
* Reformatted #2197 by @nyczol, references #2199 ([`35bdc89d7`](https://github.com/rabbitmq/rabbitmq-server/commit/35bdc89d7e8e0793868406560b3ac5b5662b6b25))
* More links in README ([`cb041f08d`](https://github.com/rabbitmq/rabbitmq-server/commit/cb041f08dd3f882d9d4e536e77514f2be12f35c4))
* (c) bump ([`a28e8bc80`](https://github.com/rabbitmq/rabbitmq-server/commit/a28e8bc8061bcede9da9312eef7766f2846912b7))
* Remove an assertion that doesn't make much sense post-#2195 ([`e05ffe4ac`](https://github.com/rabbitmq/rabbitmq-server/commit/e05ffe4ac0e82eaf4ba2f030a816389106dbc851))
* Wait for virtual host recovery longer, ref #2195 ([`5f2e44b72`](https://github.com/rabbitmq/rabbitmq-server/commit/5f2e44b722fc99bcfba49b17e67b1f85096a08ee))
* vhost_SUITE: update expectations post-#2195 ([`57309e3f6`](https://github.com/rabbitmq/rabbitmq-server/commit/57309e3f6c2294c9c14eb007288fd7c4ef4e4477))
* Merge pull request #2195 from rabbitmq/rabbitmq-server-2194 ([`4e96b6c6a`](https://github.com/rabbitmq/rabbitmq-server/commit/4e96b6c6a6b9519ed3bdff4fecdb93b11d9a692a))
* Cuttlefish schema: introduce socket_writer.gc_threshold ([`934434468`](https://github.com/rabbitmq/rabbitmq-server/commit/934434468b5f38fb692f59a43e04ff57cacd7a36))
* rabbit.gc_threshold => rabbit.writer_gc_threshold, references #2182 ([`3741b84fe`](https://github.com/rabbitmq/rabbitmq-server/commit/3741b84fe1302b308ef4674bcb11b254ecf61d90))
* Merge branch 'nyczol-configurable_gc_threshold' ([`fcaf9a8a7`](https://github.com/rabbitmq/rabbitmq-server/commit/fcaf9a8a77190f7914684a5ac17fdc5440e3d207))
* Merge pull request #2188 from rabbitmq/rabbitmq-cli-389-part2 ([`dd6e8ba46`](https://github.com/rabbitmq/rabbitmq-server/commit/dd6e8ba46bd90581bb33f763b6d5fa6ed846299b))
* Git: Sync .gitignore from master ([`4735a410c`](https://github.com/rabbitmq/rabbitmq-server/commit/4735a410cbb7a197d1e3bdea0fc0b59e7c3b73de))
* Update rabbitmq-components.mk ([`724943365`](https://github.com/rabbitmq/rabbitmq-server/commit/72494336517ded4c58c600cf85379ac939b329d8))
* quorum_queue_SUITE: Verify rabbit_ct_helpers:run_steps() return value ([`ac06d8ec4`](https://github.com/rabbitmq/rabbitmq-server/commit/ac06d8ec44553717201f66837dc4eb723bc33a3d))
* Merge pull request #2183 from rabbitmq/rabbitmq-cli-389-part1 ([`0cfacd99b`](https://github.com/rabbitmq/rabbitmq-server/commit/0cfacd99b35d280a2a3ca7e2780b1f5e4496da79))
* Merge pull request #2181 from rabbitmq/rabbitmq-server-2044 ([`e00b95410`](https://github.com/rabbitmq/rabbitmq-server/commit/e00b95410e4c701255c67b3ddc92933870d7dfab))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.2`:

* Git: Sync .gitignore from master ([`daae3c2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/daae3c21c135edf97dd650ef253e27fc9834b213))
* Update rabbitmq-components.mk ([`5966dcf`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/5966dcfd68baf27a7074a270f9d5e7de616e4ba1))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.2`:

* Update rabbitmq-components.mk ([`45508dc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/45508dc389872806caae6bba0286fcd33d8d14cc))
* Support lists of endpoints ([`7691886`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/7691886f63c161fd913227bfa8f90b5de7edd769))
* Make it possible for connection starter to opt out of failure notifications ([`34dd9e8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/34dd9e863cd9c309d792bae6cac1882ecd5ed04a))
* Update rabbitmq-components.mk ([`50b8f4d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/50b8f4d3389ad56aa3dc4b880049598dcfeddbe6))
* Merge pull request #44 from rabbitmq/handle-heartbeat-in-close_sent ([`80c8526`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/80c8526882ddbf139c0afa2d6d26e7921d0dd0b3))
* Log less on abrupt socket closure ([`68eb4ff`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/68eb4ff75399f51db51e61f06281bbe1469b91c6))
* Update rabbitmq-components.mk ([`be8444d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/be8444dc2701afb8e3534cf1c512d1cc2f37247f))
* Update rabbitmq-components.mk ([`81db3ae`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/81db3ae2b82e926771c71a9a0a011a3838c0f01f))
* Update README.md ([`4da3529`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4da3529f01c4f308eef72796146702b535beb2de))
* Minor doc updates ([`6f51e6b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6f51e6b5432a957b5a2b0b0d519dd85b7d401079))
* This test breaks on OTP 21's uri_string ([`4f662ea`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4f662ea42ac5b2b6909d99781063251e18d53a5e))
* Reduce dependency on http_uri for warning-free OTP 23 compatibility ([`56aae45`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/56aae455bc5c3fae297755fcab7239f52faeb712))
* (c) bump ([`80dde0c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/80dde0cea84e8ab299cbf3381e23894f0b3065dc))
* Git: Sync .gitignore from master ([`ad2cfa2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/ad2cfa29d1a8f6b22c4d6eb061cc17b2e5e61d20))
* Update rabbitmq-components.mk ([`32444e9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/32444e9c0c993cef037d907afa9bf829557c0506))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`b370e97`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b370e97b2a6304fbef3c2ad21b69ac7a409fe42f))
* Travis CI: Refresh config patch ([`dd2c488`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/dd2c48880ba99c359b097d005cb5a99c44b6ec81))
* Update rabbitmq-components.mk ([`159b4da`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/159b4da1c6693dbf8faef5c9f6ad34777053698f))
* Update rabbitmq-components.mk ([`31f7ec5`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/31f7ec5318479a212e2298d5eceb727bca39f321))
* Update rabbitmq-components.mk ([`9da5a8b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/9da5a8b110c82e39fa68fec883d91182ce595159))
* Update rabbitmq-components.mk ([`969ac20`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/969ac20c0565aae487f7ed0487eb2d7c7cea1dec))
* (c) bump ([`07a9bda`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/07a9bdaadd214706f6714adf4484794d278b2ae2))
* Git: Sync .gitignore from master ([`052004a`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/052004a52130320868c5f75490c321cb08730c08))
* Update rabbitmq-components.mk ([`36a902b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/36a902bd8699a8b075623ffecbbe48c17bfcbd46))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`ff08e62`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ff08e6230da8918b8f781d22a9065c9e1b2a6af8))
* Update rabbitmq-components.mk ([`422ad77`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/422ad77ccf4d62eaa3e00e42f4e4f472f5dcc667))
* Update rabbitmq-components.mk ([`4cda162`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/4cda1629bdd698546d62da9599314d1bda35f8ad))
* Update rabbitmq-components.mk ([`bb49179`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/bb4917904c812f72bf3a98e70e8135a5ba32c4a2))
* Update rabbitmq-components.mk ([`946b35a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/946b35ab609fd9407b5fec283dda798394bd1fd7))
* (c) bump ([`220c096`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/220c0968d843adeb15c23b0b218aa6b786962504))
* Git: Sync .gitignore from master ([`b1df34e`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b1df34e3ed1ba9cdde80af63478363b9267f8009))
* Update rabbitmq-components.mk ([`440449c`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/440449cd5df286fda989a3b17be53d2d651d2016))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`f58cc12`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f58cc12e0e8a645b0e5a337ca62e5a258a45cc27))
* Add some essential debug logging of requests issued ([`10491ca`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/10491ca4dff90282b3079e226df4dbfa6268ab05))
* Django example: white list localhost ([`64127f9`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/64127f9905067b97164a65f3a5ffc1acbf6a061a))
* Update rabbitmq-components.mk ([`a709116`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a709116756ae7126673998178dab361d302e7ce9))
* Update rabbitmq-components.mk ([`17bf41c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/17bf41c13afeed8d02a9ae10fb794ec82ee3d1cf))
* Update rabbitmq-components.mk ([`ac1322d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/ac1322d99b750fe2c05716e11d7171a0fd57e0fe))
* Update rabbitmq-components.mk ([`0b2169e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0b2169e41ead3a08c1e00ec8084f40d7bbd0876d))
* (c) bump ([`92efba4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/92efba45a4891f19bf22d7770a62eb41ee16f015))
* Git: Sync .gitignore from master ([`06440f5`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/06440f546038c314afc5664e4c73b151f379dc09))
* Update rabbitmq-components.mk ([`3c75354`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3c75354d65489cfb6bab668a77ca360d8af5cc40))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`7e93f31`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7e93f316fe2b90d2d340697678b58a92e03e7dc7))
* Travis CI: Refresh config patch ([`52e0409`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/52e0409bbe073169c854659648cd458155485c5d))
* Travis CI: Refresh config patch ([`a8e7a8b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a8e7a8bbcf2e566076f1c90e80ba00c3bd3bd210))
* Remove unused variable ([`780b4c8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/780b4c8129158371e2e41648fe29f4963e5a0eff))
* Merge pull request #119 from rabbitmq/rabbitmq-auth-backend-ldap-118 ([`d21c0d2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d21c0d286d78a1607b36e07470327f81e8e0fb14))
* Update rabbitmq-components.mk ([`8ae1c30`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8ae1c30e8091041bcdcf7774b83220deae9a7317))
* Update rabbitmq-components.mk ([`e0ec6b7`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e0ec6b7a0bd890762b83f9253975ceaae50fbc80))
* Update rabbitmq-components.mk ([`5dd10a0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5dd10a09e6ff2b29c94dae1e11cbef60ffc2ca5b))
* Update rabbitmq-components.mk ([`effab15`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/effab15b0b3c056794dea21aa1e270aa24fc42be))
* (c) bump ([`a97a05d`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a97a05d8be84655844784fc8d17276f8094b8a25))
* Git: Sync .gitignore from master ([`fd22fe0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fd22fe0aee8ec57298d181401b1dfd7466e548ad))
* Update rabbitmq-components.mk ([`32ee165`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/32ee165cd179c05dd84caade206622b9fbaeaa19))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`c457f67`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/c457f670fd3bbf8acb966508a26cfbd0cee83187))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`7771ce5`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/7771ce5a14c9662629fdd3959cd7c726fd490763))
* Update rabbitmq-components.mk ([`8000460`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8000460be3a9985deb1b6354cdbdbafe50276797))
* Update rabbitmq-components.mk ([`f21edb2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/f21edb20750a3853e76afdace920ae503c24e9ac))
* Update rabbitmq-components.mk ([`184958a`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/184958ad19a6debfbe17a6d96cd2c69b62194470))
* Update rabbitmq-components.mk ([`a62a663`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/a62a6634045a56d1b2a12ec62bb25b04f504894e))
* Use {pem, <<PEM>>} style configuration for asymmetric keys sample ([`58de336`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/58de3362331e8783eb3452d7ac6d307a769d275c))
* (c) bump ([`35cf27d`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/35cf27da1a9b68dfd465ff250a295b56e443909e))
* Git: Sync .gitignore from master ([`34ef697`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/34ef697b5449b58b95cb0d49e091c7309a2e6a3a))
* Update rabbitmq-components.mk ([`ea3a6d1`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/ea3a6d16074a9bfc741024cbe8f74a38880ee864))
* Merge pull request #41 from rabbitmq/papugamichal-support-predefined-jwt-section-as-additional-scope-source ([`f892acf`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/f892acf493db4742cb4d8a019e3d871ff0b8de0a))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`16d047b`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/16d047b1de91b277c94b2df4a8aa3cffd432fb7c))
* Update rabbitmq-components.mk ([`af85d30`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/af85d304501f522e38e40c7103a06ac84e237444))
* Update rabbitmq-components.mk ([`ed45426`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/ed45426c0b3e513e039005984aa38ca5935986d4))
* Update rabbitmq-components.mk ([`30560d6`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/30560d6fea9dd4edc118548acab1d8ce845fcb9a))
* Update rabbitmq-components.mk ([`86dcb5a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/86dcb5a0e58f18406f907c0798d4f47f64ca55ee))
* (c) bump ([`7431d8a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/7431d8a532fd337dea8ce7c2cf06c78f32299912))
* Git: Sync .gitignore from master ([`eef9937`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/eef993784f3640948df5b0f37e8f757760a08f49))
* Update rabbitmq-components.mk ([`b71b5db`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b71b5dbf3659d042eb72a51fe598c6745512d1c2))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`4a044f0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/4a044f0889fc8292b926e794a0285fea1cef3b2b))
* Update rabbitmq-components.mk ([`6eff773`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/6eff77324efa390cc65438f32d8f2e6f04df79d0))
* Update rabbitmq-components.mk ([`23217e9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/23217e99ae47ded4b16af44ec165ef65c6be906a))
* Update rabbitmq-components.mk ([`6e1adc3`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/6e1adc372ace15f9f5961c426c926674e1be9e29))
* Update rabbitmq-components.mk ([`9922d9d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9922d9dbf00d0316cc37b18e16d800963a58de1a))
* (c) bump ([`148d722`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/148d7229be4e553336a0fe2ce6b55638537bf714))
* Git: Sync .gitignore from master ([`ed016d6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ed016d62da807276cb694e0caddddf0a6cee4649))
* Update rabbitmq-components.mk ([`300096d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/300096dec3227299f43b3a2c61922f209b66da55))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`f6ddec1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f6ddec1a95cbf6c0410b648fce00cdc4e9c6cf30))
* Update rabbitmq-components.mk ([`dae2bea`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/dae2bea8eed5f3131f868e6b5c737a6c7f7f78aa))
* Update rabbitmq-components.mk ([`7fb4979`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7fb4979964b2423307c62fc578982df333176e7c))
* Update rabbitmq-components.mk ([`121aa11`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/121aa1121392a844d3d38909b9bf54fddaec6b45))
* Update rabbitmq-components.mk ([`717f63f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/717f63f3355e1c9ad04eeed194a1a36bec68c60f))
* (c) bump ([`6e21188`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/6e211884b0e6b3153f83f3325866ca939660a222))
* Git: Sync .gitignore from master ([`3a7cd94`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/3a7cd94881f7499cc1c445b9709fa8215b61ee27))
* Update rabbitmq-components.mk ([`2f5d719`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2f5d71981d22ff6e96792aa7b136728c148a17da))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`b7df935`](https://github.com/rabbitmq/rabbitmq-federation/commit/b7df935614d212d7b2bc3de7e37ab14ef6b7c918))
* Update rabbitmq-components.mk ([`e3eb9d9`](https://github.com/rabbitmq/rabbitmq-federation/commit/e3eb9d9e65d5a02134e780f955e471ba18604c7f))
* Update rabbitmq-components.mk ([`df57a1d`](https://github.com/rabbitmq/rabbitmq-federation/commit/df57a1d59d1d0a4d4cf2c2c4f7c1e4fbc004d703))
* Transitionary step for OTP 23 [master] compatibility ([`2ece6fd`](https://github.com/rabbitmq/rabbitmq-federation/commit/2ece6fd20f60524fd68cd0cbd7bec55e20799b6d))
* Transitionary step for OTP 23 [master] compatibility ([`b9bb940`](https://github.com/rabbitmq/rabbitmq-federation/commit/b9bb940339f825b187d98760b3232c29edcc5818))
* Update rabbitmq-components.mk ([`e35dd1f`](https://github.com/rabbitmq/rabbitmq-federation/commit/e35dd1fb65cfac8506592317627eca2f137e3d98))
* Update rabbitmq-components.mk ([`9fc6446`](https://github.com/rabbitmq/rabbitmq-federation/commit/9fc6446e93b86e5907387b938c2debfb2e87bd2a))
* (c) bump ([`b8c0452`](https://github.com/rabbitmq/rabbitmq-federation/commit/b8c04524926519f013a6b87d1bd69bb789c2475c))
* Merge branch 'velimir-cmd-channel' ([`11f2664`](https://github.com/rabbitmq/rabbitmq-federation/commit/11f2664137df59b74bd121ef2f50a07da5d344de))
* Git: Sync .gitignore from master ([`1aa3475`](https://github.com/rabbitmq/rabbitmq-federation/commit/1aa3475b8471c3b26218de4175638e3a0310063e))
* Update rabbitmq-components.mk ([`072a8a8`](https://github.com/rabbitmq/rabbitmq-federation/commit/072a8a88f67b7718aeaf11d4e607b5f2ec270866))
* Merge branch 'lrb-delete-federation-exchange' ([`8a94d21`](https://github.com/rabbitmq/rabbitmq-federation/commit/8a94d21d5082de38001a1b1e73a1b9d3b8463c5a))
* Merge pull request #99 from rabbitmq/delete-federation-exchange ([`ea0ebc7`](https://github.com/rabbitmq/rabbitmq-federation/commit/ea0ebc74c4cd0d1bd5666db28ef0e01266358e47))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`ed6859e`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/ed6859e63c95124e608fc95f1eaa118c7c729bd5))
* Update rabbitmq-components.mk ([`3637976`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3637976cf486538c78b717a2a26b99764c16638a))
* Update rabbitmq-components.mk ([`8b048c0`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/8b048c00e2be5e09c0a07cbaa69b618609336ad2))
* Update rabbitmq-components.mk ([`2249f6b`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/2249f6b0e1047ffea7981c27e313b318fb65caf3))
* Update rabbitmq-components.mk ([`148a1bb`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/148a1bb35845061d550af66cdbffa6a9f596ee21))
* (c) bump ([`926c8bb`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/926c8bb9f49657adb42b150d1e5d2ce75486045b))
* Git: Sync .gitignore from master ([`62aff2a`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/62aff2a89f4f5f9d72876bd6896bb9b85a06632c))
* Update rabbitmq-components.mk ([`f523600`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/f523600b7abf69fec77e40a957e0780517d2c394))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`1b2256b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/1b2256b9c9e497481626482d2f682ad529aa8f86))
* Travis CI: Refresh config patch ([`650f31d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/650f31dda85621ce6001b23374ba7fa0cb4397be))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`d2e8864`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d2e88645047ceb797d1e996120315ef5c7d5889f))
* Update rabbitmq-components.mk ([`9cfa7df`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9cfa7df7f2d5e6c5925c84e5d642a2a4bff2d6e3))
* Randomized Raft node startup delay ([`b1a84df`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b1a84df201c27f352be7401b9b3393f3a7836e8a))
* Synchronise plugin start with that of Raft node ([`ed6bcf2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ed6bcf291c6b4fc2d2b43a549552c1d18c77bdff))
* Inject a delay before joining client ID tracking cluster ([`168fd15`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/168fd15e5f0bcd9d0c908eb57ba3f9fc63561905))
* Ignore client ID tracker timeouts on connection closure ([`d75bee3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d75bee3f1bb76854cc575bb997f3445986fcf1b7))
* Update rabbitmq-components.mk ([`347db07`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/347db073d9e53f7889bd1a767b9e64a246c5e581))
* Merge pull request #226 from rabbitmq/async-mqtt-node ([`7f323a9`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7f323a9bd35818385144daf660ff6af2a032d274))
* Update rabbitmq-components.mk ([`ab65ed8`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ab65ed84153a200bb0357343d572eca54512db7a))
* Update rabbitmq-components.mk ([`087e32d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/087e32de9a7b4e0f1c16cff0bd6fb7ec275e8465))
* (c) bump ([`c7d401a`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c7d401aca33d5f4bf595b61916572c6a78d39b57))
* Git: Sync .gitignore from master ([`65dc146`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/65dc1465fed3da68b4c905e1e640385b52262748))
* Update rabbitmq-components.mk ([`95225a4`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/95225a4768701b7a11c4b487a454cb5bbde05972))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`afe1ad2`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/afe1ad280a41a7ca25b7978ae2dbb018f2de43d3))
* Update rabbitmq-components.mk ([`d69efd0`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d69efd04aa353eb4fea071aca492d442938e7217))
* Update rabbitmq-components.mk ([`3f66c5c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3f66c5c23e75fb681ff827dd5e0c02b3fc9b5437))
* Update rabbitmq-components.mk ([`7a7c78f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/7a7c78fd94a7780b1691e15c6ae96b1e99bfc940))
* Update rabbitmq-components.mk ([`6bdcb04`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/6bdcb04e1e880fc446c74d8afc5b6594d4781f46))
* Git: Sync .gitignore from master ([`6138af8`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/6138af81a42f74e9467d88377b5c14cb13787796))
* Update rabbitmq-components.mk ([`e934654`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/e9346546abdfe5dd664b1715008509e6d9ace22c))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`2c4f635`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2c4f63569693c80f605d88a6c6f09519552e44b0))
* Update rabbitmq-components.mk ([`8f07d9d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/8f07d9d84f9b0ff6d564a570cbcfe35c90216b18))
* Update rabbitmq-components.mk ([`9a6026b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/9a6026ba2e1372dde32094de04d2fcbc3cdd9b25))
* Update rabbitmq-components.mk ([`11ea618`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/11ea6182d08ef145ddc137129af68834f5fe8aa9))
* Update rabbitmq-components.mk ([`61be1ee`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/61be1eef1ac3455dabf998294f58323fe76a6cd3))
* (c) bump ([`b60735f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b60735f116006dd06362acfe65a9b261a214a090))
* Git: Sync .gitignore from master ([`b43da5c`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b43da5c035c13f1ea76373c856b9cc49a4a98d00))
* Update rabbitmq-components.mk ([`55b02e9`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/55b02e9f12d8872a1b6a841e4505e7ec7be1144e))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`b0d79a6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b0d79a6e5f01e051b8418accfedf225318adc9fb))
* Update rabbitmq-components.mk ([`0a448f9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/0a448f9f8fd9aa233fb8bbf4ffb812d50a27ad4c))
* Update rabbitmq-components.mk ([`cdfd3f6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/cdfd3f627d93099d536a97fe220c78e896c65f51))
* Update rabbitmq-components.mk ([`d2c04fd`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d2c04fdee734e34d236867b669ad5ef2b612558b))
* Update rabbitmq-components.mk ([`86114af`](https://github.com/rabbitmq/rabbitmq-sharding/commit/86114afd7a07a2f12f4229768ec1d6ae5bd30d86))
* (c) bump ([`59af6d1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/59af6d1ddd11c6ccfc7586392c1d04d29d5bb9ba))
* Git: Sync .gitignore from master ([`8fbbaff`](https://github.com/rabbitmq/rabbitmq-sharding/commit/8fbbaffbf8029a3e0a8308e8e7b8830de109f712))
* Update rabbitmq-components.mk ([`d96aad1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d96aad1848b90bb6edcc8001d72b4871ef28432b))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`bb87c30`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bb87c309f5c9638581da43ae7c40ac9ef8e0e48d))
* (c) year ([`668e52e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/668e52e0c88a0ba816f14311727902c20e964abd))
* Update rabbitmq-components.mk ([`44e4578`](https://github.com/rabbitmq/rabbitmq-shovel/commit/44e4578c29ace0f006db2ee1a8fd20517b84d690))
* Update rabbitmq-components.mk ([`7a8e6e1`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7a8e6e17b59a81460f83cb2bd6760c4d207cba11))
* Update rabbitmq-components.mk ([`f0b4105`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f0b4105294cca14993f19cdd0f79ea0a0a181749))
* Update rabbitmq-components.mk ([`bc7df50`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bc7df504c42d46b73004894ce4996f8fce28fafc))
* (c) bump ([`1aabff7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/1aabff7e647d4ebb057dc59a53b5393edff60ff1))
* Git: Sync .gitignore from master ([`c0e58a6`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c0e58a6a397624b9b3a42255ae9c47f2781bb6ac))
* Update rabbitmq-components.mk ([`710082b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/710082b69ebead866032f983bfe3a547444b6b3a))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`7ae304a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7ae304ab049d2b74961d3ccb575a5a2cf27b3e86))
* python_SUITE: Use Pika 1.1.0 ([`dcede3b`](https://github.com/rabbitmq/rabbitmq-stomp/commit/dcede3b607df92d13bfe67fcabbe7087cdee917c))
* Update rabbitmq-components.mk ([`e61255f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e61255f6f627896ffb73f084b4db96877b73f614))
* Update rabbitmq-components.mk ([`d057a9e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d057a9e6fc04987f59402af055f760f9574b397e))
* Update rabbitmq-components.mk ([`a87f769`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a87f769867d0e6b0bcce78e4f5f61ff6bc85d22f))
* Update rabbitmq-components.mk ([`fc2a932`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fc2a9328cdb0c44316a9bab6285de91224898e4c))
* (c) bump ([`fb13a1a`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fb13a1acd68691006d4f1ab36d3a61f5b5e79cd9))
* Git: Sync .gitignore from master ([`e40df06`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e40df06bf3eeccadbc26e7203a05673e08830a19))
* Update rabbitmq-components.mk ([`83dd56e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/83dd56ee2a3da30685d9a3fb35f8ed9ed6b1bd8d))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`9171451`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9171451264cbd325db5208453eb1988d41292efa))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`e5de23d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e5de23da4e941e98c404669542dbcd00f020e65a))
* Update rabbitmq-components.mk ([`f3f55d7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f3f55d78ab898fd3b7a7aa0805f4abba48761115))
* Update rabbitmq-components.mk ([`fd1f073`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/fd1f0739038a5343ff97bcb3adf937634374bbd8))
* Update rabbitmq-components.mk ([`d605c07`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d605c07235ca5242dd4062265fc0e894a208be4d))
* Update rabbitmq-components.mk ([`8f6764a`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/8f6764a77b123b99b9189b635e77170e939797d9))
* (c) bump ([`b952ad1`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b952ad1bb76581d6469fe0eaf3882d2f5f86dc88))
* Merge pull request #74 from rabbitmq/rabbitmq-trust-store-73 ([`3055f24`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3055f2405684eeabaedfaf8b0d2ff37613171c30))
* Git: Sync .gitignore from master ([`9abb382`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9abb382ee2003990a5db4ea168708554096a25ac))
* Update rabbitmq-components.mk ([`f3d1306`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f3d13066e359d4de461a24cb3d20d87fea912441))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`c555117`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c555117dcf50752a45626605d5dc8c6cb2fc1346))
* Update rabbitmq-components.mk ([`06bb29c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/06bb29ce4fe57402bc041c96f6f0bfaea587ecfa))
* Remove RabbitMQ from HTTP listener registry log warning ([`59d2ef3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/59d2ef36067fb7543e4edab6f5d788fc8c46d1b9))
* Update rabbitmq-components.mk ([`1190867`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/1190867204837cf7443701d1a1ca5c02af84aa04))
* Update rabbitmq-components.mk ([`ec0335d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/ec0335d0caf538350f9fc7fa50a71e5ed1d3882b))
* Update rabbitmq-components.mk ([`3105d56`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3105d567d99164ff72167a0040b67f6190bed93f))
* Merge pull request #42 from rabbitmq/rabbitmq-management-760 ([`a64166a`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a64166a663e12a779b551cebae4292202d69fdb7))
* (c) bump ([`dabb3d3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/dabb3d3190c32e05d8fb485fccf6fea87033f20d))
* Git: Sync .gitignore from master ([`eb7766e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/eb7766ee0cdf22cbbe1dee0f663d21231e1092d5))
* Update rabbitmq-components.mk ([`b2c2a4a`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b2c2a4aa1dfe65fd117cd992604bc632b69b134d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`6eaf8ff`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6eaf8ff7885b4b5f03e68c27d1c18ea12e754b2e))
* Update rabbitmq-components.mk ([`ced5837`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ced583713374a9d585d1750dd984788f9f62d3bc))
* Update rabbitmq-components.mk ([`b97d01b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b97d01b0503c22ff2a3406ae5f022d6e7fb2201d))
* Transitionary step for OTP 23 [master] compatibility ([`c22ca5e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c22ca5e65da347499e991f047c8d5a8053ca48a5))
* Update rabbitmq-components.mk ([`775e22a`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/775e22a96403cbd7db6c5702537054e8652180e3))
* Update rabbitmq-components.mk ([`28a3d47`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/28a3d4711d7b65a1b52d1ae9c1040c48854d335b))
* Merge pull request #91 from rabbitmq/rabbitmq-management-agent-90-reduce-log-spam ([`c729f04`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c729f0404c0e1ed0f534b2ec35f11e00e0f2910e))
* Log missing handle.exe warnings as such, closes #90 ([`64cccd7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/64cccd7a74e81b9fc733e37006a70ede17d834c6))
* (c) bump ([`6809698`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/68096988fc8a77d6598184e278bd1f255ed83ac8))
* Git: Sync .gitignore from master ([`20183d7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/20183d77f35c09cf3e80cb0807ba555b69d293a6))
* Update rabbitmq-components.mk ([`032335c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/032335cc63c36e70aece94dd55a9d3fa60929634))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`315e58bf`](https://github.com/rabbitmq/rabbitmq-management/commit/315e58bf6ddce241a9d2b279c4dd1d287ad5cc6a))
* rabbitmqlogo.svg: Convert text to path ([`8f7b7cdb`](https://github.com/rabbitmq/rabbitmq-management/commit/8f7b7cdbf56e2dbc14bdba9cd88deda546f245ee))
* Merge pull request #779 from IvanKaloyanov/change-rabbitmqadmin-remove-binding-no-properties-key ([`454041a3`](https://github.com/rabbitmq/rabbitmq-management/commit/454041a3f533adadbd67ee3c1971b85af319d1af))
* Update rabbitmq-components.mk ([`dc0b2a50`](https://github.com/rabbitmq/rabbitmq-management/commit/dc0b2a5049da046b56c3a0e8ce911e1d5656716e))
* Replace RabbitMQ logo and favicon by higher definition versions ([`8880476c`](https://github.com/rabbitmq/rabbitmq-management/commit/8880476c9b76d8dc6b8611ee11fb488929391143))
* Update rabbitmq-components.mk ([`7fa5ef33`](https://github.com/rabbitmq/rabbitmq-management/commit/7fa5ef3356d21f441c2a109ec4c61ab752ad1740))
* Transitionary step for OTP 23 [master] compatibility ([`5e5b1474`](https://github.com/rabbitmq/rabbitmq-management/commit/5e5b14743dce94acf281f8d0a5845321f90a7c82))
* Update rabbitmq-components.mk ([`18ef2a95`](https://github.com/rabbitmq/rabbitmq-management/commit/18ef2a95a56c850fb1abae31c1dcb9b43ff10835))
* Update rabbitmq-components.mk ([`90a19042`](https://github.com/rabbitmq/rabbitmq-management/commit/90a19042036888d4aefd94abc6ae9496537c5f8c))
* Merge pull request #769 from rabbitmq/lrb-fix-csp ([`f1e59251`](https://github.com/rabbitmq/rabbitmq-management/commit/f1e592516481153a3c4cd39962e46baad6503632))
* Revert "Fixes a function_clause in httpc:request/5" ([`29c5bea8`](https://github.com/rabbitmq/rabbitmq-management/commit/29c5bea84af614d637f0b5d0f100a5c67095a507))
* Merge pull request #768 from rabbitmq/rabbitmq-management-767 ([`1bae46d5`](https://github.com/rabbitmq/rabbitmq-management/commit/1bae46d5eb7d78ada4435ab56ec303d67d5c9f76))
* Allow ;charset=utf-8 in content-type header ([`614bb35f`](https://github.com/rabbitmq/rabbitmq-management/commit/614bb35f08e334bb72569b460ad07251e2d9e213))
* Always allow OPTIONS for /api/login ([`6f564387`](https://github.com/rabbitmq/rabbitmq-management/commit/6f564387724c8d8abe9962dba871be0191e70325))
* Merge pull request #765 from rabbitmq/post-login-endpoint ([`b0c20424`](https://github.com/rabbitmq/rabbitmq-management/commit/b0c204243cae268f4641ca43d50ca0d46558ddbc))
* (c) bump ([`812b3947`](https://github.com/rabbitmq/rabbitmq-management/commit/812b3947c8a188a8945c84ee9a9fc667eed7df4e))
* Merge pull request #762 from rabbitmq/rabbitmq-management-761 ([`60f0d28f`](https://github.com/rabbitmq/rabbitmq-management/commit/60f0d28fb2de42ab9184b1116f02f2615771d363))
* Merge pull request #759 from rabbitmq/rabbitmq-management-758 ([`d7dc76ec`](https://github.com/rabbitmq/rabbitmq-management/commit/d7dc76ec8f0c5b20510dfad2fa07c0c97a348c4d))
* Git: Sync .gitignore from master ([`7a59bf96`](https://github.com/rabbitmq/rabbitmq-management/commit/7a59bf965b94b00d3c49b5bb5cfc1675b63e0411))
* Update rabbitmq-components.mk ([`f303c878`](https://github.com/rabbitmq/rabbitmq-management/commit/f303c8787be5c1763342fa61f5cc650d54f0fc1a))
* Merge pull request #748 from rabbitmq/remove-direct-login-route ([`4e4fc005`](https://github.com/rabbitmq/rabbitmq-management/commit/4e4fc00591061269727b8b8205a3cfeeaa9d759a))
* Merge pull request #757 from rabbitmq/rabbitmq_management-627 ([`d60539bf`](https://github.com/rabbitmq/rabbitmq-management/commit/d60539bfe63ac4776ac2825cd274db738edfba41))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.2`:

* Update rabbitmq-components.mk ([`74bb4d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/74bb4d1c54c84e5ff5f0d339c32472f8586819bd))
* Update rabbitmq-components.mk ([`87470a0`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/87470a08034ed37e13bcb5c31ba3660dd26834c5))
* Bump to latest unverified generic-unix 3.8 dev build ([`2134125`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/213412512deb129ea5167f687b0feb8ac3675716))
* Use unverified generic-unix build for the Docker image ([`f4dc1e0`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/f4dc1e0b7af88ded2905605bb6656f9fd9f6528f))
* Clean up NODES table on RabbitMQ-Overview ([`4b7544c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4b7544c6b5157da35939965e697c3c3ebe8c01b5))
* Use publisher confirms for Quorum Queue workload ([`eead62a`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/eead62a24892a0d35e7d35e91abc1c47fd245281))
* Improve config for returning metrics per object ([`2f627ba`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/2f627ba1b018b543d45506c9874727a00fcf886f))
* Bump Grafana & Prometheus to latest ([`e9551c6`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e9551c6f7d1c6a4c6e309ccdf821fe925ce4f4f1))
* Fix 0/0 and enable all tests ([`10f779f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/10f779ffa96080f5e4b66d51e84c32b687a4a842))
* Aggregate metrics by default ([`ad36ba9`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/ad36ba90e7b7767f2b18cfd043da33daa9c64cea))
* Update rabbitmq-components.mk ([`aec79f6`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/aec79f65c7a794cee432ad1c83d3bdc2eb74a29e))
* Bump Docker image to latest ([`1aff646`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1aff64601c3721cf31110537ab7d77faca9a96ea))
* Add enable_metrics_aggregation to overview & qq configs ([`b858e29`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b858e29c7ff9441d631b905dfdfc6f7d1e120f41))
* Replace histogram type with gauge for raft_entry_commit_latency_seconds ([`86926de`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/86926def0f1e4dac8411116f778e10711f50f18a))
* Update rabbitmq-components.mk ([`246d0cd`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/246d0cdb2fd486a86056ca7b6f65427871ed5753))
* Bump Docker image to latest OTP version, v22.2.6 ([`b471d83`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b471d834cf34c30ff97726cc96b5486ad44df3cf))
* Revert rabbitmq_raft_entry_commit_latency to gauge & fix conversion ([`5caa419`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5caa4198b17099d87df5e7ce5faa0b8ae6edd42d))
* Remove K8S config related to rabbitmq/rabbitmq-prometheus#24 ([`413d26d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/413d26da5450d2e3a5ef672e2d5f7e366b520e88))
* Merge pull request #28 from rabbitmq/metrics-aggregation ([`5e794d4`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5e794d42ded187595aa0ad18e90cdef5ed046702))
* Fix QQ PerfTest instance name in Prometheus config ([`fe3c860`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fe3c8605fba36e1e446010596a691b8799cbcb80))
* Use $(JQ) instead of jq to reference the cli ([`ce658dc`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/ce658dcbbf2a59137acc0b8347a35f34bd74c1ac))
* Bump grafana version to latest stable since flant-statusmap-panel v0.2.0 ([`537b33c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/537b33cd6173017304fa3cc577284a91add086c5))
* Move the __inputs partial out of the Grafan dashboards dir ([`3a21abb`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3a21abb97ea1a12940bea23507b659f3d70792bb))
* Publish Erlang-Distribution Grafana dashboard to grafana.com ([`637d035`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/637d0357cacabed009b0d38599094a573bbe26b5))
* Drop Visualise in Erlang-Memory-Allocators dashboard description ([`efa9758`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/efa9758e1e689f1e959071fa668d234cd8834060))
* Publish Erlang-Memory-Allocators Grafana dashboard to grafana.com ([`015dd6e`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/015dd6ed0dc6a9aa3bb2c686bdbd56d0d40f8f4e))
* Publish RabbitMQ-Quorum-Queues-Raft Grafana dashboard to grafana.com ([`c83eeb2`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/c83eeb204de65238ecb170df642430a7237b090a))
* Decrease load on qq deployment ([`965b792`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/965b792a79bf8d72a3302e2a396106106aa21cd9))
* Update Prometheus & Grafana to latest stable ([`09ee779`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/09ee779e9d2d86d74e90240f73a69174fb2b3eaf))
* Use pgpkeys.uk instead of pgpkeys.eu ([`e0be4db`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e0be4db458b5cba056d65cae7087a9968a8ea86d))
* If one of the OpenSSL GPG keys does not load, do not fail ([`afe99ea`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/afe99ea0754b54e2d59e244a30619775b62cc848))
* Update README.md ([`03732c1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/03732c130d37d78d637c8c8525fe240c8eb8a8fb))
* Merge branch 'rabbitmq-prometheus-8' ([`2ad81b7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/2ad81b74bab05afc34770c3f70dfc6977ad60576))
* Update README.md ([`733a479`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/733a4793937c292125118fb7ba80155719125b59))
* Bump to latest v3.8.3 dev version, alpha.82 ([`3af15b2`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3af15b25948951444bd235d1d44cddb0d2cb2b2a))
* Use latest RabbitMQ 3.8.x alpha in all Docker containers ([`1f7b86f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1f7b86f02029b0144b77c077565c8489a1df91b5))
* (c) bump ([`1e2a1ca`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1e2a1caf447c901aebbe34175bf4aab25407a60a))
* Git: Sync .gitignore from master ([`e54574b`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e54574bcda8d614d65daa6ff88f70ab9cf0f6aa8))
* Update rabbitmq-components.mk ([`a6ee354`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a6ee354bc89e623ec688bfceb16de764245f3660))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`16ca837`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/16ca837cfadc92a1056644e2b10acd2d7e303230))
* Update rabbitmq-components.mk ([`74e4143`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/74e41432e9e1ea23154c17f2eda359d23f24678a))
* Update rabbitmq-components.mk ([`d7392cf`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d7392cf20dce9e831f4f9f26fc5767c47b5bc64e))
* Update rabbitmq-components.mk ([`b6e2d32`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b6e2d3268c22cd3774d67eb60592a5c1cbe28182))
* Update rabbitmq-components.mk ([`6615c3e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6615c3eb4424b50a53bbe1189995fdb9af267890))
* (c) bump ([`414f45b`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/414f45bd344ecf5ec4d5f684db2481b3da2d8125))
* Git: Sync .gitignore from master ([`6dc7dda`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6dc7ddaab17adf2738506824a8ceddc118b12606))
* Update rabbitmq-components.mk ([`31fbfdb`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/31fbfdb8b647a2a7b8eea548cbbf29fd98f17946))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`89e2311`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/89e2311efade5e0186516c705cbd43e82f512a3c))
* Update rabbitmq-components.mk ([`d225c42`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d225c4220ceeed983ccda9163ad53521420285e3))
* Update rabbitmq-components.mk ([`9a492de`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9a492de55fdc26a08670d7d24780b07e4f042702))
* Update rabbitmq-components.mk ([`1193704`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/11937041544c70fa918e59f349c2de98461659ed))
* Update rabbitmq-components.mk ([`1eeb21e`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/1eeb21e0f39561989286a4627462f3de40fdcf58))
* (c) bump ([`0ca3014`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/0ca30145b272af78e6322dee11c4196e304a3fa6))
* Git: Sync .gitignore from master ([`671fa63`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/671fa637b14e3316bb1f13260e82eca76df6d870))
* Update rabbitmq-components.mk ([`1a490b6`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/1a490b6baa3de3277e4a87ec39ad48fe8addba5f))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`a5f1c12`](https://github.com/rabbitmq/rabbitmq-top/commit/a5f1c128426becf925fe6ab0091ec49a1aa846e5))
* Update rabbitmq-components.mk ([`bd64593`](https://github.com/rabbitmq/rabbitmq-top/commit/bd645937f4c42bea66d6db2093224b986e27dc3e))
* Update rabbitmq-components.mk ([`786de4b`](https://github.com/rabbitmq/rabbitmq-top/commit/786de4bd4d141a7448ca79fc7975b611269d37b8))
* Update rabbitmq-components.mk ([`5dd1ab7`](https://github.com/rabbitmq/rabbitmq-top/commit/5dd1ab729acbedf7ba4e39b43592922e3d8fe762))
* Update rabbitmq-components.mk ([`2bacdc4`](https://github.com/rabbitmq/rabbitmq-top/commit/2bacdc448b71257c94bf2ab2ae15b9a3b0aeed07))
* (c) bump ([`8a34814`](https://github.com/rabbitmq/rabbitmq-top/commit/8a34814127627db3bf091ad932a094406085139f))
* Git: Sync .gitignore from master ([`fee2441`](https://github.com/rabbitmq/rabbitmq-top/commit/fee24414d197486274cfa543acd0dd6977140204))
* Update rabbitmq-components.mk ([`bd18627`](https://github.com/rabbitmq/rabbitmq-top/commit/bd186277d61dc1833354ffed2d016bb0f6fed044))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`3cb1ff4`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3cb1ff44b447dcc8460b39d0ad3936715bb7dac2))
* Update rabbitmq-components.mk ([`b7bcc0b`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b7bcc0b4ba73363ca489b72bdff553255b8634ae))
* Update rabbitmq-components.mk ([`ddcdab9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ddcdab90973c10faff21c378621555b6dfc94a29))
* Update rabbitmq-components.mk ([`15c717a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/15c717a5f8c5593b61f3bffb7886910e423d1b7e))
* Update rabbitmq-components.mk ([`fba1eb8`](https://github.com/rabbitmq/rabbitmq-tracing/commit/fba1eb8e8958f5299fdcea70d377f0c07136adfc))
* (c) bump ([`8082b7d`](https://github.com/rabbitmq/rabbitmq-tracing/commit/8082b7dd9a626fca499555f19c95f97a4014bb81))
* Git: Sync .gitignore from master ([`f11c62b`](https://github.com/rabbitmq/rabbitmq-tracing/commit/f11c62b5c80c94f6f94bd8636f2e9588be4abbc2))
* Update rabbitmq-components.mk ([`9cb524a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9cb524a0e774c6f945be940d17c78fd6898306c4))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`0537f4f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/0537f4fa7e97a424d0eec24abd49a2a2c7d4ee6a))
* Update rabbitmq-components.mk ([`94f0ea4`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/94f0ea418a1bc7dd994b3a81aca28007f122f1a0))
* Update rabbitmq-components.mk ([`ca19f06`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ca19f065eca9f50cf23092a2c4cc10f725901ffa))
* Update rabbitmq-components.mk ([`e034159`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e034159be4e662d67b2f1c13f0858ca15bba64bd))
* Update rabbitmq-components.mk ([`fe09e02`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/fe09e0243a7ca8c063bcb38f4b0e6df37b070b47))
* (c) bump ([`a7502e2`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a7502e2e581722f0155c74a30fd091765d876cba))
* Git: Sync .gitignore from master ([`d718136`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d7181360790929766c6e4aa3bcf021edeaedefa4))
* Update rabbitmq-components.mk ([`cb28208`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/cb282082ac0c728e849d01e50df824c98b40e288))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.2`:

* Update rabbitmq-components.mk ([`edee639`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/edee6393d7968ddb3553a7a8b9a56e5e9139ddec))
* Update rabbitmq-components.mk ([`c0b4234`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c0b4234b621a9d9e108676f2cd5d285f18d33a5e))
* Update rabbitmq-components.mk ([`167b66d`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/167b66ddb928f5039c8ca3b4d131de971ae7e4fb))
* Update rabbitmq-components.mk ([`2784452`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/2784452e43a0a2acec6e425e6d69747047e52f83))
* Merge pull request #3 from nopjia/master ([`062214a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/062214a567f1da89768303d5a032b5a489cfb79a))
* (c) bump ([`0d45e23`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/0d45e23417c25125c60dacc612a8277faef46d95))
* Git: Sync .gitignore from master ([`c9b5ec5`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c9b5ec56ee305b50ee3659b24c36b34b242f3206))
* Update rabbitmq-components.mk ([`fa614d1`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/fa614d119bfb9dc254d4f4a98c2a84224466572f))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`76ec0a1`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/76ec0a1b7585738aaf6396b7df1b4a29e10fa5f8))
* Update rabbitmq-components.mk ([`b05cea5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b05cea5d185ad890514695a08385d12900e704ef))
* Update rabbitmq-components.mk ([`f237a84`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f237a845f4762c2446b31a45193083186c48e9b9))
* Update rabbitmq-components.mk ([`e31b973`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/e31b9738ec40c66b981898de9ac3313ca6ef4630))
* Update rabbitmq-components.mk ([`07650cf`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/07650cf82be89242a8d63240c406d4c7805c7498))
* (c) bump ([`8333482`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/83334828b893c199123d7e91f328cdd13cc5c1b3))
* Git: Sync .gitignore from master ([`6b2896c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/6b2896c54b8a467d40205fe4df3e51b03b669f7e))
* Update rabbitmq-components.mk ([`dc840fc`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/dc840fc28cb175ea6249d2d182219eea6bda16d1))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.2`:

* Update rabbitmq-components.mk ([`30f215e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/30f215ebf9982a14f3216079db3682a182f53ff2))
* Update rabbitmq-components.mk ([`2a519d9`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/2a519d9a8793d6f682d027844c47c04ba2dead07))
* Update rabbitmq-components.mk ([`2f5a16e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/2f5a16eed945038b903bfcb10a9bbf4e96524be6))
* Update rabbitmq-components.mk ([`14ead9f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/14ead9f514357b923397d5cb8bd249c9344a0cd8))
* (c) bump ([`b4c7ab3`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b4c7ab35d84e3b5078c6231b548a507e68f9bd4e))
* Git: Sync .gitignore from master ([`5da8a11`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/5da8a11d464a9c21ee2dd5ddb6c34aa430157ed6))
* Update rabbitmq-components.mk ([`52f6be0`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/52f6be06439ff90d34d5e8b267cc60b8ce5f2ddf))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`1ef342d`](https://github.com/rabbitmq/rabbitmq-aws/commit/1ef342dec965c62b900422ae54ef8a544f292a20))
* Update rabbitmq-components.mk ([`40bd060`](https://github.com/rabbitmq/rabbitmq-aws/commit/40bd060090294dfc68e4416dd9368685cc2e56e9))
* Update rabbitmq-components.mk ([`e5b4afa`](https://github.com/rabbitmq/rabbitmq-aws/commit/e5b4afab9c6a727fb7202fd7fd3cb94c93fe5284))
* Update rabbitmq-components.mk ([`3cde946`](https://github.com/rabbitmq/rabbitmq-aws/commit/3cde946a2e64cd7d029c9c11ecabe4089fc1cc54))
* Update rabbitmq-components.mk ([`46fb286`](https://github.com/rabbitmq/rabbitmq-aws/commit/46fb286ec155122537ebdbb57b1ecb05efa44eb0))
* EUnit expects a list here ([`9611e15`](https://github.com/rabbitmq/rabbitmq-aws/commit/9611e155013f9782fbc8bff55f20083db5c35b46))
* Avoid doubling leading slash that messed up request signing ([`afedc67`](https://github.com/rabbitmq/rabbitmq-aws/commit/afedc67a58118f7795d85427fa7a240f9869a4a0))
* Make sure instance metadata URLs are correct post uri_string refactoring ([`9b7fdaa`](https://github.com/rabbitmq/rabbitmq-aws/commit/9b7fdaacc54d113318470a6278c62d1b23bb61b3))
* Export rabbitmq_aws_config:instance_role_url/0 ([`4526af6`](https://github.com/rabbitmq/rabbitmq-aws/commit/4526af62257776823ea455d0512629daa0e2519e))
* Remove a debugging trace ([`2511e6e`](https://github.com/rabbitmq/rabbitmq-aws/commit/2511e6e118ed92f46d95d6e3e71457659d7468ea))
* OTP 21 and 22 compatibility ([`c58b6f4`](https://github.com/rabbitmq/rabbitmq-aws/commit/c58b6f4b9e29a54fcb88f02fd0458d7dbb471fab))
* Migrate away from http_uri for warning-free OTP 23 compatibility ([`79e0008`](https://github.com/rabbitmq/rabbitmq-aws/commit/79e0008d21527e752ac91374c080b16376033804))
* Ignore xrefr ([`e980a50`](https://github.com/rabbitmq/rabbitmq-aws/commit/e980a501fb3287a5d8f3bd111ae09daa4572b69c))
* Pass xref on OTP 23 [master] ([`537e5aa`](https://github.com/rabbitmq/rabbitmq-aws/commit/537e5aa9f69ba283c7065a1a827710f81c6157fa))
* Compile on OTP 23 [master] ([`9ea9f16`](https://github.com/rabbitmq/rabbitmq-aws/commit/9ea9f16b72ecd9b71de6147abb0c886cf7b8177f))
* Git: Sync .gitignore from master ([`78a99c0`](https://github.com/rabbitmq/rabbitmq-aws/commit/78a99c030e7f46d3b0b2f92c9d1c2ac152b8ad3d))
* Update rabbitmq-components.mk ([`de21a55`](https://github.com/rabbitmq/rabbitmq-aws/commit/de21a55f634de8cf581c2718de24b6a8f96a6eb1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`6406e80`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/6406e80196817c551d659121bd84d40bdcb05c22))
* Update rabbitmq-components.mk ([`37c728e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/37c728e2c11440f0eddabc708ebf4a7b244dde6f))
* Update rabbitmq-components.mk ([`8a15b26`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/8a15b26850bff4d940821a7f34f858c8233236f6))
* Update rabbitmq-components.mk ([`635904c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/635904cb2ea460ebaced763fd4063e8c968dad37))
* Update rabbitmq-components.mk ([`38e0176`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/38e01765b31077852a68a2ea976b4e321bc2fb0f))
* Migrate away from http_uri for warning-free OTP 23 compatibility ([`4f9ce70`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4f9ce7045f732aefe79d95049c0714a5223ebabc))
* (c) bump ([`dc5d0a4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/dc5d0a423fca18d6143b3570730fc00707a6b328))
* Git: Sync .gitignore from master ([`2fec075`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2fec075a5ef4b52bd49255317601cf31c5a639a8))
* Update rabbitmq-components.mk ([`70b97b6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/70b97b6c9cd140eb8ff694ce2a65efb13cbf1637))
* Merge branch 'Gsantomaggio-add_post_parameters' ([`b2af1a5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b2af1a53ea9ab090e789dd33f43291b70b916b46))
* Merge pull request #12 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`9cb8c1a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9cb8c1ae60dc40bfb66da45ef7080cc698e194e3))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`e815b9a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e815b9a3557782886c2d19eec3897ac3d316f049))
* Update rabbitmq-components.mk ([`0d79e53`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0d79e53e16daa3fbaab997b3b41422cb56192477))
* Update rabbitmq-components.mk ([`a72d00c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/a72d00c3ab601d459df27d996281613e94c7c4d8))
* Update rabbitmq-components.mk ([`99a8afa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/99a8afa0175c34aab3587c2019bc719ab6527f97))
* Update rabbitmq-components.mk ([`078ebdf`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/078ebdf5e9043ccdcdac6fffb6d199dcc951d857))
* (c) bump ([`26c456b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/26c456bb872b0d19bba84e6f82dee244832a6f6b))
* Git: Sync .gitignore from master ([`0762ad8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0762ad838b5f45ba221667d9d71079d0e0532fae))
* Update rabbitmq-components.mk ([`ba863c7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/ba863c79efb6e68028359025ca86421f12637aff))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`1566e49`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1566e49a60d313c2bbfb22883885efa5a93c82af))
* Update rabbitmq-components.mk ([`0b0fc55`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0b0fc55731091002dee4b7ca84454fdd417da0d4))
* Update rabbitmq-components.mk ([`de2a25b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/de2a25bb217cd9c5bc66debf59f7bb6795b04615))
* Update rabbitmq-components.mk ([`a59fc36`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a59fc36e6937bfca3117590772fdb5ea62d0c7fb))
* Update rabbitmq-components.mk ([`7bea788`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7bea788bc237f6ec95f051e7a2d3633b4d0f87a9))
* Update README.md ([`b0c8569`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b0c856917c621d9ef95783ecd10db7ef225b829d))
* Adapt to rabbitmq/rabbitmq-peer-discovery-common API changes ([`355c9c5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/355c9c526f52c4460543f183db0cebad34162f76))
* (c) bump ([`ab13233`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/ab13233a0619085efedb18d657a55c0ff8898f4e))
* Merge pull request #62 from Gsantomaggio/master ([`5519ff5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5519ff5fede115a0aba487f74175a397e5de750a))
* Git: Sync .gitignore from master ([`7ea8568`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7ea856866c4d6a4b51cf2c2a2e752e7b86f2282b))
* Update rabbitmq-components.mk ([`7910d29`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7910d29b4c553776a71d5334964e184138b3741a))
* Merge branch 'Gsantomaggio-add_events' ([`10c9fd2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/10c9fd2ca12827c3f4225a95b007d5332fab699a))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`412c092`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/412c092316317243ba627179aada7dfc19f052f4))
* rabbit_peer_discovery_consul: Remove unused header ([`6bbadd9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/6bbadd97a6de4cbd03988f85764bbe9be4e2eb60))
* Update rabbitmq-components.mk ([`c34a603`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c34a60368e249e553bc576f312ad91ecdc472b35))
* Update rabbitmq-components.mk ([`2e8917d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2e8917d4f417691e4e152d6d3c6cda87ba24a57c))
* Update rabbitmq-components.mk ([`7788bc4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7788bc4f6361d147891b2fb932093ccc2cec6e02))
* Update rabbitmq-components.mk ([`ae7f7aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ae7f7aa8e0ec492da4962331ecee0a318afbf5e1))
* Adapt to rabbitmq/rabbitmq-peer-discovery-common API changes ([`bddbc08`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bddbc08edc39e6ee0ad6672972a1dce5bf9d7ecd))
* (c) bump ([`487fe18`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/487fe182a65bcf3c2a835041244e53d59efc2f59))
* Git: Sync .gitignore from master ([`2fc2dd1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2fc2dd1d9e58a6fa4d07aa82693abe333b95db0c))
* Update rabbitmq-components.mk ([`43b4590`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/43b4590fed5185e8b5bc5021b1c9202a48d23572))
* Merge pull request #38 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`7f612f0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7f612f00b707f91f0f81d3d47000fc46373fa137))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`b4a9b21`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b4a9b21704fc0a7e68bddf212dcbdd37b8c03a48))
* Update rabbitmq-components.mk ([`18f757b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/18f757b345af215c6be7edd09831bff91f50b865))
* Update rabbitmq-components.mk ([`8244bc9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/8244bc99419c527fa75db8acf3f179304bb84305))
* Update rabbitmq-components.mk ([`6a677af`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/6a677af4925fb5072b59665f5e2758832b0d49f7))
* Update rabbitmq-components.mk ([`d268071`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/d2680716ea102f102b425f8c68ddc62189f334c7))
* Adapt to rabbitmq/rabbitmq-peer-discovery-common API changes ([`5a5927d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/5a5927d14022db7319d8e519c608629f3af82df2))
* (c) bump ([`c28421b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c28421bb5fe333f40b0ad32e318d95b01fe78442))
* Git: Sync .gitignore from master ([`ba7a13c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/ba7a13c630369b2ed150f8a384c9eb520819a98a))
* Update rabbitmq-components.mk ([`db3a3c2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/db3a3c248593356a6297cbbc1304493dd8060b8d))
* Merge pull request #21 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`9dc0706`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/9dc0706bbb15d60b130dada3b41a49e6c7103a00))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.2`:

* Add package changelog entries for 3.8.3-rc.2 ([`672d1b2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/672d1b2d1fda5d3f6ff88b09cd8a87d02101d3a3))
* Travis CI: Update config from rabbitmq-common ([`4dd56c9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4dd56c989f74c481a78e049f219bbfc6d241b7e3))
* RPM: Adapt build/runtime dependencies to the OpenSUSE Erlang package ([`4df4c2e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4df4c2efbf8979b86bcb77337c68508776b9840b))
* packaging: Cleanup of Debian and RPM packages ([`2aa9e53`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2aa9e5335fdab0177a19d13b315870c86d8c2db4))
* Update rabbitmq-components.mk ([`8bb9f54`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8bb9f54f0e3db220586c8b68efcd326ddc5439c1))
* Makefile: Ignore `docker` subdirectory when creating source archive ([`e1f8749`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e1f87493be9f2901c3dfa25b7ca3026b9d0db7cd))
* Add package changelog entries for 3.8.3-rc.1 ([`f49e4fa`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f49e4fa9395642ed0a86831284846010c6effffa))
* Update rabbitmq-components.mk ([`9424ad4`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9424ad48e9bcc286b0af8428d3ddefc20e2aafd3))
* Update rabbitmq-components.mk ([`a06751b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a06751b6bef859743e0fb268c6de084b5bd16312))
* Update rabbitmq-components.mk ([`5df30dd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5df30dd66598d75ba127f7d83874cdbc4748e015))
* Add package changelog entries for 3.8.3-beta.3 ([`767c9d8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/767c9d87618e9ea013003997fa650da59a72d5d8))
* Merge pull request #114 from bogdando/fix_ci ([`ba90de2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ba90de205afa15169d1e43d5d3cee5a4e478c5de))
* (c) bump ([`c1f908e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/c1f908e41dc8550e7a3614019de695c99ced4b45))
* Add package changelog entries for 3.8.3-beta.2 ([`a57adf2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a57adf2452d1f4d6e38ca849de30c761647f964d))
* Add package changelog entries for 3.8.3-beta.1 ([`8acf2ba`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8acf2bacb74bda3d0827ba3e95f997d8895bbc7d))
* Git: Sync .gitignore from master ([`d55a0b6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d55a0b6e951aa4f030124af2e5f8f678559bca76))
* Update rabbitmq-components.mk ([`652a451`](https://github.com/rabbitmq/rabbitmq-server-release/commit/652a451631c25b187afc2e068f1c14b2ead4a1fa))
