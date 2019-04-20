# Changes since RabbitMQ 3.7.14

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.14`:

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

* Makefile: Remove cipher/hash/iterations default values from default app. env. ([`35c892081`](https://github.com/rabbitmq/rabbitmq-server/commit/35c892081923629fb5b6b0f598f0ddb4da1fd4fd))
* Introduce rabbit_vhost:count/0 (cherry picked from commit dc3c04ffc3862d89d24f55594ae62ab0f8747fdd) (cherry picked from commit d43970fa5bafa972f442471a99fc74bba58bd10f) ([`da6ae4a46`](https://github.com/rabbitmq/rabbitmq-server/commit/da6ae4a46b22d5ba5fd26199d1a2fddc20f99ccf))
* Merge pull request #1975 from rabbitmq/connection_tracking_no_transactions ([`ca15b133f`](https://github.com/rabbitmq/rabbitmq-server/commit/ca15b133f8ca3657571119b33abb4e721d0d2fda))
* Merge pull request #1976 from rabbitmq/rabbitmq-server-1973-2 ([`2ad481bba`](https://github.com/rabbitmq/rabbitmq-server/commit/2ad481bba170335a30efd57996abcfe399783e44))
* Merge pull request #1974 from rabbitmq/rabbitmq-server-1973 ([`3af42998a`](https://github.com/rabbitmq/rabbitmq-server/commit/3af42998a738baa7bc9e423a6da85f2aa5f89af4))
* Restore rabbit_connection_tracking_handler:close_connections/3 ([`6a108c181`](https://github.com/rabbitmq/rabbitmq-server/commit/6a108c181dd45dbd9a81778b75f6da6027908f6b))
* Merge pull request #1971 from rabbitmq/connection_tracking_process ([`134e40d12`](https://github.com/rabbitmq/rabbitmq-server/commit/134e40d12fef83689d943ff103ee41f901c679ad))
* Merge pull request #1960 from rabbitmq/mnesia_use_ram_schema_on_consistency_check ([`b2734ec9b`](https://github.com/rabbitmq/rabbitmq-server/commit/b2734ec9bbd4eb3739905ed0388126a86f7f63b8))
* Merge pull request #1963 from rabbitmq/rabbitmq-server-1962 ([`7ac67b43c`](https://github.com/rabbitmq/rabbitmq-server/commit/7ac67b43c2763bec82cdabed45b8d659b48e1231))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.14`:

