# Changes since RabbitMQ 3.7.7-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.6`:

* rabbirmq-run.mk: Use rabbitmqctl(1) instead of erl_call(1) ([`255b39d`](https://github.com/rabbitmq/rabbitmq-common/commit/255b39d73a32da40a736ad8e76bfe71763d0c81e))
* rabbit_pbe: Mark ChaCha20-Poly1305 as unsupported ([`a94b376`](https://github.com/rabbitmq/rabbitmq-common/commit/a94b37680bd1eec2482936533ee5f479558d2ecc))
* Compile Erlang/OTP 21 ([`df1197d`](https://github.com/rabbitmq/rabbitmq-common/commit/df1197d88e90717ada7c29cbacc689cfe057aa4d))
* rabbitmq-components.mk: Update lager to 3.6.3 ([`31283a6`](https://github.com/rabbitmq/rabbitmq-common/commit/31283a67c00596af8701c65b34de3bcee62e0324))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.7-beta.2`:

* (doc) fix typo in mqtt vhost section ([`f86d82c95`](https://github.com/rabbitmq/rabbitmq-server/commit/f86d82c95f1e281689f4b5c6a639fe572802d991))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.7-beta.2`:

* Allow auth_ldap.dn_lookup_bind to be set to anon in rabbitmq.conf, closes #94 ([`ef30e80`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ef30e80944813120656fd749ed2039382f81c8e8))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.7-rc.1`:

* Wording ([`8f88c74`](https://github.com/rabbitmq/rabbitmq-federation/commit/8f88c74063b4eafd9f9fe9c79614c155783a1c3c))
* When trying to open a channel, don't expect that the connection is up and running. Protect against connection being down or closing. ([`a14dc76`](https://github.com/rabbitmq/rabbitmq-federation/commit/a14dc76520aeb0fec5446be088c8b5f4a28df520))
* Fixes the "zombie" direct connections, when using Federated Exchanges and forcibly closing the upstream connections. This happens deterministically 100% of the time. The fact that direct connections do not close, causes a process and memory leak on RabbitMQ. ([`4397e79`](https://github.com/rabbitmq/rabbitmq-federation/commit/4397e79103b6da48e842804da63d7ad235b8ef2c))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.7-rc.1`:

* Handle sendfile bodies when writing access logs ([`4610082`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/4610082f4d00dfa8cbd9f4a413d1c522296cde78))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.7-beta.2`:

* Switch management.login_session_timeout to minutes ([`2cd4a21d`](https://github.com/rabbitmq/rabbitmq-management/commit/2cd4a21d4d3087100732383b4f1f22d98aa18cd1))
* Add test to config_schema_SUITE for new management.login_session_timeout setting ([`c7662915`](https://github.com/rabbitmq/rabbitmq-management/commit/c7662915afbfdd45e89c064424f1e3b61d0aa558))
* Update main.js ([`598fc843`](https://github.com/rabbitmq/rabbitmq-management/commit/598fc843ab2281559dc735898d86decff0860939))
* Make login session expiration configurable ([`4a6d006a`](https://github.com/rabbitmq/rabbitmq-management/commit/4a6d006aac806a913bb09d573930912f95d5e38e))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.7-rc.2`:

* Remove the 'id' info that cannot be serialised by jsx ([`d5a436d`](https://github.com/rabbitmq/rabbitmq-top/commit/d5a436d220c4d0fcf3de04eb3f9f952f35d7e819))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.7-rc.2`:

* Make ./examples more discoverable ([`a2d906f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a2d906fd8e33a268e1065a9d2922f77df20d6ab3))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.7-rc.1`:

* Make it possible to use NIC for service name calculation when svc_addr_auto is set to true ([`03a52b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/03a52b7c0224fdcefc127f6a0283aa821a643571))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.7-rc.2`:

* Delete cookie if present, then copy ([`7c55487`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7c55487a3ef49c20700e43b2c4dcdb9d50a04dc7))
* Copy from "new" location of .erlang.cookie file ([`6b6e268`](https://github.com/rabbitmq/rabbitmq-server-release/commit/6b6e268f504055a8e3a8d9a61acc447f50b3c372))
* debian/control: Bump Elixir requirement to 1.6.6 ([`28e27f9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/28e27f9ccdffc3c558a2076136bd86527d43857b))
* Use sysexists exit codes in OCF agent script ([`e6fbfd3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e6fbfd30dbca079bf0ece94aea607fae00087cd8))

# Changes since RabbitMQ 3.7.6

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.6`:

* rabbirmq-run.mk: Use rabbitmqctl(1) instead of erl_call(1) ([`255b39d`](https://github.com/rabbitmq/rabbitmq-common/commit/255b39d73a32da40a736ad8e76bfe71763d0c81e))
* rabbit_pbe: Mark ChaCha20-Poly1305 as unsupported ([`a94b376`](https://github.com/rabbitmq/rabbitmq-common/commit/a94b37680bd1eec2482936533ee5f479558d2ecc))
* Compile Erlang/OTP 21 ([`df1197d`](https://github.com/rabbitmq/rabbitmq-common/commit/df1197d88e90717ada7c29cbacc689cfe057aa4d))
* rabbitmq-components.mk: Update lager to 3.6.3 ([`31283a6`](https://github.com/rabbitmq/rabbitmq-common/commit/31283a67c00596af8701c65b34de3bcee62e0324))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.6`:

* (doc) fix typo in mqtt vhost section ([`f86d82c95`](https://github.com/rabbitmq/rabbitmq-server/commit/f86d82c95f1e281689f4b5c6a639fe572802d991))
* Be more defensive about what output rabbitmqctl eval produces here ([`924819cf1`](https://github.com/rabbitmq/rabbitmq-server/commit/924819cf1a9dc46a5dfaaf18ce4036965770877d))
* Compile Erlang/OTP 21 ([`48ccd5cc5`](https://github.com/rabbitmq/rabbitmq-server/commit/48ccd5cc530777631364fb6be0a687ca9abe098a))
* Update rabbitmq-components.mk ([`f8473d5b8`](https://github.com/rabbitmq/rabbitmq-server/commit/f8473d5b83a1fc9205561f26a3e8a1d4660b9c32))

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

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`0290cdd`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/0290cdd5863caa70bcc52af8fee3fa9b81efecf3))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`bf07ac1`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/bf07ac18b03d5a167f0f97a08cabff43e127446c))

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

Commits since `v3.7.6`:

* Wording ([`8f88c74`](https://github.com/rabbitmq/rabbitmq-federation/commit/8f88c74063b4eafd9f9fe9c79614c155783a1c3c))
* When trying to open a channel, don't expect that the connection is up and running. Protect against connection being down or closing. ([`a14dc76`](https://github.com/rabbitmq/rabbitmq-federation/commit/a14dc76520aeb0fec5446be088c8b5f4a28df520))
* Fixes the "zombie" direct connections, when using Federated Exchanges and forcibly closing the upstream connections. This happens deterministically 100% of the time. The fact that direct connections do not close, causes a process and memory leak on RabbitMQ. ([`4397e79`](https://github.com/rabbitmq/rabbitmq-federation/commit/4397e79103b6da48e842804da63d7ad235b8ef2c))
* Update rabbitmq-components.mk ([`1a93480`](https://github.com/rabbitmq/rabbitmq-federation/commit/1a93480006066a67717c48caf2a896611b5cbfd7))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`65dad81`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/65dad81f3953145b11ad3365acbd33b8e0acb31b))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.6`:

* Makefile: Use our emqttc fork, at least temporarily ([`d19f75f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d19f75f61abce7b742db9d2ea7922b76f1a59a3d))
* Compile Erlang/OTP 21 ([`8f06107`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/8f06107edc1e4469ff55a92cfffa9c5839671599))
* Update rabbitmq-components.mk ([`75adfe1`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/75adfe1f76f36b05a4dbf3b2ce84d5f7800d071e))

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

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`fcde6ec`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fcde6ec90451d8aa378a3386a85819cb9d3389a1))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.6`:

* Compile on OTP 21 from scratch ([`1953aae`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1953aaeb127b614390045b14ab00b55890f31279))
* Update rabbitmq-components.mk ([`4d8d9ab`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d8d9ab3c8caaa6b37e7ae1eeec774523e5cb36a))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.6`:

* Handle sendfile bodies when writing access logs ([`4610082`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/4610082f4d00dfa8cbd9f4a413d1c522296cde78))
* Update rabbitmq-components.mk ([`b22b76a`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b22b76a99890b43ecb92a2b08f326b09d5a59e16))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.6`:

* Compile on OTP 21 from scratch ([`70bd63c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/70bd63c819991b33325f73034be408ae4242fb1b))
* Update rabbitmq-components.mk ([`a47c014`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a47c014f58dfc42cbea748f2102205c0abe168fe))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.6`:

* Switch management.login_session_timeout to minutes ([`2cd4a21d`](https://github.com/rabbitmq/rabbitmq-management/commit/2cd4a21d4d3087100732383b4f1f22d98aa18cd1))
* Add test to config_schema_SUITE for new management.login_session_timeout setting ([`c7662915`](https://github.com/rabbitmq/rabbitmq-management/commit/c7662915afbfdd45e89c064424f1e3b61d0aa558))
* Update main.js ([`598fc843`](https://github.com/rabbitmq/rabbitmq-management/commit/598fc843ab2281559dc735898d86decff0860939))
* Make login session expiration configurable ([`4a6d006a`](https://github.com/rabbitmq/rabbitmq-management/commit/4a6d006aac806a913bb09d573930912f95d5e38e))
* rabbit_mgmt_http_SUITE: Percent-encode `^` in URLs ([`a6a6bce1`](https://github.com/rabbitmq/rabbitmq-management/commit/a6a6bce1f239167c1855c2014272bf54751edada))
* Use %2F instead of %2f to percent-encode the `/` vhost ([`ee0ab6e6`](https://github.com/rabbitmq/rabbitmq-management/commit/ee0ab6e6bee5bfb3df7bad0cedb0755f3398ec5c))
* Update rabbitmq-components.mk ([`254381c3`](https://github.com/rabbitmq/rabbitmq-management/commit/254381c36430c8beca12aa9cb7c2e705134ca45c))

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

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`7d1c1ef`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7d1c1ef18eb90b7785ed9a006de880c0e3437703))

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

Commits since `v3.7.6`:

* Make ./examples more discoverable ([`a2d906f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a2d906fd8e33a268e1065a9d2922f77df20d6ab3))
* change probe period from 10s to 60s ([`31a0000`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/31a00006cf431a7e3822fce0bd5331ec64827d0c))
* Update rabbitmq-components.mk ([`bcace71`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bcace71ade2256f46f5a5669cb1f625ef702d636))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.6`:

* Make it possible to use NIC for service name calculation when svc_addr_auto is set to true ([`03a52b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/03a52b7c0224fdcefc127f6a0283aa821a643571))
* Update rabbitmq-components.mk ([`b2176aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b2176aab7a300649b50c926dce6d9f5c78a32e2d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.6`:

* Update rabbitmq-components.mk ([`1346e94`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1346e94f504c90ada0de7f4d9db5ee285bc15c09))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.6`:

* Delete cookie if present, then copy ([`7c55487`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7c55487a3ef49c20700e43b2c4dcdb9d50a04dc7))
* Copy from "new" location of .erlang.cookie file ([`6b6e268`](https://github.com/rabbitmq/rabbitmq-server-release/commit/6b6e268f504055a8e3a8d9a61acc447f50b3c372))
* debian/control: Bump Elixir requirement to 1.6.6 ([`28e27f9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/28e27f9ccdffc3c558a2076136bd86527d43857b))
* Use sysexists exit codes in OCF agent script ([`e6fbfd3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e6fbfd30dbca079bf0ece94aea607fae00087cd8))
* Add package changelog entries for 3.7.7-rc.2 ([`6fe4b3d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/6fe4b3d7a3a104930679b8f9295e8393135a8d1a))
* Add package changelog entries for 3.7.7-rc.1 ([`44138be`](https://github.com/rabbitmq/rabbitmq-server-release/commit/44138bedcc6a041f28c6050942890f79d09e72bb))
* Add package changelog entries for 3.7.7-beta.2 ([`466fa4d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/466fa4da86dee0cfb4ec4013702f7a5e25fbc78b))
* Add package changelog entries for 3.7.7-beta.1 ([`f092fee`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f092feeb141c3c0ae22ac59d128a1b74083d8cd9))
* Update rabbitmq-components.mk ([`52617cd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/52617cdb41b3f8e3e7d2585077ae2cd36d27a03e))
