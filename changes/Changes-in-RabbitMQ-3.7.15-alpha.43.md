# Changes since RabbitMQ 3.7.14

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.14`:

* rabbitmq-components.mk: Pin stdout_formatter version to 0.2.2 ([`f53a0d2`](https://github.com/rabbitmq/rabbitmq-common/commit/f53a0d256cb7d1660a3a44e5bffcbab712eec9a9))
* Update rabbitmq-components.mk ([`9b93f06`](https://github.com/rabbitmq/rabbitmq-common/commit/9b93f06b08855b4141361cc619a1b2e726e157fb))
* Merge pull request #325 from rabbitmq/rabbitmq-erlang-client-91 ([`8e147d2`](https://github.com/rabbitmq/rabbitmq-common/commit/8e147d271c0b0c97bb4c048a4046cf4d7392b498))
* Add rabbitmq-prometheus to rabbitmq-components.mk ([`9dddc08`](https://github.com/rabbitmq/rabbitmq-common/commit/9dddc0801953aab64b71a83e925ef63c9d72396a))
* rabbit_misc: introduce rabbitmq_and_erlang_versions/0 ([`1e1b189`](https://github.com/rabbitmq/rabbitmq-common/commit/1e1b1892af8db74d55b67341a97afcb15d8f80a3))
* rabbit_pbe: Default cipher's name depends on Erlang version ([`59922cf`](https://github.com/rabbitmq/rabbitmq-common/commit/59922cf7be3214d220fad521fa348ebed49e2122))
* rabbit_pbe: Use the new `crypto:supports/1` function in Erlang 22 ([`70db02e`](https://github.com/rabbitmq/rabbitmq-common/commit/70db02e7c056b0f920fb3126df3de8d3f8f27038))
* rabbit_resource_monitor_misc:parse_information_unit/1: coerce input to a list ([`9051c08`](https://github.com/rabbitmq/rabbitmq-common/commit/9051c08064cc88e0f7bdc4205cc1bf93928ccd3d))
* rabbit_ssl_options: Blacklist TLS 1.3 until Erlang client implementation is finished ([`122b2c9`](https://github.com/rabbitmq/rabbitmq-common/commit/122b2c9c50b68e008db6fe6d0d6d4086db503645))
* Merge pull request #322 from rabbitmq/dont-support-ctr ([`bcf2894`](https://github.com/rabbitmq/rabbitmq-common/commit/bcf2894e2e4935063d6ddaa4708dff064d6d96c0))
* Make rabbit_pbe work for OTP-22 ([`fb534d3`](https://github.com/rabbitmq/rabbitmq-common/commit/fb534d3bcf2c9550b39c9e0b7506166d9655cad2))
* Merge pull request #322 from rabbitmq/dont-support-ctr Don't support aes_ctr ciphers until OTP-22+ (cherry picked from commit 2099137b8ce9bb5b53bdacb4edbe8d589576d2b6) ([`38ee6fd`](https://github.com/rabbitmq/rabbitmq-common/commit/38ee6fd8721932e99c8b3f22b2eeabc1382743f8))
* rabbit_misc: Generate a `NEW_PID_EXT`-based binary in compose_pid/4 ([`f9b5e71`](https://github.com/rabbitmq/rabbitmq-common/commit/f9b5e717dae44584643c5a95f745d220b8cb6ae4))
* Merge pull request #319 from rabbitmq/rabbit-common-318 ([`fc2ea79`](https://github.com/rabbitmq/rabbitmq-common/commit/fc2ea79ba568b13652c29bda99f2d610f969dc44))
* Merge pull request #317 from rabbitmq/new_pid_ext-otp22-bis ([`afe29f8`](https://github.com/rabbitmq/rabbitmq-common/commit/afe29f848581c39084c0d74ebba2366c6963c329))
* vm_memory_monitor: handle KB as well as kB ([`003efe4`](https://github.com/rabbitmq/rabbitmq-common/commit/003efe462991be56baf6796fb82c6282b03625ed))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`3371e14c0`](https://github.com/rabbitmq/rabbitmq-server/commit/3371e14c06a9f51d68cd96ce1b6121820b35202e))
* rabbit_queue_location_validator: Fix pattern in validate_policy/1 ([`a744484d5`](https://github.com/rabbitmq/rabbitmq-server/commit/a744484d53837e6ea41a353c481dd3f0b60bf06c))
* Merge pull request #1999 from rabbitmq/queue-master-location-validation ([`792598eb4`](https://github.com/rabbitmq/rabbitmq-server/commit/792598eb4697ef7b35c48f76a41217dd9d9504af))
* Update rabbitmq-components.mk ([`e459bda99`](https://github.com/rabbitmq/rabbitmq-server/commit/e459bda99786db53b4bdaf05004dca89ade48b67))
* Merge pull request #1994 from rabbitmq/rabbitmq-server-1980 ([`27641a71d`](https://github.com/rabbitmq/rabbitmq-server/commit/27641a71d1c08d64255bfc0ddc45602d7dbf8862))
* Merge pull request #1719 from rabbitmq/rejects-confirms-interdependency ([`415a6a5a3`](https://github.com/rabbitmq/rabbitmq-server/commit/415a6a5a31da3bdd9c293cea001f70a5329d7121))
* A testcase to verify confirms-rejects race condition fixed in 8b37501451d2ef66dbf16b62b84684b74157dcbc. ([`bf57fa286`](https://github.com/rabbitmq/rabbitmq-server/commit/bf57fa286eb053b38b61aa64bc678c70e21d0d2d))
* Merge pull request #1719 from rabbitmq/rejects-confirms-interdependency ([`b0ef14c1f`](https://github.com/rabbitmq/rabbitmq-server/commit/b0ef14c1ffd6261cb7761a8657d0cd81b36902dc))
* rabbit_ssl: more xref ignores for OTP version-specific fns ([`eb10d7c0c`](https://github.com/rabbitmq/rabbitmq-server/commit/eb10d7c0cdbe91904b3f1cf6d0fec53a7df037a2))
* rabbit_ssl: support OTP 20.3, 21.3 and 22 (current master) cipher suite API ([`9abec52ef`](https://github.com/rabbitmq/rabbitmq-server/commit/9abec52efd4660fcd8e2210d610faabef08ba33c))
* Merge pull request #1989 from rabbitmq/rabbitmq-erlang-client-91 ([`1985af6b0`](https://github.com/rabbitmq/rabbitmq-server/commit/1985af6b0f5fae4a7a58f7f88f205f9d04f8cca1))
* Merge pull request #1993 from velimir/newline-config-validation ([`296f88384`](https://github.com/rabbitmq/rabbitmq-server/commit/296f88384a2ff9bf8ae84c5997d4054347b808cc))
* rabbit_ssl: more xref excludes of OTP version-specific functions ([`f022f22e3`](https://github.com/rabbitmq/rabbitmq-server/commit/f022f22e30cbb4f740605a7057c66a6a50764861))
* xref: ignore OTP version-specific functions ([`a39237e5f`](https://github.com/rabbitmq/rabbitmq-server/commit/a39237e5f14cc75c8582f2c16073d62872edaddb))
* rabbit_ssl: exclude missing functions from Dialyzer warnings ([`dc00d191d`](https://github.com/rabbitmq/rabbitmq-server/commit/dc00d191dd55ade723d020a9c7980df77c7bc4d5))
* Merge branch 'velimir-schema-check-boot-failed' ([`26c4ecaa1`](https://github.com/rabbitmq/rabbitmq-server/commit/26c4ecaa1cba670b57801276d3ba7c499e447909))
* Add functions to get erlang or openssl formatted ciphers. ([`babb99cd1`](https://github.com/rabbitmq/rabbitmq-server/commit/babb99cd1e217254f73b703781f85be60fe520af))
* Merge pull request #1987 from rabbitmq/clarify_si_unit_symbols ([`4bf892d1d`](https://github.com/rabbitmq/rabbitmq-server/commit/4bf892d1da7c7464f71e058d4637ec194bf8e9ff))
* Update rabbitmq-components.mk ([`c5e68bdac`](https://github.com/rabbitmq/rabbitmq-server/commit/c5e68bdac791acaa17f5cf69f23618876765c3e1))
* Makefile: Remove cipher/hash/iterations default values from default app. env. ([`35c892081`](https://github.com/rabbitmq/rabbitmq-server/commit/35c892081923629fb5b6b0f598f0ddb4da1fd4fd))
* Introduce rabbit_vhost:count/0 (cherry picked from commit dc3c04ffc3862d89d24f55594ae62ab0f8747fdd) (cherry picked from commit d43970fa5bafa972f442471a99fc74bba58bd10f) ([`da6ae4a46`](https://github.com/rabbitmq/rabbitmq-server/commit/da6ae4a46b22d5ba5fd26199d1a2fddc20f99ccf))
* Merge pull request #1975 from rabbitmq/connection_tracking_no_transactions ([`ca15b133f`](https://github.com/rabbitmq/rabbitmq-server/commit/ca15b133f8ca3657571119b33abb4e721d0d2fda))
* Merge pull request #1976 from rabbitmq/rabbitmq-server-1973-2 ([`2ad481bba`](https://github.com/rabbitmq/rabbitmq-server/commit/2ad481bba170335a30efd57996abcfe399783e44))
* Merge pull request #1974 from rabbitmq/rabbitmq-server-1973 ([`3af42998a`](https://github.com/rabbitmq/rabbitmq-server/commit/3af42998a738baa7bc9e423a6da85f2aa5f89af4))
* Restore rabbit_connection_tracking_handler:close_connections/3 ([`6a108c181`](https://github.com/rabbitmq/rabbitmq-server/commit/6a108c181dd45dbd9a81778b75f6da6027908f6b))
* Merge pull request #1971 from rabbitmq/connection_tracking_process ([`134e40d12`](https://github.com/rabbitmq/rabbitmq-server/commit/134e40d12fef83689d943ff103ee41f901c679ad))
* Merge pull request #1960 from rabbitmq/mnesia_use_ram_schema_on_consistency_check ([`b2734ec9b`](https://github.com/rabbitmq/rabbitmq-server/commit/b2734ec9bbd4eb3739905ed0388126a86f7f63b8))
* Merge pull request #1963 from rabbitmq/rabbitmq-server-1962 ([`7ac67b43c`](https://github.com/rabbitmq/rabbitmq-server/commit/7ac67b43c2763bec82cdabed45b8d659b48e1231))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`121944f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/121944fd8ef020c2c00cbcd8e19ad53dada31412))
* Update rabbitmq-components.mk ([`c63b472`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/c63b472fd624b2d7ba1696c8d9f24fb574a756be))
* Update rabbitmq-components.mk ([`9c53af6`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9c53af67a811140faddef5582f99762ddaa6c0d5))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8cab386`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8cab386126e2ae64a68ed159161903547431133e))
* Update rabbitmq-components.mk ([`372ceb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/372ceb4d71b020d56516a76dcd0c32623a853d7d))
* Update rabbitmq-components.mk ([`0697d7d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0697d7d26fb84dfa0a77f5e4ea18c85a8c28be18))
* activemq_ct_helpers: Skip test if waiting for ActiveMQ fails ([`31da745`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/31da745766f0266ac48f66d9ad725d55b240db70))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.14`:

* Merge pull request #85 from rabbitmq/access-failures ([`28ea54f`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/28ea54f0f0c4a39c36ed41f956ef4985a7283671))
* Update rabbitmq-components.mk ([`0cff220`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0cff2209b3fcff453f153160593e3281f5a81dd6))
* Merge pull request #86 from rabbitmq/default_vhost_setting_application ([`5e269b1`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5e269b179f7e5d5c7bb82911d77179862e962efb))
* Update rabbitmq-components.mk ([`8413c6e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8413c6eee00327d8b92236c9b593fa190b970d24))
* Update rabbitmq-components.mk ([`fcc64cd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fcc64cd04f621a1bb696f2b06412d02eff471ea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`df9281d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/df9281d1775f916c4b69adb988878a423291e838))
* Update rabbitmq-components.mk ([`94bb673`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/94bb67344e241e4e8fae48a0a0f61b901a8d4377))
* Update rabbitmq-components.mk ([`5da5208`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5da5208724314d97ca559082d414c563bfb64e8b))
* Bigger timeouts to reduce false-positives ([`5ada447`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5ada447da9820ca8ea5cabab02c33a4db555f081))
* rabbit_auth_cache_SUITE: Bump `random_timing` expiry to 30 seconds ([`325be01`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/325be0168dc93d929c3138708731c3a2b4307bb6))
* Use socket for underlying backend call in vhost check ([`340602f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/340602fa6dd4c665c9077ab7007ea391f639872c))
* Only cache based on client IP ([`1f11fc9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/1f11fc9ab88981beed895382518bf52f39e59405))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`f8c4ef1`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f8c4ef107bb4ef0f8a189a7cd90b67585eafaa6d))
* Update rabbitmq-components.mk ([`27a694f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/27a694f7207b3b205fdd4adeb5cc3501d5113c60))
* Merge pull request #88 from soumen1102/soumen1102-readme.md-updated ([`c223d1b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/c223d1b7c49383aca2e418971f1b65d9131643ad))
* Update rabbitmq-components.mk ([`0a00a7a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0a00a7a8f40046e70391ac795cc8d7c4ea3375c3))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`ecccef8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ecccef896d2f4837674582f4b77a11318a7ed7c0))
* Update rabbitmq-components.mk ([`cd4d271`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cd4d271e2aec48fd5d7ff93b23fb9b2cc393a98e))
* Update rabbitmq-components.mk ([`8bf7a55`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8bf7a555ee7aee7aab00d42d960a3a0789cec41b))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`10d4e39`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/10d4e3940f6746d8fc0e67743fe0df9ac1fa305c))
* Update rabbitmq-components.mk ([`e891ef6`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e891ef65395547841dd6269532bb43e00329f44e))
* Update rabbitmq-components.mk ([`e76ee34`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e76ee34b73baab4165d305f340cc2f4ef0eec3b7))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`c292bdb`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c292bdbca9406e3c1ae43a431d530c5b115b14f6))
* Update rabbitmq-components.mk ([`65ff6c1`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/65ff6c1bece06dea52105804b4588be21ee97eed))
* Update rabbitmq-components.mk ([`dba3bd0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dba3bd0e17bb723e1273563e3fe2b832dee72e84))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`bf5b1d6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bf5b1d617f6114cb4241692c70bdab8b204173ef))
* Update rabbitmq-components.mk ([`b97cb20`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b97cb20be70f7abdcdc9bf6fcbbb15ef240996a4))
* Update rabbitmq-components.mk ([`4b5432d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/4b5432d5622bfeb55834b5c9e4e5111935d92b90))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`640c9af`](https://github.com/rabbitmq/rabbitmq-federation/commit/640c9affbb1f688e539864df579009bb6a328a80))
* Update rabbitmq-components.mk ([`99159ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/99159ced1f1b2915ae661655435be2114f22f3b0))
* Merge pull request #91 from rabbitmq/federation-consumer-name ([`fef7efa`](https://github.com/rabbitmq/rabbitmq-federation/commit/fef7efa6e6ac118c10557b72417fe60922c73a69))
* Update rabbitmq-components.mk ([`2534e5b`](https://github.com/rabbitmq/rabbitmq-federation/commit/2534e5b61cae4ff449b817e980cf20c09d7ee579))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`b6f5c63`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b6f5c6350b8bc5c9a4a619eecd2824216799775c))
* Fix "like" expression in message selector ([`9f6c5ae`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9f6c5ae404a0958b4e14f5ab7c94028c2030117e))
* Update rabbitmq-components.mk ([`1f5ff3a`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1f5ff3a72a88498ebf8c5f917a8541a7ee686b56))
* Update rabbitmq-components.mk ([`536bf58`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/536bf585729b4e6db530f28d3e304d92b3d6d08a))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8dec323`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/8dec323e408b6cbf342b3e1f8ed5dee79c85e75c))
* Update rabbitmq-components.mk ([`4698997`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/4698997fe9fb453e9d3c9e3306ae37542ab12833))
* Update rabbitmq-components.mk ([`f7a03bd`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/f7a03bdcd5bfabfebeb19728ec7d4c1e248a7331))
* CLI tool: wording ([`ffafcd4`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ffafcd41e15998814ad306ff5cc70c184c44d90b))
* CLI commands: provide more information to the new help command ([`93c373a`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/93c373aef0976708706ac1a34d04309b097aea8f))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`1860dfe`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/1860dfe895b103ce17366d604f5b35611d468a7e))
* Update rabbitmq-components.mk ([`bb75917`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bb75917c3cd098725dd5ae342821f4d2f852b0d5))
* Update rabbitmq-components.mk ([`74f6399`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/74f6399728b27cf3c049cc32cbdc4b6e74fa029f))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`6d333c2`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6d333c250e01bb7522e6f00f6cb1f04a4c165db5))
* Update rabbitmq-components.mk ([`714e49e`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/714e49e5730e39637478dec94f67f6b2646db5d5))
* Update rabbitmq-components.mk ([`64c2e78`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/64c2e780c151f46bf355bd267ed77ec5249776ce))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`1c2dd13`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1c2dd13c7ef08d78694142c02d3543dc071ae2c0))
* Update rabbitmq-components.mk ([`69153fb`](https://github.com/rabbitmq/rabbitmq-sharding/commit/69153fb3a3dd95f7ef7f756754f5387dde5f0323))
* Update rabbitmq-components.mk ([`5cea173`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5cea1738bb9bbc32296da44f90483280fd2047d2))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.14`:

* Merge pull request #57 from rabbitmq/better-amqp10-error-handling ([`1e83575`](https://github.com/rabbitmq/rabbitmq-shovel/commit/1e83575bf11133ae2cf847358d357d52a6aa5ff0))
* Update rabbitmq-components.mk ([`cafb147`](https://github.com/rabbitmq/rabbitmq-shovel/commit/cafb147ef217b48a8bee1b5bec592251bd3904f0))
* Update rabbitmq-components.mk ([`dfe35cf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/dfe35cf67ec488c18e1c4e2ae0cd03b9a2901783))
* Update rabbitmq-components.mk ([`fe1b765`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fe1b7656f0dbf6029893d660352e9d081b678d97))
* Explain the change in #54 ([`bd52c24`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bd52c24ba842dfe4cf7652ee72258d387fed0338))
* Merge pull request #54 from velimir/close-connection ([`e3ea81b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e3ea81b9c3d91839d782837e04d6d6cabb32ab7b))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8c38f5f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/8c38f5f36e5e6f458e5bce0ee381e6a7813d3bae))
* Update rabbitmq-components.mk ([`fddb7c6`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fddb7c6a1fcf5e5db815d5b505ada32f84740da5))
* Update rabbitmq-components.mk ([`75e30b9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/75e30b907bedf257dccb90e6cd9a975229848b13))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4d90eed`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d90eedd824df77572cadd0d08ac5995ea7a84a8))
* Update rabbitmq-components.mk ([`3d4e637`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3d4e63798cdf94fef156cd488d61542172bec7c5))
* Update rabbitmq-components.mk ([`4b23cc0`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4b23cc0300f6ffb955ee58b1f869e733d8901193))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4186785`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/41867854ac948f5042765af0c25136b085f66008))
* Update rabbitmq-components.mk ([`212ad9d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/212ad9d6fe03a8dbe8d316e19728260f2290cfd5))
* Update rabbitmq-components.mk ([`a6b6621`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a6b66212b879afa0cecd48f79abd0d13435e5ef4))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8afae88`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8afae883e74a6be0b619378ef484fe5c569daa51))
* Update rabbitmq-components.mk ([`ee23f21`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ee23f212ac12ca9925c0abc7440d5da3a5391535))
* Update rabbitmq-components.mk ([`275f8df`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/275f8dffbcf064cb140479661a27820e8e492d39))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`d96add6e`](https://github.com/rabbitmq/rabbitmq-management/commit/d96add6e340ce0ad1f6f1d95fe9dccf97ca6b6f6))
* Update rabbitmq-components.mk ([`02a52fba`](https://github.com/rabbitmq/rabbitmq-management/commit/02a52fba0c423cb3fb52613e201dbb5a0647f1df))
* Merge pull request #698 from rabbitmq/disable-sendfile ([`fa89a420`](https://github.com/rabbitmq/rabbitmq-management/commit/fa89a420213ca31b0de1383ef186e8e8e51d956b))
* Merge pull request #693 from rabbitmq/overview-rates ([`bf20ab26`](https://github.com/rabbitmq/rabbitmq-management/commit/bf20ab26e61fa4a6c24f96926251dc3f338c221a))
* Merge pull request #694 from rabbitmq/fix_si_unit_symbol ([`307744eb`](https://github.com/rabbitmq/rabbitmq-management/commit/307744eb897492f12210462e2fd6a8dfb90d069d))
* Update rabbitmq-components.mk ([`aa8642b3`](https://github.com/rabbitmq/rabbitmq-management/commit/aa8642b326aa6e26f5780740a9390a62d5129ae8))
* Update a test to be forward compatible with rabbit:status/0 format changes ([`41d5ebf0`](https://github.com/rabbitmq/rabbitmq-management/commit/41d5ebf0a91600228a482547faafc81698d08c78))
* Merge pull request #688 from rabbitmq/do_not_fail_on_no_user_vhost ([`8d3a3f1c`](https://github.com/rabbitmq/rabbitmq-management/commit/8d3a3f1ccbd3c494a00b7f2a4b1b724088b27f9e))
* Merge pull request #687 from rabbitmq/cors_header_bindings ([`47832d83`](https://github.com/rabbitmq/rabbitmq-management/commit/47832d83ff07998c72e3b0497214acf31df5d227))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`0ff53f1`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0ff53f1e8e85e09628e6fa44c1ef91d58135c9de))
* Update rabbitmq-components.mk ([`1889637`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/18896371f40cb7b81488680fc409f86095e11ce9))
* Update rabbitmq-components.mk ([`b8c8da6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b8c8da66db06edca313509feae3286490daed241))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`292ae5d`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/292ae5d964c4d2734b65a9626b4a9fb912a1f268))
* Update rabbitmq-components.mk ([`9a83c5f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9a83c5f833e1a89e3202ba6bab2c99c06de2696c))
* Update rabbitmq-components.mk ([`6cab9b1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/6cab9b1b87607633e59990f1828ff0ac8f70ddc8))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`9e8dc9a`](https://github.com/rabbitmq/rabbitmq-top/commit/9e8dc9a04b35e4b79a884c0f6d57d2835b2bf9ba))
* Update rabbitmq-components.mk ([`2246ce7`](https://github.com/rabbitmq/rabbitmq-top/commit/2246ce73da0e04e9b4d91a1e17e94380dff39270))
* Update rabbitmq-components.mk ([`b982446`](https://github.com/rabbitmq/rabbitmq-top/commit/b982446fe59e3cb00281591fae25a23f7d654440))
* Compiler warning ([`47033bd`](https://github.com/rabbitmq/rabbitmq-top/commit/47033bdf53410b5b7be09d43cb3f95be8234ab57))
* Take undefined return value from ets:info into account ([`f60d25c`](https://github.com/rabbitmq/rabbitmq-top/commit/f60d25c673a6ad90e682d55d1b259aa4845ea548))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`cfaf9be`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cfaf9befc892c03d5cef3859c8cd918c8f6c8094))
* Update rabbitmq-components.mk ([`c9e0779`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c9e0779844baf7b21afb33754e378543839e874b))
* Update rabbitmq-components.mk ([`8f0de49`](https://github.com/rabbitmq/rabbitmq-tracing/commit/8f0de4988f57fa86c1af61398dab2b4cfa2cc0d9))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`3497ea2`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3497ea229478b182ab5f23c404de3f060547c0b1))
* Update rabbitmq-components.mk ([`b23a039`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b23a039c2585387e33ebefd463c97abd55782b22))
* Update rabbitmq-components.mk ([`789eff6`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/789eff6d36e9f5947f4ee10ae3339eb0ad39d96b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`efe5798`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/efe579846ea1d65c118922225a78fcc5f5a84c67))
* Update rabbitmq-components.mk ([`5a00705`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5a00705be9478c39e3032f1b68453de01c155158))
* Update rabbitmq-components.mk ([`a63eb36`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/a63eb367b6de8a57d4d4cfa14e5b138a37a6fabf))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4c7f39d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4c7f39ddbd8c4bf4f4034c52ef35cb4f550c8971))
* Update rabbitmq-components.mk ([`de6e999`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/de6e9998d0e28b026f2593a9f485f5b91750b715))
* Update rabbitmq-components.mk ([`5d6ecf2`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5d6ecf27735268549046bf3fa1d65231b6e5b15d))
* Tests for #110 ([`66b0b3a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/66b0b3ad21f6e6197c4177f0e8233d7ce15a0f3e))
* Allow fallback to default_login when using a CONNECT frame ([`09eec55`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/09eec55901679dbabe565a44f5ee56af4cf11f62))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`38d31b8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/38d31b8ac458abd3e2b02116812cba3ff11c2edb))
* Update rabbitmq-components.mk ([`189f090`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/189f090d035cff99f27eabc9f78808b40dc4f3e2))
* Update rabbitmq-components.mk ([`96ead95`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/96ead95156edf2e24fd67c5204f600b343129d40))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`e364608`](https://github.com/rabbitmq/rabbitmq-aws/commit/e3646083a185371e053428ae34aaf2d12577c84f))
* Update rabbitmq-components.mk ([`c827608`](https://github.com/rabbitmq/rabbitmq-aws/commit/c82760818d6b6ee1bdf1937ba709f0db090be45e))
* Update rabbitmq-components.mk ([`c72a56e`](https://github.com/rabbitmq/rabbitmq-aws/commit/c72a56ebb52f343b6a5a23a758e90e92a7997483))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`9fd263d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9fd263d521e36fe995c49005412f1cec15a75637))
* Update rabbitmq-components.mk ([`bde5616`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/bde5616a5b7869249279de4d30e08da826ca04fd))
* Update rabbitmq-components.mk ([`5414f90`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5414f90f502f7f87ea5ebaa0cc16beb6b8a949be))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`55e6742`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/55e6742727621b5d65343fea4d14e351f1067828))
* Update rabbitmq-components.mk ([`d783695`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d783695b7f5aef0bb00e4e5e2fbdc042f62e3060))
* Update rabbitmq-components.mk ([`3d34e48`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3d34e4854699f61cbc5bbeae2b0eb0ed578bab73))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`5ff614f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5ff614f2d733ef3e9e10dc6e3c2624dec19dc5b6))
* Update rabbitmq-components.mk ([`1c98df0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1c98df05a1de0870c283e2bd6764777987d3e2e6))
* Update rabbitmq-components.mk ([`0804a61`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0804a61d378e6cd228d8c161049dd3b3a3366cff))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`195f15f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/195f15f7fc77c4e7226df01390a09a9a1e4a8efc))
* Update rabbitmq-components.mk ([`2f45564`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2f4556437d68c2aef4ce58c023dd58d1d6332d9d))
* Update rabbitmq-components.mk ([`ffa86a1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ffa86a1a13efaa286b13d239ba24cc28e80f3058))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`a07cfb2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a07cfb200bc241981b33641d6ecb760ad8b1004f))
* Update rabbitmq-components.mk ([`b6a2987`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b6a298711c5ab6d1140794b43b6a7b2d915d8102))
* Update rabbitmq-components.mk ([`1984cb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1984cb33ab43b2cee725f11523ab346731d76fef))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4a1959c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4a1959c0328607fa9019225457a742cc59b35afd))
* Update rabbitmq-components.mk ([`751ef12`](https://github.com/rabbitmq/rabbitmq-server-release/commit/751ef1231aa0739610cf61ff058ecdc14ba151dc))
* Update rabbitmq-components.mk ([`45ad53f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/45ad53fe540464b3e1984bf214ae5fed53d74c43))
* Require Elixir 1.7.4 for building ([`bffb77a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bffb77ab85df59c2487e752b9a3df98d11fd74d0))
* URL Cleanup ([`ef30ac7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef30ac755fc73ac0d53f2eeb8cbb97fa07318fd0))

# Changes since RabbitMQ 3.7.14

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.14`:

* rabbitmq-components.mk: Pin stdout_formatter version to 0.2.2 ([`f53a0d2`](https://github.com/rabbitmq/rabbitmq-common/commit/f53a0d256cb7d1660a3a44e5bffcbab712eec9a9))
* Update rabbitmq-components.mk ([`9b93f06`](https://github.com/rabbitmq/rabbitmq-common/commit/9b93f06b08855b4141361cc619a1b2e726e157fb))
* Merge pull request #325 from rabbitmq/rabbitmq-erlang-client-91 ([`8e147d2`](https://github.com/rabbitmq/rabbitmq-common/commit/8e147d271c0b0c97bb4c048a4046cf4d7392b498))
* Add rabbitmq-prometheus to rabbitmq-components.mk ([`9dddc08`](https://github.com/rabbitmq/rabbitmq-common/commit/9dddc0801953aab64b71a83e925ef63c9d72396a))
* rabbit_misc: introduce rabbitmq_and_erlang_versions/0 ([`1e1b189`](https://github.com/rabbitmq/rabbitmq-common/commit/1e1b1892af8db74d55b67341a97afcb15d8f80a3))
* rabbit_pbe: Default cipher's name depends on Erlang version ([`59922cf`](https://github.com/rabbitmq/rabbitmq-common/commit/59922cf7be3214d220fad521fa348ebed49e2122))
* rabbit_pbe: Use the new `crypto:supports/1` function in Erlang 22 ([`70db02e`](https://github.com/rabbitmq/rabbitmq-common/commit/70db02e7c056b0f920fb3126df3de8d3f8f27038))
* rabbit_resource_monitor_misc:parse_information_unit/1: coerce input to a list ([`9051c08`](https://github.com/rabbitmq/rabbitmq-common/commit/9051c08064cc88e0f7bdc4205cc1bf93928ccd3d))
* rabbit_ssl_options: Blacklist TLS 1.3 until Erlang client implementation is finished ([`122b2c9`](https://github.com/rabbitmq/rabbitmq-common/commit/122b2c9c50b68e008db6fe6d0d6d4086db503645))
* Merge pull request #322 from rabbitmq/dont-support-ctr ([`bcf2894`](https://github.com/rabbitmq/rabbitmq-common/commit/bcf2894e2e4935063d6ddaa4708dff064d6d96c0))
* Make rabbit_pbe work for OTP-22 ([`fb534d3`](https://github.com/rabbitmq/rabbitmq-common/commit/fb534d3bcf2c9550b39c9e0b7506166d9655cad2))
* Merge pull request #322 from rabbitmq/dont-support-ctr Don't support aes_ctr ciphers until OTP-22+ (cherry picked from commit 2099137b8ce9bb5b53bdacb4edbe8d589576d2b6) ([`38ee6fd`](https://github.com/rabbitmq/rabbitmq-common/commit/38ee6fd8721932e99c8b3f22b2eeabc1382743f8))
* rabbit_misc: Generate a `NEW_PID_EXT`-based binary in compose_pid/4 ([`f9b5e71`](https://github.com/rabbitmq/rabbitmq-common/commit/f9b5e717dae44584643c5a95f745d220b8cb6ae4))
* Merge pull request #319 from rabbitmq/rabbit-common-318 ([`fc2ea79`](https://github.com/rabbitmq/rabbitmq-common/commit/fc2ea79ba568b13652c29bda99f2d610f969dc44))
* Merge pull request #317 from rabbitmq/new_pid_ext-otp22-bis ([`afe29f8`](https://github.com/rabbitmq/rabbitmq-common/commit/afe29f848581c39084c0d74ebba2366c6963c329))
* vm_memory_monitor: handle KB as well as kB ([`003efe4`](https://github.com/rabbitmq/rabbitmq-common/commit/003efe462991be56baf6796fb82c6282b03625ed))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`3371e14c0`](https://github.com/rabbitmq/rabbitmq-server/commit/3371e14c06a9f51d68cd96ce1b6121820b35202e))
* rabbit_queue_location_validator: Fix pattern in validate_policy/1 ([`a744484d5`](https://github.com/rabbitmq/rabbitmq-server/commit/a744484d53837e6ea41a353c481dd3f0b60bf06c))
* Merge pull request #1999 from rabbitmq/queue-master-location-validation ([`792598eb4`](https://github.com/rabbitmq/rabbitmq-server/commit/792598eb4697ef7b35c48f76a41217dd9d9504af))
* Update rabbitmq-components.mk ([`e459bda99`](https://github.com/rabbitmq/rabbitmq-server/commit/e459bda99786db53b4bdaf05004dca89ade48b67))
* Merge pull request #1994 from rabbitmq/rabbitmq-server-1980 ([`27641a71d`](https://github.com/rabbitmq/rabbitmq-server/commit/27641a71d1c08d64255bfc0ddc45602d7dbf8862))
* Merge pull request #1719 from rabbitmq/rejects-confirms-interdependency ([`415a6a5a3`](https://github.com/rabbitmq/rabbitmq-server/commit/415a6a5a31da3bdd9c293cea001f70a5329d7121))
* A testcase to verify confirms-rejects race condition fixed in 8b37501451d2ef66dbf16b62b84684b74157dcbc. ([`bf57fa286`](https://github.com/rabbitmq/rabbitmq-server/commit/bf57fa286eb053b38b61aa64bc678c70e21d0d2d))
* Merge pull request #1719 from rabbitmq/rejects-confirms-interdependency ([`b0ef14c1f`](https://github.com/rabbitmq/rabbitmq-server/commit/b0ef14c1ffd6261cb7761a8657d0cd81b36902dc))
* rabbit_ssl: more xref ignores for OTP version-specific fns ([`eb10d7c0c`](https://github.com/rabbitmq/rabbitmq-server/commit/eb10d7c0cdbe91904b3f1cf6d0fec53a7df037a2))
* rabbit_ssl: support OTP 20.3, 21.3 and 22 (current master) cipher suite API ([`9abec52ef`](https://github.com/rabbitmq/rabbitmq-server/commit/9abec52efd4660fcd8e2210d610faabef08ba33c))
* Merge pull request #1989 from rabbitmq/rabbitmq-erlang-client-91 ([`1985af6b0`](https://github.com/rabbitmq/rabbitmq-server/commit/1985af6b0f5fae4a7a58f7f88f205f9d04f8cca1))
* Merge pull request #1993 from velimir/newline-config-validation ([`296f88384`](https://github.com/rabbitmq/rabbitmq-server/commit/296f88384a2ff9bf8ae84c5997d4054347b808cc))
* rabbit_ssl: more xref excludes of OTP version-specific functions ([`f022f22e3`](https://github.com/rabbitmq/rabbitmq-server/commit/f022f22e30cbb4f740605a7057c66a6a50764861))
* xref: ignore OTP version-specific functions ([`a39237e5f`](https://github.com/rabbitmq/rabbitmq-server/commit/a39237e5f14cc75c8582f2c16073d62872edaddb))
* rabbit_ssl: exclude missing functions from Dialyzer warnings ([`dc00d191d`](https://github.com/rabbitmq/rabbitmq-server/commit/dc00d191dd55ade723d020a9c7980df77c7bc4d5))
* Merge branch 'velimir-schema-check-boot-failed' ([`26c4ecaa1`](https://github.com/rabbitmq/rabbitmq-server/commit/26c4ecaa1cba670b57801276d3ba7c499e447909))
* Add functions to get erlang or openssl formatted ciphers. ([`babb99cd1`](https://github.com/rabbitmq/rabbitmq-server/commit/babb99cd1e217254f73b703781f85be60fe520af))
* Merge pull request #1987 from rabbitmq/clarify_si_unit_symbols ([`4bf892d1d`](https://github.com/rabbitmq/rabbitmq-server/commit/4bf892d1da7c7464f71e058d4637ec194bf8e9ff))
* Update rabbitmq-components.mk ([`c5e68bdac`](https://github.com/rabbitmq/rabbitmq-server/commit/c5e68bdac791acaa17f5cf69f23618876765c3e1))
* Makefile: Remove cipher/hash/iterations default values from default app. env. ([`35c892081`](https://github.com/rabbitmq/rabbitmq-server/commit/35c892081923629fb5b6b0f598f0ddb4da1fd4fd))
* Introduce rabbit_vhost:count/0 (cherry picked from commit dc3c04ffc3862d89d24f55594ae62ab0f8747fdd) (cherry picked from commit d43970fa5bafa972f442471a99fc74bba58bd10f) ([`da6ae4a46`](https://github.com/rabbitmq/rabbitmq-server/commit/da6ae4a46b22d5ba5fd26199d1a2fddc20f99ccf))
* Merge pull request #1975 from rabbitmq/connection_tracking_no_transactions ([`ca15b133f`](https://github.com/rabbitmq/rabbitmq-server/commit/ca15b133f8ca3657571119b33abb4e721d0d2fda))
* Merge pull request #1976 from rabbitmq/rabbitmq-server-1973-2 ([`2ad481bba`](https://github.com/rabbitmq/rabbitmq-server/commit/2ad481bba170335a30efd57996abcfe399783e44))
* Merge pull request #1974 from rabbitmq/rabbitmq-server-1973 ([`3af42998a`](https://github.com/rabbitmq/rabbitmq-server/commit/3af42998a738baa7bc9e423a6da85f2aa5f89af4))
* Restore rabbit_connection_tracking_handler:close_connections/3 ([`6a108c181`](https://github.com/rabbitmq/rabbitmq-server/commit/6a108c181dd45dbd9a81778b75f6da6027908f6b))
* Merge pull request #1971 from rabbitmq/connection_tracking_process ([`134e40d12`](https://github.com/rabbitmq/rabbitmq-server/commit/134e40d12fef83689d943ff103ee41f901c679ad))
* Merge pull request #1960 from rabbitmq/mnesia_use_ram_schema_on_consistency_check ([`b2734ec9b`](https://github.com/rabbitmq/rabbitmq-server/commit/b2734ec9bbd4eb3739905ed0388126a86f7f63b8))
* Merge pull request #1963 from rabbitmq/rabbitmq-server-1962 ([`7ac67b43c`](https://github.com/rabbitmq/rabbitmq-server/commit/7ac67b43c2763bec82cdabed45b8d659b48e1231))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`121944f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/121944fd8ef020c2c00cbcd8e19ad53dada31412))
* Update rabbitmq-components.mk ([`c63b472`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/c63b472fd624b2d7ba1696c8d9f24fb574a756be))
* Update rabbitmq-components.mk ([`9c53af6`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9c53af67a811140faddef5582f99762ddaa6c0d5))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8cab386`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8cab386126e2ae64a68ed159161903547431133e))
* Update rabbitmq-components.mk ([`372ceb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/372ceb4d71b020d56516a76dcd0c32623a853d7d))
* Update rabbitmq-components.mk ([`0697d7d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0697d7d26fb84dfa0a77f5e4ea18c85a8c28be18))
* activemq_ct_helpers: Skip test if waiting for ActiveMQ fails ([`31da745`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/31da745766f0266ac48f66d9ad725d55b240db70))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.14`:

* Merge pull request #85 from rabbitmq/access-failures ([`28ea54f`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/28ea54f0f0c4a39c36ed41f956ef4985a7283671))
* Update rabbitmq-components.mk ([`0cff220`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0cff2209b3fcff453f153160593e3281f5a81dd6))
* Merge pull request #86 from rabbitmq/default_vhost_setting_application ([`5e269b1`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5e269b179f7e5d5c7bb82911d77179862e962efb))
* Update rabbitmq-components.mk ([`8413c6e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/8413c6eee00327d8b92236c9b593fa190b970d24))
* Update rabbitmq-components.mk ([`fcc64cd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fcc64cd04f621a1bb696f2b06412d02eff471ea3))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`df9281d`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/df9281d1775f916c4b69adb988878a423291e838))
* Update rabbitmq-components.mk ([`94bb673`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/94bb67344e241e4e8fae48a0a0f61b901a8d4377))
* Update rabbitmq-components.mk ([`5da5208`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5da5208724314d97ca559082d414c563bfb64e8b))
* Bigger timeouts to reduce false-positives ([`5ada447`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5ada447da9820ca8ea5cabab02c33a4db555f081))
* rabbit_auth_cache_SUITE: Bump `random_timing` expiry to 30 seconds ([`325be01`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/325be0168dc93d929c3138708731c3a2b4307bb6))
* Use socket for underlying backend call in vhost check ([`340602f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/340602fa6dd4c665c9077ab7007ea391f639872c))
* Only cache based on client IP ([`1f11fc9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/1f11fc9ab88981beed895382518bf52f39e59405))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`f8c4ef1`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f8c4ef107bb4ef0f8a189a7cd90b67585eafaa6d))
* Update rabbitmq-components.mk ([`27a694f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/27a694f7207b3b205fdd4adeb5cc3501d5113c60))
* Merge pull request #88 from soumen1102/soumen1102-readme.md-updated ([`c223d1b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/c223d1b7c49383aca2e418971f1b65d9131643ad))
* Update rabbitmq-components.mk ([`0a00a7a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/0a00a7a8f40046e70391ac795cc8d7c4ea3375c3))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`ecccef8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ecccef896d2f4837674582f4b77a11318a7ed7c0))
* Update rabbitmq-components.mk ([`cd4d271`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cd4d271e2aec48fd5d7ff93b23fb9b2cc393a98e))
* Update rabbitmq-components.mk ([`8bf7a55`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/8bf7a555ee7aee7aab00d42d960a3a0789cec41b))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`10d4e39`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/10d4e3940f6746d8fc0e67743fe0df9ac1fa305c))
* Update rabbitmq-components.mk ([`e891ef6`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e891ef65395547841dd6269532bb43e00329f44e))
* Update rabbitmq-components.mk ([`e76ee34`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/e76ee34b73baab4165d305f340cc2f4ef0eec3b7))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`c292bdb`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c292bdbca9406e3c1ae43a431d530c5b115b14f6))
* Update rabbitmq-components.mk ([`65ff6c1`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/65ff6c1bece06dea52105804b4588be21ee97eed))
* Update rabbitmq-components.mk ([`dba3bd0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dba3bd0e17bb723e1273563e3fe2b832dee72e84))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`bf5b1d6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bf5b1d617f6114cb4241692c70bdab8b204173ef))
* Update rabbitmq-components.mk ([`b97cb20`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b97cb20be70f7abdcdc9bf6fcbbb15ef240996a4))
* Update rabbitmq-components.mk ([`4b5432d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/4b5432d5622bfeb55834b5c9e4e5111935d92b90))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`640c9af`](https://github.com/rabbitmq/rabbitmq-federation/commit/640c9affbb1f688e539864df579009bb6a328a80))
* Update rabbitmq-components.mk ([`99159ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/99159ced1f1b2915ae661655435be2114f22f3b0))
* Merge pull request #91 from rabbitmq/federation-consumer-name ([`fef7efa`](https://github.com/rabbitmq/rabbitmq-federation/commit/fef7efa6e6ac118c10557b72417fe60922c73a69))
* Update rabbitmq-components.mk ([`2534e5b`](https://github.com/rabbitmq/rabbitmq-federation/commit/2534e5b61cae4ff449b817e980cf20c09d7ee579))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`b6f5c63`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b6f5c6350b8bc5c9a4a619eecd2824216799775c))
* Fix "like" expression in message selector ([`9f6c5ae`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9f6c5ae404a0958b4e14f5ab7c94028c2030117e))
* Update rabbitmq-components.mk ([`1f5ff3a`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1f5ff3a72a88498ebf8c5f917a8541a7ee686b56))
* Update rabbitmq-components.mk ([`536bf58`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/536bf585729b4e6db530f28d3e304d92b3d6d08a))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8dec323`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/8dec323e408b6cbf342b3e1f8ed5dee79c85e75c))
* Update rabbitmq-components.mk ([`4698997`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/4698997fe9fb453e9d3c9e3306ae37542ab12833))
* Update rabbitmq-components.mk ([`f7a03bd`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/f7a03bdcd5bfabfebeb19728ec7d4c1e248a7331))
* CLI tool: wording ([`ffafcd4`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/ffafcd41e15998814ad306ff5cc70c184c44d90b))
* CLI commands: provide more information to the new help command ([`93c373a`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/93c373aef0976708706ac1a34d04309b097aea8f))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`1860dfe`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/1860dfe895b103ce17366d604f5b35611d468a7e))
* Update rabbitmq-components.mk ([`bb75917`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bb75917c3cd098725dd5ae342821f4d2f852b0d5))
* Update rabbitmq-components.mk ([`74f6399`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/74f6399728b27cf3c049cc32cbdc4b6e74fa029f))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`6d333c2`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6d333c250e01bb7522e6f00f6cb1f04a4c165db5))
* Update rabbitmq-components.mk ([`714e49e`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/714e49e5730e39637478dec94f67f6b2646db5d5))
* Update rabbitmq-components.mk ([`64c2e78`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/64c2e780c151f46bf355bd267ed77ec5249776ce))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`1c2dd13`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1c2dd13c7ef08d78694142c02d3543dc071ae2c0))
* Update rabbitmq-components.mk ([`69153fb`](https://github.com/rabbitmq/rabbitmq-sharding/commit/69153fb3a3dd95f7ef7f756754f5387dde5f0323))
* Update rabbitmq-components.mk ([`5cea173`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5cea1738bb9bbc32296da44f90483280fd2047d2))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.14`:

* Merge pull request #57 from rabbitmq/better-amqp10-error-handling ([`1e83575`](https://github.com/rabbitmq/rabbitmq-shovel/commit/1e83575bf11133ae2cf847358d357d52a6aa5ff0))
* Update rabbitmq-components.mk ([`cafb147`](https://github.com/rabbitmq/rabbitmq-shovel/commit/cafb147ef217b48a8bee1b5bec592251bd3904f0))
* Update rabbitmq-components.mk ([`dfe35cf`](https://github.com/rabbitmq/rabbitmq-shovel/commit/dfe35cf67ec488c18e1c4e2ae0cd03b9a2901783))
* Update rabbitmq-components.mk ([`fe1b765`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fe1b7656f0dbf6029893d660352e9d081b678d97))
* Explain the change in #54 ([`bd52c24`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bd52c24ba842dfe4cf7652ee72258d387fed0338))
* Merge pull request #54 from velimir/close-connection ([`e3ea81b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e3ea81b9c3d91839d782837e04d6d6cabb32ab7b))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8c38f5f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/8c38f5f36e5e6f458e5bce0ee381e6a7813d3bae))
* Update rabbitmq-components.mk ([`fddb7c6`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fddb7c6a1fcf5e5db815d5b505ada32f84740da5))
* Update rabbitmq-components.mk ([`75e30b9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/75e30b907bedf257dccb90e6cd9a975229848b13))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4d90eed`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4d90eedd824df77572cadd0d08ac5995ea7a84a8))
* Update rabbitmq-components.mk ([`3d4e637`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3d4e63798cdf94fef156cd488d61542172bec7c5))
* Update rabbitmq-components.mk ([`4b23cc0`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/4b23cc0300f6ffb955ee58b1f869e733d8901193))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4186785`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/41867854ac948f5042765af0c25136b085f66008))
* Update rabbitmq-components.mk ([`212ad9d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/212ad9d6fe03a8dbe8d316e19728260f2290cfd5))
* Update rabbitmq-components.mk ([`a6b6621`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a6b66212b879afa0cecd48f79abd0d13435e5ef4))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`8afae88`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8afae883e74a6be0b619378ef484fe5c569daa51))
* Update rabbitmq-components.mk ([`ee23f21`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ee23f212ac12ca9925c0abc7440d5da3a5391535))
* Update rabbitmq-components.mk ([`275f8df`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/275f8dffbcf064cb140479661a27820e8e492d39))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`d96add6e`](https://github.com/rabbitmq/rabbitmq-management/commit/d96add6e340ce0ad1f6f1d95fe9dccf97ca6b6f6))
* Update rabbitmq-components.mk ([`02a52fba`](https://github.com/rabbitmq/rabbitmq-management/commit/02a52fba0c423cb3fb52613e201dbb5a0647f1df))
* Merge pull request #698 from rabbitmq/disable-sendfile ([`fa89a420`](https://github.com/rabbitmq/rabbitmq-management/commit/fa89a420213ca31b0de1383ef186e8e8e51d956b))
* Merge pull request #693 from rabbitmq/overview-rates ([`bf20ab26`](https://github.com/rabbitmq/rabbitmq-management/commit/bf20ab26e61fa4a6c24f96926251dc3f338c221a))
* Merge pull request #694 from rabbitmq/fix_si_unit_symbol ([`307744eb`](https://github.com/rabbitmq/rabbitmq-management/commit/307744eb897492f12210462e2fd6a8dfb90d069d))
* Update rabbitmq-components.mk ([`aa8642b3`](https://github.com/rabbitmq/rabbitmq-management/commit/aa8642b326aa6e26f5780740a9390a62d5129ae8))
* Update a test to be forward compatible with rabbit:status/0 format changes ([`41d5ebf0`](https://github.com/rabbitmq/rabbitmq-management/commit/41d5ebf0a91600228a482547faafc81698d08c78))
* Merge pull request #688 from rabbitmq/do_not_fail_on_no_user_vhost ([`8d3a3f1c`](https://github.com/rabbitmq/rabbitmq-management/commit/8d3a3f1ccbd3c494a00b7f2a4b1b724088b27f9e))
* Merge pull request #687 from rabbitmq/cors_header_bindings ([`47832d83`](https://github.com/rabbitmq/rabbitmq-management/commit/47832d83ff07998c72e3b0497214acf31df5d227))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`0ff53f1`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0ff53f1e8e85e09628e6fa44c1ef91d58135c9de))
* Update rabbitmq-components.mk ([`1889637`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/18896371f40cb7b81488680fc409f86095e11ce9))
* Update rabbitmq-components.mk ([`b8c8da6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b8c8da66db06edca313509feae3286490daed241))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`292ae5d`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/292ae5d964c4d2734b65a9626b4a9fb912a1f268))
* Update rabbitmq-components.mk ([`9a83c5f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9a83c5f833e1a89e3202ba6bab2c99c06de2696c))
* Update rabbitmq-components.mk ([`6cab9b1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/6cab9b1b87607633e59990f1828ff0ac8f70ddc8))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`9e8dc9a`](https://github.com/rabbitmq/rabbitmq-top/commit/9e8dc9a04b35e4b79a884c0f6d57d2835b2bf9ba))
* Update rabbitmq-components.mk ([`2246ce7`](https://github.com/rabbitmq/rabbitmq-top/commit/2246ce73da0e04e9b4d91a1e17e94380dff39270))
* Update rabbitmq-components.mk ([`b982446`](https://github.com/rabbitmq/rabbitmq-top/commit/b982446fe59e3cb00281591fae25a23f7d654440))
* Compiler warning ([`47033bd`](https://github.com/rabbitmq/rabbitmq-top/commit/47033bdf53410b5b7be09d43cb3f95be8234ab57))
* Take undefined return value from ets:info into account ([`f60d25c`](https://github.com/rabbitmq/rabbitmq-top/commit/f60d25c673a6ad90e682d55d1b259aa4845ea548))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`cfaf9be`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cfaf9befc892c03d5cef3859c8cd918c8f6c8094))
* Update rabbitmq-components.mk ([`c9e0779`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c9e0779844baf7b21afb33754e378543839e874b))
* Update rabbitmq-components.mk ([`8f0de49`](https://github.com/rabbitmq/rabbitmq-tracing/commit/8f0de4988f57fa86c1af61398dab2b4cfa2cc0d9))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`3497ea2`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3497ea229478b182ab5f23c404de3f060547c0b1))
* Update rabbitmq-components.mk ([`b23a039`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b23a039c2585387e33ebefd463c97abd55782b22))
* Update rabbitmq-components.mk ([`789eff6`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/789eff6d36e9f5947f4ee10ae3339eb0ad39d96b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`efe5798`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/efe579846ea1d65c118922225a78fcc5f5a84c67))
* Update rabbitmq-components.mk ([`5a00705`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5a00705be9478c39e3032f1b68453de01c155158))
* Update rabbitmq-components.mk ([`a63eb36`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/a63eb367b6de8a57d4d4cfa14e5b138a37a6fabf))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4c7f39d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4c7f39ddbd8c4bf4f4034c52ef35cb4f550c8971))
* Update rabbitmq-components.mk ([`de6e999`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/de6e9998d0e28b026f2593a9f485f5b91750b715))
* Update rabbitmq-components.mk ([`5d6ecf2`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5d6ecf27735268549046bf3fa1d65231b6e5b15d))
* Tests for #110 ([`66b0b3a`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/66b0b3ad21f6e6197c4177f0e8233d7ce15a0f3e))
* Allow fallback to default_login when using a CONNECT frame ([`09eec55`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/09eec55901679dbabe565a44f5ee56af4cf11f62))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`38d31b8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/38d31b8ac458abd3e2b02116812cba3ff11c2edb))
* Update rabbitmq-components.mk ([`189f090`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/189f090d035cff99f27eabc9f78808b40dc4f3e2))
* Update rabbitmq-components.mk ([`96ead95`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/96ead95156edf2e24fd67c5204f600b343129d40))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`e364608`](https://github.com/rabbitmq/rabbitmq-aws/commit/e3646083a185371e053428ae34aaf2d12577c84f))
* Update rabbitmq-components.mk ([`c827608`](https://github.com/rabbitmq/rabbitmq-aws/commit/c82760818d6b6ee1bdf1937ba709f0db090be45e))
* Update rabbitmq-components.mk ([`c72a56e`](https://github.com/rabbitmq/rabbitmq-aws/commit/c72a56ebb52f343b6a5a23a758e90e92a7997483))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`9fd263d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/9fd263d521e36fe995c49005412f1cec15a75637))
* Update rabbitmq-components.mk ([`bde5616`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/bde5616a5b7869249279de4d30e08da826ca04fd))
* Update rabbitmq-components.mk ([`5414f90`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5414f90f502f7f87ea5ebaa0cc16beb6b8a949be))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`55e6742`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/55e6742727621b5d65343fea4d14e351f1067828))
* Update rabbitmq-components.mk ([`d783695`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d783695b7f5aef0bb00e4e5e2fbdc042f62e3060))
* Update rabbitmq-components.mk ([`3d34e48`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3d34e4854699f61cbc5bbeae2b0eb0ed578bab73))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`5ff614f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5ff614f2d733ef3e9e10dc6e3c2624dec19dc5b6))
* Update rabbitmq-components.mk ([`1c98df0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1c98df05a1de0870c283e2bd6764777987d3e2e6))
* Update rabbitmq-components.mk ([`0804a61`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0804a61d378e6cd228d8c161049dd3b3a3366cff))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`195f15f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/195f15f7fc77c4e7226df01390a09a9a1e4a8efc))
* Update rabbitmq-components.mk ([`2f45564`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2f4556437d68c2aef4ce58c023dd58d1d6332d9d))
* Update rabbitmq-components.mk ([`ffa86a1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ffa86a1a13efaa286b13d239ba24cc28e80f3058))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`a07cfb2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a07cfb200bc241981b33641d6ecb760ad8b1004f))
* Update rabbitmq-components.mk ([`b6a2987`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b6a298711c5ab6d1140794b43b6a7b2d915d8102))
* Update rabbitmq-components.mk ([`1984cb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1984cb33ab43b2cee725f11523ab346731d76fef))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.14`:

* Update rabbitmq-components.mk ([`4a1959c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4a1959c0328607fa9019225457a742cc59b35afd))
* Update rabbitmq-components.mk ([`751ef12`](https://github.com/rabbitmq/rabbitmq-server-release/commit/751ef1231aa0739610cf61ff058ecdc14ba151dc))
* Update rabbitmq-components.mk ([`45ad53f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/45ad53fe540464b3e1984bf214ae5fed53d74c43))
* Require Elixir 1.7.4 for building ([`bffb77a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bffb77ab85df59c2487e752b9a3df98d11fd74d0))
* URL Cleanup ([`ef30ac7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef30ac755fc73ac0d53f2eeb8cbb97fa07318fd0))
