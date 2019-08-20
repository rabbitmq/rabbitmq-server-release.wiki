# Changes since RabbitMQ 3.7.17

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.17`:

* Depend on credentials_obfuscation 1.1.0 ([`dc568cb`](https://github.com/rabbitmq/rabbitmq-common/commit/dc568cba3f57e4845df0ed14a325cef19aff86f2))
* A typo ([`7dc1823`](https://github.com/rabbitmq/rabbitmq-common/commit/7dc18230944e35a950746812a41ef4cfb5e402f9))
* Use credentials_obfuscation from Hex ([`566a31a`](https://github.com/rabbitmq/rabbitmq-common/commit/566a31a7c5e3814a33313e3e78d88e0ffafd1b77))
* Merge pull request #334 from rabbitmq/optimise-erlang-timers ([`1e7ae5e`](https://github.com/rabbitmq/rabbitmq-common/commit/1e7ae5ea3d6b6d6f367741089cf5104c08442fe2))
* Merge branch 'codeadict-gen_server2_stop' ([`46c5be5`](https://github.com/rabbitmq/rabbitmq-common/commit/46c5be56b0a72dd2ce0ad604795fac6295d8e7a8))
* Merge pull request #332 from rabbitmq/rabbitmq-erlang-client-123-crypted-password-in-state ([`85b6ede`](https://github.com/rabbitmq/rabbitmq-common/commit/85b6edefe878144e3be4c2b68a8c483e0883e3d6))
* rabbitmq-{build,run,tools}.mk: Pass several variables to sub-makes ([`e90c8b6`](https://github.com/rabbitmq/rabbitmq-common/commit/e90c8b6529ede5d141c91bcd1d9f00995fd08e80))
* rabbitmq-run.mk: No need to find erl_call(1) ([`c692f50`](https://github.com/rabbitmq/rabbitmq-common/commit/c692f50fc316f4ffb90384a79785bf440abee540))
* rabbitmq-run.mk: Use GNU Make functions to prepare $(DIST_ERL_LIBS) ([`cc6e605`](https://github.com/rabbitmq/rabbitmq-common/commit/cc6e605ea879d3b7a8411ee5c4ea46d580e2fdff))
* rabbitmq-run.mk: Compute MQTT and STOMP TCP ports for `run-broker` ([`298f314`](https://github.com/rabbitmq/rabbitmq-common/commit/298f314d593660e38be6c303e001ea6f3de66d83))
* Allow RABBITMQ_CONFIG_FILE make variable to be overwritten ([`55abeef`](https://github.com/rabbitmq/rabbitmq-common/commit/55abeefaadfb429b6d10e8e05d908431329a600f))
* Replace use of erl_call with rabbitmqctl ([`bd86223`](https://github.com/rabbitmq/rabbitmq-common/commit/bd86223360b398385fdee7d5f923e9bddb14024f))
* Bump Lager to 3.8.0 ([`eda9bfc`](https://github.com/rabbitmq/rabbitmq-common/commit/eda9bfc995b39b8fd13ee059e33a1e408580f02e))
* rabbitmq-tools.mk: Fix tags counting in `commits-since-release` ([`9d66a57`](https://github.com/rabbitmq/rabbitmq-common/commit/9d66a575edf48a41df62c460da49cd67063112ca))
* rabbitmq-tools.mk: Handle RabbitMQ components without tags ([`52adce6`](https://github.com/rabbitmq/rabbitmq-common/commit/52adce6ab87ddb5d32bfca9275731dfa24599ee8))
* Bump observer_cli to 1.5.2 ([`fd78925`](https://github.com/rabbitmq/rabbitmq-common/commit/fd789259c6ffad957291c1e4c34515f627755f83))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.17`:

