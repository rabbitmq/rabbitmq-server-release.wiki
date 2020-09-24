# Changes since RabbitMQ 3.8.8

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.8`:

* codegen.py: Use MPL 2.0 for the generated file as well ([`53a1c9f`](https://github.com/rabbitmq/rabbitmq-common/commit/53a1c9f3cb56b03fbbb3da51f8b01f6970011815))
* Makefile: Use license naming expected by Hex.pm ([`a045176`](https://github.com/rabbitmq/rabbitmq-common/commit/a045176c9c24d9c7a7922bfb3020243ac4c1677e))
* Fix whitespace changes between master and v3.8.x ([`d0f969a`](https://github.com/rabbitmq/rabbitmq-common/commit/d0f969acde3f96f03969f4aa4b1f1dfc357b9ed9))
* rabbit_registry_class: Fix copyright year ([`c37c22b`](https://github.com/rabbitmq/rabbitmq-common/commit/c37c22b0af60fd2005b4e6c32227b3ad25c2342a))
* GitHub Actions: Pass FAIL_FAST=1 and SKIP_AS_ERROR=1 to `make ct` ([`d3fd902`](https://github.com/rabbitmq/rabbitmq-common/commit/d3fd902db9fd183b4dd3565974cef1f2c5e59f0b))
* rabbitmq-components.mk: Improve top-level DEPS_DIR detection for rabbit_prelaunch ([`704ae54`](https://github.com/rabbitmq/rabbitmq-common/commit/704ae5452b1736a1317584048dab649b1d8b9adb))
* rabbitmq-build.mk: Don't add rabbitmq_cli to compiler path in amqp_client ([`87ba4ef`](https://github.com/rabbitmq/rabbitmq-common/commit/87ba4efaa7f37c406ab5aefadbd9dc78e4edc4ff))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.8`:

