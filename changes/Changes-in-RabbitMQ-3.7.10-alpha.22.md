# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* Remove a macro related to the removed truncate module ([`5235b75`](https://github.com/rabbitmq/rabbitmq-common/commit/5235b752bad24f8a7dbbcfa54c20c1163576b91a))
* Stop microstate accounting after sampling ([`57eeaa4`](https://github.com/rabbitmq/rabbitmq-common/commit/57eeaa433ff44a4a62a8b7a27b0426ad4d7ff51e))
* Introduce rabbit_runtime ([`78e0a8e`](https://github.com/rabbitmq/rabbitmq-common/commit/78e0a8e38470fea1b68a8e817cc12f690dfa892a))
* rabbitmq-hexpm.mk: Switch to hexpm-cli 0.2.0 ([`9e52134`](https://github.com/rabbitmq/rabbitmq-common/commit/9e5213456c388c9555fa2e2bd958180d945796aa))
* Add a macro to identify processes in Looking Glass ([`4d517e2`](https://github.com/rabbitmq/rabbitmq-common/commit/4d517e239f26bac7490a5ac4b36b23bc0d9e3e59))
* Support rabbit_proxy_socket tuples in rabbit_net:getstat/2 ([`4154987`](https://github.com/rabbitmq/rabbitmq-common/commit/41549878a3030ce534bdc4fa94c3fa6e8168fc57))
* Use the built-in Ranch PROXY protocol support ([`fd50f08`](https://github.com/rabbitmq/rabbitmq-common/commit/fd50f08d5a87f3908ec2c373096ae583d72ba93f))
* rabbitmq_clusterer has been out of support since 3.7.0 ([`0f7dfec`](https://github.com/rabbitmq/rabbitmq-common/commit/0f7dfecc87dfe31f1031c9f523dc60f213fc3640))
* rabbitmq_management_visualiser has been unsupported since 3.7.0 ([`409cb8b`](https://github.com/rabbitmq/rabbitmq-common/commit/409cb8b42a6f3d8f4f76183c24a95cfce1f7c73d))
* Restore the Ra dependency ([`32ba4fb`](https://github.com/rabbitmq/rabbitmq-common/commit/32ba4fb1082a8460367e26abf6a37856d3a4ea62))
* Update rabbitmq-components.mk ([`414f0bb`](https://github.com/rabbitmq/rabbitmq-common/commit/414f0bbbc26b6b8e97612f3da663606529a335bb))
* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* Remove the unused truncate module ([`795141ab6`](https://github.com/rabbitmq/rabbitmq-server/commit/795141ab6a5c10607aa9ab59c44f133e17af52bb))
* Add awk rule for new mandoc "Bd Bd-indent" class ([`907917d0a`](https://github.com/rabbitmq/rabbitmq-server/commit/907917d0a084a597dae38eb25a848628067a5f58))
* Document new cli switches ([`124d1d0d5`](https://github.com/rabbitmq/rabbitmq-server/commit/124d1d0d54e8754199ebaeca993705af0013a6f0))
* Add code to enforce deadline when getting channel info items. Standardize return value from info gen_server handler ([`f116fc10c`](https://github.com/rabbitmq/rabbitmq-server/commit/f116fc10caf0fd692ba5a3253c32736d66ec161b))
* Explain how man pages are generated ([`96e8c5039`](https://github.com/rabbitmq/rabbitmq-server/commit/96e8c5039018baf9008a456ec976909b938029df))
* Use the built-in Ranch PROXY protocol support ([`d77e11531`](https://github.com/rabbitmq/rabbitmq-server/commit/d77e11531f8477d1662d6ed42e93c411e9203982))
* Update rabbitmq-components.mk ([`076d1282f`](https://github.com/rabbitmq/rabbitmq-server/commit/076d1282f04bd11b6719ab82286f8a18993833d7))
* Update rabbitmq-components.mk ([`7c36f2699`](https://github.com/rabbitmq/rabbitmq-server/commit/7c36f269962a4e75914c4109ccd7ae6cb184c04b))
* Update rabbitmq-components.mk ([`cf14c1587`](https://github.com/rabbitmq/rabbitmq-server/commit/cf14c15875f1a2eb7539353bae7cdca839b5197c))
* Update rabbitmq-components.mk ([`93702bca7`](https://github.com/rabbitmq/rabbitmq-server/commit/93702bca70be2b22893cd27e3e0320e16357b112))
* Update rabbitmq-components.mk ([`7ec82cd3d`](https://github.com/rabbitmq/rabbitmq-server/commit/7ec82cd3da7f701ece5bc4e992acf1b7351c7be6))
* plugins_dist_dir/0 => plugins_dir/0 ([`1fa96f8a9`](https://github.com/rabbitmq/rabbitmq-server/commit/1fa96f8a9bdee8ca7f22345673386d4d5921339d))
* rabbitmq_plugins: export plugins_dist_dir/0, plugins_expand_dir/0, introduce enabled_plugins_file/0 ([`1dfc44a2f`](https://github.com/rabbitmq/rabbitmq-server/commit/1dfc44a2f898819eee6a1f07da8bfbf3015b9865))
* Contributors are welcome on the mailing list ([`1af6e96e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1af6e96e0c7661089b78c390e7ba5666068f3347))
* README updates ([`e1fdcc52a`](https://github.com/rabbitmq/rabbitmq-server/commit/e1fdcc52a5af371bd61fd6060cbad88b1b491ce5))
* Update rabbitmq.conf.example for #1784 ([`f14f48bbb`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f48bbb1b922b5809bd1aa82bbf3f3c035d52d))
* Make it possible to configure kernel.inet_dist_listen_{min,max} via new style config ([`4c5a11364`](https://github.com/rabbitmq/rabbitmq-server/commit/4c5a11364b8610b9f259f5e2a8f70a11ada56666))
* Don't force -q in rabbitmq-plugins ([`aa0aba891`](https://github.com/rabbitmq/rabbitmq-server/commit/aa0aba89194fc97df107f790c7dc27001fb5a56e))
* Don't force --formatter=plugins on rabbitmq-plugins commands ([`d44ab5a3e`](https://github.com/rabbitmq/rabbitmq-server/commit/d44ab5a3ee93e6378f7be8f2092f0aa7b56c8701))
* Merge pull request #1776 from rabbitmq/rabbitmq-cli-276 ([`89ee42bab`](https://github.com/rabbitmq/rabbitmq-server/commit/89ee42bab64307490525dcb52ae23dc6177f3ae4))
* Merge pull request #1778 from rabbitmq/rabbitmq-server-1777 ([`ae2d2818f`](https://github.com/rabbitmq/rabbitmq-server/commit/ae2d2818ff34c3f02e3430f1882fea471024c367))
* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7a54932`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7a549322c565670c9c8e051e9812ef5bd081a2cf))
* Update rabbitmq-components.mk ([`f478efe`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f478efe0b146821419329f8b3a5d1afc28c06baf))
* Update rabbitmq-components.mk ([`b68ccce`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/b68cccedffbc31b6231fd4512a1d220c00da7a76))
* Update rabbitmq-components.mk ([`6d8ad5d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6d8ad5dc03b553e5b40244c6c52c143b6b675107))
* Update rabbitmq-components.mk ([`311fdc7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/311fdc7fcb7f8e259833b5519491c002785d30b3))
* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b0a5685`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/b0a5685ddd96bfa0737ffb59f50e279b79ebab4f))
* Update rabbitmq-components.mk ([`e866854`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/e866854ba22d1e7bf672ef8fee6ceabd52e760dc))
* Update rabbitmq-components.mk ([`50f3e48`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/50f3e48267fe3de7e5515ff183d139a77c94d5ef))
* Update rabbitmq-components.mk ([`c94062c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c94062ce019b6bd2331bdd8eae60e5573b7d83b9))
* Update rabbitmq-components.mk ([`a113793`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a1137937bdb38aab47e48bead91a26cb34020e09))
* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b3862f8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b3862f8792c8c4bab5a7625b41c0e2d0d5d6d073))
* Update rabbitmq-components.mk ([`abd9b4d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/abd9b4d7b499346bc46bc40d9e5587aa5da19b17))
* Update rabbitmq-components.mk ([`84daae6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/84daae6fce4e9c96e50a142feec42a97054beea1))
* Update rabbitmq-components.mk ([`4d1b4b2`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4d1b4b2b0efb61bc9f1b70c8893c9cb7d66698c8))
* Update rabbitmq-components.mk ([`8bd158a`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8bd158ae0da6c7246545a125ce1ad63b326ba37d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b4635a0`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b4635a0ce67312870babec4df24225d56008f0f1))
* Update rabbitmq-components.mk ([`e631c5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/e631c5f644747a517606dbe74707436089423022))
* Update rabbitmq-components.mk ([`a1e8ba1`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a1e8ba181d2761c119c186c3fcf44a7155634b99))
* Update rabbitmq-components.mk ([`15b159d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/15b159da4db10117ed638dbbb636ac1372d7e29a))
* Update rabbitmq-components.mk ([`8142240`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/8142240b50700c7c8b437c01dd55fcde83f4d38e))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f39d691`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f39d691837122981b04c01c813bf31006d4df53a))
* Update rabbitmq-components.mk ([`de4b08d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/de4b08d8aa44550f7acf21bbd3ea5fc0819a5bf7))
* Update rabbitmq-components.mk ([`f77c2e8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f77c2e8b05b43c244ef02f849930d7c75afb1f79))
* Update rabbitmq-components.mk ([`0c68291`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0c682913a12560b9dd022fbf041efc5f77589aa9))
* Update rabbitmq-components.mk ([`a7d481c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a7d481c85f10fbdb3bfde04c93173d5f9abf745c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`c1e962a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1e962a00b20aa9a3cdc31e8e21496501e1564cb))
* Update rabbitmq-components.mk ([`9d35a8b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9d35a8b87814e79b03af778ead8bc4055e87b3c0))
* Update rabbitmq-components.mk ([`b3ba2b5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b3ba2b5b6a2a3e81cfe185db989551890cb44661))
* Update rabbitmq-components.mk ([`3c83f21`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3c83f219f219c4dde0754e7dc9f2e83c676594d5))
* Update rabbitmq-components.mk ([`f20a043`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/f20a04357eb20954644c3b23b11ee6d480ae2813))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b731677`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b7316773474dd854751a2b3c32494d9e3aefa7bc))
* Update rabbitmq-components.mk ([`c71fe26`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c71fe26a7f2239f1b6b5385922213375b0155aeb))
* Update rabbitmq-components.mk ([`4e50708`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/4e507087076f06dc8da5c3ac7ae7a36c217bb82f))
* Update rabbitmq-components.mk ([`e426b50`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e426b50a5b98891168ac3f8f5569f92a342370e6))
* Update rabbitmq-components.mk ([`bf7857f`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/bf7857f2740066a13977d12ad84f497356d6392a))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`dc2a4d6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dc2a4d68f7f9bc37b136aeb7355542f59c4be8a9))
* Update rabbitmq-components.mk ([`9d4d5eb`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9d4d5eb417f7b6451e3e39e26f42513308d4b4a9))
* Update rabbitmq-components.mk ([`c324b5c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c324b5cded06c4317f4479d2641e82d42f4e6c00))
* Update rabbitmq-components.mk ([`b18cbd6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b18cbd673fe3fa45f74764d64c1250c45b25936c))
* Update rabbitmq-components.mk ([`72e4f25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/72e4f255ac99d2a148c4c702cd88a8b42360d5e3))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f112b00`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f112b00e774dfb6d50097ee03f5698b32766ce27))
* Update rabbitmq-components.mk ([`1737752`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/17377524619299e66a4523b89a7160529418b5d8))
* Update rabbitmq-components.mk ([`1ffbd73`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/1ffbd7325b5f415792ecbc1ab042cbfe9c356056))
* Update rabbitmq-components.mk ([`e930500`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e9305004757e31aeef37a835ab826db49007fd18))
* Update rabbitmq-components.mk ([`eb71e5e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eb71e5e774ea0e01bf40888fcbde0ed7ed03e4b4))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`82ac60f`](https://github.com/rabbitmq/rabbitmq-federation/commit/82ac60fb765814fb92df2c81fbb1ce32dc657f70))
* Update rabbitmq-components.mk ([`b3c9e7e`](https://github.com/rabbitmq/rabbitmq-federation/commit/b3c9e7eecf6f9c08d87aa55e8c5c9ad80fa829f1))
* Update rabbitmq-components.mk ([`cec43ca`](https://github.com/rabbitmq/rabbitmq-federation/commit/cec43ca23b3f1da047d5d661e04ec6c63df85d75))
* Update rabbitmq-components.mk ([`08444d3`](https://github.com/rabbitmq/rabbitmq-federation/commit/08444d388c8d77fd6c8e85bb3289b0d3609b8587))
* Update rabbitmq-components.mk ([`e9fda67`](https://github.com/rabbitmq/rabbitmq-federation/commit/e9fda6790b14e12ac19952ffd01a66847412ddea))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7a26c97`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7a26c975ae809edda077fd92efc60ae47237a31e))
* Update rabbitmq-components.mk ([`8db1516`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/8db151635fde0819a6c8dc1c957d00f326e3cdab))
* Update rabbitmq-components.mk ([`6506313`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/65063135b3877b0afc79ad60c3b96f246e24e74f))
* Update rabbitmq-components.mk ([`d6ad716`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d6ad716e6ec573382daa612fb5f7586a717756c8))
* Update rabbitmq-components.mk ([`7362a34`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7362a347219807732d45686ccf395600e7cda998))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.9`:

* Remove a duplicate control_throttle ([`4ee9ac2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/4ee9ac2bb379a25144f4f8fa592cdb7510395844))
* Allow giving the peer address directly for initial_state ([`b20496b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b20496b051941b2d02263368db10e672f41f52aa))
* Use the built-in Ranch PROXY protocol support ([`d897f32`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d897f329f5e2f87f76f97b508a14bb284d3d84e3))
* Update rabbitmq-components.mk ([`a538b08`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a538b08565249fa4d73ff820e1df53eaed9d845f))
* Update rabbitmq-components.mk ([`73752fe`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/73752fe045e4557977fd4a31685700eca89a579d))
* Update rabbitmq-components.mk ([`66d15e6`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/66d15e62a604d8f04e42739b7a5377bde65df0aa))
* Update rabbitmq-components.mk ([`7e76162`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7e76162f0e5df57e606ffaaa8162d04029e17b23))
* Update rabbitmq-components.mk ([`b37b9e3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b37b9e33c74639f2c61439c2d36bc37ebc80325c))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`e1eeb2e`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/e1eeb2e2f9faafd098f547938a6095b6253ba1e4))
* Update rabbitmq-components.mk ([`5531d44`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5531d44278863f170b858b1c1a61d3039a62c5d3))
* Update rabbitmq-components.mk ([`383f8bc`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/383f8bcaf53ab47c5d889696333282dc11057067))
* Update rabbitmq-components.mk ([`3a3b921`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3a3b921960f9afbb204faabaf63a2267611698ff))
* Update rabbitmq-components.mk ([`9aeb039`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/9aeb0399440784796faf0eaa22b2fffb1d7d467f))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`5889470`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/58894702ff032c364b3f83f253d541ad9aedd639))
* Update rabbitmq-components.mk ([`6083399`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6083399c0c78e74a671929bebd6046ea16cd7f93))
* Update rabbitmq-components.mk ([`ae69d78`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/ae69d788b2de3b8fe44dca9d4bcab691646c384a))
* Update rabbitmq-components.mk ([`f610c9b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f610c9ba47eed36d2788ab89fab981b8910f472c))
* Update rabbitmq-components.mk ([`eaa2ddf`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/eaa2ddfdc812fe7de074198c490998c28e0fdf33))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`6d9c96a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/6d9c96a263d99503fdbf2acfd61448ffa511c051))
* Update rabbitmq-components.mk ([`c67fd44`](https://github.com/rabbitmq/rabbitmq-sharding/commit/c67fd4488d6fc957bd7faf0e094f8e8e0eca4de6))
* Update rabbitmq-components.mk ([`db2715a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/db2715af99475606212c1c262343a9d3587c3ff0))
* Update rabbitmq-components.mk ([`2735c33`](https://github.com/rabbitmq/rabbitmq-sharding/commit/2735c336d4c22bb8a0ee119f8897122e839d9bf7))
* Update rabbitmq-components.mk ([`bb710e7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/bb710e724a0e4c8de9f60bde3929c3cc2ee90f1b))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`04f1c72`](https://github.com/rabbitmq/rabbitmq-shovel/commit/04f1c72d16315bbc7186141c20963568934b7972))
* Update rabbitmq-components.mk ([`caa9ea4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/caa9ea4b5b4289496c9b323edc8d3521db02abcd))
* Update rabbitmq-components.mk ([`2e941ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2e941ab9521fb0e25159a26712f42e911196fce3))
* Update rabbitmq-components.mk ([`609414e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/609414e776416dcdde3299b30477c0be268c162b))
* Update rabbitmq-components.mk ([`c24c20d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c24c20d55a5591238346147f7b66dac05265086c))
* More tests that use empty publish properties ([`f5dc846`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f5dc8461f95a0ae8929dca7d5a20e41035a5d98a))
* Add a few basic tests that use blank AMQP 0-9-1 publish properties ([`582d1b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/582d1b70af3e224c6cf3da12c55bdb43a19ad0df))
* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.9`:

* Use the built-in Ranch PROXY protocol support ([`0dc2a22`](https://github.com/rabbitmq/rabbitmq-stomp/commit/0dc2a22a885d30bcbb58d44a507f11d66a5b57e8))
* Update rabbitmq-components.mk ([`4634661`](https://github.com/rabbitmq/rabbitmq-stomp/commit/463466155baedfa421893612c8456356c877b7f8))
* Update rabbitmq-components.mk ([`05ee361`](https://github.com/rabbitmq/rabbitmq-stomp/commit/05ee3612782a53afd17457c1ffe1227220f13f9c))
* Update rabbitmq-components.mk ([`e26f045`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e26f045b99b415f564843422296f481a6f312c0b))
* Update rabbitmq-components.mk ([`96b896e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/96b896eb3e3c9c22f19b7b20751d3cffb4fb36db))
* Update rabbitmq-components.mk ([`8f9d6c4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/8f9d6c4b759c0d03e3d2405bf38e904bfa82a8d5))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f529774`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f529774c5bed1e08cf2b1cebcf6a923bd0c1c43c))
* Update rabbitmq-components.mk ([`cb92e84`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cb92e847281377b48734e329555dc6a57b47889a))
* Update rabbitmq-components.mk ([`1469eae`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1469eae064a9c84b9cf80ae6a1cb5c5e1c177ddb))
* Update rabbitmq-components.mk ([`6ff31ed`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/6ff31ed7d89c95625c05605183d1fc1ea6c37b76))
* Update rabbitmq-components.mk ([`4d55df7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d55df78edf8c01e879b329f8db0449b8dfdb773))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`9212cf6`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9212cf6432c8dcc65098d9ead722eb3c8033e1a5))
* Update rabbitmq-components.mk ([`735ef85`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/735ef85c6de540efb92f32f1d27385331035e4cf))
* Update rabbitmq-components.mk ([`eb9c7cc`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/eb9c7cc6134bc456f99313f5e5f97970b9624d1e))
* Update rabbitmq-components.mk ([`9d47ec8`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9d47ec852a8a6d4ca2696e35d06553e9f6f36561))
* Update rabbitmq-components.mk ([`34b4704`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/34b4704ffd8630205c368da5035b572591e88a38))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ee571fd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ee571fd44dbf5f201ed65c85960597cf90e6faf7))
* Update rabbitmq-components.mk ([`92629d6`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/92629d6a1540890c7d096c2c1cb6900cfb33cc19))
* Update rabbitmq-components.mk ([`e2d6dbd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e2d6dbdb5c32c19683b9bb04e747b4833be65972))
* Update rabbitmq-components.mk ([`6760fc9`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6760fc9eeeda88ceba752eb3e8e95001b8ed7354))
* Update rabbitmq-components.mk ([`b0d8f77`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b0d8f778b2e979a9e3a173f1ca8d6938ade36351))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Take timeout case into account ([`b4d8ee17`](https://github.com/rabbitmq/rabbitmq-management/commit/b4d8ee1763e2dd86d903aa8685a63315ade54257))
* Update rabbitmq-components.mk ([`ed556fad`](https://github.com/rabbitmq/rabbitmq-management/commit/ed556fad7344e55c9025b66296cde3702f5e9f36))
* Update rabbitmq-components.mk ([`fa398ae7`](https://github.com/rabbitmq/rabbitmq-management/commit/fa398ae7001b46411ab299403dc3857766943f0b))
* Update rabbitmq-components.mk ([`b09e559b`](https://github.com/rabbitmq/rabbitmq-management/commit/b09e559be23b5b21005e0cda52cb420e09f50b9f))
* Update rabbitmq-components.mk ([`994d8762`](https://github.com/rabbitmq/rabbitmq-management/commit/994d876288a3f793447d46dbdc9c3f030541a73f))
* Update rabbitmq-components.mk ([`e5907534`](https://github.com/rabbitmq/rabbitmq-management/commit/e59075343d90a5b0e4dea0b515aef7773329ee69))
* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`a1a0680`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/a1a0680419e6525ef283581cd408916f6a16b77d))
* Update rabbitmq-components.mk ([`414683d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/414683d5dd9afe57017de8458ead923f2989d1ba))
* Update rabbitmq-components.mk ([`1f14fe3`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/1f14fe3f64c803e3c9a3550d50d7e74f8788845c))
* Update rabbitmq-components.mk ([`45c86c9`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/45c86c99722c9cc4a31553c24aa28a254c081683))
* Update rabbitmq-components.mk ([`8921d91`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/8921d91fdf852a6e767474be4abb480ffa8a77e1))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ce76d71`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/ce76d71d31a313465fb50662fea17d66c41b7fb9))
* Update rabbitmq-components.mk ([`65db438`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/65db438d23aa49e1c8ee21a601144f3130a49892))
* Update rabbitmq-components.mk ([`092fcb9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/092fcb9f3e2c931e5db20a765b8494ee4e3a57d8))
* Update rabbitmq-components.mk ([`8b1fb9f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/8b1fb9fcae00befb6af63554cb9633d9ca2fd23f))
* Update rabbitmq-components.mk ([`fbb1b40`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/fbb1b4034dc1c8cbbbef9fb915c5ce847e5fb17e))
* README edits ([`66f7eb8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66f7eb819b23813dba87690515567480e9a9a58a))
* Fix enabled plugin ([`5b6206a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5b6206a927a1cc46bef6715d621443a952c248cf))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`80cfd5d`](https://github.com/rabbitmq/rabbitmq-top/commit/80cfd5df54a8a3018374488318c37b48a1e5c817))
* Update rabbitmq-components.mk ([`1bbff89`](https://github.com/rabbitmq/rabbitmq-top/commit/1bbff89094fa1dd6f89f355c68fec75eb9c37cc6))
* Update rabbitmq-components.mk ([`18ee695`](https://github.com/rabbitmq/rabbitmq-top/commit/18ee6951de4018ba9b2e3f8b901a99aaa0ac5043))
* Update rabbitmq-components.mk ([`9a1de55`](https://github.com/rabbitmq/rabbitmq-top/commit/9a1de557baa9d9ea2725d784986e573d16c46554))
* Update rabbitmq-components.mk ([`b9dff90`](https://github.com/rabbitmq/rabbitmq-top/commit/b9dff90b84cd86b31aa5ded70707a937cca7c15f))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f114e2e`](https://github.com/rabbitmq/rabbitmq-tracing/commit/f114e2e38990ce81e496a4498dc1507401f34b56))
* Update rabbitmq-components.mk ([`81759e2`](https://github.com/rabbitmq/rabbitmq-tracing/commit/81759e2144af07468a1b9a4d669808e2c5b5dee0))
* Update rabbitmq-components.mk ([`c7178f1`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c7178f1b2aa17f601b7aef20eda9541028c0e58c))
* Update rabbitmq-components.mk ([`e9c93a9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/e9c93a9e89c59508e445a1129b1905ebbfc245d9))
* Update rabbitmq-components.mk ([`fea3974`](https://github.com/rabbitmq/rabbitmq-tracing/commit/fea3974951f17baa13e42ee3981731c8a59c1d7f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.9`:

* Merge pull request #51 from rabbitmq/lrb-fix-schema-port ([`db011d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/db011d34b05d6fd41f88ba75129a6b44fa2dc0b4))
* Make sure a TCP listener is started by default ([`af3ba59`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/af3ba59ab28e7518b341cc8028360a736f75595b))
* Merge pull request #49 from rabbitmq/rabbitmq-web-mqtt-48 ([`bf08830`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/bf0883099391ec5598ca68b252bf0c702b490868))
* Bring web_mqtt.ssl.ip back in this test ([`4818eb8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4818eb8922aa4c88c2ed3ba867a34e731c7fe3f3))
* Support more web_mqtt.ssl.* options, including cipher suites ([`a4646ec`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a4646ec1d5abd008513952eeb5f3ad7434b9927c))
* Add settings to disable TCP and TLS listeners explicitly ([`9e7fce6`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/9e7fce60374d2a11ccd921a58dcfbc3f48fd6d65))
* Add proxy_protocol flag to new configuration format ([`a5154b3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a5154b3869861131172cce47afe7b58a64f477bc))
* Re-merge: oass on unwrapped socket here ([`ea4e2c0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ea4e2c0d73dc67a433b6206c7122b3ef81373288))
* Compile ([`6ea7b24`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/6ea7b240ff676cc1e527a72d495c6138e16a6d85))
* Implement credits flow ([`e79e6e0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e79e6e0931ae9588b61826501c5f356a37ea6ffe))
* Drive by cosmetic changes ([`1aacc83`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/1aacc839e89bc20fd6089e75489bcd417135e81b))
* Add two missing hibernate in returned tuples ([`e18cceb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e18cceb40d4ed496fd170f8ad69f04e823b19464))
* Default to port 15675 for TLS, too ([`d1ad947`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d1ad947723d01a6166aa0065585b823e26c1c772))
* Add PROXY protocol support ([`a690c87`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a690c87c795f8a758aec95ed68a34e58bf421bcb))
* Update rabbitmq-components.mk ([`4797d32`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4797d32b7018d8f90d3cb03fdb7b929129de98ca))
* Update rabbitmq-components.mk ([`10e7403`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/10e740376617209f73b07fab194e33373a4f2791))
* Update rabbitmq-components.mk ([`d8dd0ad`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d8dd0addac40becb6fcfaafae8c5524fa7a17415))
* Update rabbitmq-components.mk ([`d5bd1ca`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d5bd1ca5ff05290a1064c1f9d400ca9946c68e16))
* Update rabbitmq-components.mk ([`641ebab`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/641ebabf2aee25272b38f069610c21880d905d1b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`dd0b215`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dd0b2158672656452e23600ff17668c9ed054f4c))
* Update rabbitmq-components.mk ([`4b7e411`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/4b7e41184ef0b1e602acbdaf43bf64689b332da8))
* Update rabbitmq-components.mk ([`debae9a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/debae9a10538e799a7113bf1f29ce282e58b30e5))
* Update rabbitmq-components.mk ([`e516fc3`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/e516fc35bc22a02f758db585bee390cfcfe290ab))
* Update rabbitmq-components.mk ([`08f0e0a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/08f0e0a3b35407261e35afac50a36600daad6d1e))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Make sure a TCP listener is started by default ([`03bbcc1`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/03bbcc149708e3a094fc5ea2c56b94be82ba0690))
* Merge pull request #106 from rabbitmq/rabbitmq-web-stomp-104 ([`eeadf77`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eeadf770315020852ca0826950f9013599f23351))
* Support more web_stomp.ssl.* options, including cipher suites ([`7f77afb`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7f77afb45382b423c139ac583d52092b26674395))
* Add settings to disable TCP and TLS listeners explicitly ([`43bd903`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/43bd9030f2fb3b9e955201b3cd31d83d19267d99))
* Close STOMP connection on termination ([`f0d2b94`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f0d2b943c5b6933e89d3da72ac136e8ca522b76e))
* Merge pull request #99 from rabbitmq/proxy-protocol-in-new-style-config ([`52a797c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/52a797c95d79b4ed8bff2b04ec660bfe6ff6c66c))
* Add PROXY protocol support ([`19dff72`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/19dff723a23d96bf0f0eea5186124b1168ffc0cf))
* Update rabbitmq-components.mk ([`1785bd6`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1785bd67711eb0a2740b3f698acc5da60ab34c94))
* Update rabbitmq-components.mk ([`7ed3319`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7ed33191e19a41b0dbde6214a80ed6d55039a73b))
* Update rabbitmq-components.mk ([`f915d2a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f915d2ab2ba4a0a54c01c248659fee744f8f1a21))
* Update rabbitmq-components.mk ([`794fc3a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/794fc3a2ebb23f360e141e3eda9b55a8172b13e5))
* Update rabbitmq-components.mk ([`38c76a4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/38c76a4ef511a423ee56cce3ad1f6ebb39d85c75))
* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`5433fad`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/5433fada5e33f218e7e0c94889b8bbf48476ba4d))
* Update rabbitmq-components.mk ([`974eade`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/974eade0e84df66e90bddb0de21b2f51434d524d))
* Update rabbitmq-components.mk ([`16abd7e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/16abd7e05e0a66215df1e04ff8250e3b0d9c1ce6))
* Update rabbitmq-components.mk ([`f987696`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/f987696a511df12c3a71358d793db4558228b446))
* Update rabbitmq-components.mk ([`755410c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/755410caac14597d299445837dc32eb445008740))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7d856fb`](https://github.com/rabbitmq/rabbitmq-aws/commit/7d856fb8ef899939629182467fc3a55c46e4a710))
* Update rabbitmq-components.mk ([`9ee7aa3`](https://github.com/rabbitmq/rabbitmq-aws/commit/9ee7aa304acaa298c528191dee237cedde44fa73))
* Update rabbitmq-components.mk ([`4f7abc3`](https://github.com/rabbitmq/rabbitmq-aws/commit/4f7abc3378de45d54a5c78f71a5518bffd496d15))
* Update rabbitmq-components.mk ([`f21508e`](https://github.com/rabbitmq/rabbitmq-aws/commit/f21508e8ad4fb31dbae091af0aecea08fae616da))
* Update rabbitmq-components.mk ([`5261a01`](https://github.com/rabbitmq/rabbitmq-aws/commit/5261a01c240a03b51968ed02fccb25307ab2f688))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ec4baa2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/ec4baa2404a508f0035c407318cd045475509d24))
* Update rabbitmq-components.mk ([`a2546aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/a2546aa426110f217a4737bc27dea64f5d49c369))
* Update rabbitmq-components.mk ([`09f7c37`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/09f7c3787cbcab1b758a4e35911df2aa9a4b7b7a))
* Update rabbitmq-components.mk ([`4cc0e71`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4cc0e7103dc7b2b33c5146df99acbb26b98a0884))
* Update rabbitmq-components.mk ([`2f1a6d5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2f1a6d5aab6c6650a8214781ce3c41703957ea32))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`4012133`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/401213300730436f532b5bdb40bdb9b883218eef))
* Update rabbitmq-components.mk ([`0e3665b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0e3665b3c5016a774e1ed9031d4b710feededa9f))
* Update rabbitmq-components.mk ([`391dda0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/391dda089c93aad91213e4a785c4bf124c179cc1))
* Update rabbitmq-components.mk ([`a7ee71c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/a7ee71c60ab3a7f20425bd98318ae38303f26623))
* Update rabbitmq-components.mk ([`3c25c7c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3c25c7cb661e2479b85a09cc5593322da7ce5ef1))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b3765ae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b3765ae7e5ae2322b37d4d2d92e4c630824d3401))
* Update rabbitmq-components.mk ([`3b369a4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3b369a4f13f181c65ac28929c020352cd97f5ba3))
* Update rabbitmq-components.mk ([`6dba0fb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/6dba0fbeead49a86ea7c51af1cf667e7aa0b6255))
* Update rabbitmq-components.mk ([`bbf2f72`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bbf2f72823d83a1c1ad46a1783fcc5d16585d407))
* Update rabbitmq-components.mk ([`4877246`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4877246634d6f3480ebc2d2a676a99abd4c4bbe8))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`298ffee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/298ffeeb47429f0844e97c738a41a013f2d70f6f))
* Update rabbitmq-components.mk ([`10ba670`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/10ba6702d148e7e3024c0e7f20c616c62b1c4e12))
* Update rabbitmq-components.mk ([`de36840`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/de36840e17a0ff4a1111a086fa598269ee7ce1a9))
* Update rabbitmq-components.mk ([`5ac8344`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ac8344c1f4924f1f1437d74fb7d54285ec52422))
* Update rabbitmq-components.mk ([`bcd7d21`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bcd7d211148a8083eb6fef1cb1a1d2a7676ac33f))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b0e9cf4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b0e9cf4eb4ccbdf38fe1375dbb8406ca4ee4b8ad))
* Update rabbitmq-components.mk ([`305ae35`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/305ae35c895212e3300df95aa204f8587e92d2cd))
* Update rabbitmq-components.mk ([`63ba900`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/63ba9005805eec2dba0555e2196129e6af53e02e))
* Update rabbitmq-components.mk ([`b96dcad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b96dcad81e9959476c2e33e8699450bf48088d56))
* Update rabbitmq-components.mk ([`cfbcbad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/cfbcbad07bc29a5bd4caed11ad2958dd33b1d6d9))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`d1c127b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d1c127b600024d26a6e6897949845cbb49814e59))
* Update rabbitmq-components.mk ([`a587de5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a587de579a7b292513e841592b3a2dd880bd3e84))
* Update rabbitmq-components.mk ([`f6a6a9a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f6a6a9aff0b83fdc5c04fabf26b8ea3124425edc))
* Update rabbitmq-components.mk ([`ef634ad`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef634adfbd18c319d1218de6e9682aaff280c7bd))
* Update rabbitmq-components.mk ([`0e5b570`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0e5b57061d2c4aabb894b6606246f92c755dc06c))
* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))

# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* Remove a macro related to the removed truncate module ([`5235b75`](https://github.com/rabbitmq/rabbitmq-common/commit/5235b752bad24f8a7dbbcfa54c20c1163576b91a))
* Stop microstate accounting after sampling ([`57eeaa4`](https://github.com/rabbitmq/rabbitmq-common/commit/57eeaa433ff44a4a62a8b7a27b0426ad4d7ff51e))
* Introduce rabbit_runtime ([`78e0a8e`](https://github.com/rabbitmq/rabbitmq-common/commit/78e0a8e38470fea1b68a8e817cc12f690dfa892a))
* rabbitmq-hexpm.mk: Switch to hexpm-cli 0.2.0 ([`9e52134`](https://github.com/rabbitmq/rabbitmq-common/commit/9e5213456c388c9555fa2e2bd958180d945796aa))
* Add a macro to identify processes in Looking Glass ([`4d517e2`](https://github.com/rabbitmq/rabbitmq-common/commit/4d517e239f26bac7490a5ac4b36b23bc0d9e3e59))
* Support rabbit_proxy_socket tuples in rabbit_net:getstat/2 ([`4154987`](https://github.com/rabbitmq/rabbitmq-common/commit/41549878a3030ce534bdc4fa94c3fa6e8168fc57))
* Use the built-in Ranch PROXY protocol support ([`fd50f08`](https://github.com/rabbitmq/rabbitmq-common/commit/fd50f08d5a87f3908ec2c373096ae583d72ba93f))
* rabbitmq_clusterer has been out of support since 3.7.0 ([`0f7dfec`](https://github.com/rabbitmq/rabbitmq-common/commit/0f7dfecc87dfe31f1031c9f523dc60f213fc3640))
* rabbitmq_management_visualiser has been unsupported since 3.7.0 ([`409cb8b`](https://github.com/rabbitmq/rabbitmq-common/commit/409cb8b42a6f3d8f4f76183c24a95cfce1f7c73d))
* Restore the Ra dependency ([`32ba4fb`](https://github.com/rabbitmq/rabbitmq-common/commit/32ba4fb1082a8460367e26abf6a37856d3a4ea62))
* Update rabbitmq-components.mk ([`414f0bb`](https://github.com/rabbitmq/rabbitmq-common/commit/414f0bbbc26b6b8e97612f3da663606529a335bb))
* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* Remove the unused truncate module ([`795141ab6`](https://github.com/rabbitmq/rabbitmq-server/commit/795141ab6a5c10607aa9ab59c44f133e17af52bb))
* Add awk rule for new mandoc "Bd Bd-indent" class ([`907917d0a`](https://github.com/rabbitmq/rabbitmq-server/commit/907917d0a084a597dae38eb25a848628067a5f58))
* Document new cli switches ([`124d1d0d5`](https://github.com/rabbitmq/rabbitmq-server/commit/124d1d0d54e8754199ebaeca993705af0013a6f0))
* Add code to enforce deadline when getting channel info items. Standardize return value from info gen_server handler ([`f116fc10c`](https://github.com/rabbitmq/rabbitmq-server/commit/f116fc10caf0fd692ba5a3253c32736d66ec161b))
* Explain how man pages are generated ([`96e8c5039`](https://github.com/rabbitmq/rabbitmq-server/commit/96e8c5039018baf9008a456ec976909b938029df))
* Use the built-in Ranch PROXY protocol support ([`d77e11531`](https://github.com/rabbitmq/rabbitmq-server/commit/d77e11531f8477d1662d6ed42e93c411e9203982))
* Update rabbitmq-components.mk ([`076d1282f`](https://github.com/rabbitmq/rabbitmq-server/commit/076d1282f04bd11b6719ab82286f8a18993833d7))
* Update rabbitmq-components.mk ([`7c36f2699`](https://github.com/rabbitmq/rabbitmq-server/commit/7c36f269962a4e75914c4109ccd7ae6cb184c04b))
* Update rabbitmq-components.mk ([`cf14c1587`](https://github.com/rabbitmq/rabbitmq-server/commit/cf14c15875f1a2eb7539353bae7cdca839b5197c))
* Update rabbitmq-components.mk ([`93702bca7`](https://github.com/rabbitmq/rabbitmq-server/commit/93702bca70be2b22893cd27e3e0320e16357b112))
* Update rabbitmq-components.mk ([`7ec82cd3d`](https://github.com/rabbitmq/rabbitmq-server/commit/7ec82cd3da7f701ece5bc4e992acf1b7351c7be6))
* plugins_dist_dir/0 => plugins_dir/0 ([`1fa96f8a9`](https://github.com/rabbitmq/rabbitmq-server/commit/1fa96f8a9bdee8ca7f22345673386d4d5921339d))
* rabbitmq_plugins: export plugins_dist_dir/0, plugins_expand_dir/0, introduce enabled_plugins_file/0 ([`1dfc44a2f`](https://github.com/rabbitmq/rabbitmq-server/commit/1dfc44a2f898819eee6a1f07da8bfbf3015b9865))
* Contributors are welcome on the mailing list ([`1af6e96e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1af6e96e0c7661089b78c390e7ba5666068f3347))
* README updates ([`e1fdcc52a`](https://github.com/rabbitmq/rabbitmq-server/commit/e1fdcc52a5af371bd61fd6060cbad88b1b491ce5))
* Update rabbitmq.conf.example for #1784 ([`f14f48bbb`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f48bbb1b922b5809bd1aa82bbf3f3c035d52d))
* Make it possible to configure kernel.inet_dist_listen_{min,max} via new style config ([`4c5a11364`](https://github.com/rabbitmq/rabbitmq-server/commit/4c5a11364b8610b9f259f5e2a8f70a11ada56666))
* Don't force -q in rabbitmq-plugins ([`aa0aba891`](https://github.com/rabbitmq/rabbitmq-server/commit/aa0aba89194fc97df107f790c7dc27001fb5a56e))
* Don't force --formatter=plugins on rabbitmq-plugins commands ([`d44ab5a3e`](https://github.com/rabbitmq/rabbitmq-server/commit/d44ab5a3ee93e6378f7be8f2092f0aa7b56c8701))
* Merge pull request #1776 from rabbitmq/rabbitmq-cli-276 ([`89ee42bab`](https://github.com/rabbitmq/rabbitmq-server/commit/89ee42bab64307490525dcb52ae23dc6177f3ae4))
* Merge pull request #1778 from rabbitmq/rabbitmq-server-1777 ([`ae2d2818f`](https://github.com/rabbitmq/rabbitmq-server/commit/ae2d2818ff34c3f02e3430f1882fea471024c367))
* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7a54932`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/7a549322c565670c9c8e051e9812ef5bd081a2cf))
* Update rabbitmq-components.mk ([`f478efe`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f478efe0b146821419329f8b3a5d1afc28c06baf))
* Update rabbitmq-components.mk ([`b68ccce`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/b68cccedffbc31b6231fd4512a1d220c00da7a76))
* Update rabbitmq-components.mk ([`6d8ad5d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6d8ad5dc03b553e5b40244c6c52c143b6b675107))
* Update rabbitmq-components.mk ([`311fdc7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/311fdc7fcb7f8e259833b5519491c002785d30b3))
* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b0a5685`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/b0a5685ddd96bfa0737ffb59f50e279b79ebab4f))
* Update rabbitmq-components.mk ([`e866854`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/e866854ba22d1e7bf672ef8fee6ceabd52e760dc))
* Update rabbitmq-components.mk ([`50f3e48`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/50f3e48267fe3de7e5515ff183d139a77c94d5ef))
* Update rabbitmq-components.mk ([`c94062c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c94062ce019b6bd2331bdd8eae60e5573b7d83b9))
* Update rabbitmq-components.mk ([`a113793`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a1137937bdb38aab47e48bead91a26cb34020e09))
* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b3862f8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b3862f8792c8c4bab5a7625b41c0e2d0d5d6d073))
* Update rabbitmq-components.mk ([`abd9b4d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/abd9b4d7b499346bc46bc40d9e5587aa5da19b17))
* Update rabbitmq-components.mk ([`84daae6`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/84daae6fce4e9c96e50a142feec42a97054beea1))
* Update rabbitmq-components.mk ([`4d1b4b2`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/4d1b4b2b0efb61bc9f1b70c8893c9cb7d66698c8))
* Update rabbitmq-components.mk ([`8bd158a`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8bd158ae0da6c7246545a125ce1ad63b326ba37d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b4635a0`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b4635a0ce67312870babec4df24225d56008f0f1))
* Update rabbitmq-components.mk ([`e631c5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/e631c5f644747a517606dbe74707436089423022))
* Update rabbitmq-components.mk ([`a1e8ba1`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a1e8ba181d2761c119c186c3fcf44a7155634b99))
* Update rabbitmq-components.mk ([`15b159d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/15b159da4db10117ed638dbbb636ac1372d7e29a))
* Update rabbitmq-components.mk ([`8142240`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/8142240b50700c7c8b437c01dd55fcde83f4d38e))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f39d691`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f39d691837122981b04c01c813bf31006d4df53a))
* Update rabbitmq-components.mk ([`de4b08d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/de4b08d8aa44550f7acf21bbd3ea5fc0819a5bf7))
* Update rabbitmq-components.mk ([`f77c2e8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f77c2e8b05b43c244ef02f849930d7c75afb1f79))
* Update rabbitmq-components.mk ([`0c68291`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0c682913a12560b9dd022fbf041efc5f77589aa9))
* Update rabbitmq-components.mk ([`a7d481c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a7d481c85f10fbdb3bfde04c93173d5f9abf745c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`c1e962a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1e962a00b20aa9a3cdc31e8e21496501e1564cb))
* Update rabbitmq-components.mk ([`9d35a8b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9d35a8b87814e79b03af778ead8bc4055e87b3c0))
* Update rabbitmq-components.mk ([`b3ba2b5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b3ba2b5b6a2a3e81cfe185db989551890cb44661))
* Update rabbitmq-components.mk ([`3c83f21`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3c83f219f219c4dde0754e7dc9f2e83c676594d5))
* Update rabbitmq-components.mk ([`f20a043`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/f20a04357eb20954644c3b23b11ee6d480ae2813))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b731677`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b7316773474dd854751a2b3c32494d9e3aefa7bc))
* Update rabbitmq-components.mk ([`c71fe26`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c71fe26a7f2239f1b6b5385922213375b0155aeb))
* Update rabbitmq-components.mk ([`4e50708`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/4e507087076f06dc8da5c3ac7ae7a36c217bb82f))
* Update rabbitmq-components.mk ([`e426b50`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e426b50a5b98891168ac3f8f5569f92a342370e6))
* Update rabbitmq-components.mk ([`bf7857f`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/bf7857f2740066a13977d12ad84f497356d6392a))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`dc2a4d6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dc2a4d68f7f9bc37b136aeb7355542f59c4be8a9))
* Update rabbitmq-components.mk ([`9d4d5eb`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9d4d5eb417f7b6451e3e39e26f42513308d4b4a9))
* Update rabbitmq-components.mk ([`c324b5c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c324b5cded06c4317f4479d2641e82d42f4e6c00))
* Update rabbitmq-components.mk ([`b18cbd6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b18cbd673fe3fa45f74764d64c1250c45b25936c))
* Update rabbitmq-components.mk ([`72e4f25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/72e4f255ac99d2a148c4c702cd88a8b42360d5e3))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f112b00`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f112b00e774dfb6d50097ee03f5698b32766ce27))
* Update rabbitmq-components.mk ([`1737752`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/17377524619299e66a4523b89a7160529418b5d8))
* Update rabbitmq-components.mk ([`1ffbd73`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/1ffbd7325b5f415792ecbc1ab042cbfe9c356056))
* Update rabbitmq-components.mk ([`e930500`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e9305004757e31aeef37a835ab826db49007fd18))
* Update rabbitmq-components.mk ([`eb71e5e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eb71e5e774ea0e01bf40888fcbde0ed7ed03e4b4))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`82ac60f`](https://github.com/rabbitmq/rabbitmq-federation/commit/82ac60fb765814fb92df2c81fbb1ce32dc657f70))
* Update rabbitmq-components.mk ([`b3c9e7e`](https://github.com/rabbitmq/rabbitmq-federation/commit/b3c9e7eecf6f9c08d87aa55e8c5c9ad80fa829f1))
* Update rabbitmq-components.mk ([`cec43ca`](https://github.com/rabbitmq/rabbitmq-federation/commit/cec43ca23b3f1da047d5d661e04ec6c63df85d75))
* Update rabbitmq-components.mk ([`08444d3`](https://github.com/rabbitmq/rabbitmq-federation/commit/08444d388c8d77fd6c8e85bb3289b0d3609b8587))
* Update rabbitmq-components.mk ([`e9fda67`](https://github.com/rabbitmq/rabbitmq-federation/commit/e9fda6790b14e12ac19952ffd01a66847412ddea))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7a26c97`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7a26c975ae809edda077fd92efc60ae47237a31e))
* Update rabbitmq-components.mk ([`8db1516`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/8db151635fde0819a6c8dc1c957d00f326e3cdab))
* Update rabbitmq-components.mk ([`6506313`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/65063135b3877b0afc79ad60c3b96f246e24e74f))
* Update rabbitmq-components.mk ([`d6ad716`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d6ad716e6ec573382daa612fb5f7586a717756c8))
* Update rabbitmq-components.mk ([`7362a34`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7362a347219807732d45686ccf395600e7cda998))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.9`:

* Remove a duplicate control_throttle ([`4ee9ac2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/4ee9ac2bb379a25144f4f8fa592cdb7510395844))
* Allow giving the peer address directly for initial_state ([`b20496b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b20496b051941b2d02263368db10e672f41f52aa))
* Use the built-in Ranch PROXY protocol support ([`d897f32`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d897f329f5e2f87f76f97b508a14bb284d3d84e3))
* Update rabbitmq-components.mk ([`a538b08`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a538b08565249fa4d73ff820e1df53eaed9d845f))
* Update rabbitmq-components.mk ([`73752fe`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/73752fe045e4557977fd4a31685700eca89a579d))
* Update rabbitmq-components.mk ([`66d15e6`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/66d15e62a604d8f04e42739b7a5377bde65df0aa))
* Update rabbitmq-components.mk ([`7e76162`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7e76162f0e5df57e606ffaaa8162d04029e17b23))
* Update rabbitmq-components.mk ([`b37b9e3`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b37b9e33c74639f2c61439c2d36bc37ebc80325c))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`e1eeb2e`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/e1eeb2e2f9faafd098f547938a6095b6253ba1e4))
* Update rabbitmq-components.mk ([`5531d44`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5531d44278863f170b858b1c1a61d3039a62c5d3))
* Update rabbitmq-components.mk ([`383f8bc`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/383f8bcaf53ab47c5d889696333282dc11057067))
* Update rabbitmq-components.mk ([`3a3b921`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3a3b921960f9afbb204faabaf63a2267611698ff))
* Update rabbitmq-components.mk ([`9aeb039`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/9aeb0399440784796faf0eaa22b2fffb1d7d467f))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`5889470`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/58894702ff032c364b3f83f253d541ad9aedd639))
* Update rabbitmq-components.mk ([`6083399`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6083399c0c78e74a671929bebd6046ea16cd7f93))
* Update rabbitmq-components.mk ([`ae69d78`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/ae69d788b2de3b8fe44dca9d4bcab691646c384a))
* Update rabbitmq-components.mk ([`f610c9b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f610c9ba47eed36d2788ab89fab981b8910f472c))
* Update rabbitmq-components.mk ([`eaa2ddf`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/eaa2ddfdc812fe7de074198c490998c28e0fdf33))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`6d9c96a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/6d9c96a263d99503fdbf2acfd61448ffa511c051))
* Update rabbitmq-components.mk ([`c67fd44`](https://github.com/rabbitmq/rabbitmq-sharding/commit/c67fd4488d6fc957bd7faf0e094f8e8e0eca4de6))
* Update rabbitmq-components.mk ([`db2715a`](https://github.com/rabbitmq/rabbitmq-sharding/commit/db2715af99475606212c1c262343a9d3587c3ff0))
* Update rabbitmq-components.mk ([`2735c33`](https://github.com/rabbitmq/rabbitmq-sharding/commit/2735c336d4c22bb8a0ee119f8897122e839d9bf7))
* Update rabbitmq-components.mk ([`bb710e7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/bb710e724a0e4c8de9f60bde3929c3cc2ee90f1b))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`04f1c72`](https://github.com/rabbitmq/rabbitmq-shovel/commit/04f1c72d16315bbc7186141c20963568934b7972))
* Update rabbitmq-components.mk ([`caa9ea4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/caa9ea4b5b4289496c9b323edc8d3521db02abcd))
* Update rabbitmq-components.mk ([`2e941ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2e941ab9521fb0e25159a26712f42e911196fce3))
* Update rabbitmq-components.mk ([`609414e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/609414e776416dcdde3299b30477c0be268c162b))
* Update rabbitmq-components.mk ([`c24c20d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c24c20d55a5591238346147f7b66dac05265086c))
* More tests that use empty publish properties ([`f5dc846`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f5dc8461f95a0ae8929dca7d5a20e41035a5d98a))
* Add a few basic tests that use blank AMQP 0-9-1 publish properties ([`582d1b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/582d1b70af3e224c6cf3da12c55bdb43a19ad0df))
* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.9`:

* Use the built-in Ranch PROXY protocol support ([`0dc2a22`](https://github.com/rabbitmq/rabbitmq-stomp/commit/0dc2a22a885d30bcbb58d44a507f11d66a5b57e8))
* Update rabbitmq-components.mk ([`4634661`](https://github.com/rabbitmq/rabbitmq-stomp/commit/463466155baedfa421893612c8456356c877b7f8))
* Update rabbitmq-components.mk ([`05ee361`](https://github.com/rabbitmq/rabbitmq-stomp/commit/05ee3612782a53afd17457c1ffe1227220f13f9c))
* Update rabbitmq-components.mk ([`e26f045`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e26f045b99b415f564843422296f481a6f312c0b))
* Update rabbitmq-components.mk ([`96b896e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/96b896eb3e3c9c22f19b7b20751d3cffb4fb36db))
* Update rabbitmq-components.mk ([`8f9d6c4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/8f9d6c4b759c0d03e3d2405bf38e904bfa82a8d5))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f529774`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/f529774c5bed1e08cf2b1cebcf6a923bd0c1c43c))
* Update rabbitmq-components.mk ([`cb92e84`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cb92e847281377b48734e329555dc6a57b47889a))
* Update rabbitmq-components.mk ([`1469eae`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1469eae064a9c84b9cf80ae6a1cb5c5e1c177ddb))
* Update rabbitmq-components.mk ([`6ff31ed`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/6ff31ed7d89c95625c05605183d1fc1ea6c37b76))
* Update rabbitmq-components.mk ([`4d55df7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d55df78edf8c01e879b329f8db0449b8dfdb773))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`9212cf6`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9212cf6432c8dcc65098d9ead722eb3c8033e1a5))
* Update rabbitmq-components.mk ([`735ef85`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/735ef85c6de540efb92f32f1d27385331035e4cf))
* Update rabbitmq-components.mk ([`eb9c7cc`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/eb9c7cc6134bc456f99313f5e5f97970b9624d1e))
* Update rabbitmq-components.mk ([`9d47ec8`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9d47ec852a8a6d4ca2696e35d06553e9f6f36561))
* Update rabbitmq-components.mk ([`34b4704`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/34b4704ffd8630205c368da5035b572591e88a38))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ee571fd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ee571fd44dbf5f201ed65c85960597cf90e6faf7))
* Update rabbitmq-components.mk ([`92629d6`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/92629d6a1540890c7d096c2c1cb6900cfb33cc19))
* Update rabbitmq-components.mk ([`e2d6dbd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e2d6dbdb5c32c19683b9bb04e747b4833be65972))
* Update rabbitmq-components.mk ([`6760fc9`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6760fc9eeeda88ceba752eb3e8e95001b8ed7354))
* Update rabbitmq-components.mk ([`b0d8f77`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b0d8f778b2e979a9e3a173f1ca8d6938ade36351))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Take timeout case into account ([`b4d8ee17`](https://github.com/rabbitmq/rabbitmq-management/commit/b4d8ee1763e2dd86d903aa8685a63315ade54257))
* Update rabbitmq-components.mk ([`ed556fad`](https://github.com/rabbitmq/rabbitmq-management/commit/ed556fad7344e55c9025b66296cde3702f5e9f36))
* Update rabbitmq-components.mk ([`fa398ae7`](https://github.com/rabbitmq/rabbitmq-management/commit/fa398ae7001b46411ab299403dc3857766943f0b))
* Update rabbitmq-components.mk ([`b09e559b`](https://github.com/rabbitmq/rabbitmq-management/commit/b09e559be23b5b21005e0cda52cb420e09f50b9f))
* Update rabbitmq-components.mk ([`994d8762`](https://github.com/rabbitmq/rabbitmq-management/commit/994d876288a3f793447d46dbdc9c3f030541a73f))
* Update rabbitmq-components.mk ([`e5907534`](https://github.com/rabbitmq/rabbitmq-management/commit/e59075343d90a5b0e4dea0b515aef7773329ee69))
* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`a1a0680`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/a1a0680419e6525ef283581cd408916f6a16b77d))
* Update rabbitmq-components.mk ([`414683d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/414683d5dd9afe57017de8458ead923f2989d1ba))
* Update rabbitmq-components.mk ([`1f14fe3`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/1f14fe3f64c803e3c9a3550d50d7e74f8788845c))
* Update rabbitmq-components.mk ([`45c86c9`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/45c86c99722c9cc4a31553c24aa28a254c081683))
* Update rabbitmq-components.mk ([`8921d91`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/8921d91fdf852a6e767474be4abb480ffa8a77e1))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ce76d71`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/ce76d71d31a313465fb50662fea17d66c41b7fb9))
* Update rabbitmq-components.mk ([`65db438`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/65db438d23aa49e1c8ee21a601144f3130a49892))
* Update rabbitmq-components.mk ([`092fcb9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/092fcb9f3e2c931e5db20a765b8494ee4e3a57d8))
* Update rabbitmq-components.mk ([`8b1fb9f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/8b1fb9fcae00befb6af63554cb9633d9ca2fd23f))
* Update rabbitmq-components.mk ([`fbb1b40`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/fbb1b4034dc1c8cbbbef9fb915c5ce847e5fb17e))
* README edits ([`66f7eb8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66f7eb819b23813dba87690515567480e9a9a58a))
* Fix enabled plugin ([`5b6206a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5b6206a927a1cc46bef6715d621443a952c248cf))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`80cfd5d`](https://github.com/rabbitmq/rabbitmq-top/commit/80cfd5df54a8a3018374488318c37b48a1e5c817))
* Update rabbitmq-components.mk ([`1bbff89`](https://github.com/rabbitmq/rabbitmq-top/commit/1bbff89094fa1dd6f89f355c68fec75eb9c37cc6))
* Update rabbitmq-components.mk ([`18ee695`](https://github.com/rabbitmq/rabbitmq-top/commit/18ee6951de4018ba9b2e3f8b901a99aaa0ac5043))
* Update rabbitmq-components.mk ([`9a1de55`](https://github.com/rabbitmq/rabbitmq-top/commit/9a1de557baa9d9ea2725d784986e573d16c46554))
* Update rabbitmq-components.mk ([`b9dff90`](https://github.com/rabbitmq/rabbitmq-top/commit/b9dff90b84cd86b31aa5ded70707a937cca7c15f))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`f114e2e`](https://github.com/rabbitmq/rabbitmq-tracing/commit/f114e2e38990ce81e496a4498dc1507401f34b56))
* Update rabbitmq-components.mk ([`81759e2`](https://github.com/rabbitmq/rabbitmq-tracing/commit/81759e2144af07468a1b9a4d669808e2c5b5dee0))
* Update rabbitmq-components.mk ([`c7178f1`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c7178f1b2aa17f601b7aef20eda9541028c0e58c))
* Update rabbitmq-components.mk ([`e9c93a9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/e9c93a9e89c59508e445a1129b1905ebbfc245d9))
* Update rabbitmq-components.mk ([`fea3974`](https://github.com/rabbitmq/rabbitmq-tracing/commit/fea3974951f17baa13e42ee3981731c8a59c1d7f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.9`:

* Merge pull request #51 from rabbitmq/lrb-fix-schema-port ([`db011d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/db011d34b05d6fd41f88ba75129a6b44fa2dc0b4))
* Make sure a TCP listener is started by default ([`af3ba59`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/af3ba59ab28e7518b341cc8028360a736f75595b))
* Merge pull request #49 from rabbitmq/rabbitmq-web-mqtt-48 ([`bf08830`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/bf0883099391ec5598ca68b252bf0c702b490868))
* Bring web_mqtt.ssl.ip back in this test ([`4818eb8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4818eb8922aa4c88c2ed3ba867a34e731c7fe3f3))
* Support more web_mqtt.ssl.* options, including cipher suites ([`a4646ec`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a4646ec1d5abd008513952eeb5f3ad7434b9927c))
* Add settings to disable TCP and TLS listeners explicitly ([`9e7fce6`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/9e7fce60374d2a11ccd921a58dcfbc3f48fd6d65))
* Add proxy_protocol flag to new configuration format ([`a5154b3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a5154b3869861131172cce47afe7b58a64f477bc))
* Re-merge: oass on unwrapped socket here ([`ea4e2c0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ea4e2c0d73dc67a433b6206c7122b3ef81373288))
* Compile ([`6ea7b24`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/6ea7b240ff676cc1e527a72d495c6138e16a6d85))
* Implement credits flow ([`e79e6e0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e79e6e0931ae9588b61826501c5f356a37ea6ffe))
* Drive by cosmetic changes ([`1aacc83`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/1aacc839e89bc20fd6089e75489bcd417135e81b))
* Add two missing hibernate in returned tuples ([`e18cceb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e18cceb40d4ed496fd170f8ad69f04e823b19464))
* Default to port 15675 for TLS, too ([`d1ad947`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d1ad947723d01a6166aa0065585b823e26c1c772))
* Add PROXY protocol support ([`a690c87`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a690c87c795f8a758aec95ed68a34e58bf421bcb))
* Update rabbitmq-components.mk ([`4797d32`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4797d32b7018d8f90d3cb03fdb7b929129de98ca))
* Update rabbitmq-components.mk ([`10e7403`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/10e740376617209f73b07fab194e33373a4f2791))
* Update rabbitmq-components.mk ([`d8dd0ad`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d8dd0addac40becb6fcfaafae8c5524fa7a17415))
* Update rabbitmq-components.mk ([`d5bd1ca`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d5bd1ca5ff05290a1064c1f9d400ca9946c68e16))
* Update rabbitmq-components.mk ([`641ebab`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/641ebabf2aee25272b38f069610c21880d905d1b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`dd0b215`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dd0b2158672656452e23600ff17668c9ed054f4c))
* Update rabbitmq-components.mk ([`4b7e411`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/4b7e41184ef0b1e602acbdaf43bf64689b332da8))
* Update rabbitmq-components.mk ([`debae9a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/debae9a10538e799a7113bf1f29ce282e58b30e5))
* Update rabbitmq-components.mk ([`e516fc3`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/e516fc35bc22a02f758db585bee390cfcfe290ab))
* Update rabbitmq-components.mk ([`08f0e0a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/08f0e0a3b35407261e35afac50a36600daad6d1e))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Make sure a TCP listener is started by default ([`03bbcc1`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/03bbcc149708e3a094fc5ea2c56b94be82ba0690))
* Merge pull request #106 from rabbitmq/rabbitmq-web-stomp-104 ([`eeadf77`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/eeadf770315020852ca0826950f9013599f23351))
* Support more web_stomp.ssl.* options, including cipher suites ([`7f77afb`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7f77afb45382b423c139ac583d52092b26674395))
* Add settings to disable TCP and TLS listeners explicitly ([`43bd903`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/43bd9030f2fb3b9e955201b3cd31d83d19267d99))
* Close STOMP connection on termination ([`f0d2b94`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f0d2b943c5b6933e89d3da72ac136e8ca522b76e))
* Merge pull request #99 from rabbitmq/proxy-protocol-in-new-style-config ([`52a797c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/52a797c95d79b4ed8bff2b04ec660bfe6ff6c66c))
* Add PROXY protocol support ([`19dff72`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/19dff723a23d96bf0f0eea5186124b1168ffc0cf))
* Update rabbitmq-components.mk ([`1785bd6`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1785bd67711eb0a2740b3f698acc5da60ab34c94))
* Update rabbitmq-components.mk ([`7ed3319`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7ed33191e19a41b0dbde6214a80ed6d55039a73b))
* Update rabbitmq-components.mk ([`f915d2a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/f915d2ab2ba4a0a54c01c248659fee744f8f1a21))
* Update rabbitmq-components.mk ([`794fc3a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/794fc3a2ebb23f360e141e3eda9b55a8172b13e5))
* Update rabbitmq-components.mk ([`38c76a4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/38c76a4ef511a423ee56cce3ad1f6ebb39d85c75))
* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`5433fad`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/5433fada5e33f218e7e0c94889b8bbf48476ba4d))
* Update rabbitmq-components.mk ([`974eade`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/974eade0e84df66e90bddb0de21b2f51434d524d))
* Update rabbitmq-components.mk ([`16abd7e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/16abd7e05e0a66215df1e04ff8250e3b0d9c1ce6))
* Update rabbitmq-components.mk ([`f987696`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/f987696a511df12c3a71358d793db4558228b446))
* Update rabbitmq-components.mk ([`755410c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/755410caac14597d299445837dc32eb445008740))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`7d856fb`](https://github.com/rabbitmq/rabbitmq-aws/commit/7d856fb8ef899939629182467fc3a55c46e4a710))
* Update rabbitmq-components.mk ([`9ee7aa3`](https://github.com/rabbitmq/rabbitmq-aws/commit/9ee7aa304acaa298c528191dee237cedde44fa73))
* Update rabbitmq-components.mk ([`4f7abc3`](https://github.com/rabbitmq/rabbitmq-aws/commit/4f7abc3378de45d54a5c78f71a5518bffd496d15))
* Update rabbitmq-components.mk ([`f21508e`](https://github.com/rabbitmq/rabbitmq-aws/commit/f21508e8ad4fb31dbae091af0aecea08fae616da))
* Update rabbitmq-components.mk ([`5261a01`](https://github.com/rabbitmq/rabbitmq-aws/commit/5261a01c240a03b51968ed02fccb25307ab2f688))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`ec4baa2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/ec4baa2404a508f0035c407318cd045475509d24))
* Update rabbitmq-components.mk ([`a2546aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/a2546aa426110f217a4737bc27dea64f5d49c369))
* Update rabbitmq-components.mk ([`09f7c37`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/09f7c3787cbcab1b758a4e35911df2aa9a4b7b7a))
* Update rabbitmq-components.mk ([`4cc0e71`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4cc0e7103dc7b2b33c5146df99acbb26b98a0884))
* Update rabbitmq-components.mk ([`2f1a6d5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2f1a6d5aab6c6650a8214781ce3c41703957ea32))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`4012133`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/401213300730436f532b5bdb40bdb9b883218eef))
* Update rabbitmq-components.mk ([`0e3665b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0e3665b3c5016a774e1ed9031d4b710feededa9f))
* Update rabbitmq-components.mk ([`391dda0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/391dda089c93aad91213e4a785c4bf124c179cc1))
* Update rabbitmq-components.mk ([`a7ee71c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/a7ee71c60ab3a7f20425bd98318ae38303f26623))
* Update rabbitmq-components.mk ([`3c25c7c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3c25c7cb661e2479b85a09cc5593322da7ce5ef1))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b3765ae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b3765ae7e5ae2322b37d4d2d92e4c630824d3401))
* Update rabbitmq-components.mk ([`3b369a4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3b369a4f13f181c65ac28929c020352cd97f5ba3))
* Update rabbitmq-components.mk ([`6dba0fb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/6dba0fbeead49a86ea7c51af1cf667e7aa0b6255))
* Update rabbitmq-components.mk ([`bbf2f72`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bbf2f72823d83a1c1ad46a1783fcc5d16585d407))
* Update rabbitmq-components.mk ([`4877246`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4877246634d6f3480ebc2d2a676a99abd4c4bbe8))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`298ffee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/298ffeeb47429f0844e97c738a41a013f2d70f6f))
* Update rabbitmq-components.mk ([`10ba670`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/10ba6702d148e7e3024c0e7f20c616c62b1c4e12))
* Update rabbitmq-components.mk ([`de36840`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/de36840e17a0ff4a1111a086fa598269ee7ce1a9))
* Update rabbitmq-components.mk ([`5ac8344`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ac8344c1f4924f1f1437d74fb7d54285ec52422))
* Update rabbitmq-components.mk ([`bcd7d21`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bcd7d211148a8083eb6fef1cb1a1d2a7676ac33f))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`b0e9cf4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b0e9cf4eb4ccbdf38fe1375dbb8406ca4ee4b8ad))
* Update rabbitmq-components.mk ([`305ae35`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/305ae35c895212e3300df95aa204f8587e92d2cd))
* Update rabbitmq-components.mk ([`63ba900`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/63ba9005805eec2dba0555e2196129e6af53e02e))
* Update rabbitmq-components.mk ([`b96dcad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b96dcad81e9959476c2e33e8699450bf48088d56))
* Update rabbitmq-components.mk ([`cfbcbad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/cfbcbad07bc29a5bd4caed11ad2958dd33b1d6d9))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Update rabbitmq-components.mk ([`d1c127b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d1c127b600024d26a6e6897949845cbb49814e59))
* Update rabbitmq-components.mk ([`a587de5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a587de579a7b292513e841592b3a2dd880bd3e84))
* Update rabbitmq-components.mk ([`f6a6a9a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f6a6a9aff0b83fdc5c04fabf26b8ea3124425edc))
* Update rabbitmq-components.mk ([`ef634ad`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef634adfbd18c319d1218de6e9682aaff280c7bd))
* Update rabbitmq-components.mk ([`0e5b570`](https://github.com/rabbitmq/rabbitmq-server-release/commit/0e5b57061d2c4aabb894b6606246f92c755dc06c))
* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))
