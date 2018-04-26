# Changes since RabbitMQ 3.7.5-beta.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.5-beta.2`:

* Export rabbit_net:hostname/0 ([`dedb604`](https://github.com/rabbitmq/rabbitmq-common/commit/dedb604d3e394bb003e8c9faae0190c82b44c1c5))
* rabbitmq-tools.mk: New targets to print Git repoository URLs ([`3a09453`](https://github.com/rabbitmq/rabbitmq-common/commit/3a09453f50d987b65ff903a0d0848d87f72db333))
* Update erlang.mk ([`989cf2d`](https://github.com/rabbitmq/rabbitmq-common/commit/989cf2debf996e274587c8db15cebf0690365a0f))
* rabbitmq-components.mk: Update Ranch to 1.5.0 ([`bba3c06`](https://github.com/rabbitmq/rabbitmq-common/commit/bba3c06573f889820d57dedac5290c2ee161e922))
* rabbit_event: Add `gen_event:start_link/2` to `-ignore_xref()` ([`dc559da`](https://github.com/rabbitmq/rabbitmq-common/commit/dc559da7acbb88cbb142c4e6044157c010e5b35e))
* Travis CI: Ensure Elixir 1.6.0 is installed ([`43c06ec`](https://github.com/rabbitmq/rabbitmq-common/commit/43c06eceeab5a302ad383e757c361cfa34c3dfcf))
* Travis CI: Install Elixir 1.6.0 ([`d4f5bed`](https://github.com/rabbitmq/rabbitmq-common/commit/d4f5bede8015fce87877a70d1202724b8b7450a4))
* Travis CI: Test against Erlang 20.3 instead of 20.1 ([`1ce9b2c`](https://github.com/rabbitmq/rabbitmq-common/commit/1ce9b2c0705ff9c22190b5cbe015a1b2143353e2))
* Travis CI: Don't send notifications for successful builds ([`3691acf`](https://github.com/rabbitmq/rabbitmq-common/commit/3691acfe735c05a2e17b086cf2b48bb6ef743b99))
* Fix Erlang 19.3 support ([`d2ba0c4`](https://github.com/rabbitmq/rabbitmq-common/commit/d2ba0c44264d7f78ac23a868cca8ca32122badb6))
* Use ETS operations that are available in Erlang 19.3 ([`aa9057a`](https://github.com/rabbitmq/rabbitmq-common/commit/aa9057afff7b581921574a37a1bf5766a0813e47))
* Always run a full GC on rabbit_event ([`ea2a4f5`](https://github.com/rabbitmq/rabbitmq-common/commit/ea2a4f5e7de45664524892ad960cbd123a6ba646))
* Build smaller match spec conditions rather than a single big one ([`60c28ca`](https://github.com/rabbitmq/rabbitmq-common/commit/60c28ca26abd2590698b5a9f03acaa54780e2b9b))
* Delete metrics for all deleted queues in 4 ETS operations ([`887e776`](https://github.com/rabbitmq/rabbitmq-common/commit/887e7763a212017be580b25895032d7ad05dce59))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.5-beta.2`:

* Revert "Introduce a new policy: ha-promote-on-failure (always by default)" ([`77cba3b24`](https://github.com/rabbitmq/rabbitmq-server/commit/77cba3b246cbe2df1d6ff746ba1dc183015518f1))
* Do not mention gm_deaths in error message. ([`fc77a2cbb`](https://github.com/rabbitmq/rabbitmq-server/commit/fc77a2cbb49ea57a8d7aa79eb5f19a6026361302))
* Test that ha-promote-on-failure takes precedence over ha-promote-on-shutdown ([`d539677e1`](https://github.com/rabbitmq/rabbitmq-server/commit/d539677e198d0fcf3d05b6cfd80117e306690965))
* Test for ha-promote-on-failure policy key ([`64b488189`](https://github.com/rabbitmq/rabbitmq-server/commit/64b488189da35fb2d162cdd97198181ff7016fd5))
* Introduce a new policy: ha-promote-on-failure (always by default) ([`e37705bb8`](https://github.com/rabbitmq/rabbitmq-server/commit/e37705bb8d8c6fed6007d2d14cc83e9f129e8423))
* Fix a typo ([`916121882`](https://github.com/rabbitmq/rabbitmq-server/commit/916121882d423df2e60846ed62947608d551452a))
* Handle bump_reduce_memory_use non-true case ([`6bd794aa4`](https://github.com/rabbitmq/rabbitmq-server/commit/6bd794aa4e6caafa722f2878ea87864998011a45))
* Use rabbit_net:hostname ([`240f52aa3`](https://github.com/rabbitmq/rabbitmq-server/commit/240f52aa37dc0924b2a265b5ae29b133f9c860ed))
* Update erlang.mk ([`b29927ee6`](https://github.com/rabbitmq/rabbitmq-server/commit/b29927ee6e9c6462673bd18745db586674c65e35))
* Update rabbitmq-components.mk ([`ab326d0af`](https://github.com/rabbitmq/rabbitmq-server/commit/ab326d0afc60067b0c19dde19ce2bdb055910f3d))
* Cuttlefish schema: wording ([`1d908fe1e`](https://github.com/rabbitmq/rabbitmq-server/commit/1d908fe1e21333bd3c3693c5b70aff445ad88701))
* Travis CI: Update config from rabbitmq-common ([`c71da5e56`](https://github.com/rabbitmq/rabbitmq-server/commit/c71da5e56d107371ccf61b69f53c5ff7795cb012))
* rabbit_parameter_validation: support maps in proplist validator ([`f14f66f1e`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f66f1e6feefc0bff7f7d5fd40fb40d810d492))
* Run binding deletions in a Mnesia transaction ([`dfa270677`](https://github.com/rabbitmq/rabbitmq-server/commit/dfa270677f6b5191f0dc994a571728a8bf93957f))
* Delete metrics for all deleted queues in a single operation ([`eab08df1f`](https://github.com/rabbitmq/rabbitmq-server/commit/eab08df1ffd3ba21174fa688469b547649bc9db2))
* Group queue deletions on_node_down into 10 operations per transaction ([`4927aeb64`](https://github.com/rabbitmq/rabbitmq-server/commit/4927aeb648be6ced9185d62f63ce1db58308bac6))
* Add back INTERNAL_USER info to on_node_down function ([`a94faecc9`](https://github.com/rabbitmq/rabbitmq-server/commit/a94faecc98f4f40fe7a649d564b9025cbe5736b6))
* Split single Mnesia transaction that runs on_node_down ([`52dba0346`](https://github.com/rabbitmq/rabbitmq-server/commit/52dba0346cf092d9f6160ab7776487ed24df408a))
* Wait at most 5 secs for a node to reply to rabbit_node_monitor:partitions/0 ([`30a1a2f76`](https://github.com/rabbitmq/rabbitmq-server/commit/30a1a2f76bb21b598e1f3ce5e67725032cb38701))
* Do not read exchange & queue before deleting, simply delete ([`034003932`](https://github.com/rabbitmq/rabbitmq-server/commit/034003932683f8669be0c743de2a3654adac78d2))
* Delete bindings from mnesia without full table scan ([`0752ddb4d`](https://github.com/rabbitmq/rabbitmq-server/commit/0752ddb4dc5f78673605616a038057616c08cc6c))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.5-beta.2`:

* tidy up ([`91fd922`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91fd9224580d9901d18ba4655fb375e5755b6a81))
* User larger symbol type for arrays ([`e650dc8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e650dc85171bb42851e83778e62143eac926311b))
* Fix array serialization ([`143d4d1`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/143d4d15656f790c66efb3338655bbfeacfca122))
* Travis CI: Update config from rabbitmq-common ([`7f28f92`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7f28f92eaaf82774dd6a9dbd03851c18df276777))
* Update erlang.mk ([`8625e06`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/8625e06d9f12e5b1d8345537ddd73620605b669b))
* Update rabbitmq-components.mk ([`a000fd2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/a000fd27eae75a493979177d2be5c1aac2afab5e))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.5-beta.2`:

* Make compatible with amqp10_common changes ([`edcc495`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/edcc495335d52af9b84012a9d12d7a18169527c4))
* Update erlang.mk ([`3755ca9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/3755ca902a8b1751272bcd135fe21b432fed2a02))
* Update rabbitmq-components.mk ([`d3d7099`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d3d70990c7b20e4f5a740cbcafa0f737fd599fe6))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.5-beta.2`:

* Tolerate the modified outcome ([`ea03fe3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ea03fe3a9af49b57ab4622cc19cba6af0728848c))
* Travis CI: Update config from rabbitmq-common ([`161d5d1`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/161d5d12bb9e773cd6c9d2b693fa68c08f6a11fb))
* Update erlang.mk ([`fb8d2f6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fb8d2f664ccec88961f9063a8fee084c3d39e14a))
* Update rabbitmq-components.mk ([`48e86a8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/48e86a87164ba241a3b221721bc74dd8c8c97fa6))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`9dcef15`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9dcef152320c0d185fdae4af13aaea3c65743405))
* Update erlang.mk ([`58b0438`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/58b0438e8bdca98b9ab39bf30b5b4a49e0e03aef))
* Update rabbitmq-components.mk ([`8399f1f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/8399f1f9eb92b69787fc87114c1b24e56fe9f313))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`70c3670`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/70c36706a9b3ad2cf6cdcb62b756632ce4e3c8b2))
* Update erlang.mk ([`0e1d954`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0e1d954b27c77a1a4b66f3cc27c97052a1c63cf0))
* Update rabbitmq-components.mk ([`14fc346`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/14fc3469759653b0cf03b3272398378739e247e1))
* README updates ([`eec6b4a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/eec6b4ae2bd0fb313eddf27b14713f4f1119af47))
* Add auth backend PHP example ([`23765f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/23765f2aaba862cf23773d3394fd3e0fc4d9859e))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`ca9fa96`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ca9fa961d45778a454add0f5ddb4e08cf8fde75e))
* Update erlang.mk ([`fa2d65c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fa2d65cdcd3f4f81315546d70b82b4ac05c067cf))
* Update rabbitmq-components.mk ([`ac5a310`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ac5a310d66a21d9368786010dd4851a096a6ac9c))
* Log this as a warning ([`09c77c0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/09c77c030518b3ae969fcecfc76115d274b3b767))
* Extract a constant ([`d0af045`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d0af045bf8ef60c1e595192a4703fa03b4d7ef21))
* Handle gen_tcp errors here, too ([`c298abf`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c298abfa44a4687c64d1e54a943845582351155f))
* Retry LDAP operations on eldap reported connection errors ([`56f29c0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/56f29c0a9a37aeb3cd5754d3fdbaf1d017526a66))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`bcb96d3`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/bcb96d3244236d4be5d8957e2b0bcd0c19c7bcef))
* Update erlang.mk ([`3dd7f69`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3dd7f69894ac78590bb30d9388541563237758b2))
* Update rabbitmq-components.mk ([`f273db5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/f273db5e781e6ef91438aa9dbceef67451d26f4a))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`3c59025`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3c59025edce7156442a3e83a1661702d56263aa2))
* Update erlang.mk ([`bcd6f24`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bcd6f244aceae488ccae748fff16df2e6f9a3117))
* Update rabbitmq-components.mk ([`b7fb49d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b7fb49d2a90e78290055d42d886b5eb8f3d193f2))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`b12fcc9`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b12fcc9e39d61f3e11fac6cb43df2a4e58266a8f))
* Update erlang.mk ([`23aa205`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/23aa205c5bc431f73c0c0c769f40710b6a8e5947))
* Update rabbitmq-components.mk ([`0ae49ed`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/0ae49ed3ae794b65fa05a5e79e45f521f51ca1e7))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.5-beta.2`:

* Update erlang.mk ([`e98555a`](https://github.com/rabbitmq/rabbitmq-federation/commit/e98555a21a1d33a990f47d076fc73d0cbb0d8389))
* Update rabbitmq-components.mk ([`91b2966`](https://github.com/rabbitmq/rabbitmq-federation/commit/91b2966950581e490aeda80a75f866e8fb2ecbf3))
* Travis CI: Update config from rabbitmq-common ([`55c6cdc`](https://github.com/rabbitmq/rabbitmq-federation/commit/55c6cdc77d1092c4fae502692a4f9668627d749d))
* Be more defensive when operating on proplists ([`27a9cf9`](https://github.com/rabbitmq/rabbitmq-federation/commit/27a9cf90c835b0528f8918605a1ff9010d78a829))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`989c820`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/989c820f290774c3ce5285cbd532cd525ba9f2c3))
* Update erlang.mk ([`1ccc56a`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1ccc56aff99dd4f5294a51d05aa2cba37e0b5ef6))
* Update rabbitmq-components.mk ([`818ff1d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/818ff1dfd2a510c825eb1d3d89561e1c2a72c0f7))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update patch for automatic `.travis.yml` update ([`ca25044`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ca25044d2eb27d0def20c34be5c676e753679621))
* Travis CI: Update config from rabbitmq-common ([`bb771a8`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/bb771a869ffc41e5ea5d29e77c44f9448faa7dcd))
* Update erlang.mk ([`ac85164`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ac85164aa1e00778dfd63cdc2812da80c6a29239))
* Update rabbitmq-components.mk ([`7a46d3b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7a46d3b7b4967c086e0f94b00f81e9e683f9d4e4))
* Makefile: Do not hard-code the supposed name of GNU Make's executable ([`83444c1`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/83444c139d98187fcdbc5a2fd371ddd84f73d4ed))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`5e5f21f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5e5f21fcdbb9aab900163d0b92f2602229c45a94))
* Update erlang.mk ([`47bc275`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/47bc275c9187aac3e9a7b6cb3a476bbd3687ddfc))
* Update rabbitmq-components.mk ([`055d66c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/055d66cf55b8888d5f06a40bcaba8c0286cf119d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`7a54cc3`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7a54cc39e8c9184f10d477ef9f79c58e9759a991))
* Update erlang.mk ([`ff9a077`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/ff9a077d61b77e5ce0679bf8054d31368b6bd6fe))
* Update rabbitmq-components.mk ([`81102d4`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/81102d431bc3b1e8d621d639bacdc8c28d8d2abe))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`b336d35`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b336d35f58fff69e3c046dfcd97839cf36435e53))
* Update erlang.mk ([`5b336ee`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5b336ee15b4a9cb2943527a593bc31a3f3edea81))
* Update rabbitmq-components.mk ([`1af815a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1af815ab77bc6f7660ee66e2828ff6e1a104fe72))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`9f73bfd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9f73bfdd165b582a494f15c221b1abc84480b629))
* Update erlang.mk ([`d36a6fd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d36a6fd25bed53124363d0ce9b29d9c425675a27))
* Update rabbitmq-components.mk ([`0d675f0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/0d675f0bf4970d055cfb1bd72d7fce9e4cb5a413))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`e41bbff`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e41bbff3817e7a010482a9d875acf8c5da841397))
* Update erlang.mk ([`85699aa`](https://github.com/rabbitmq/rabbitmq-stomp/commit/85699aa2884b94b44ad0e0b871bd7e5a4ef556e7))
* Update rabbitmq-components.mk ([`f599ea9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f599ea9d75ec9d2afb31b223316aaa5999d439ad))
* Python 3 compatbility: cosmetic drive-by changes ([`2adff28`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2adff2827b3e89fe88b49036e678394b11c511bb))
* Ditto ([`1227c5f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/1227c5f632752ee9767348354cb0e54e49fcb1ff))
* Python 3 compatibility ([`95848da`](https://github.com/rabbitmq/rabbitmq-stomp/commit/95848dad2fec0f7b03ce1296e24aa10856e22681))
* Add a missing parenthesis ([`aed9806`](https://github.com/rabbitmq/rabbitmq-stomp/commit/aed98064a5322da74914086359cd2be1fd98e402))
* Python 3 compatibility ([`d78eeec`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d78eeeca0353b6d5a6ef9baf88de4e76d676b3cc))
* Use Pika 0.11.x ([`04c9841`](https://github.com/rabbitmq/rabbitmq-stomp/commit/04c98413fa34ce33c96bc8313745c7113e8d4d28))
* One more test ([`3102416`](https://github.com/rabbitmq/rabbitmq-stomp/commit/31024167469dbd6592fe3b9d74b1538c7cf7569d))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`ad3f11d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ad3f11d3a21ed9333c03c8b51092514fa0e53355))
* Update erlang.mk ([`f6d4416`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f6d4416c1bc68d8b0441dc16525adbd178c97d0f))
* Update rabbitmq-components.mk ([`91f85bd`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/91f85bd54394faeee7fb799c360a85df0f86cc55))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`a4c34ed`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a4c34eda37176259e899656b93e77116934a683b))
* Update erlang.mk ([`1b5a01f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/1b5a01f85081d72b8c28d542bda1b027b8423ff5))
* Update rabbitmq-components.mk ([`fc703ac`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/fc703ac559225a8504bffbcb3df089ef4a358b08))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`1dbfff0`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1dbfff0384b9f0abd6079958eb2de85c4ab8bc54))
* Update erlang.mk ([`4118cf7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/4118cf737cb0769452d34b994a2cf4345999e44e))
* Update rabbitmq-components.mk ([`9f16d61`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9f16d617815200ca72f13057fd6a1de3c7cb4ed3))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.5-beta.2`:

* Add helpers for ha-promote-on-failure policy ([`faac9da6`](https://github.com/rabbitmq/rabbitmq-management/commit/faac9da60b00424b5114654d78a37bb8cfb9cf35))
* Ensure stats documentation uses correct field names ([`e86909c4`](https://github.com/rabbitmq/rabbitmq-management/commit/e86909c45ef764ce483ce0f2c84c56deb984b148))
* Travis CI: Update config from rabbitmq-common ([`1638993c`](https://github.com/rabbitmq/rabbitmq-management/commit/1638993cd6727f8666b279cbce94ee7db88d584f))
* Update erlang.mk ([`789101ac`](https://github.com/rabbitmq/rabbitmq-management/commit/789101acc57a5a6b5e9ff4dd0ec2fec5ce4852d5))
* Update rabbitmq-components.mk ([`31ea3d39`](https://github.com/rabbitmq/rabbitmq-management/commit/31ea3d39be087a66558963db0fcbf42b93145569))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`0623440`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0623440c1f1139b2193c936a9059e5e388f3e0a5))
* Update erlang.mk ([`2c0a85a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/2c0a85a7e248cb2f0dc7bae5dd7850c25371b678))
* Update rabbitmq-components.mk ([`51bb46a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/51bb46a1854704eca1bd8a1d681ba0756652116e))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`058bbea`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/058bbea69c0f7fdc094e2490c839fa2d0c195c3d))
* Update erlang.mk ([`7c85740`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7c8574018b9d155333f95e43dd32df4ac4d9c360))
* Update rabbitmq-components.mk ([`66da1bb`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66da1bbc01b559a2df96287413a4e43873a012a2))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`d876859`](https://github.com/rabbitmq/rabbitmq-top/commit/d8768590e58ee766ee8ebc62f779b45bbbc3dfdb))
* Update erlang.mk ([`8c99a2f`](https://github.com/rabbitmq/rabbitmq-top/commit/8c99a2fcdbe65b98c11cc195e286e9f4bd8f2e2c))
* Update rabbitmq-components.mk ([`4d811b9`](https://github.com/rabbitmq/rabbitmq-top/commit/4d811b95d04a6fa28806e9a60a9593528004a3b5))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`7fa5fc5`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7fa5fc50738f453ae409761b0892a21c28c37bf7))
* Update erlang.mk ([`6af028c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/6af028ca23e7bac8a30bb7383e9b06102bfadd75))
* Update rabbitmq-components.mk ([`a36bcca`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a36bcca4e1519153306189e189dee60caaf860c4))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`5c06b70`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5c06b70a467d87353b85bcfd1f19d7b0fac305ef))
* Update erlang.mk ([`7e5de41`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/7e5de41940ff54d08d91453774b6b0bca00c05eb))
* Update rabbitmq-components.mk ([`0373668`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/03736682272ac1c9abc836c435ecd5df6101ae5b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.5-beta.2`:

* Update erlang.mk ([`5909d22`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5909d222739b314f38ec8daf74ef04d4760b80ea))
* Update rabbitmq-components.mk ([`79d7b3d`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/79d7b3d8f850185735dbaf22264c07befbe4e644))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`8f50c92`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/8f50c928138f852e6a578af29d8d5185f6e44eeb))
* Update erlang.mk ([`7edf776`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7edf7769bb03ef984edd59c7542964d40bbf9427))
* Update rabbitmq-components.mk ([`0ed139e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0ed139e829bef091ce00cfbfda06992bf194545f))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.5-beta.2`:

* Update erlang.mk ([`d81fad3`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d81fad3da6927a3569f6d33704ed7ecdcd1d96ab))
* Update rabbitmq-components.mk ([`e28f808`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/e28f8081cca96f3b9e3ed4fbc05e8b5ea3f098b4))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`ea9e76f`](https://github.com/rabbitmq/rabbitmq-aws/commit/ea9e76f8b0b0850b0ecbe855c0966b3cce4e48a2))
* Update erlang.mk ([`9ca4829`](https://github.com/rabbitmq/rabbitmq-aws/commit/9ca482925b64de72eda5f458100d3284a84a5fbb))
* Update rabbitmq-components.mk ([`76e3375`](https://github.com/rabbitmq/rabbitmq-aws/commit/76e33754f249cb96e0d21462ff42fd0bd49b31e9))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`9114656`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9114656f60600dfeac33e5220cc5560bc83f9556))
* Update erlang.mk ([`49573d8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/49573d868960c92ca47947726afc22f9f50f704b))
* Update rabbitmq-components.mk ([`876d62a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/876d62a94af6af95542ea9925cc4adbac3a3b52c))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`f2d4054`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/f2d405488525437ead501a688cdc1f363a447d6d))
* Update erlang.mk ([`3e24a5a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3e24a5a9182435f3500e7a1d8a2d8b12c2945d16))
* Update rabbitmq-components.mk ([`27141ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/27141ce29975c4cb69b577bcf11949261b36964c))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`c72ddc2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c72ddc209bd5131f6815a28b179369f1b9c9f722))
* Update erlang.mk ([`ac8bb60`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/ac8bb6081e8c57035cd354014fbcb2b3baaf34ec))
* Update rabbitmq-components.mk ([`973c0b4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/973c0b4a396e8b4f63d9e20afd933bdff8a9cfdd))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`76fa942`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/76fa94298bb73163ff7da6c7fe0f0b41f68ef154))
* Update erlang.mk ([`7fd4c16`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7fd4c16112359319fe1d5f7dee37835ba91d0901))
* Update rabbitmq-components.mk ([`181af62`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/181af624afd323cd37ff03d3b5a72b27369620ee))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.5-beta.2`:

* Travis CI: Update config from rabbitmq-common ([`257e41d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/257e41db9ae1c3ca1f7f058a285ea0278114c8d3))
* Update erlang.mk ([`485635d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/485635d1b7a328eac961defdc6cd8423ca2a1414))
* Update rabbitmq-components.mk ([`09c77c0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/09c77c06383ca332bc751c4b177ee79754280bd7))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.5-beta.2`:

* Makefile: Move `--no-recursion` before `-T` ([`b91a914`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b91a9147d3376555678dbca863b3e5ac367a3d46))
* Makefile: Pass `--only prod` to `mix deps.get` ([`d657af6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d657af62b0376f360e3f9518be1a14fc08dcdf49))
* Reflect the Elixir 1.6.0+ requirement in control file ([`1b4c0e1`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1b4c0e1ed2692d6b5e2df25631b3b50e30b4abfa))
* Update erlang.mk ([`70e92d0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/70e92d0a8b6ce230922f0d595769c207d17e1a3f))
* Update rabbitmq-components.mk ([`ed1db50`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ed1db5013ffe62552f3dd9377545f65f730f94e2))

# Changes since RabbitMQ 3.7.4

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.4`:

* Export rabbit_net:hostname/0 ([`dedb604`](https://github.com/rabbitmq/rabbitmq-common/commit/dedb604d3e394bb003e8c9faae0190c82b44c1c5))
* rabbitmq-tools.mk: New targets to print Git repoository URLs ([`3a09453`](https://github.com/rabbitmq/rabbitmq-common/commit/3a09453f50d987b65ff903a0d0848d87f72db333))
* Update erlang.mk ([`989cf2d`](https://github.com/rabbitmq/rabbitmq-common/commit/989cf2debf996e274587c8db15cebf0690365a0f))
* rabbitmq-components.mk: Update Ranch to 1.5.0 ([`bba3c06`](https://github.com/rabbitmq/rabbitmq-common/commit/bba3c06573f889820d57dedac5290c2ee161e922))
* rabbit_event: Add `gen_event:start_link/2` to `-ignore_xref()` ([`dc559da`](https://github.com/rabbitmq/rabbitmq-common/commit/dc559da7acbb88cbb142c4e6044157c010e5b35e))
* Travis CI: Ensure Elixir 1.6.0 is installed ([`43c06ec`](https://github.com/rabbitmq/rabbitmq-common/commit/43c06eceeab5a302ad383e757c361cfa34c3dfcf))
* Travis CI: Install Elixir 1.6.0 ([`d4f5bed`](https://github.com/rabbitmq/rabbitmq-common/commit/d4f5bede8015fce87877a70d1202724b8b7450a4))
* Travis CI: Test against Erlang 20.3 instead of 20.1 ([`1ce9b2c`](https://github.com/rabbitmq/rabbitmq-common/commit/1ce9b2c0705ff9c22190b5cbe015a1b2143353e2))
* Travis CI: Don't send notifications for successful builds ([`3691acf`](https://github.com/rabbitmq/rabbitmq-common/commit/3691acfe735c05a2e17b086cf2b48bb6ef743b99))
* Fix Erlang 19.3 support ([`d2ba0c4`](https://github.com/rabbitmq/rabbitmq-common/commit/d2ba0c44264d7f78ac23a868cca8ca32122badb6))
* Use ETS operations that are available in Erlang 19.3 ([`aa9057a`](https://github.com/rabbitmq/rabbitmq-common/commit/aa9057afff7b581921574a37a1bf5766a0813e47))
* Always run a full GC on rabbit_event ([`ea2a4f5`](https://github.com/rabbitmq/rabbitmq-common/commit/ea2a4f5e7de45664524892ad960cbd123a6ba646))
* Build smaller match spec conditions rather than a single big one ([`60c28ca`](https://github.com/rabbitmq/rabbitmq-common/commit/60c28ca26abd2590698b5a9f03acaa54780e2b9b))
* Delete metrics for all deleted queues in 4 ETS operations ([`887e776`](https://github.com/rabbitmq/rabbitmq-common/commit/887e7763a212017be580b25895032d7ad05dce59))
* Check process before getting amqp_params ([`b220b4a`](https://github.com/rabbitmq/rabbitmq-common/commit/b220b4acbdda80bdc72d6ba0081c83213996c030))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.4`:

* Revert "Introduce a new policy: ha-promote-on-failure (always by default)" ([`77cba3b24`](https://github.com/rabbitmq/rabbitmq-server/commit/77cba3b246cbe2df1d6ff746ba1dc183015518f1))
* Do not mention gm_deaths in error message. ([`fc77a2cbb`](https://github.com/rabbitmq/rabbitmq-server/commit/fc77a2cbb49ea57a8d7aa79eb5f19a6026361302))
* Test that ha-promote-on-failure takes precedence over ha-promote-on-shutdown ([`d539677e1`](https://github.com/rabbitmq/rabbitmq-server/commit/d539677e198d0fcf3d05b6cfd80117e306690965))
* Test for ha-promote-on-failure policy key ([`64b488189`](https://github.com/rabbitmq/rabbitmq-server/commit/64b488189da35fb2d162cdd97198181ff7016fd5))
* Introduce a new policy: ha-promote-on-failure (always by default) ([`e37705bb8`](https://github.com/rabbitmq/rabbitmq-server/commit/e37705bb8d8c6fed6007d2d14cc83e9f129e8423))
* Fix a typo ([`916121882`](https://github.com/rabbitmq/rabbitmq-server/commit/916121882d423df2e60846ed62947608d551452a))
* Handle bump_reduce_memory_use non-true case ([`6bd794aa4`](https://github.com/rabbitmq/rabbitmq-server/commit/6bd794aa4e6caafa722f2878ea87864998011a45))
* Use rabbit_net:hostname ([`240f52aa3`](https://github.com/rabbitmq/rabbitmq-server/commit/240f52aa37dc0924b2a265b5ae29b133f9c860ed))
* Update erlang.mk ([`b29927ee6`](https://github.com/rabbitmq/rabbitmq-server/commit/b29927ee6e9c6462673bd18745db586674c65e35))
* Update rabbitmq-components.mk ([`ab326d0af`](https://github.com/rabbitmq/rabbitmq-server/commit/ab326d0afc60067b0c19dde19ce2bdb055910f3d))
* Cuttlefish schema: wording ([`1d908fe1e`](https://github.com/rabbitmq/rabbitmq-server/commit/1d908fe1e21333bd3c3693c5b70aff445ad88701))
* Travis CI: Update config from rabbitmq-common ([`c71da5e56`](https://github.com/rabbitmq/rabbitmq-server/commit/c71da5e56d107371ccf61b69f53c5ff7795cb012))
* rabbit_parameter_validation: support maps in proplist validator ([`f14f66f1e`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f66f1e6feefc0bff7f7d5fd40fb40d810d492))
* Remove a test that need reworking to be more predictable ([`75d5193a3`](https://github.com/rabbitmq/rabbitmq-server/commit/75d5193a3f5d32038e3a3af45cc77e82793bdfcf))
* Run binding deletions in a Mnesia transaction ([`dfa270677`](https://github.com/rabbitmq/rabbitmq-server/commit/dfa270677f6b5191f0dc994a571728a8bf93957f))
* Delete metrics for all deleted queues in a single operation ([`eab08df1f`](https://github.com/rabbitmq/rabbitmq-server/commit/eab08df1ffd3ba21174fa688469b547649bc9db2))
* Group queue deletions on_node_down into 10 operations per transaction ([`4927aeb64`](https://github.com/rabbitmq/rabbitmq-server/commit/4927aeb648be6ced9185d62f63ce1db58308bac6))
* Add back INTERNAL_USER info to on_node_down function ([`a94faecc9`](https://github.com/rabbitmq/rabbitmq-server/commit/a94faecc98f4f40fe7a649d564b9025cbe5736b6))
* Split single Mnesia transaction that runs on_node_down ([`52dba0346`](https://github.com/rabbitmq/rabbitmq-server/commit/52dba0346cf092d9f6160ab7776487ed24df408a))
* Wait at most 5 secs for a node to reply to rabbit_node_monitor:partitions/0 ([`30a1a2f76`](https://github.com/rabbitmq/rabbitmq-server/commit/30a1a2f76bb21b598e1f3ce5e67725032cb38701))
* Do not read exchange & queue before deleting, simply delete ([`034003932`](https://github.com/rabbitmq/rabbitmq-server/commit/034003932683f8669be0c743de2a3654adac78d2))
* Delete bindings from mnesia without full table scan ([`0752ddb4d`](https://github.com/rabbitmq/rabbitmq-server/commit/0752ddb4dc5f78673605616a038057616c08cc6c))
* Improve background_gc docs in example config files ([`5f7b7cd66`](https://github.com/rabbitmq/rabbitmq-server/commit/5f7b7cd66b9c0274e7b0b52494f320da7b5798fb))
* Make is_booted function compatible with pre-3.7.4 remote nodes ([`4f3131053`](https://github.com/rabbitmq/rabbitmq-server/commit/4f3131053eb80d11787c4772e421507a653354cc))
* Check that default vhost is started on all nodes after restart ([`5d88f5a40`](https://github.com/rabbitmq/rabbitmq-server/commit/5d88f5a4064d310333f2a1df6253a76dd2aaee04))
* Compile from scratch ([`539ed2d97`](https://github.com/rabbitmq/rabbitmq-server/commit/539ed2d9708d70dd299d4e5cab4d61b7cb3157e9))
* Include current node to the to-start list ([`fb0f71b3e`](https://github.com/rabbitmq/rabbitmq-server/commit/fb0f71b3e5523e7a0f0e4348d44cc14f0bc1ebdc))
* Wording ([`06afc7fe3`](https://github.com/rabbitmq/rabbitmq-server/commit/06afc7fe367e2635221b96ec5081b811c5883211))
* Clarify ([`b7a756c5e`](https://github.com/rabbitmq/rabbitmq-server/commit/b7a756c5ec573c88582a8a713920b762b1cb2d4c))
* Test concurrent application start with no data. ([`854c89049`](https://github.com/rabbitmq/rabbitmq-server/commit/854c89049219d5c1cc954b952dd0f1305583f239))
* Do not try to start a vhost supervisors on not fully booted nodes. ([`1aa737b71`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa737b714595f219baf86bd2ddfe9bbf6730134))
* Add special case in handle_other for normal TCP port exit ([`fbddd66e9`](https://github.com/rabbitmq/rabbitmq-server/commit/fbddd66e964eaca136b8e3f147df7b9f3790fdce))
* Wording, compile from scratch ([`0e57c034e`](https://github.com/rabbitmq/rabbitmq-server/commit/0e57c034e31fe7f5ad6f05f144afa38f24a0676d))
* Make error message when refusing to delete non-empty message less radical. ([`e06da65ff`](https://github.com/rabbitmq/rabbitmq-server/commit/e06da65ff3f25ad622fcf777b0a8a146d2bcddbd))
* Force-delete queues, which have no live master or slave processes. ([`97db801ae`](https://github.com/rabbitmq/rabbitmq-server/commit/97db801ae37b610b69c232e2333daa3f6ce75b61))
* Check process before getting amqp_params ([`5b5b06be3`](https://github.com/rabbitmq/rabbitmq-server/commit/5b5b06be3b9dde1032d366744da653acbb444b61))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.4`:

* tidy up ([`91fd922`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91fd9224580d9901d18ba4655fb375e5755b6a81))
* User larger symbol type for arrays ([`e650dc8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e650dc85171bb42851e83778e62143eac926311b))
* Fix array serialization ([`143d4d1`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/143d4d15656f790c66efb3338655bbfeacfca122))
* Travis CI: Update config from rabbitmq-common ([`7f28f92`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7f28f92eaaf82774dd6a9dbd03851c18df276777))
* Update erlang.mk ([`8625e06`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/8625e06d9f12e5b1d8345537ddd73620605b669b))
* Update rabbitmq-components.mk ([`a000fd2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/a000fd27eae75a493979177d2be5c1aac2afab5e))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.4`:

* Make compatible with amqp10_common changes ([`edcc495`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/edcc495335d52af9b84012a9d12d7a18169527c4))
* Update erlang.mk ([`3755ca9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/3755ca902a8b1751272bcd135fe21b432fed2a02))
* Update rabbitmq-components.mk ([`d3d7099`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d3d70990c7b20e4f5a740cbcafa0f737fd599fe6))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.4`:

* Tolerate the modified outcome ([`ea03fe3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ea03fe3a9af49b57ab4622cc19cba6af0728848c))
* Travis CI: Update config from rabbitmq-common ([`161d5d1`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/161d5d12bb9e773cd6c9d2b693fa68c08f6a11fb))
* Update erlang.mk ([`fb8d2f6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fb8d2f664ccec88961f9063a8fee084c3d39e14a))
* Update rabbitmq-components.mk ([`48e86a8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/48e86a87164ba241a3b221721bc74dd8c8c97fa6))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`9dcef15`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9dcef152320c0d185fdae4af13aaea3c65743405))
* Update erlang.mk ([`58b0438`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/58b0438e8bdca98b9ab39bf30b5b4a49e0e03aef))
* Update rabbitmq-components.mk ([`8399f1f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/8399f1f9eb92b69787fc87114c1b24e56fe9f313))
* One more doco example ([`c82c0bc`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c82c0bc30f7e6dde6c1c9c3362c1099fc15a8d80))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`70c3670`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/70c36706a9b3ad2cf6cdcb62b756632ce4e3c8b2))
* Update erlang.mk ([`0e1d954`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0e1d954b27c77a1a4b66f3cc27c97052a1c63cf0))
* Update rabbitmq-components.mk ([`14fc346`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/14fc3469759653b0cf03b3272398378739e247e1))
* README updates ([`eec6b4a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/eec6b4ae2bd0fb313eddf27b14713f4f1119af47))
* Add auth backend PHP example ([`23765f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/23765f2aaba862cf23773d3394fd3e0fc4d9859e))
* README edits, references #65 ([`be097b2`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/be097b27f2436a4ba499699601ac6879577bfcb0))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`ca9fa96`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ca9fa961d45778a454add0f5ddb4e08cf8fde75e))
* Update erlang.mk ([`fa2d65c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fa2d65cdcd3f4f81315546d70b82b4ac05c067cf))
* Update rabbitmq-components.mk ([`ac5a310`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ac5a310d66a21d9368786010dd4851a096a6ac9c))
* Log this as a warning ([`09c77c0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/09c77c030518b3ae969fcecfc76115d274b3b767))
* Extract a constant ([`d0af045`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d0af045bf8ef60c1e595192a4703fa03b4d7ef21))
* Handle gen_tcp errors here, too ([`c298abf`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c298abfa44a4687c64d1e54a943845582351155f))
* Retry LDAP operations on eldap reported connection errors ([`56f29c0`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/56f29c0a9a37aeb3cd5754d3fdbaf1d017526a66))
* Make it possible to configure TLS options via auth_ldap.ssl_options ([`353bed5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/353bed5852ad9a010dcb015b881a9971feac479f))
* Make it possible to configure group_lookup_base via new style config file ([`6828b45`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6828b45b20ea579e15fa066b28263face9b5f004))
* Ninja fix for #86 ([`a88e47b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a88e47bba8a84534052b91b6418b4e00ae3f0f41))
* Timeouts are in milliseconds ([`9df989d`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9df989d0cc302f30491bedd9ec5333eae7adc5d6))
* Change idle_timeout default to 300 seconds ([`61a1682`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/61a1682669b638e5947f06deebdcac5c314ecbf2))
* Recreate LDAP connection and retry on all TCP socket errors ([`ce033b8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ce033b8c7828088549d0b1cf00b078d147af5e84))
* Explain how to override LDAP server port for running tests locally ([`a6a5667`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a6a5667329937f50f65078f5b1c41e83d4facf61))
* Correct target directory path in Vagrantfile ([`96988c6`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96988c6b2c6b12fb8c684f283b53550d9969ad57))
* A more sensible TESTING.md ([`a86b412`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a86b41219939bd347ba888624dca26a00009a626))
* README-tests.md => TESTING.md ([`0c1f7e3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/0c1f7e3a7d7688962d26419d57dde246633b2443))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`bcb96d3`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/bcb96d3244236d4be5d8957e2b0bcd0c19c7bcef))
* Update erlang.mk ([`3dd7f69`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3dd7f69894ac78590bb30d9388541563237758b2))
* Update rabbitmq-components.mk ([`f273db5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/f273db5e781e6ef91438aa9dbceef67451d26f4a))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`3c59025`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3c59025edce7156442a3e83a1661702d56263aa2))
* Update erlang.mk ([`bcd6f24`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bcd6f244aceae488ccae748fff16df2e6f9a3117))
* Update rabbitmq-components.mk ([`b7fb49d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b7fb49d2a90e78290055d42d886b5eb8f3d193f2))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`b12fcc9`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b12fcc9e39d61f3e11fac6cb43df2a4e58266a8f))
* Update erlang.mk ([`23aa205`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/23aa205c5bc431f73c0c0c769f40710b6a8e5947))
* Update rabbitmq-components.mk ([`0ae49ed`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/0ae49ed3ae794b65fa05a5e79e45f521f51ca1e7))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.4`:

* Update erlang.mk ([`e98555a`](https://github.com/rabbitmq/rabbitmq-federation/commit/e98555a21a1d33a990f47d076fc73d0cbb0d8389))
* Update rabbitmq-components.mk ([`91b2966`](https://github.com/rabbitmq/rabbitmq-federation/commit/91b2966950581e490aeda80a75f866e8fb2ecbf3))
* Travis CI: Update config from rabbitmq-common ([`55c6cdc`](https://github.com/rabbitmq/rabbitmq-federation/commit/55c6cdc77d1092c4fae502692a4f9668627d749d))
* Be more defensive when operating on proplists ([`27a9cf9`](https://github.com/rabbitmq/rabbitmq-federation/commit/27a9cf90c835b0528f8918605a1ff9010d78a829))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`989c820`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/989c820f290774c3ce5285cbd532cd525ba9f2c3))
* Update erlang.mk ([`1ccc56a`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1ccc56aff99dd4f5294a51d05aa2cba37e0b5ef6))
* Update rabbitmq-components.mk ([`818ff1d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/818ff1dfd2a510c825eb1d3d89561e1c2a72c0f7))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.4`:

* Travis CI: Update patch for automatic `.travis.yml` update ([`ca25044`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ca25044d2eb27d0def20c34be5c676e753679621))
* Travis CI: Update config from rabbitmq-common ([`bb771a8`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/bb771a869ffc41e5ea5d29e77c44f9448faa7dcd))
* Update erlang.mk ([`ac85164`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ac85164aa1e00778dfd63cdc2812da80c6a29239))
* Update rabbitmq-components.mk ([`7a46d3b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7a46d3b7b4967c086e0f94b00f81e9e683f9d4e4))
* Makefile: Do not hard-code the supposed name of GNU Make's executable ([`83444c1`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/83444c139d98187fcdbc5a2fd371ddd84f73d4ed))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`5e5f21f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5e5f21fcdbb9aab900163d0b92f2602229c45a94))
* Update erlang.mk ([`47bc275`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/47bc275c9187aac3e9a7b6cb3a476bbd3687ddfc))
* Update rabbitmq-components.mk ([`055d66c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/055d66cf55b8888d5f06a40bcaba8c0286cf119d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`7a54cc3`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7a54cc39e8c9184f10d477ef9f79c58e9759a991))
* Update erlang.mk ([`ff9a077`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/ff9a077d61b77e5ce0679bf8054d31368b6bd6fe))
* Update rabbitmq-components.mk ([`81102d4`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/81102d431bc3b1e8d621d639bacdc8c28d8d2abe))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`b336d35`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b336d35f58fff69e3c046dfcd97839cf36435e53))
* Update erlang.mk ([`5b336ee`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5b336ee15b4a9cb2943527a593bc31a3f3edea81))
* Update rabbitmq-components.mk ([`1af815a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1af815ab77bc6f7660ee66e2828ff6e1a104fe72))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`9f73bfd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/9f73bfdd165b582a494f15c221b1abc84480b629))
* Update erlang.mk ([`d36a6fd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d36a6fd25bed53124363d0ce9b29d9c425675a27))
* Update rabbitmq-components.mk ([`0d675f0`](https://github.com/rabbitmq/rabbitmq-shovel/commit/0d675f0bf4970d055cfb1bd72d7fce9e4cb5a413))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`e41bbff`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e41bbff3817e7a010482a9d875acf8c5da841397))
* Update erlang.mk ([`85699aa`](https://github.com/rabbitmq/rabbitmq-stomp/commit/85699aa2884b94b44ad0e0b871bd7e5a4ef556e7))
* Update rabbitmq-components.mk ([`f599ea9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f599ea9d75ec9d2afb31b223316aaa5999d439ad))
* Python 3 compatbility: cosmetic drive-by changes ([`2adff28`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2adff2827b3e89fe88b49036e678394b11c511bb))
* Ditto ([`1227c5f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/1227c5f632752ee9767348354cb0e54e49fcb1ff))
* Python 3 compatibility ([`95848da`](https://github.com/rabbitmq/rabbitmq-stomp/commit/95848dad2fec0f7b03ce1296e24aa10856e22681))
* Add a missing parenthesis ([`aed9806`](https://github.com/rabbitmq/rabbitmq-stomp/commit/aed98064a5322da74914086359cd2be1fd98e402))
* Python 3 compatibility ([`d78eeec`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d78eeeca0353b6d5a6ef9baf88de4e76d676b3cc))
* Use Pika 0.11.x ([`04c9841`](https://github.com/rabbitmq/rabbitmq-stomp/commit/04c98413fa34ce33c96bc8313745c7113e8d4d28))
* One more test ([`3102416`](https://github.com/rabbitmq/rabbitmq-stomp/commit/31024167469dbd6592fe3b9d74b1538c7cf7569d))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`ad3f11d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ad3f11d3a21ed9333c03c8b51092514fa0e53355))
* Update erlang.mk ([`f6d4416`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f6d4416c1bc68d8b0441dc16525adbd178c97d0f))
* Update rabbitmq-components.mk ([`91f85bd`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/91f85bd54394faeee7fb799c360a85df0f86cc55))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`a4c34ed`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a4c34eda37176259e899656b93e77116934a683b))
* Update erlang.mk ([`1b5a01f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/1b5a01f85081d72b8c28d542bda1b027b8423ff5))
* Update rabbitmq-components.mk ([`fc703ac`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/fc703ac559225a8504bffbcb3df089ef4a358b08))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`1dbfff0`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1dbfff0384b9f0abd6079958eb2de85c4ab8bc54))
* Update erlang.mk ([`4118cf7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/4118cf737cb0769452d34b994a2cf4345999e44e))
* Update rabbitmq-components.mk ([`9f16d61`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9f16d617815200ca72f13057fd6a1de3c7cb4ed3))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.4`:

* Add helpers for ha-promote-on-failure policy ([`faac9da6`](https://github.com/rabbitmq/rabbitmq-management/commit/faac9da60b00424b5114654d78a37bb8cfb9cf35))
* Ensure stats documentation uses correct field names ([`e86909c4`](https://github.com/rabbitmq/rabbitmq-management/commit/e86909c45ef764ce483ce0f2c84c56deb984b148))
* Travis CI: Update config from rabbitmq-common ([`1638993c`](https://github.com/rabbitmq/rabbitmq-management/commit/1638993cd6727f8666b279cbce94ee7db88d584f))
* Update erlang.mk ([`789101ac`](https://github.com/rabbitmq/rabbitmq-management/commit/789101acc57a5a6b5e9ff4dd0ec2fec5ce4852d5))
* Update rabbitmq-components.mk ([`31ea3d39`](https://github.com/rabbitmq/rabbitmq-management/commit/31ea3d39be087a66558963db0fcbf42b93145569))
* Don't depend on transient metrics; use the same counter as everywhere else ([`21ca6584`](https://github.com/rabbitmq/rabbitmq-management/commit/21ca6584ea01920b9a5968022f02bdbac6cad6db))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`0623440`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0623440c1f1139b2193c936a9059e5e388f3e0a5))
* Update erlang.mk ([`2c0a85a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/2c0a85a7e248cb2f0dc7bae5dd7850c25371b678))
* Update rabbitmq-components.mk ([`51bb46a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/51bb46a1854704eca1bd8a1d681ba0756652116e))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`058bbea`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/058bbea69c0f7fdc094e2490c839fa2d0c195c3d))
* Update erlang.mk ([`7c85740`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7c8574018b9d155333f95e43dd32df4ac4d9c360))
* Update rabbitmq-components.mk ([`66da1bb`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66da1bbc01b559a2df96287413a4e43873a012a2))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`d876859`](https://github.com/rabbitmq/rabbitmq-top/commit/d8768590e58ee766ee8ebc62f779b45bbbc3dfdb))
* Update erlang.mk ([`8c99a2f`](https://github.com/rabbitmq/rabbitmq-top/commit/8c99a2fcdbe65b98c11cc195e286e9f4bd8f2e2c))
* Update rabbitmq-components.mk ([`4d811b9`](https://github.com/rabbitmq/rabbitmq-top/commit/4d811b95d04a6fa28806e9a60a9593528004a3b5))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`7fa5fc5`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7fa5fc50738f453ae409761b0892a21c28c37bf7))
* Update erlang.mk ([`6af028c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/6af028ca23e7bac8a30bb7383e9b06102bfadd75))
* Update rabbitmq-components.mk ([`a36bcca`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a36bcca4e1519153306189e189dee60caaf860c4))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`5c06b70`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5c06b70a467d87353b85bcfd1f19d7b0fac305ef))
* Update erlang.mk ([`7e5de41`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/7e5de41940ff54d08d91453774b6b0bca00c05eb))
* Update rabbitmq-components.mk ([`0373668`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/03736682272ac1c9abc836c435ecd5df6101ae5b))
* Add support for a listener configuration parameter that uses the cuttlefish ip datatype, and associated tests ([`080da9e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/080da9efe41c0fd0482dbdf209d07f75ba8a5ed0))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.4`:

* Update erlang.mk ([`5909d22`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5909d222739b314f38ec8daf74ef04d4760b80ea))
* Update rabbitmq-components.mk ([`79d7b3d`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/79d7b3d8f850185735dbaf22264c07befbe4e644))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`8f50c92`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/8f50c928138f852e6a578af29d8d5185f6e44eeb))
* Update erlang.mk ([`7edf776`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7edf7769bb03ef984edd59c7542964d40bbf9427))
* Update rabbitmq-components.mk ([`0ed139e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0ed139e829bef091ce00cfbfda06992bf194545f))
* Remove an unused default key ([`bfb335d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/bfb335d2ac54965f68cdc8b2aaa8af59dfb6ec51))
* Begin updating schema tests ([`a360799`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/a360799809eb554dd00b945b11372747a6fa2bee))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.4`:

* Update erlang.mk ([`d81fad3`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d81fad3da6927a3569f6d33704ed7ecdcd1d96ab))
* Update rabbitmq-components.mk ([`e28f808`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/e28f8081cca96f3b9e3ed4fbc05e8b5ea3f098b4))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`ea9e76f`](https://github.com/rabbitmq/rabbitmq-aws/commit/ea9e76f8b0b0850b0ecbe855c0966b3cce4e48a2))
* Update erlang.mk ([`9ca4829`](https://github.com/rabbitmq/rabbitmq-aws/commit/9ca482925b64de72eda5f458100d3284a84a5fbb))
* Update rabbitmq-components.mk ([`76e3375`](https://github.com/rabbitmq/rabbitmq-aws/commit/76e33754f249cb96e0d21462ff42fd0bd49b31e9))
* Compute API endpoint TLD from configured region ([`7a7160f`](https://github.com/rabbitmq/rabbitmq-aws/commit/7a7160fbabf98f05c6d7f6c7d39ba8a7b1f1678b))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`9114656`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9114656f60600dfeac33e5220cc5560bc83f9556))
* Update erlang.mk ([`49573d8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/49573d868960c92ca47947726afc22f9f50f704b))
* Update rabbitmq-components.mk ([`876d62a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/876d62a94af6af95542ea9925cc4adbac3a3b52c))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`f2d4054`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/f2d405488525437ead501a688cdc1f363a447d6d))
* Update erlang.mk ([`3e24a5a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3e24a5a9182435f3500e7a1d8a2d8b12c2945d16))
* Update rabbitmq-components.mk ([`27141ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/27141ce29975c4cb69b577bcf11949261b36964c))
* Makefile: Load Erlang.mk early plugins ([`e2d11ec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e2d11ec57a1f8296d4422d7539b3da2ea70b363b))
* Explain test prerequisites ([`d854598`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d854598e859b5e15e854abaf53f10caafa2da1cb))
* integration_SUITE: Initial cluster formation testsuite ([`320b29b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/320b29babd0ff55852813776484c6e25290a7e64))
* Take all hostnames from an `instancesSet` ([`d4a5141`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d4a51410b8f70c120657ad9923d9349d81edefcc))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`c72ddc2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c72ddc209bd5131f6815a28b179369f1b9c9f722))
* Update erlang.mk ([`ac8bb60`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/ac8bb6081e8c57035cd354014fbcb2b3baaf34ec))
* Update rabbitmq-components.mk ([`973c0b4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/973c0b4a396e8b4f63d9e20afd933bdff8a9cfdd))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`76fa942`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/76fa94298bb73163ff7da6c7fe0f0b41f68ef154))
* Update erlang.mk ([`7fd4c16`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7fd4c16112359319fe1d5f7dee37835ba91d0901))
* Update rabbitmq-components.mk ([`181af62`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/181af624afd323cd37ff03d3b5a72b27369620ee))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.4`:

* Travis CI: Update config from rabbitmq-common ([`257e41d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/257e41db9ae1c3ca1f7f058a285ea0278114c8d3))
* Update erlang.mk ([`485635d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/485635d1b7a328eac961defdc6cd8423ca2a1414))
* Update rabbitmq-components.mk ([`09c77c0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/09c77c06383ca332bc751c4b177ee79754280bd7))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.4`:

* Makefile: Move `--no-recursion` before `-T` ([`b91a914`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b91a9147d3376555678dbca863b3e5ac367a3d46))
* Makefile: Pass `--only prod` to `mix deps.get` ([`d657af6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d657af62b0376f360e3f9518be1a14fc08dcdf49))
* Reflect the Elixir 1.6.0+ requirement in control file ([`1b4c0e1`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1b4c0e1ed2692d6b5e2df25631b3b50e30b4abfa))
* Update erlang.mk ([`70e92d0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/70e92d0a8b6ce230922f0d595769c207d17e1a3f))
* Update rabbitmq-components.mk ([`ed1db50`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ed1db5013ffe62552f3dd9377545f65f730f94e2))
* Add package changelog entries for 3.7.5-beta.2 ([`50ff2e5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/50ff2e55dd2dcabf50d4ae5d9b972663e313dd36))
* Add package changelog entries for 3.7.5-beta.1 ([`26a38dd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/26a38ddb084bf9f74b28d69a6c6014194289538b))