* Make maintenance mode tests that involve QQs conditional ([`1068e3eda`](https://github.com/rabbitmq/rabbitmq-server/commit/1068e3eda4bc43168c4053dd60be9ddafcf584c1))
* Erlang 21.3 is no longer supported, drop the CI badge ([`c6d8abfaa`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d8abfaad3a87f00219e22776f7dd0bc76f9d6e))
* Update rabbitmq-components.mk ([`3698d29c6`](https://github.com/rabbitmq/rabbitmq-server/commit/3698d29c6bd7287b90c6e748312b83bac867d77b))
* Merge pull request #2450 from rabbitmq/aten-poll-interval ([`1d736f32c`](https://github.com/rabbitmq/rabbitmq-server/commit/1d736f32cb2f01b49d8cb079bbdec4553e374297))
* Merge pull request #2449 from rabbitmq/lrb-revert-unintentional-assertion ([`8390ef4e9`](https://github.com/rabbitmq/rabbitmq-server/commit/8390ef4e9d3eb568d44fab33ff11d4ae16d2b5bb))
* More debug logging for runtime parameter updates ([`d08662273`](https://github.com/rabbitmq/rabbitmq-server/commit/d0866227338e960d394d8f8f13c88ed3003e092b))
* Merge pull request #2443 from rabbitmq/mk-new-ra-wal-settings-in-conf-schema ([`f7a6da67b`](https://github.com/rabbitmq/rabbitmq-server/commit/f7a6da67bf4c1b683c024279b1d2b57d05289889))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`7ac2ca8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7ac2ca8dbb041e3509bdd903c68876d1da72f02b))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`65ca83f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/65ca83fc9aa0d371a4a6949716392a284207d71e))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`4a08b4b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4a08b4bf8fdafefb051ec7e05f2ea76884e800cc))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`bba8021`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/bba80213076e539d3a8b27e2651b9b2302703e37))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`25fab4f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/25fab4fee4004e3432e083ce772df0289dde0aaa))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`067990f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/067990ff76ee7702f4c0363ad667e9a25a89716f))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`0950328`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/0950328cc204a26aee7f70307123d61d23224214))
* Merge pull request #53 from Robert-Gustafsson/only_extra_scopes_source ([`949745a`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/949745a8c28f0f402e87212c0529e445ea067c51))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`8d28384`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8d2838425fca1c9d6bdd7e23825055f14bdc4bd3))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b4b2e91`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b4b2e919d0be412d033c0774d4d329237d453e1f))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`cebe849`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/cebe849935e9f381cb4e9457686afcd8760cd626))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.8`:

* exchange_SUITE: Fix format string ([`01b977b`](https://github.com/rabbitmq/rabbitmq-federation/commit/01b977b899024a21abc4054eb7c11d0ddc3aa938))
* Update rabbitmq-components.mk ([`dd24477`](https://github.com/rabbitmq/rabbitmq-federation/commit/dd244776efed0719dc7d865ac7397a6425b2f6fd))
* Merge pull request #115 from rabbitmq/rabbitmq-federation-114 ([`4118a03`](https://github.com/rabbitmq/rabbitmq-federation/commit/4118a03ccbed0dbc0fc2ffd16319959d67caaebd))
* Merge pull request #117 from rabbitmq/lrb-restore-timer-rabbitmq-federation-113 ([`3b8c598`](https://github.com/rabbitmq/rabbitmq-federation/commit/3b8c598599741a61753b37ddf2bf9b348b35daff))
* Merge pull request #113 from rabbitmq/mk-flexible-cycle-detection-node-identifier ([`3545edc`](https://github.com/rabbitmq/rabbitmq-federation/commit/3545edcc268f4962506cd077d01f32152937d6a0))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`fdf8de5`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fdf8de5636c4f63c0707d4345d9b07a3879221bb))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`acf82ad`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/acf82ad5fc5300889a06fb61a185f6345877aa34))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`fb38b5a`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/fb38b5aecaa5c85a6fd40eae7f8b1d56c2d154d4))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`7e6cd16`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7e6cd1616def8604c7d0350eedbdc30dffd69d06))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`dc1cd9f`](https://github.com/rabbitmq/rabbitmq-sharding/commit/dc1cd9fd3b74a3c439d73d3f191bfaf6334fdd62))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`53770b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/53770b7d73fce76e50b15ed7f5fb2333e981cc81))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`5399e19`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5399e1917e64877640d412f8785524d5b846de68))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`6645a17`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/6645a17a21edc3cca84a57bc89f23713d23c93bd))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`444437d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/444437d1c68e7ea00b17f7f805cd88519da92891))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b59583a`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b59583aac4921c94bc0bc6c2e5491f70fb8cef69))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.8`:

* Merge pull request #848 from rabbitmq/rabbitmq-management-839 ([`d387334d`](https://github.com/rabbitmq/rabbitmq-management/commit/d387334d73b14ec556a5d2da1d988144bc8c3bb5))
* Update rabbitmq-components.mk ([`05867467`](https://github.com/rabbitmq/rabbitmq-management/commit/058674670bafc71646aca479079b868edcb41419))
* Merge pull request #841 from coderanger/patch-1 ([`d45f241f`](https://github.com/rabbitmq/rabbitmq-management/commit/d45f241f372b310fc4a27c526e62461d5f0cfdb6))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`bba8236`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/bba82369f0b578ebe6c94b2f85f6822003e1cdcc))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b0de4dd`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b0de4ddfcdef17b0fc48ddc40097174e6468c07f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`1a8d29a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/1a8d29a6191661e2243bb4ff95ae9a30faaeeef0))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`f5f7b88`](https://github.com/rabbitmq/rabbitmq-top/commit/f5f7b88ef8acd9d9a64974abe022dc4df4ad2e45))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`9f739cf`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9f739cf95c5ec55171679be65f079d081d53915f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`abdcebc`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/abdcebcd749f97232444fc261067cec1d60b6cbc))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`8698f1f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8698f1ffb75eaf970b4ec66a1ef96d4790ed41b6))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`47a985f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/47a985fa6b649c637750943d8fa51834298cddd5))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`636f8a8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/636f8a81b0088e591f7f9fc0ac0b9b63185e4523))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`e6e5f1d`](https://github.com/rabbitmq/rabbitmq-aws/commit/e6e5f1df17739e55324c8ba56e72d36a9ef75ce0))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`12697e9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/12697e9d7681dc59837256e301c1e6e66adb4314))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`60081f9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/60081f9970d053cdd519f478e8bf869b9fc6f473))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`9b2c3a4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/9b2c3a44aba2b6ece1731e435a4afd7ed4391045))
* Merge pull request #70 from rabbitmq/rabbitmq-peer-discovery_co_353 ([`903a264`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/903a2646ba037bc94c4ceaedd75e5e6db0d9f513))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`48b2d05`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/48b2d050815fed8ec12a317f07cbbf8681646ea7))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`de06284`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/de06284d60b63083bb0ab3ae46c3cf6971daa145))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.8`:

* Add package changelog entries for 3.8.9 ([`5cf3d07`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5cf3d076ee7939161de93123a09ccd1237895217))
* Update rabbitmq-components.mk ([`a1130bd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a1130bd759427e17c0d0f282e9faf526bb0722fc))

# Changes since RabbitMQ 3.8.8

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.8`:

* codegen.py: Use MPL 2.0 for the generated file as well ([`53a1c9f`](https://github.com/rabbitmq/rabbitmq-common/commit/53a1c9f3cb56b03fbbb3da51f8b01f6970011815))
* Makefile: Use license naming expected by Hex.pm ([`a045176`](https://github.com/rabbitmq/rabbitmq-common/commit/a045176c9c24d9c7a7922bfb3020243ac4c1677e))
* Fix whitespace changes between master and v3.8.x ([`d0f969a`](https://github.com/rabbitmq/rabbitmq-common/commit/d0f969acde3f96f03969f4aa4b1f1dfc357b9ed9))
* rabbit_registry_class: Fix copyright year ([`c37c22b`](https://github.com/rabbitmq/rabbitmq-common/commit/c37c22b0af60fd2005b4e6c32227b3ad25c2342a))
* GitHub Actions: Pass FAIL_FAST=1 and SKIP_AS_ERROR=1 to `make ct` ([`d3fd902`](https://github.com/rabbitmq/rabbitmq-common/commit/d3fd902db9fd183b4dd3565974cef1f2c5e59f0b))
* rabbitmq-components.mk: Improve top-level DEPS_DIR detection for rabbit_prelaunch ([`704ae54`](https://github.com/rabbitmq/rabbitmq-common/commit/704ae5452b1736a1317584048dab649b1d8b9adb))
* rabbitmq-build.mk: Don't add rabbitmq_cli to compiler path in amqp_client ([`87ba4ef`](https://github.com/rabbitmq/rabbitmq-common/commit/87ba4efaa7f37c406ab5aefadbd9dc78e4edc4ff))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.8`:

* Make maintenance mode tests that involve QQs conditional ([`1068e3eda`](https://github.com/rabbitmq/rabbitmq-server/commit/1068e3eda4bc43168c4053dd60be9ddafcf584c1))
* Erlang 21.3 is no longer supported, drop the CI badge ([`c6d8abfaa`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d8abfaad3a87f00219e22776f7dd0bc76f9d6e))
* Update rabbitmq-components.mk ([`3698d29c6`](https://github.com/rabbitmq/rabbitmq-server/commit/3698d29c6bd7287b90c6e748312b83bac867d77b))
* Merge pull request #2450 from rabbitmq/aten-poll-interval ([`1d736f32c`](https://github.com/rabbitmq/rabbitmq-server/commit/1d736f32cb2f01b49d8cb079bbdec4553e374297))
* Merge pull request #2449 from rabbitmq/lrb-revert-unintentional-assertion ([`8390ef4e9`](https://github.com/rabbitmq/rabbitmq-server/commit/8390ef4e9d3eb568d44fab33ff11d4ae16d2b5bb))
* More debug logging for runtime parameter updates ([`d08662273`](https://github.com/rabbitmq/rabbitmq-server/commit/d0866227338e960d394d8f8f13c88ed3003e092b))
* Merge pull request #2443 from rabbitmq/mk-new-ra-wal-settings-in-conf-schema ([`f7a6da67b`](https://github.com/rabbitmq/rabbitmq-server/commit/f7a6da67bf4c1b683c024279b1d2b57d05289889))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`7ac2ca8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7ac2ca8dbb041e3509bdd903c68876d1da72f02b))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`65ca83f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/65ca83fc9aa0d371a4a6949716392a284207d71e))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`4a08b4b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4a08b4bf8fdafefb051ec7e05f2ea76884e800cc))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`bba8021`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/bba80213076e539d3a8b27e2651b9b2302703e37))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`25fab4f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/25fab4fee4004e3432e083ce772df0289dde0aaa))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`067990f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/067990ff76ee7702f4c0363ad667e9a25a89716f))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`0950328`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/0950328cc204a26aee7f70307123d61d23224214))
* Merge pull request #53 from Robert-Gustafsson/only_extra_scopes_source ([`949745a`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/949745a8c28f0f402e87212c0529e445ea067c51))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`8d28384`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8d2838425fca1c9d6bdd7e23825055f14bdc4bd3))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b4b2e91`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b4b2e919d0be412d033c0774d4d329237d453e1f))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`cebe849`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/cebe849935e9f381cb4e9457686afcd8760cd626))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.8`:

* exchange_SUITE: Fix format string ([`01b977b`](https://github.com/rabbitmq/rabbitmq-federation/commit/01b977b899024a21abc4054eb7c11d0ddc3aa938))
* Update rabbitmq-components.mk ([`dd24477`](https://github.com/rabbitmq/rabbitmq-federation/commit/dd244776efed0719dc7d865ac7397a6425b2f6fd))
* Merge pull request #115 from rabbitmq/rabbitmq-federation-114 ([`4118a03`](https://github.com/rabbitmq/rabbitmq-federation/commit/4118a03ccbed0dbc0fc2ffd16319959d67caaebd))
* Merge pull request #117 from rabbitmq/lrb-restore-timer-rabbitmq-federation-113 ([`3b8c598`](https://github.com/rabbitmq/rabbitmq-federation/commit/3b8c598599741a61753b37ddf2bf9b348b35daff))
* Merge pull request #113 from rabbitmq/mk-flexible-cycle-detection-node-identifier ([`3545edc`](https://github.com/rabbitmq/rabbitmq-federation/commit/3545edcc268f4962506cd077d01f32152937d6a0))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`fdf8de5`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fdf8de5636c4f63c0707d4345d9b07a3879221bb))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`acf82ad`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/acf82ad5fc5300889a06fb61a185f6345877aa34))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`fb38b5a`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/fb38b5aecaa5c85a6fd40eae7f8b1d56c2d154d4))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`7e6cd16`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7e6cd1616def8604c7d0350eedbdc30dffd69d06))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`dc1cd9f`](https://github.com/rabbitmq/rabbitmq-sharding/commit/dc1cd9fd3b74a3c439d73d3f191bfaf6334fdd62))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`53770b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/53770b7d73fce76e50b15ed7f5fb2333e981cc81))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`5399e19`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5399e1917e64877640d412f8785524d5b846de68))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`6645a17`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/6645a17a21edc3cca84a57bc89f23713d23c93bd))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`444437d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/444437d1c68e7ea00b17f7f805cd88519da92891))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b59583a`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b59583aac4921c94bc0bc6c2e5491f70fb8cef69))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.8`:

* Merge pull request #848 from rabbitmq/rabbitmq-management-839 ([`d387334d`](https://github.com/rabbitmq/rabbitmq-management/commit/d387334d73b14ec556a5d2da1d988144bc8c3bb5))
* Update rabbitmq-components.mk ([`05867467`](https://github.com/rabbitmq/rabbitmq-management/commit/058674670bafc71646aca479079b868edcb41419))
* Merge pull request #841 from coderanger/patch-1 ([`d45f241f`](https://github.com/rabbitmq/rabbitmq-management/commit/d45f241f372b310fc4a27c526e62461d5f0cfdb6))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`bba8236`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/bba82369f0b578ebe6c94b2f85f6822003e1cdcc))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`b0de4dd`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b0de4ddfcdef17b0fc48ddc40097174e6468c07f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`1a8d29a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/1a8d29a6191661e2243bb4ff95ae9a30faaeeef0))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`f5f7b88`](https://github.com/rabbitmq/rabbitmq-top/commit/f5f7b88ef8acd9d9a64974abe022dc4df4ad2e45))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`9f739cf`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9f739cf95c5ec55171679be65f079d081d53915f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`abdcebc`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/abdcebcd749f97232444fc261067cec1d60b6cbc))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`8698f1f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8698f1ffb75eaf970b4ec66a1ef96d4790ed41b6))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`47a985f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/47a985fa6b649c637750943d8fa51834298cddd5))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`636f8a8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/636f8a81b0088e591f7f9fc0ac0b9b63185e4523))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`e6e5f1d`](https://github.com/rabbitmq/rabbitmq-aws/commit/e6e5f1df17739e55324c8ba56e72d36a9ef75ce0))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`12697e9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/12697e9d7681dc59837256e301c1e6e66adb4314))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`60081f9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/60081f9970d053cdd519f478e8bf869b9fc6f473))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`9b2c3a4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/9b2c3a44aba2b6ece1731e435a4afd7ed4391045))
* Merge pull request #70 from rabbitmq/rabbitmq-peer-discovery_co_353 ([`903a264`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/903a2646ba037bc94c4ceaedd75e5e6db0d9f513))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`48b2d05`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/48b2d050815fed8ec12a317f07cbbf8681646ea7))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.8`:

* Update rabbitmq-components.mk ([`de06284`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/de06284d60b63083bb0ab3ae46c3cf6971daa145))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.8`:

* Add package changelog entries for 3.8.9 ([`5cf3d07`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5cf3d076ee7939161de93123a09ccd1237895217))
* Update rabbitmq-components.mk ([`a1130bd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a1130bd759427e17c0d0f282e9faf526bb0722fc))
