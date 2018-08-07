# Changes since RabbitMQ 3.7.8-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.7`:

* Make rabbit_event:notify NOT fail if rabbit_event is not started yet. ([`405adb9`](https://github.com/rabbitmq/rabbitmq-common/commit/405adb93de7593d7a3dd4f572bc947aeff5934c2))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.8-rc.2`:

* Remove requirement that ip or host be set, since the default is 127.0.0.1 ([`c5f449484`](https://github.com/rabbitmq/rabbitmq-server/commit/c5f449484fabf57e9ed9d7b0fa3564eadbb18457))
* Add translation to support .host and .ip setting syslog.dest_host ([`322389001`](https://github.com/rabbitmq/rabbitmq-server/commit/322389001a748c6dd02c468dfadff499374fbcbc))
* Add support for syslog server hostname ([`83b9ce177`](https://github.com/rabbitmq/rabbitmq-server/commit/83b9ce177be5cb729fd38f42f4ae719e0fba7ec5))
* Max number of atoms hasn't changed in 118b448631a699736f1380d7990989c7e61f94ff, back out my changes ([`da7d6e4df`](https://github.com/rabbitmq/rabbitmq-server/commit/da7d6e4dfc2d69e140d296b57ddcbe4f4c38b9e2))
* Correct resource limit defaults: Erlang distribution buffer size and others ([`b8d5ca8a8`](https://github.com/rabbitmq/rabbitmq-server/commit/b8d5ca8a8a014b508ea7573ac06c9918e1042947))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.8-rc.1`:

* Fix formatting ([`d3e1d83`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d3e1d83895b103e58a3925458c5dd907877c0bca))
* Doc edits ([`c275349`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c275349fd557cdc28a0525e3ffe585134c6cf4b1))
* Documentation improvements ([`427afe0`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/427afe0ae5e60d4b4d3e505864915e9415aa0836))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.8-rc.1`:

* More README edits ([`594f668`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/594f6689ec4118f802e5c68454730e0300106457))
* Wording and README edits ([`efd9599`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/efd9599ba9bfdffce012a6ad104a7c04c8cf9b1c))
* * Updated Readme. ([`824cda8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/824cda8f7008aabfa6a9683c7d76e39ccc7eb34b))
* * Added standard logging. * Changed user checked response for correct tags placement. ([`e91ac2e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e91ac2e155c24f920c565b0829ffaac2ed4e2b24))
* ASP .NET Core 2.1 example ([`26a049d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/26a049d0ceae99aece43ae7e7972b42311bdc21a))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.7-beta.2`:

* Allow auth_ldap.dn_lookup_bind to be set to anon in rabbitmq.conf, closes #94 ([`ef30e80`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ef30e80944813120656fd749ed2039382f81c8e8))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.7`:

* avoid multiple creation of upstream queue name when defining upstream exchange name. Use that already held in the link state. ([`bc7bd23`](https://github.com/rabbitmq/rabbitmq-federation/commit/bc7bd23d97ff22982dbc34bed3e926f1825de33d))
* acquire upstream & downstream connection names once per exchange or queue link initialization ([`b250c08`](https://github.com/rabbitmq/rabbitmq-federation/commit/b250c089f546e93b6a916d1c87e12fbc4d565fe0))
* make federation util name/1 helper for resource translation more explicit (it translates both exchange and queue resources, from both links) ([`950009b`](https://github.com/rabbitmq/rabbitmq-federation/commit/950009bc67148729c1e6b335dcc6d296088abb2b))
* fix exchange link child-spec release handling module ([`4ce1a1e`](https://github.com/rabbitmq/rabbitmq-federation/commit/4ce1a1ef576198fb8e3a59fe689c19d59f3fc3aa))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.7`:

* Don't await a logger process that won't ever be started on OTP 21 ([`63586ac`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/63586ac321a4347399a56b76af6a1e5b94e3177d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.7`:

* Add rabbit_stomp_connection_info module ([`a1ea5d9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a1ea5d90786fc459ff4f3424844b49853446dc84))
* Python test suite: compatibility with Python 3.5+ ([`93b0677`](https://github.com/rabbitmq/rabbitmq-stomp/commit/93b06771123b64bfcf26cd184054086f246439e9))
* Don't await a logger process that won't ever be started on OTP 21 ([`b6e1c19`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b6e1c193e7831bd0b83fdb2388a4a58e722dd328))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.8-rc.2`:

* Extra debug logging for HTTP[S] listeners ([`200db58`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/200db5838dab7870d4067c49366647033019bdb4))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.8-rc.2`:

* Remove duplicates from proplists in one more case ([`14cf61e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/14cf61ec7c71077e2a6e2faa62844018157a31c6))
* Avoid duplicate keys in rabbit_mgmt_format:strip_pids/1 ([`8c4d529`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8c4d529ce0d368cbcfea20be3f13029fc1eabd48))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.8-rc.2`:

* Expose more Cowboy listener options in Cuttlefish schema ([`4616881c`](https://github.com/rabbitmq/rabbitmq-management/commit/4616881cee703f6f6227efbbb469c52461717f8f))
* Expose more Cowboy listener options in Cuttlefish schema ([`83acc51e`](https://github.com/rabbitmq/rabbitmq-management/commit/83acc51e79b6f367cff3b5e9a6b422a1834c7ab9))
* Expose more Cowboy listeners in Cuttlefish schema (WIP) ([`53c42f32`](https://github.com/rabbitmq/rabbitmq-management/commit/53c42f32e2ea115a1183db3feaa6a5c0c2d92672))
* Expose Cowboy listeners in Cuttlefish schema (WIP) ([`8c67b4ea`](https://github.com/rabbitmq/rabbitmq-management/commit/8c67b4ea81846c3d472bcaac46433e5fe9222dcd))
* Fix typo in www/js/global.js ([`5e4b6138`](https://github.com/rabbitmq/rabbitmq-management/commit/5e4b6138be2667577b5dfae9fa473f1c3d6e8374))
* Merge pull request #595 from rabbitmq/rabbitmq-management-593 ([`0abf417e`](https://github.com/rabbitmq/rabbitmq-management/commit/0abf417e0f74a17500e11b9579c42711f5d9b995))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.7-rc.2`:

* Remove the 'id' info that cannot be serialised by jsx ([`d5a436d`](https://github.com/rabbitmq/rabbitmq-top/commit/d5a436d220c4d0fcf3de04eb3f9f952f35d7e819))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.8-rc.1`:

* Filter out option username and password ([`ed8639f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ed8639fe7904f6c8e32b45e8a6dcb8f09423cf6c))
* Naming ([`5befef7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5befef7ad516eda88685e2a4402d26a78a189762))
* /n/ => /nodes/ in API endpoint list ([`44fe367`](https://github.com/rabbitmq/rabbitmq-tracing/commit/44fe36705d48033117acd87d1692abf58c9df0a2))
* /n/ => /node/ in routes ([`66c30ff`](https://github.com/rabbitmq/rabbitmq-tracing/commit/66c30ff272e1b58ec269c7b191fa48774783da03))
* Document prefix HTTP api calls with node with '/n/' to distinguish from the others ([`42dc870`](https://github.com/rabbitmq/rabbitmq-tracing/commit/42dc870cecda5ddb74bf34ae6c1af3319428ff20))
* Provide consumer username and password in HTTP api ([`1f01029`](https://github.com/rabbitmq/rabbitmq-tracing/commit/1f01029b1f92feef28938bc180d61d5c3a1db5f8))
* Prefix HTTP api calls with node with '/n/' to distinguish from the others ([`53953d7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/53953d7117f0952b74f7426b2b5187cb2ef75f4b))
* Include node in HTTP API and UI ([`ec82201`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ec8220133ae971fafa8360d8fadc4b6b2050072e))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.7`:

* Ditto ([`358fe32`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/358fe32737205f90f158cfdbd6abf254809e56bf))
* Example README edits ([`3cbe028`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3cbe028181b54888823304baf9c8c61bd917546c))
* More comments and links in the stateful sets example ([`cc61755`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/cc61755a1f1941c67a16efa150f42d0bad361193))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.7-rc.1`:

* Make it possible to use NIC for service name calculation when svc_addr_auto is set to true ([`03a52b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/03a52b7c0224fdcefc127f6a0283aa821a643571))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.7`:

* Be explicit about supported etcd versions ([`c122ac9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c122ac9f6365d0cbe16f0a9b6b083315eeac0162))

# Changes since RabbitMQ 3.7.7

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.7`:

* Make rabbit_event:notify NOT fail if rabbit_event is not started yet. ([`405adb9`](https://github.com/rabbitmq/rabbitmq-common/commit/405adb93de7593d7a3dd4f572bc947aeff5934c2))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.7`:

* Remove requirement that ip or host be set, since the default is 127.0.0.1 ([`c5f449484`](https://github.com/rabbitmq/rabbitmq-server/commit/c5f449484fabf57e9ed9d7b0fa3564eadbb18457))
* Add translation to support .host and .ip setting syslog.dest_host ([`322389001`](https://github.com/rabbitmq/rabbitmq-server/commit/322389001a748c6dd02c468dfadff499374fbcbc))
* Add support for syslog server hostname ([`83b9ce177`](https://github.com/rabbitmq/rabbitmq-server/commit/83b9ce177be5cb729fd38f42f4ae719e0fba7ec5))
* Max number of atoms hasn't changed in 118b448631a699736f1380d7990989c7e61f94ff, back out my changes ([`da7d6e4df`](https://github.com/rabbitmq/rabbitmq-server/commit/da7d6e4dfc2d69e140d296b57ddcbe4f4c38b9e2))
* Correct resource limit defaults: Erlang distribution buffer size and others ([`b8d5ca8a8`](https://github.com/rabbitmq/rabbitmq-server/commit/b8d5ca8a8a014b508ea7573ac06c9918e1042947))
* Cosmetics ([`e1c9dce47`](https://github.com/rabbitmq/rabbitmq-server/commit/e1c9dce472da633c8f389889a6991d6fa7fb9376))
* Prepare bindings table in a separate recover function. ([`fff18f938`](https://github.com/rabbitmq/rabbitmq-server/commit/fff18f9389df7681dc8c6c5215a5f3c765eff556))
* Compile from scratch ([`bdd5120ac`](https://github.com/rabbitmq/rabbitmq-server/commit/bdd5120ac1849476a0367820cc593057b5d057fd))
* Cancel synchronisation when memory alarm is triggered ([`871dfc71e`](https://github.com/rabbitmq/rabbitmq-server/commit/871dfc71ecd10601c651864da7f8aecd6cd3d06e))
* Ninja fix: correct a type spec typo ([`ea6a1f1b0`](https://github.com/rabbitmq/rabbitmq-server/commit/ea6a1f1b0151c394dc02174afbba03b3048344e9))
* rabbitmqctl.8: Wrap a long line ([`d6f7ff024`](https://github.com/rabbitmq/rabbitmq-server/commit/d6f7ff024198090db24d5ab283dd58bbd2a2a392))
* Updates based on feedback in PR #1641 ([`f280ce1f6`](https://github.com/rabbitmq/rabbitmq-server/commit/f280ce1f600cf7e5bfc08b1359833dd6cafe6a9c))
* Additional info for `rabbitmqctl rename_cluster_node` man page ([`307caed32`](https://github.com/rabbitmq/rabbitmq-server/commit/307caed3249220f3e384a4a23baa9f7d738ff70b))
* Merge pull request #1643 from rabbitmq/rabbitmq-server-1642 ([`4eadacf68`](https://github.com/rabbitmq/rabbitmq-server/commit/4eadacf684834b1d1924e90c565b2c894869767c))
* This test requires code_server_cache to be started ([`afae8da05`](https://github.com/rabbitmq/rabbitmq-server/commit/afae8da05327095db123483f06d6e22324547ab2))
* Add code_server cache to prevent code:get_object_code abuse ([`5ce676481`](https://github.com/rabbitmq/rabbitmq-server/commit/5ce67648197d3ca959ffd897ed22aee9e3930532))
* Log which module in the chain successfully authenticated the user ([`6cd67d1d2`](https://github.com/rabbitmq/rabbitmq-server/commit/6cd67d1d2a9d7760d83c591331b51a5bc7299492))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`796eb9b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/796eb9b716d63005cfef611c571bb20e82c6b053))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`5800b08`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5800b08737ba009f9e59b2a51d6f77f5d87b53d7))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.6`:

* Compile Erlang/OTP 21 ([`a5dff25`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/a5dff25e49f8dfffdba9d3be8588b4d750120c4e))
* Update rabbitmq-components.mk ([`47fc86a`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/47fc86a0d104e761a9f9ad0402a1572d48b640c9))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.7`:

* Fix formatting ([`d3e1d83`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d3e1d83895b103e58a3925458c5dd907877c0bca))
* Doc edits ([`c275349`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c275349fd557cdc28a0525e3ffe585134c6cf4b1))
* Documentation improvements ([`427afe0`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/427afe0ae5e60d4b4d3e505864915e9415aa0836))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.7`:

* More README edits ([`594f668`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/594f6689ec4118f802e5c68454730e0300106457))
* Wording and README edits ([`efd9599`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/efd9599ba9bfdffce012a6ad104a7c04c8cf9b1c))
* * Updated Readme. ([`824cda8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/824cda8f7008aabfa6a9683c7d76e39ccc7eb34b))
* * Added standard logging. * Changed user checked response for correct tags placement. ([`e91ac2e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e91ac2e155c24f920c565b0829ffaac2ed4e2b24))
* ASP .NET Core 2.1 example ([`26a049d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/26a049d0ceae99aece43ae7e7972b42311bdc21a))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.6`:

* Allow auth_ldap.dn_lookup_bind to be set to anon in rabbitmq.conf, closes #94 ([`ef30e80`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ef30e80944813120656fd749ed2039382f81c8e8))
* Update rabbitmq-components.mk ([`e955a58`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e955a58fc4bd8273409e7c3d894d785b156ee942))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`15db7c2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/15db7c210163754b76b143e40394ca924a7e7328))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`4557b7e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/4557b7e600c4851721b2659acd5c75a77261154b))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`ed0b922`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/ed0b922b9973f43e5cde2027393191ec4986566f))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.7`:

* avoid multiple creation of upstream queue name when defining upstream exchange name. Use that already held in the link state. ([`bc7bd23`](https://github.com/rabbitmq/rabbitmq-federation/commit/bc7bd23d97ff22982dbc34bed3e926f1825de33d))
* acquire upstream & downstream connection names once per exchange or queue link initialization ([`b250c08`](https://github.com/rabbitmq/rabbitmq-federation/commit/b250c089f546e93b6a916d1c87e12fbc4d565fe0))
* make federation util name/1 helper for resource translation more explicit (it translates both exchange and queue resources, from both links) ([`950009b`](https://github.com/rabbitmq/rabbitmq-federation/commit/950009bc67148729c1e6b335dcc6d296088abb2b))
* fix exchange link child-spec release handling module ([`4ce1a1e`](https://github.com/rabbitmq/rabbitmq-federation/commit/4ce1a1ef576198fb8e3a59fe689c19d59f3fc3aa))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`65dad81`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/65dad81f3953145b11ad3365acbd33b8e0acb31b))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.7`:

* Don't await a logger process that won't ever be started on OTP 21 ([`63586ac`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/63586ac321a4347399a56b76af6a1e5b94e3177d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`79c7baf`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/79c7bafefe46639ff25f939ea8ab64b073b3fe80))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`4940512`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/4940512e4a3a2d8865e6f5e55bcb02b432e9cd6f))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`05cd0ee`](https://github.com/rabbitmq/rabbitmq-sharding/commit/05cd0eef1319ea4707632388d75b5defb40738ec))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`7768f2f`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7768f2fce8e21ea2e7c96fc42a0d19f3dde83fca))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.7`:

* Add rabbit_stomp_connection_info module ([`a1ea5d9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a1ea5d90786fc459ff4f3424844b49853446dc84))
* Python test suite: compatibility with Python 3.5+ ([`93b0677`](https://github.com/rabbitmq/rabbitmq-stomp/commit/93b06771123b64bfcf26cd184054086f246439e9))
* Don't await a logger process that won't ever be started on OTP 21 ([`b6e1c19`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b6e1c193e7831bd0b83fdb2388a4a58e722dd328))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.6`:

* Compile on OTP 21 from scratch ([`1953aae`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1953aaeb127b614390045b14ab00b55890f31279))
* Update rabbitmq-components.mk ([`4d8d9ab`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d8d9ab3c8caaa6b37e7ae1eeec774523e5cb36a))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.7`:

* Extra debug logging for HTTP[S] listeners ([`200db58`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/200db5838dab7870d4067c49366647033019bdb4))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.7`:

* Remove duplicates from proplists in one more case ([`14cf61e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/14cf61ec7c71077e2a6e2faa62844018157a31c6))
* Avoid duplicate keys in rabbit_mgmt_format:strip_pids/1 ([`8c4d529`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8c4d529ce0d368cbcfea20be3f13029fc1eabd48))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.7`:

* Expose more Cowboy listener options in Cuttlefish schema ([`4616881c`](https://github.com/rabbitmq/rabbitmq-management/commit/4616881cee703f6f6227efbbb469c52461717f8f))
* Expose more Cowboy listener options in Cuttlefish schema ([`83acc51e`](https://github.com/rabbitmq/rabbitmq-management/commit/83acc51e79b6f367cff3b5e9a6b422a1834c7ab9))
* Expose more Cowboy listeners in Cuttlefish schema (WIP) ([`53c42f32`](https://github.com/rabbitmq/rabbitmq-management/commit/53c42f32e2ea115a1183db3feaa6a5c0c2d92672))
* Expose Cowboy listeners in Cuttlefish schema (WIP) ([`8c67b4ea`](https://github.com/rabbitmq/rabbitmq-management/commit/8c67b4ea81846c3d472bcaac46433e5fe9222dcd))
* Fix typo in www/js/global.js ([`5e4b6138`](https://github.com/rabbitmq/rabbitmq-management/commit/5e4b6138be2667577b5dfae9fa473f1c3d6e8374))
* Merge pull request #595 from rabbitmq/rabbitmq-management-593 ([`0abf417e`](https://github.com/rabbitmq/rabbitmq-management/commit/0abf417e0f74a17500e11b9579c42711f5d9b995))
* Bumping vhost start timeout ([`57ce4faf`](https://github.com/rabbitmq/rabbitmq-management/commit/57ce4faf99cd65eb190738df23ed1ba37e7f6537))
* Naming ([`41b2017b`](https://github.com/rabbitmq/rabbitmq-management/commit/41b2017b09facb09eddf7fd2e9de47684b0f1f19))
* Return result from waiting for vhost to start in put_vhost function. ([`53090555`](https://github.com/rabbitmq/rabbitmq-management/commit/5309055503161f6dbf6018f64d371147dd3207e1))
* Await for virtual host to fully initialise on all nodes when it is added ([`9726a56b`](https://github.com/rabbitmq/rabbitmq-management/commit/9726a56b620285f2108d3bf88bdff8e1f1297ab3))
* Merge pull request #590 from rabbitmq/scroll-to-top-after-navigate ([`15abb691`](https://github.com/rabbitmq/rabbitmq-management/commit/15abb6912cd4c0549b9bc6a3793d2fec720bb9a5))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`66b706a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/66b706ae5ff486594d6c0a48aad106bc98810a59))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`ecbad89`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/ecbad8929983043fd4fe16f280d06bcdb8c4e300))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.6`:

* Remove the 'id' info that cannot be serialised by jsx ([`d5a436d`](https://github.com/rabbitmq/rabbitmq-top/commit/d5a436d220c4d0fcf3de04eb3f9f952f35d7e819))
* Update rabbitmq-components.mk ([`128e73c`](https://github.com/rabbitmq/rabbitmq-top/commit/128e73c26feb18007fd8abd81093db9252a846b8))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.7`:

* Filter out option username and password ([`ed8639f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ed8639fe7904f6c8e32b45e8a6dcb8f09423cf6c))
* Naming ([`5befef7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5befef7ad516eda88685e2a4402d26a78a189762))
* /n/ => /nodes/ in API endpoint list ([`44fe367`](https://github.com/rabbitmq/rabbitmq-tracing/commit/44fe36705d48033117acd87d1692abf58c9df0a2))
* /n/ => /node/ in routes ([`66c30ff`](https://github.com/rabbitmq/rabbitmq-tracing/commit/66c30ff272e1b58ec269c7b191fa48774783da03))
* Document prefix HTTP api calls with node with '/n/' to distinguish from the others ([`42dc870`](https://github.com/rabbitmq/rabbitmq-tracing/commit/42dc870cecda5ddb74bf34ae6c1af3319428ff20))
* Provide consumer username and password in HTTP api ([`1f01029`](https://github.com/rabbitmq/rabbitmq-tracing/commit/1f01029b1f92feef28938bc180d61d5c3a1db5f8))
* Prefix HTTP api calls with node with '/n/' to distinguish from the others ([`53953d7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/53953d7117f0952b74f7426b2b5187cb2ef75f4b))
* Include node in HTTP API and UI ([`ec82201`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ec8220133ae971fafa8360d8fadc4b6b2050072e))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`f46ac7b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f46ac7be1a79040bf1d3e176020106f8ba968fbb))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`5aa33ee`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5aa33ee06773e8d2f465043f39a1a7e24f93ebd3))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.6`:

* Use rabbit_ws_handler as a regular module, not a parameterized one ([`44916ef`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/44916ef72851ffc536a04d2454eff2b64c1517b8))
* Update rabbitmq-components.mk ([`6eba226`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/6eba226d4605bd4c41f49418821001d65e8aea19))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`066a03b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/066a03b79c1cd6734c9ed987260472e90b7ea42d))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`8dc3132`](https://github.com/rabbitmq/rabbitmq-aws/commit/8dc31327641c688701138d51b3f8a3833ec524da))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`c0e4325`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/c0e4325e96ebb75c1a5fb391088e73e199a883cc))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`86be785`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/86be7852c5c648c39ec326f1a15a1c3eb775a39a))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.7`:

* Ditto ([`358fe32`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/358fe32737205f90f158cfdbd6abf254809e56bf))
* Example README edits ([`3cbe028`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3cbe028181b54888823304baf9c8c61bd917546c))
* More comments and links in the stateful sets example ([`cc61755`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/cc61755a1f1941c67a16efa150f42d0bad361193))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.6`:

* Make it possible to use NIC for service name calculation when svc_addr_auto is set to true ([`03a52b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/03a52b7c0224fdcefc127f6a0283aa821a643571))
* Update rabbitmq-components.mk ([`b2176aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b2176aab7a300649b50c926dce6d9f5c78a32e2d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.7`:

* Be explicit about supported etcd versions ([`c122ac9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c122ac9f6365d0cbe16f0a9b6b083315eeac0162))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.7`:

* Add package changelog entries for 3.7.8-rc.2 ([`2a62c4c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2a62c4c0e18e25fdcc223ab517edc860464fb4b3))
* Add package changelog entries for 3.7.8-rc.1 ([`9d787d8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9d787d8b6eb71a559284f89d2e1b23fecf9808b4))
* debian/control: Remove package revision from version requirement ([`cfbdabf`](https://github.com/rabbitmq/rabbitmq-server-release/commit/cfbdabf073a0ce865b658fdb059963c553ef9b14))