* channel_source suite: remove an assertion that relies on unobfuscated password ([`bc1a1249a`](https://github.com/rabbitmq/rabbitmq-server/commit/bc1a1249a708be2aa3fb2061ed4a8771b5f25ccc))
* Merge pull request #2082 from rabbitmq/optimise-erlang-timers ([`2a891a0fc`](https://github.com/rabbitmq/rabbitmq-server/commit/2a891a0fc5ed942fc38aa7101636ed1e73a8cc67))
* Remove short name formatting ([`6054e6116`](https://github.com/rabbitmq/rabbitmq-server/commit/6054e611628e65544a0f58a71ee528bf95324a8e))
* tcp_listener_sup: Switch to ranch:child_spec/5 ([`175dbfb69`](https://github.com/rabbitmq/rabbitmq-server/commit/175dbfb69e9734748ef21098328b0f20de93fcca))
* Log file management suite: adapt to Lager 3.8 ([`6a9eb18ca`](https://github.com/rabbitmq/rabbitmq-server/commit/6a9eb18ca1f1f3d5166e923f54f4ed349a1b95a2))
* Update rabbitmq-components.mk ([`a51590366`](https://github.com/rabbitmq/rabbitmq-server/commit/a515903662566e0fc158918bc1c42fc1a0a8384a))
* Bundle Cuttlefish 2.3.0 escript produced on Erlang/OTP 20.3 ([`26fea7e78`](https://github.com/rabbitmq/rabbitmq-server/commit/26fea7e78de89c7ea6facbe8b208507fd5c55622))
* Log Cuttlefish command at debug level ([`a39338c8b`](https://github.com/rabbitmq/rabbitmq-server/commit/a39338c8b3200fbcc341fc93dd2978326de1859b))
* Change queue type default ([`60fd06efb`](https://github.com/rabbitmq/rabbitmq-server/commit/60fd06efbf43d4be69bbaf9cfd97b0bc871cf0b6))
* Update rabbitmq-components.mk ([`b83b20e9e`](https://github.com/rabbitmq/rabbitmq-server/commit/b83b20e9e78fdc2c81a39b257deede4193a59775))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`894cb98`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/894cb98e454374980866546b9bf2902ff6fe55c6))
* Update rabbitmq-components.mk ([`9290208`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9290208145d21c98b944f22d86c1c12c98e9d81b))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.17`:

* Merge pull request #41 from rabbitmq/optimise-erlang-timers ([`675a68b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/675a68b36c838c28871cb3c372099f4751eb1020))
* Update rabbitmq-components.mk ([`bf56c82`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/bf56c82d7ebc680942f71ca219bca675f460645f))
* Update rabbitmq-components.mk ([`0c81e51`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0c81e514f827afd80e99c399ae062452573b7eed))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.17`:

* Merge pull request #92 from rabbitmq/handle-refused-access ([`2c09aad`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c09aad0a85f38be74ef6123b181fccba8ece7b7))
* Update rabbitmq-components.mk ([`8f801b9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8f801b95ce6ebcefde48d1a271ebf34c79d6e641))
* Update rabbitmq-components.mk ([`c43efc9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c43efc961e623ae25a085688f595671c78d7954e))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`7e67230`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/7e67230727873a335c9d84755d8f26dc5bbe5c68))
* Update rabbitmq-components.mk ([`346960d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/346960d92914be8d9be481d27e65daf25081fa8c))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`ec7d64f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/ec7d64fb9987817e1ef52267083370de2675fd52))
* Update rabbitmq-components.mk ([`604be0a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/604be0af1a7e7108cfa0443e5a12830b14d0769c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`eba42a3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/eba42a3b735e6fedacfe91a530af02fb849d76fb))
* Update rabbitmq-components.mk ([`8430bfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8430bfd47f80e9f637eb9938c772589b9c43ed37))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`b43a0a5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b43a0a582e83f5faf793551fcdb087ba1d60a7fa))
* Update rabbitmq-components.mk ([`dbd33ae`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/dbd33ae5c410f1844cd535a04ce1d40aad6d623d))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`23b1cee`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/23b1cee78dcd37610760da1d5bdf24a25bbc9ab8))
* Update rabbitmq-components.mk ([`64b5252`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/64b5252a0741290a96c2b0b3113f3d3a7ef18665))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`fc47124`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fc471240a2ef14fb0b255de9d2aa67a983e79f8d))
* Update rabbitmq-components.mk ([`ccffddd`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/ccffddd8967db8ff7423c49e7fa708a2f329d208))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.17`:

* Merge pull request #94 from rabbitmq/rabbitmq-erlang-client-123-crypted-password-in-state ([`de6de5a`](https://github.com/rabbitmq/rabbitmq-federation/commit/de6de5a54da5dc20df86e1584548ce317c9472af))
* Update rabbitmq-components.mk ([`7846598`](https://github.com/rabbitmq/rabbitmq-federation/commit/7846598b3b9c8bbee360acbac7de981eb4136160))
* Update rabbitmq-components.mk ([`586c540`](https://github.com/rabbitmq/rabbitmq-federation/commit/586c540e7de528b68464e3a3444d3f4250f1945c))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`ca8c7dc`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/ca8c7dc31578b0aaf04aa0e021d1c6655ccc1961))
* Update rabbitmq-components.mk ([`8d977b7`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/8d977b775063701738130dab08f3bb0467fbd30f))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5fb68e2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5fb68e2175cc421d2716d2b2387401d715e80ab9))
* Update rabbitmq-components.mk ([`62f1b34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/62f1b34612e47b6938be94889a2d64f8e56d7508))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`18c74b1`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/18c74b12c5ed5700880b7484b910c87c4caf0fea))
* Update rabbitmq-components.mk ([`df1d226`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df1d226365bb40616f7ecfe5679b6caf1b590a27))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`6181c3d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6181c3d06c8d12c0f3bc9bb7a8dad9ba1d669fca))
* Update rabbitmq-components.mk ([`10f49fd`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/10f49fdb7e9785e61a2c3c04b8b0e18d9e99f838))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5cd6ad7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5cd6ad7bbee17de0f8466d84d72b6465597279d1))
* Update rabbitmq-components.mk ([`3b85258`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3b85258fcad718a8c08708a1da128c2d99797e38))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`e61ce8a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e61ce8a08354de4297b554e94f21bbe4736d932a))
* Update rabbitmq-components.mk ([`91a4ca3`](https://github.com/rabbitmq/rabbitmq-shovel/commit/91a4ca31b0d25b0d90c614f956a8433c3770ba64))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`29ae3f1`](https://github.com/rabbitmq/rabbitmq-stomp/commit/29ae3f185300b2c2dd162d4b8bf8b2bd5fe5dcf2))
* Update rabbitmq-components.mk ([`2f84c26`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2f84c263a0f513c1e5a73c96480064a3db4a5f9f))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`599e6aa`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/599e6aab451cdeeb928a047e4f3f5171335173f8))
* Update rabbitmq-components.mk ([`5982253`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/5982253556ac21bb35ce6d64797f1bcb114cba65))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`bd85a15`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/bd85a156d5089fe66ea9fd84292c30c511bdd5a6))
* Update rabbitmq-components.mk ([`60df051`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/60df051dab4d8f744cb2655e001fa12df013d20a))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`1dfb62f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1dfb62fa29cddf95ec6277842dd4922b140e196a))
* Update rabbitmq-components.mk ([`b1b586f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b1b586f2ddf360c60b0b09840980d4f07c01c04f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.17`:

* Merge pull request #731 from rabbitmq/optimise-erlang-timers ([`de93673b`](https://github.com/rabbitmq/rabbitmq-management/commit/de93673bbd29e59227a3b7c6a03e17034457ab36))
* Update rabbitmq-components.mk ([`84761a1e`](https://github.com/rabbitmq/rabbitmq-management/commit/84761a1e8f81d4ee32954026bf41beb118337580))
* Update rabbitmq-components.mk ([`b3cfe986`](https://github.com/rabbitmq/rabbitmq-management/commit/b3cfe9864882ec7194a2e2c59f7cdc26c0a192b3))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`523f04e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/523f04e7362fcaffbf9f90cf077214dcac73f742))
* Update rabbitmq-components.mk ([`e59f063`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/e59f063c8684c79f16d193dd36a6649df9f6ec57))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f820a98`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f820a98caffbdfe2d5b1d20a1d02efa8e0b613aa))
* Update rabbitmq-components.mk ([`535e73e`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/535e73e7846791c6daf8a05e3f65f21cb9988569))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f7b7309`](https://github.com/rabbitmq/rabbitmq-top/commit/f7b73093a6af73cd58a7d599e0efc44eee791bd6))
* Update rabbitmq-components.mk ([`94f0b98`](https://github.com/rabbitmq/rabbitmq-top/commit/94f0b9822e858bc53e3b6d1f8c832208148483ca))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5faf6d7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5faf6d7383f73cbf37110f2b286c4fb0bf1242a1))
* Update rabbitmq-components.mk ([`c121772`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c121772cfd4ea974b6a5054cbe332b8af395a79f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`20947a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/20947a87f374c56be5f93e4ddf4bb5ab4c2c1bfb))
* Update rabbitmq-components.mk ([`f1da888`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f1da888e55e6e205afa36952c3aeb540b156b8b4))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.17`:

* Bump jQuery to 3.4.1 ([`8113963`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/81139631330a44d2966fdad69f927d6eccb6d178))
* Update rabbitmq-components.mk ([`8104812`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/81048128c8e03a385f6dc2b4bb58698e8e51da65))
* Update rabbitmq-components.mk ([`059717c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/059717ca034f148671918d66b6b4e231aa8571cb))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`fa07052`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/fa070522663c3c9f439709c5fe7ca4aecb270ba4))
* Update rabbitmq-components.mk ([`c386d16`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c386d161afc47309b93c00f926aa786e963b2696))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.17`:

* Bump jQuery to 3.4.1 ([`60466f4`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/60466f47b3f039cd093c79df16faafbe5c9d5ee2))
* Update rabbitmq-components.mk ([`dfa564b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/dfa564b92ab0641de5bc25787b7a2739a2c6238a))
* Update rabbitmq-components.mk ([`412ad67`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/412ad67db94c6097dc6a7f711a70bad1fbc6e88c))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`1c8d4b1`](https://github.com/rabbitmq/rabbitmq-aws/commit/1c8d4b1a825aa77f3b4ed4b0da3694981b77314c))
* Update rabbitmq-components.mk ([`6713b34`](https://github.com/rabbitmq/rabbitmq-aws/commit/6713b34afa532da1127fb48c8ab25e18f04d7b61))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`9168706`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/91687067211545a9f5e0e47b66a1d6e21ad42e4d))
* Update rabbitmq-components.mk ([`7f43d41`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7f43d41e63582185cc3ad8daf6d58073073774d5))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`77c1b42`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/77c1b42d947dcc74ca9570952d5827879f560a75))
* Update rabbitmq-components.mk ([`5887aeb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/5887aebb65a250248917b5aca7b627bb9a0e925c))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`7a768db`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7a768dbc5281d49220cc581a338d3e7a204a7d5c))
* Update rabbitmq-components.mk ([`65e8c56`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/65e8c562312d380b9aa454c8f971c7e4ea32ff5b))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`d2877a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d2877a0f736b11f941b880e0a817638dc12cadf5))
* Update rabbitmq-components.mk ([`5389771`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/53897714a702f69e83d3d82cfdacc4539175b7f8))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f3ce8dc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f3ce8dc80fed8c0666e464b491353d053abe0bd3))
* Update rabbitmq-components.mk ([`8b542b8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/8b542b87c5b80c9fd6626be8f9cbd9244bcf2ffc))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`794bf25`](https://github.com/rabbitmq/rabbitmq-server-release/commit/794bf25abb5fba74c6de00475c3caa1562a109c8))
* Update rabbitmq-components.mk ([`5f1cc39`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5f1cc39c753380601ad7454468c69d9dc832ea44))

# Changes since RabbitMQ 3.7.17

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.17`:

* Depend on credentials_obfuscation 1.1.0 ([`dc568cb`](https://github.com/rabbitmq/rabbitmq-common/commit/dc568cba3f57e4845df0ed14a325cef19aff86f2))
* A typo ([`7dc1823`](https://github.com/rabbitmq/rabbitmq-common/commit/7dc18230944e35a950746812a41ef4cfb5e402f9))
* Use credentials_obfuscation from Hex ([`566a31a`](https://github.com/rabbitmq/rabbitmq-common/commit/566a31a7c5e3814a33313e3e78d88e0ffafd1b77))
* Merge pull request #334 from rabbitmq/optimise-erlang-timers ([`1e7ae5e`](https://github.com/rabbitmq/rabbitmq-common/commit/1e7ae5ea3d6b6d6f367741089cf5104c08442fe2))
* Merge branch 'codeadict-gen_server2_stop' ([`46c5be5`](https://github.com/rabbitmq/rabbitmq-common/commit/46c5be56b0a72dd2ce0ad604795fac6295d8e7a8))
* Merge pull request #332 from rabbitmq/rabbitmq-erlang-client-123-crypted-password-in-state ([`85b6ede`](https://github.com/rabbitmq/rabbitmq-common/commit/85b6edefe878144e3be4c2b68a8c483e0883e3d6))
* rabbitmq-{build,run,tools}.mk: Pass several variables to sub-makes ([`e90c8b6`](https://github.com/rabbitmq/rabbitmq-common/commit/e90c8b6529ede5d141c91bcd1d9f00995fd08e80))
* rabbitmq-run.mk: No need to find erl_call(1) ([`c692f50`](https://github.com/rabbitmq/rabbitmq-common/commit/c692f50fc316f4ffb90384a79785bf440abee540))
* rabbitmq-run.mk: Use GNU Make functions to prepare $(DIST_ERL_LIBS) ([`cc6e605`](https://github.com/rabbitmq/rabbitmq-common/commit/cc6e605ea879d3b7a8411ee5c4ea46d580e2fdff))
* rabbitmq-run.mk: Compute MQTT and STOMP TCP ports for `run-broker` ([`298f314`](https://github.com/rabbitmq/rabbitmq-common/commit/298f314d593660e38be6c303e001ea6f3de66d83))
* Allow RABBITMQ_CONFIG_FILE make variable to be overwritten ([`55abeef`](https://github.com/rabbitmq/rabbitmq-common/commit/55abeefaadfb429b6d10e8e05d908431329a600f))
* Replace use of erl_call with rabbitmqctl ([`bd86223`](https://github.com/rabbitmq/rabbitmq-common/commit/bd86223360b398385fdee7d5f923e9bddb14024f))
* Bump Lager to 3.8.0 ([`eda9bfc`](https://github.com/rabbitmq/rabbitmq-common/commit/eda9bfc995b39b8fd13ee059e33a1e408580f02e))
* rabbitmq-tools.mk: Fix tags counting in `commits-since-release` ([`9d66a57`](https://github.com/rabbitmq/rabbitmq-common/commit/9d66a575edf48a41df62c460da49cd67063112ca))
* rabbitmq-tools.mk: Handle RabbitMQ components without tags ([`52adce6`](https://github.com/rabbitmq/rabbitmq-common/commit/52adce6ab87ddb5d32bfca9275731dfa24599ee8))
* Bump observer_cli to 1.5.2 ([`fd78925`](https://github.com/rabbitmq/rabbitmq-common/commit/fd789259c6ffad957291c1e4c34515f627755f83))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.17`:

* channel_source suite: remove an assertion that relies on unobfuscated password ([`bc1a1249a`](https://github.com/rabbitmq/rabbitmq-server/commit/bc1a1249a708be2aa3fb2061ed4a8771b5f25ccc))
* Merge pull request #2082 from rabbitmq/optimise-erlang-timers ([`2a891a0fc`](https://github.com/rabbitmq/rabbitmq-server/commit/2a891a0fc5ed942fc38aa7101636ed1e73a8cc67))
* Remove short name formatting ([`6054e6116`](https://github.com/rabbitmq/rabbitmq-server/commit/6054e611628e65544a0f58a71ee528bf95324a8e))
* tcp_listener_sup: Switch to ranch:child_spec/5 ([`175dbfb69`](https://github.com/rabbitmq/rabbitmq-server/commit/175dbfb69e9734748ef21098328b0f20de93fcca))
* Log file management suite: adapt to Lager 3.8 ([`6a9eb18ca`](https://github.com/rabbitmq/rabbitmq-server/commit/6a9eb18ca1f1f3d5166e923f54f4ed349a1b95a2))
* Update rabbitmq-components.mk ([`a51590366`](https://github.com/rabbitmq/rabbitmq-server/commit/a515903662566e0fc158918bc1c42fc1a0a8384a))
* Bundle Cuttlefish 2.3.0 escript produced on Erlang/OTP 20.3 ([`26fea7e78`](https://github.com/rabbitmq/rabbitmq-server/commit/26fea7e78de89c7ea6facbe8b208507fd5c55622))
* Log Cuttlefish command at debug level ([`a39338c8b`](https://github.com/rabbitmq/rabbitmq-server/commit/a39338c8b3200fbcc341fc93dd2978326de1859b))
* Change queue type default ([`60fd06efb`](https://github.com/rabbitmq/rabbitmq-server/commit/60fd06efbf43d4be69bbaf9cfd97b0bc871cf0b6))
* Update rabbitmq-components.mk ([`b83b20e9e`](https://github.com/rabbitmq/rabbitmq-server/commit/b83b20e9e78fdc2c81a39b257deede4193a59775))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`894cb98`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/894cb98e454374980866546b9bf2902ff6fe55c6))
* Update rabbitmq-components.mk ([`9290208`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9290208145d21c98b944f22d86c1c12c98e9d81b))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.17`:

* Merge pull request #41 from rabbitmq/optimise-erlang-timers ([`675a68b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/675a68b36c838c28871cb3c372099f4751eb1020))
* Update rabbitmq-components.mk ([`bf56c82`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/bf56c82d7ebc680942f71ca219bca675f460645f))
* Update rabbitmq-components.mk ([`0c81e51`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0c81e514f827afd80e99c399ae062452573b7eed))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.17`:

* Merge pull request #92 from rabbitmq/handle-refused-access ([`2c09aad`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c09aad0a85f38be74ef6123b181fccba8ece7b7))
* Update rabbitmq-components.mk ([`8f801b9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8f801b95ce6ebcefde48d1a271ebf34c79d6e641))
* Update rabbitmq-components.mk ([`c43efc9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c43efc961e623ae25a085688f595671c78d7954e))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`7e67230`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/7e67230727873a335c9d84755d8f26dc5bbe5c68))
* Update rabbitmq-components.mk ([`346960d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/346960d92914be8d9be481d27e65daf25081fa8c))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`ec7d64f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/ec7d64fb9987817e1ef52267083370de2675fd52))
* Update rabbitmq-components.mk ([`604be0a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/604be0af1a7e7108cfa0443e5a12830b14d0769c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`eba42a3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/eba42a3b735e6fedacfe91a530af02fb849d76fb))
* Update rabbitmq-components.mk ([`8430bfd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8430bfd47f80e9f637eb9938c772589b9c43ed37))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`b43a0a5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b43a0a582e83f5faf793551fcdb087ba1d60a7fa))
* Update rabbitmq-components.mk ([`dbd33ae`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/dbd33ae5c410f1844cd535a04ce1d40aad6d623d))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`23b1cee`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/23b1cee78dcd37610760da1d5bdf24a25bbc9ab8))
* Update rabbitmq-components.mk ([`64b5252`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/64b5252a0741290a96c2b0b3113f3d3a7ef18665))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`fc47124`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fc471240a2ef14fb0b255de9d2aa67a983e79f8d))
* Update rabbitmq-components.mk ([`ccffddd`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/ccffddd8967db8ff7423c49e7fa708a2f329d208))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.17`:

* Merge pull request #94 from rabbitmq/rabbitmq-erlang-client-123-crypted-password-in-state ([`de6de5a`](https://github.com/rabbitmq/rabbitmq-federation/commit/de6de5a54da5dc20df86e1584548ce317c9472af))
* Update rabbitmq-components.mk ([`7846598`](https://github.com/rabbitmq/rabbitmq-federation/commit/7846598b3b9c8bbee360acbac7de981eb4136160))
* Update rabbitmq-components.mk ([`586c540`](https://github.com/rabbitmq/rabbitmq-federation/commit/586c540e7de528b68464e3a3444d3f4250f1945c))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`ca8c7dc`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/ca8c7dc31578b0aaf04aa0e021d1c6655ccc1961))
* Update rabbitmq-components.mk ([`8d977b7`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/8d977b775063701738130dab08f3bb0467fbd30f))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5fb68e2`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5fb68e2175cc421d2716d2b2387401d715e80ab9))
* Update rabbitmq-components.mk ([`62f1b34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/62f1b34612e47b6938be94889a2d64f8e56d7508))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`18c74b1`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/18c74b12c5ed5700880b7484b910c87c4caf0fea))
* Update rabbitmq-components.mk ([`df1d226`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df1d226365bb40616f7ecfe5679b6caf1b590a27))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`6181c3d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6181c3d06c8d12c0f3bc9bb7a8dad9ba1d669fca))
* Update rabbitmq-components.mk ([`10f49fd`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/10f49fdb7e9785e61a2c3c04b8b0e18d9e99f838))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5cd6ad7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5cd6ad7bbee17de0f8466d84d72b6465597279d1))
* Update rabbitmq-components.mk ([`3b85258`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3b85258fcad718a8c08708a1da128c2d99797e38))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`e61ce8a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e61ce8a08354de4297b554e94f21bbe4736d932a))
* Update rabbitmq-components.mk ([`91a4ca3`](https://github.com/rabbitmq/rabbitmq-shovel/commit/91a4ca31b0d25b0d90c614f956a8433c3770ba64))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`29ae3f1`](https://github.com/rabbitmq/rabbitmq-stomp/commit/29ae3f185300b2c2dd162d4b8bf8b2bd5fe5dcf2))
* Update rabbitmq-components.mk ([`2f84c26`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2f84c263a0f513c1e5a73c96480064a3db4a5f9f))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`599e6aa`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/599e6aab451cdeeb928a047e4f3f5171335173f8))
* Update rabbitmq-components.mk ([`5982253`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/5982253556ac21bb35ce6d64797f1bcb114cba65))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`bd85a15`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/bd85a156d5089fe66ea9fd84292c30c511bdd5a6))
* Update rabbitmq-components.mk ([`60df051`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/60df051dab4d8f744cb2655e001fa12df013d20a))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`1dfb62f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/1dfb62fa29cddf95ec6277842dd4922b140e196a))
* Update rabbitmq-components.mk ([`b1b586f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b1b586f2ddf360c60b0b09840980d4f07c01c04f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.17`:

* Merge pull request #731 from rabbitmq/optimise-erlang-timers ([`de93673b`](https://github.com/rabbitmq/rabbitmq-management/commit/de93673bbd29e59227a3b7c6a03e17034457ab36))
* Update rabbitmq-components.mk ([`84761a1e`](https://github.com/rabbitmq/rabbitmq-management/commit/84761a1e8f81d4ee32954026bf41beb118337580))
* Update rabbitmq-components.mk ([`b3cfe986`](https://github.com/rabbitmq/rabbitmq-management/commit/b3cfe9864882ec7194a2e2c59f7cdc26c0a192b3))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`523f04e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/523f04e7362fcaffbf9f90cf077214dcac73f742))
* Update rabbitmq-components.mk ([`e59f063`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/e59f063c8684c79f16d193dd36a6649df9f6ec57))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f820a98`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f820a98caffbdfe2d5b1d20a1d02efa8e0b613aa))
* Update rabbitmq-components.mk ([`535e73e`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/535e73e7846791c6daf8a05e3f65f21cb9988569))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f7b7309`](https://github.com/rabbitmq/rabbitmq-top/commit/f7b73093a6af73cd58a7d599e0efc44eee791bd6))
* Update rabbitmq-components.mk ([`94f0b98`](https://github.com/rabbitmq/rabbitmq-top/commit/94f0b9822e858bc53e3b6d1f8c832208148483ca))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`5faf6d7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5faf6d7383f73cbf37110f2b286c4fb0bf1242a1))
* Update rabbitmq-components.mk ([`c121772`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c121772cfd4ea974b6a5054cbe332b8af395a79f))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`20947a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/20947a87f374c56be5f93e4ddf4bb5ab4c2c1bfb))
* Update rabbitmq-components.mk ([`f1da888`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f1da888e55e6e205afa36952c3aeb540b156b8b4))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.17`:

* Bump jQuery to 3.4.1 ([`8113963`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/81139631330a44d2966fdad69f927d6eccb6d178))
* Update rabbitmq-components.mk ([`8104812`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/81048128c8e03a385f6dc2b4bb58698e8e51da65))
* Update rabbitmq-components.mk ([`059717c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/059717ca034f148671918d66b6b4e231aa8571cb))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`fa07052`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/fa070522663c3c9f439709c5fe7ca4aecb270ba4))
* Update rabbitmq-components.mk ([`c386d16`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c386d161afc47309b93c00f926aa786e963b2696))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.17`:

* Bump jQuery to 3.4.1 ([`60466f4`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/60466f47b3f039cd093c79df16faafbe5c9d5ee2))
* Update rabbitmq-components.mk ([`dfa564b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/dfa564b92ab0641de5bc25787b7a2739a2c6238a))
* Update rabbitmq-components.mk ([`412ad67`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/412ad67db94c6097dc6a7f711a70bad1fbc6e88c))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`1c8d4b1`](https://github.com/rabbitmq/rabbitmq-aws/commit/1c8d4b1a825aa77f3b4ed4b0da3694981b77314c))
* Update rabbitmq-components.mk ([`6713b34`](https://github.com/rabbitmq/rabbitmq-aws/commit/6713b34afa532da1127fb48c8ab25e18f04d7b61))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`9168706`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/91687067211545a9f5e0e47b66a1d6e21ad42e4d))
* Update rabbitmq-components.mk ([`7f43d41`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7f43d41e63582185cc3ad8daf6d58073073774d5))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`77c1b42`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/77c1b42d947dcc74ca9570952d5827879f560a75))
* Update rabbitmq-components.mk ([`5887aeb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/5887aebb65a250248917b5aca7b627bb9a0e925c))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`7a768db`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7a768dbc5281d49220cc581a338d3e7a204a7d5c))
* Update rabbitmq-components.mk ([`65e8c56`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/65e8c562312d380b9aa454c8f971c7e4ea32ff5b))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`d2877a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d2877a0f736b11f941b880e0a817638dc12cadf5))
* Update rabbitmq-components.mk ([`5389771`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/53897714a702f69e83d3d82cfdacc4539175b7f8))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`f3ce8dc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f3ce8dc80fed8c0666e464b491353d053abe0bd3))
* Update rabbitmq-components.mk ([`8b542b8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/8b542b87c5b80c9fd6626be8f9cbd9244bcf2ffc))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.17`:

* Update rabbitmq-components.mk ([`794bf25`](https://github.com/rabbitmq/rabbitmq-server-release/commit/794bf25abb5fba74c6de00475c3caa1562a109c8))
* Update rabbitmq-components.mk ([`5f1cc39`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5f1cc39c753380601ad7454468c69d9dc832ea44))
