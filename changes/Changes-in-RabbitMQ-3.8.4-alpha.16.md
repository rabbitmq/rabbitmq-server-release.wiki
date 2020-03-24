# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3`:

* Default TAR to tar, use gtar on FreeBSD & Darwin ([`0583bfd`](https://github.com/rabbitmq/rabbitmq-common/commit/0583bfd12b64f136dcdee9f898d9aa71195355b3))
* rabbitmq-tools.mk: Exclude nodes' `mnesia` directory form archive ([`7e3d1e4`](https://github.com/rabbitmq/rabbitmq-common/commit/7e3d1e41aed096bdf04293cffbf9a179ebb86418))
* rabbitmq-tools.mk: Add compress-ct-logs target ([`82f8d66`](https://github.com/rabbitmq/rabbitmq-common/commit/82f8d6623674e009cb166bb0a40e07f434ddb946))
* rabbitmq-run.mk: Build RabbitMQ once when using start-{brokers,cluster} ([`d24640d`](https://github.com/rabbitmq/rabbitmq-common/commit/d24640d349c49c8ece7eb9a4364de9452c045d1d))
* rabbitmq-run.mk: Use := instead of ?= in target-specific var. assignment ([`d874c90`](https://github.com/rabbitmq/rabbitmq-common/commit/d874c9063bc6c95235cd766cd7c4dcd9dd9a3f3b))
* rabbitmq-run.mk: Re-use $(comma) from Erlang.mk ([`d545198`](https://github.com/rabbitmq/rabbitmq-common/commit/d54519841364f5fa9fc480c2c069191841760593))
* rabbitmq-build.mk: Don't add Elixir lib dir to `$ERL_LIBS` ([`99e5008`](https://github.com/rabbitmq/rabbitmq-common/commit/99e5008d199729d58d2d394f29807179af0052f2))
* Add MQTT and STOMP port calc to start-cluster ([`11bbda1`](https://github.com/rabbitmq/rabbitmq-common/commit/11bbda145e63989bf78323f72105850572b1ca83))
* (c) updates for 2020 ([`a7b2465`](https://github.com/rabbitmq/rabbitmq-common/commit/a7b246598c29e122157051e95dfe803ddc89a814))
* rabbit_nodes_common:make/1: support node parts that are not strings ([`a00588d`](https://github.com/rabbitmq/rabbitmq-common/commit/a00588d29e75600ddc71edbe0f5c6bae9aad1cde))
* Merge pull request #363 from rabbitmq/lrb-fix-color-formatting ([`ae8237d`](https://github.com/rabbitmq/rabbitmq-common/commit/ae8237d3a5e7f920db9577fc501877d7844bc311))
* Use a better colour for all debug logs ([`fcbadfb`](https://github.com/rabbitmq/rabbitmq-common/commit/fcbadfb54e5b9793d880550e41918887b69f7922))
* Keep test_rabbitmq_config_with_tls in sync with the default one ([`1160f9f`](https://github.com/rabbitmq/rabbitmq-common/commit/1160f9fa79f8fe24ddacab14f3c5258f4c1379f6))
* Enable colourful debug logging by default ([`7486f07`](https://github.com/rabbitmq/rabbitmq-common/commit/7486f07b06b82d7e367baf19f7b1724e4683aa8d))
* Merge pull request #359 from rabbitmq/erlang-mk-query-deps ([`a392950`](https://github.com/rabbitmq/rabbitmq-common/commit/a3929507d4e9e0ce52e6fbc5b15c44ff8a0e400a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3`:

* Make the list of discovered nodes unique before using it ([`a83d700c0`](https://github.com/rabbitmq/rabbitmq-server/commit/a83d700c0a65a3896cab07184d14ac1089ea388d))
* Make sure peer discovery module is loaded before initialisation ([`7ef5eef85`](https://github.com/rabbitmq/rabbitmq-server/commit/7ef5eef850a78274632b73a79365a059effcd4e4))
* Make default peer discovery retry settings consistent ([`66204ef50`](https://github.com/rabbitmq/rabbitmq-server/commit/66204ef508396c9216d2bbc87fe99df1ed37633c))
* Retry on [some] peer discovery failures ([`30e0b84bd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e0b84bd5d9c9059fefdbb38b1dd07cf1f646bf))
* Classic config peer discovery: conditionally support registration ([`0d93ebcec`](https://github.com/rabbitmq/rabbitmq-server/commit/0d93ebceccd040e79e5b1a5be5bc2c2fbb001a58))
* rabbit_nodes: introduce make/2 for convenience ([`c1f107b00`](https://github.com/rabbitmq/rabbitmq-server/commit/c1f107b00e8c396ba6b2c21559c4373f96ed66b0))
* Integration tess for classic config peer discovery backend ([`d430525a9`](https://github.com/rabbitmq/rabbitmq-server/commit/d430525a9320df3c76b15cf0d4f1c646bcd38d19))
* Log it when schema tables were successfully synced ([`a5378aa8d`](https://github.com/rabbitmq/rabbitmq-server/commit/a5378aa8dcea5b1879af206b07dcc493fa9e17aa))
* Compiles from scratch ([`c6d2e98a1`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d2e98a195013df72d288580d7ca800f16529c3))
* Add a test case that imports definitions on boot ([`e94292c68`](https://github.com/rabbitmq/rabbitmq-server/commit/e94292c68f298a6e9fbc7ca88ad2864374c6f21a))
* Make sure definition import work pool is started before actual import boot step ([`bdf4e1602`](https://github.com/rabbitmq/rabbitmq-server/commit/bdf4e16029e22c2ccbe586a26d70a5a5037b4095))
* Merge pull request #2248 from rabbitmq/mk-concurrent-definition-import ([`72154747b`](https://github.com/rabbitmq/rabbitmq-server/commit/72154747bc078eb89854dffbbf208f97ac857c51))
* Do not export definitions of built-in exchanges ([`367a4c731`](https://github.com/rabbitmq/rabbitmq-server/commit/367a4c73148a6812078fcfd7a545be6ea34817ed))
* fix crashing queues starting up while other node is not fully running ([`364ced0e8`](https://github.com/rabbitmq/rabbitmq-server/commit/364ced0e8160ef7f2401cf8658bcd4478374eb66))
* dynamic_ha_SUITE: Increase the chance of concurrent rebalances ([`3b1bf444e`](https://github.com/rabbitmq/rabbitmq-server/commit/3b1bf444eb306202b2fbbfca2cd625e496bb0892))
* Update erlang.mk ([`b1711b732`](https://github.com/rabbitmq/rabbitmq-server/commit/b1711b732e109433e8446211f3f0bf880a55922f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.3-rc.2`:

* Travis CI: Update config from rabbitmq-common ([`41c4597`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/41c459759b9f019f95c4103e05e81b55a7da987b))
* Update erlang.mk ([`91a861f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91a861f87cfdf2add734b32c842558831c27db15))
* Update rabbitmq-components.mk ([`1e5ca41`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/1e5ca4139efd0e634e267a4f6d64732ab5392db9))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`6480fa4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6480fa4a0c6a56337c91af74c3bddd2128d411ae))
* Makefile: Include Erlang.mk plugins ([`60a533f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/60a533fc23cbacc55dd3bededfd9a25b4036e3ee))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

* Update erlang.mk ([`7dcdb1d`](https://github.com/rabbitmq/rabbitmq-federation/commit/7dcdb1d17f9c7e1ee1f8157d930d85cd046b133f))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Makefile: Improve Hex cache export ([`7186a11`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7186a1109535a3cf8fa913f839996d890d447dad))
* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))

# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3`:

* Default TAR to tar, use gtar on FreeBSD & Darwin ([`0583bfd`](https://github.com/rabbitmq/rabbitmq-common/commit/0583bfd12b64f136dcdee9f898d9aa71195355b3))
* rabbitmq-tools.mk: Exclude nodes' `mnesia` directory form archive ([`7e3d1e4`](https://github.com/rabbitmq/rabbitmq-common/commit/7e3d1e41aed096bdf04293cffbf9a179ebb86418))
* rabbitmq-tools.mk: Add compress-ct-logs target ([`82f8d66`](https://github.com/rabbitmq/rabbitmq-common/commit/82f8d6623674e009cb166bb0a40e07f434ddb946))
* rabbitmq-run.mk: Build RabbitMQ once when using start-{brokers,cluster} ([`d24640d`](https://github.com/rabbitmq/rabbitmq-common/commit/d24640d349c49c8ece7eb9a4364de9452c045d1d))
* rabbitmq-run.mk: Use := instead of ?= in target-specific var. assignment ([`d874c90`](https://github.com/rabbitmq/rabbitmq-common/commit/d874c9063bc6c95235cd766cd7c4dcd9dd9a3f3b))
* rabbitmq-run.mk: Re-use $(comma) from Erlang.mk ([`d545198`](https://github.com/rabbitmq/rabbitmq-common/commit/d54519841364f5fa9fc480c2c069191841760593))
* rabbitmq-build.mk: Don't add Elixir lib dir to `$ERL_LIBS` ([`99e5008`](https://github.com/rabbitmq/rabbitmq-common/commit/99e5008d199729d58d2d394f29807179af0052f2))
* Add MQTT and STOMP port calc to start-cluster ([`11bbda1`](https://github.com/rabbitmq/rabbitmq-common/commit/11bbda145e63989bf78323f72105850572b1ca83))
* (c) updates for 2020 ([`a7b2465`](https://github.com/rabbitmq/rabbitmq-common/commit/a7b246598c29e122157051e95dfe803ddc89a814))
* rabbit_nodes_common:make/1: support node parts that are not strings ([`a00588d`](https://github.com/rabbitmq/rabbitmq-common/commit/a00588d29e75600ddc71edbe0f5c6bae9aad1cde))
* Merge pull request #363 from rabbitmq/lrb-fix-color-formatting ([`ae8237d`](https://github.com/rabbitmq/rabbitmq-common/commit/ae8237d3a5e7f920db9577fc501877d7844bc311))
* Use a better colour for all debug logs ([`fcbadfb`](https://github.com/rabbitmq/rabbitmq-common/commit/fcbadfb54e5b9793d880550e41918887b69f7922))
* Keep test_rabbitmq_config_with_tls in sync with the default one ([`1160f9f`](https://github.com/rabbitmq/rabbitmq-common/commit/1160f9fa79f8fe24ddacab14f3c5258f4c1379f6))
* Enable colourful debug logging by default ([`7486f07`](https://github.com/rabbitmq/rabbitmq-common/commit/7486f07b06b82d7e367baf19f7b1724e4683aa8d))
* Merge pull request #359 from rabbitmq/erlang-mk-query-deps ([`a392950`](https://github.com/rabbitmq/rabbitmq-common/commit/a3929507d4e9e0ce52e6fbc5b15c44ff8a0e400a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3`:

* Make the list of discovered nodes unique before using it ([`a83d700c0`](https://github.com/rabbitmq/rabbitmq-server/commit/a83d700c0a65a3896cab07184d14ac1089ea388d))
* Make sure peer discovery module is loaded before initialisation ([`7ef5eef85`](https://github.com/rabbitmq/rabbitmq-server/commit/7ef5eef850a78274632b73a79365a059effcd4e4))
* Make default peer discovery retry settings consistent ([`66204ef50`](https://github.com/rabbitmq/rabbitmq-server/commit/66204ef508396c9216d2bbc87fe99df1ed37633c))
* Retry on [some] peer discovery failures ([`30e0b84bd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e0b84bd5d9c9059fefdbb38b1dd07cf1f646bf))
* Classic config peer discovery: conditionally support registration ([`0d93ebcec`](https://github.com/rabbitmq/rabbitmq-server/commit/0d93ebceccd040e79e5b1a5be5bc2c2fbb001a58))
* rabbit_nodes: introduce make/2 for convenience ([`c1f107b00`](https://github.com/rabbitmq/rabbitmq-server/commit/c1f107b00e8c396ba6b2c21559c4373f96ed66b0))
* Integration tess for classic config peer discovery backend ([`d430525a9`](https://github.com/rabbitmq/rabbitmq-server/commit/d430525a9320df3c76b15cf0d4f1c646bcd38d19))
* Log it when schema tables were successfully synced ([`a5378aa8d`](https://github.com/rabbitmq/rabbitmq-server/commit/a5378aa8dcea5b1879af206b07dcc493fa9e17aa))
* Compiles from scratch ([`c6d2e98a1`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d2e98a195013df72d288580d7ca800f16529c3))
* Add a test case that imports definitions on boot ([`e94292c68`](https://github.com/rabbitmq/rabbitmq-server/commit/e94292c68f298a6e9fbc7ca88ad2864374c6f21a))
* Make sure definition import work pool is started before actual import boot step ([`bdf4e1602`](https://github.com/rabbitmq/rabbitmq-server/commit/bdf4e16029e22c2ccbe586a26d70a5a5037b4095))
* Merge pull request #2248 from rabbitmq/mk-concurrent-definition-import ([`72154747b`](https://github.com/rabbitmq/rabbitmq-server/commit/72154747bc078eb89854dffbbf208f97ac857c51))
* Do not export definitions of built-in exchanges ([`367a4c731`](https://github.com/rabbitmq/rabbitmq-server/commit/367a4c73148a6812078fcfd7a545be6ea34817ed))
* fix crashing queues starting up while other node is not fully running ([`364ced0e8`](https://github.com/rabbitmq/rabbitmq-server/commit/364ced0e8160ef7f2401cf8658bcd4478374eb66))
* dynamic_ha_SUITE: Increase the chance of concurrent rebalances ([`3b1bf444e`](https://github.com/rabbitmq/rabbitmq-server/commit/3b1bf444eb306202b2fbbfca2cd625e496bb0892))
* Update erlang.mk ([`b1711b732`](https://github.com/rabbitmq/rabbitmq-server/commit/b1711b732e109433e8446211f3f0bf880a55922f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`41c4597`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/41c459759b9f019f95c4103e05e81b55a7da987b))
* Update erlang.mk ([`91a861f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91a861f87cfdf2add734b32c842558831c27db15))
* Update rabbitmq-components.mk ([`1e5ca41`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/1e5ca4139efd0e634e267a4f6d64732ab5392db9))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`6480fa4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6480fa4a0c6a56337c91af74c3bddd2128d411ae))
* Makefile: Include Erlang.mk plugins ([`60a533f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/60a533fc23cbacc55dd3bededfd9a25b4036e3ee))
* Git: Sync .gitignore from master ([`daae3c2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/daae3c21c135edf97dd650ef253e27fc9834b213))
* Update rabbitmq-components.mk ([`5966dcf`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/5966dcfd68baf27a7074a270f9d5e7de616e4ba1))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

* Update erlang.mk ([`7dcdb1d`](https://github.com/rabbitmq/rabbitmq-federation/commit/7dcdb1d17f9c7e1ee1f8157d930d85cd046b133f))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Makefile: Improve Hex cache export ([`7186a11`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7186a1109535a3cf8fa913f839996d890d447dad))
* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))