* activemq_ct_helpers: Skip test if waiting for ActiveMQ fails ([`31da745`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/31da745766f0266ac48f66d9ad725d55b240db70))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.14`:

* Bigger timeouts to reduce false-positives ([`5ada447`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5ada447da9820ca8ea5cabab02c33a4db555f081))
* rabbit_auth_cache_SUITE: Bump `random_timing` expiry to 30 seconds ([`325be01`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/325be0168dc93d929c3138708731c3a2b4307bb6))
* Use socket for underlying backend call in vhost check ([`340602f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/340602fa6dd4c665c9077ab7007ea391f639872c))
* Only cache based on client IP ([`1f11fc9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/1f11fc9ab88981beed895382518bf52f39e59405))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.14`:

* Explain the change in #54 ([`bd52c24`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bd52c24ba842dfe4cf7652ee72258d387fed0338))
* Merge pull request #54 from velimir/close-connection ([`e3ea81b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e3ea81b9c3d91839d782837e04d6d6cabb32ab7b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.14`:

* Update a test to be forward compatible with rabbit:status/0 format changes ([`41d5ebf0`](https://github.com/rabbitmq/rabbitmq-management/commit/41d5ebf0a91600228a482547faafc81698d08c78))
* Merge pull request #688 from rabbitmq/do_not_fail_on_no_user_vhost ([`8d3a3f1c`](https://github.com/rabbitmq/rabbitmq-management/commit/8d3a3f1ccbd3c494a00b7f2a4b1b724088b27f9e))
* Merge pull request #687 from rabbitmq/cors_header_bindings ([`47832d83`](https://github.com/rabbitmq/rabbitmq-management/commit/47832d83ff07998c72e3b0497214acf31df5d227))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.14`:

* Compiler warning ([`47033bd`](https://github.com/rabbitmq/rabbitmq-top/commit/47033bdf53410b5b7be09d43cb3f95be8234ab57))
* Take undefined return value from ets:info into account ([`f60d25c`](https://github.com/rabbitmq/rabbitmq-top/commit/f60d25c673a6ad90e682d55d1b259aa4845ea548))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.14`:

* Require Elixir 1.7.4 for building ([`bffb77a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bffb77ab85df59c2487e752b9a3df98d11fd74d0))
* URL Cleanup ([`ef30ac7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef30ac755fc73ac0d53f2eeb8cbb97fa07318fd0))

# Changes since RabbitMQ 3.7.14

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.14`:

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

* Makefile: Remove cipher/hash/iterations default values from default app. env. ([`35c892081`](https://github.com/rabbitmq/rabbitmq-server/commit/35c892081923629fb5b6b0f598f0ddb4da1fd4fd))
* Introduce rabbit_vhost:count/0 (cherry picked from commit dc3c04ffc3862d89d24f55594ae62ab0f8747fdd) (cherry picked from commit d43970fa5bafa972f442471a99fc74bba58bd10f) ([`da6ae4a46`](https://github.com/rabbitmq/rabbitmq-server/commit/da6ae4a46b22d5ba5fd26199d1a2fddc20f99ccf))
* Merge pull request #1975 from rabbitmq/connection_tracking_no_transactions ([`ca15b133f`](https://github.com/rabbitmq/rabbitmq-server/commit/ca15b133f8ca3657571119b33abb4e721d0d2fda))
* Merge pull request #1976 from rabbitmq/rabbitmq-server-1973-2 ([`2ad481bba`](https://github.com/rabbitmq/rabbitmq-server/commit/2ad481bba170335a30efd57996abcfe399783e44))
* Merge pull request #1974 from rabbitmq/rabbitmq-server-1973 ([`3af42998a`](https://github.com/rabbitmq/rabbitmq-server/commit/3af42998a738baa7bc9e423a6da85f2aa5f89af4))
* Restore rabbit_connection_tracking_handler:close_connections/3 ([`6a108c181`](https://github.com/rabbitmq/rabbitmq-server/commit/6a108c181dd45dbd9a81778b75f6da6027908f6b))
* Merge pull request #1971 from rabbitmq/connection_tracking_process ([`134e40d12`](https://github.com/rabbitmq/rabbitmq-server/commit/134e40d12fef83689d943ff103ee41f901c679ad))
* Merge pull request #1960 from rabbitmq/mnesia_use_ram_schema_on_consistency_check ([`b2734ec9b`](https://github.com/rabbitmq/rabbitmq-server/commit/b2734ec9bbd4eb3739905ed0388126a86f7f63b8))
* Merge pull request #1963 from rabbitmq/rabbitmq-server-1962 ([`7ac67b43c`](https://github.com/rabbitmq/rabbitmq-server/commit/7ac67b43c2763bec82cdabed45b8d659b48e1231))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.14`:

* activemq_ct_helpers: Skip test if waiting for ActiveMQ fails ([`31da745`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/31da745766f0266ac48f66d9ad725d55b240db70))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.14`:

* Bigger timeouts to reduce false-positives ([`5ada447`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5ada447da9820ca8ea5cabab02c33a4db555f081))
* rabbit_auth_cache_SUITE: Bump `random_timing` expiry to 30 seconds ([`325be01`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/325be0168dc93d929c3138708731c3a2b4307bb6))
* Use socket for underlying backend call in vhost check ([`340602f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/340602fa6dd4c665c9077ab7007ea391f639872c))
* Only cache based on client IP ([`1f11fc9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/1f11fc9ab88981beed895382518bf52f39e59405))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.14`:

* Explain the change in #54 ([`bd52c24`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bd52c24ba842dfe4cf7652ee72258d387fed0338))
* Merge pull request #54 from velimir/close-connection ([`e3ea81b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/e3ea81b9c3d91839d782837e04d6d6cabb32ab7b))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.14`:

* Update a test to be forward compatible with rabbit:status/0 format changes ([`41d5ebf0`](https://github.com/rabbitmq/rabbitmq-management/commit/41d5ebf0a91600228a482547faafc81698d08c78))
* Merge pull request #688 from rabbitmq/do_not_fail_on_no_user_vhost ([`8d3a3f1c`](https://github.com/rabbitmq/rabbitmq-management/commit/8d3a3f1ccbd3c494a00b7f2a4b1b724088b27f9e))
* Merge pull request #687 from rabbitmq/cors_header_bindings ([`47832d83`](https://github.com/rabbitmq/rabbitmq-management/commit/47832d83ff07998c72e3b0497214acf31df5d227))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.14`:

* Compiler warning ([`47033bd`](https://github.com/rabbitmq/rabbitmq-top/commit/47033bdf53410b5b7be09d43cb3f95be8234ab57))
* Take undefined return value from ets:info into account ([`f60d25c`](https://github.com/rabbitmq/rabbitmq-top/commit/f60d25c673a6ad90e682d55d1b259aa4845ea548))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.14`:

* Require Elixir 1.7.4 for building ([`bffb77a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/bffb77ab85df59c2487e752b9a3df98d11fd74d0))
* URL Cleanup ([`ef30ac7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ef30ac755fc73ac0d53f2eeb8cbb97fa07318fd0))
