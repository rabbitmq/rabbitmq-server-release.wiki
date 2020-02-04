# Changes since RabbitMQ 3.7.24-beta.1

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.24-beta.1`:

* Introduce rabbit_{exchange,amqqueue}:lookup_many/1 ([`864ec1e7b`](https://github.com/rabbitmq/rabbitmq-server/commit/864ec1e7b3834203f18cf6528910ff05aac0e40c))
* rabbit_exchange:lookup/1: support lists of keys like rabbit_amqqueue does (cherry picked from commit 6eb7144387f89747e7d65b05a4dea42c20457e06) ([`f26104137`](https://github.com/rabbitmq/rabbitmq-server/commit/f26104137ac922d7ca0c76b8b33cc3f43e9009ec))
* Remove duplicate specs ([`5ec6bbd04`](https://github.com/rabbitmq/rabbitmq-server/commit/5ec6bbd046d4caa248c9286e66e5effec87557b6))
* rabbit_guide:string/2: support binary prefixes (cherry picked from commit de658de4a998dc3f205bb5882d06b5d1769c7db0) ([`6c79213d4`](https://github.com/rabbitmq/rabbitmq-server/commit/6c79213d49c336f891c9a87ead15a6f50b8b793b))
* Merge pull request #2228 from rabbitmq/rabbitmq-server-2222-2 ([`b35ac6ee2`](https://github.com/rabbitmq/rabbitmq-server/commit/b35ac6ee2aef64a29de23ccfcc3988742a796005))
* Make it possible to pre-configure cluster name via config ([`a1ac3cde0`](https://github.com/rabbitmq/rabbitmq-server/commit/a1ac3cde0c7815f0378f754815b06e04ebc6336c))
* Merge pull request #2227 from rabbitmq/rabbitmq-server-2222 Override OTP handlers to gracefully shut down on SIGTERM, SIGQUIT (cherry picked from commit aa48d22d073c2b10122a920034dc4f6825424cab) ([`6ebf50b26`](https://github.com/rabbitmq/rabbitmq-server/commit/6ebf50b26f2eb6c2cac58ff368b367d263982845))
* Merge pull request #2221 from loguntsov/patch-1 ([`399ae68df`](https://github.com/rabbitmq/rabbitmq-server/commit/399ae68df46b50d9badfa626e77db65a6237cc30))
* fix decrypt_start_app_wrong_passphrase in unit_SUITE ([`f993dd2f8`](https://github.com/rabbitmq/rabbitmq-server/commit/f993dd2f8a1aceb7a674b573ed9ced34ada5b579))
* unit_SUITE: Declare test plugins' dependencies ([`d5a57bdfe`](https://github.com/rabbitmq/rabbitmq-server/commit/d5a57bdfebe167e64931998faea058d484ebd5c2))
* unit_SUITE: Fix test plugin's dependencies ([`8267eb498`](https://github.com/rabbitmq/rabbitmq-server/commit/8267eb49867691b55d467129ed9bc055571e6bdf))
* rabbit_plugins: Filter non-plugins out ([`d6746af0e`](https://github.com/rabbitmq/rabbitmq-server/commit/d6746af0ea025878b34612a28a4268b773091391))
* Merge pull request #2209 from rabbitmq/tomyouyou-tomyouyou-autoheal-l ([`b55db118b`](https://github.com/rabbitmq/rabbitmq-server/commit/b55db118b67ca3428302c1351bd3424941f209d8))
* Drive-by change: correct a typo ([`3b2c600d2`](https://github.com/rabbitmq/rabbitmq-server/commit/3b2c600d2baaae6e2184a3e7454ba1faab286b13))
* rabbit_feature_flags: Remove module part in local function calls ([`5fb67e353`](https://github.com/rabbitmq/rabbitmq-server/commit/5fb67e35392a3d38036dde185da509f5054e9124))
* This feature flag log message should be a debug one ([`84305ace6`](https://github.com/rabbitmq/rabbitmq-server/commit/84305ace6ffbe2bae497fa10ab58cd7d1c935d33))
* Merge pull request #2204 from rabbitmq/vesc-959-change-msg-to-debug ([`6d57e0a77`](https://github.com/rabbitmq/rabbitmq-server/commit/6d57e0a7746269cadef2f4903a2f1a0a03935202))
* rabbit_variable_queue: Adapt to new rabbit_recovery_terms:open_table/1 ([`256d04778`](https://github.com/rabbitmq/rabbitmq-server/commit/256d047788030256bb15c00f824b84f5d92638b6))
* rabbit_variable_queue: Normalize indentation ([`113d40977`](https://github.com/rabbitmq/rabbitmq-server/commit/113d40977b128e87fee468d765beef978beb0f6e))
* Reformatted #2198 by @nyczol, references #2197, #2199 ([`fa78a548a`](https://github.com/rabbitmq/rabbitmq-server/commit/fa78a548a1407f5e1b5a646bbcff0b592fc63ae0))
* Remove an assertion that doesn't make much sense post-#2195 ([`69e15ebb2`](https://github.com/rabbitmq/rabbitmq-server/commit/69e15ebb2ce398a084f0df96abebb9c7e48b5617))
* Wait for virtual host recovery longer, ref #2195 ([`b73ae5e8b`](https://github.com/rabbitmq/rabbitmq-server/commit/b73ae5e8b719c2edb3f1f05471a0424d42053c30))
* vhost_SUITE: update expectations post-#2195 ([`5a022822e`](https://github.com/rabbitmq/rabbitmq-server/commit/5a022822e7b466d5648f099e9b0c0f2b9d8d6b06))
* Merge pull request #2195 from rabbitmq/rabbitmq-server-2194 ([`218a682f7`](https://github.com/rabbitmq/rabbitmq-server/commit/218a682f75558fb0c5709e318849a0eb0382b188))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.24-beta.1`:

* Disable OTP 23 warnings for xref, too ([`13fa0ed`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/13fa0ed78dc503f91da145edb4b1a5e3dc4f1303))
* Exclude http_uri:parse/2, too ([`7b194eb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/7b194ebcef54de15118f3851b14515d204bf1b33))
* Silence new deprecation warnings on OTP 23 ([`e68c992`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/e68c9924912503d83dfd43e541bd18e544e692ee))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.24-beta.1`:

* Revert "Merge pull request #42 from rabbitmq/rabbitmq-management-760" ([`6387535`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/63875357abf430c12a0364a20bd6a0e84bb7338a))
* Merge pull request #42 from rabbitmq/rabbitmq-management-760 ([`64fb5e5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/64fb5e53ffc8aaa89f2d1b5aa3fc1176a5ec26dc))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.24-beta.1`:

* Merge pull request #91 from rabbitmq/rabbitmq-management-agent-90-reduce-log-spam ([`88bce2b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/88bce2b3d4216c2c4db6d8ae914411f24768c659))
* Log missing handle.exe warnings as such, closes #90 ([`d849756`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d849756ca3e124a9cdb7c8b2e60d5bf8259bc82c))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.24-beta.1`:

* Revert "Fixes a function_clause in httpc:request/5" ([`677ca591`](https://github.com/rabbitmq/rabbitmq-management/commit/677ca5910d9f4368ac46e7894017b1227fd813bf))
* Merge pull request #768 from rabbitmq/rabbitmq-management-767 ([`6746b669`](https://github.com/rabbitmq/rabbitmq-management/commit/6746b669613d1dc1a3374f7e8ed20bd3beb281bd))
* Allow ;charset=utf-8 in content-type header ([`1d338c6c`](https://github.com/rabbitmq/rabbitmq-management/commit/1d338c6c725f2ed59a7e907c50ff9de7469278b8))
* Always allow OPTIONS for /api/login ([`b305eb9f`](https://github.com/rabbitmq/rabbitmq-management/commit/b305eb9f7a9a7180518afac4548e42d4aa32fbda))
* Merge pull request #765 from rabbitmq/post-login-endpoint ([`ceb84cd6`](https://github.com/rabbitmq/rabbitmq-management/commit/ceb84cd618a347d2c6423525df0ab379a087345b))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.24-beta.1`:

* Merge pull request #3 from nopjia/master ([`cc0b30c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/cc0b30c3e9b900da8fb794374f218886293432fa))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.24-beta.1`:

* Ignore xrefr ([`5ca8792`](https://github.com/rabbitmq/rabbitmq-aws/commit/5ca8792f54eb048327d7445559eae8237acfb8cb))
* Disable OTP 23 warnings for xref, too ([`6a4de40`](https://github.com/rabbitmq/rabbitmq-aws/commit/6a4de4093f0dee09a0c59fd40c6fc0d0fd0f38b7))
* Silence one more deprecation warning new in OTP 23 ([`0a18a77`](https://github.com/rabbitmq/rabbitmq-aws/commit/0a18a7757904279f72373e1cd775e9a919caa4a4))
* Silence new deprecation warnings on OTP 23 ([`75e1668`](https://github.com/rabbitmq/rabbitmq-aws/commit/75e1668f974e39836dcaeddac8a725b137a996b6))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.24-beta.1`:

* Disable OTP 23 warnings for xref, too ([`f6c5c0c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f6c5c0cf806fb80367fe4c9ddbdc1a5f6a4a027e))
* Silence new deprecation warnings on OTP 23 ([`b377979`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b3779793c6371cef986337cd166148ec40df1599))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.24-beta.1`:

* Add package changelog entries for 3.7.24-rc.1 ([`1962b1a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1962b1a1511a9de586d83afc33a5af91a2f3bfb2))
* Merge pull request #114 from bogdando/fix_ci ([`54d7660`](https://github.com/rabbitmq/rabbitmq-server-release/commit/54d7660b189d0ee720c58132eb5dcddf3e59a7bc))

# Changes since RabbitMQ 3.7.23

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.23`:

* Merge branch 'nyczol-configurable_gc_threshold' ([`b70710a`](https://github.com/rabbitmq/rabbitmq-common/commit/b70710a8ddd276db831886e0debc6a5c661e61dd))
* Git: Sync .gitignore from master ([`6ab6b04`](https://github.com/rabbitmq/rabbitmq-common/commit/6ab6b04f62bec811c3b5b82103a6e9771fc992d0))
* rabbitmq-components.mk: Locate Umbrella relative to $(APPS_DIR)/my_app as well ([`c9acbb7`](https://github.com/rabbitmq/rabbitmq-common/commit/c9acbb7782eebec85b130f0c77ea01d7e9b9a1da))
* rabbitmq-tools.mk: Add `sync-gitignore-from-master` helper ([`76032a7`](https://github.com/rabbitmq/rabbitmq-common/commit/76032a72b6bd6be3195a767417a9b9c6431eca78))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.23`:

* Introduce rabbit_{exchange,amqqueue}:lookup_many/1 ([`864ec1e7b`](https://github.com/rabbitmq/rabbitmq-server/commit/864ec1e7b3834203f18cf6528910ff05aac0e40c))
* rabbit_exchange:lookup/1: support lists of keys like rabbit_amqqueue does (cherry picked from commit 6eb7144387f89747e7d65b05a4dea42c20457e06) ([`f26104137`](https://github.com/rabbitmq/rabbitmq-server/commit/f26104137ac922d7ca0c76b8b33cc3f43e9009ec))
* Remove duplicate specs ([`5ec6bbd04`](https://github.com/rabbitmq/rabbitmq-server/commit/5ec6bbd046d4caa248c9286e66e5effec87557b6))
* rabbit_guide:string/2: support binary prefixes (cherry picked from commit de658de4a998dc3f205bb5882d06b5d1769c7db0) ([`6c79213d4`](https://github.com/rabbitmq/rabbitmq-server/commit/6c79213d49c336f891c9a87ead15a6f50b8b793b))
* Merge pull request #2228 from rabbitmq/rabbitmq-server-2222-2 ([`b35ac6ee2`](https://github.com/rabbitmq/rabbitmq-server/commit/b35ac6ee2aef64a29de23ccfcc3988742a796005))
* Make it possible to pre-configure cluster name via config ([`a1ac3cde0`](https://github.com/rabbitmq/rabbitmq-server/commit/a1ac3cde0c7815f0378f754815b06e04ebc6336c))
* Merge pull request #2227 from rabbitmq/rabbitmq-server-2222 Override OTP handlers to gracefully shut down on SIGTERM, SIGQUIT (cherry picked from commit aa48d22d073c2b10122a920034dc4f6825424cab) ([`6ebf50b26`](https://github.com/rabbitmq/rabbitmq-server/commit/6ebf50b26f2eb6c2cac58ff368b367d263982845))
* Merge pull request #2221 from loguntsov/patch-1 ([`399ae68df`](https://github.com/rabbitmq/rabbitmq-server/commit/399ae68df46b50d9badfa626e77db65a6237cc30))
* fix decrypt_start_app_wrong_passphrase in unit_SUITE ([`f993dd2f8`](https://github.com/rabbitmq/rabbitmq-server/commit/f993dd2f8a1aceb7a674b573ed9ced34ada5b579))
* unit_SUITE: Declare test plugins' dependencies ([`d5a57bdfe`](https://github.com/rabbitmq/rabbitmq-server/commit/d5a57bdfebe167e64931998faea058d484ebd5c2))
* unit_SUITE: Fix test plugin's dependencies ([`8267eb498`](https://github.com/rabbitmq/rabbitmq-server/commit/8267eb49867691b55d467129ed9bc055571e6bdf))
* rabbit_plugins: Filter non-plugins out ([`d6746af0e`](https://github.com/rabbitmq/rabbitmq-server/commit/d6746af0ea025878b34612a28a4268b773091391))
* Merge pull request #2209 from rabbitmq/tomyouyou-tomyouyou-autoheal-l ([`b55db118b`](https://github.com/rabbitmq/rabbitmq-server/commit/b55db118b67ca3428302c1351bd3424941f209d8))
* Drive-by change: correct a typo ([`3b2c600d2`](https://github.com/rabbitmq/rabbitmq-server/commit/3b2c600d2baaae6e2184a3e7454ba1faab286b13))
* rabbit_feature_flags: Remove module part in local function calls ([`5fb67e353`](https://github.com/rabbitmq/rabbitmq-server/commit/5fb67e35392a3d38036dde185da509f5054e9124))
* This feature flag log message should be a debug one ([`84305ace6`](https://github.com/rabbitmq/rabbitmq-server/commit/84305ace6ffbe2bae497fa10ab58cd7d1c935d33))
* Merge pull request #2204 from rabbitmq/vesc-959-change-msg-to-debug ([`6d57e0a77`](https://github.com/rabbitmq/rabbitmq-server/commit/6d57e0a7746269cadef2f4903a2f1a0a03935202))
* rabbit_variable_queue: Adapt to new rabbit_recovery_terms:open_table/1 ([`256d04778`](https://github.com/rabbitmq/rabbitmq-server/commit/256d047788030256bb15c00f824b84f5d92638b6))
* rabbit_variable_queue: Normalize indentation ([`113d40977`](https://github.com/rabbitmq/rabbitmq-server/commit/113d40977b128e87fee468d765beef978beb0f6e))
* Reformatted #2198 by @nyczol, references #2197, #2199 ([`fa78a548a`](https://github.com/rabbitmq/rabbitmq-server/commit/fa78a548a1407f5e1b5a646bbcff0b592fc63ae0))
* Remove an assertion that doesn't make much sense post-#2195 ([`69e15ebb2`](https://github.com/rabbitmq/rabbitmq-server/commit/69e15ebb2ce398a084f0df96abebb9c7e48b5617))
* Wait for virtual host recovery longer, ref #2195 ([`b73ae5e8b`](https://github.com/rabbitmq/rabbitmq-server/commit/b73ae5e8b719c2edb3f1f05471a0424d42053c30))
* vhost_SUITE: update expectations post-#2195 ([`5a022822e`](https://github.com/rabbitmq/rabbitmq-server/commit/5a022822e7b466d5648f099e9b0c0f2b9d8d6b06))
* Merge pull request #2195 from rabbitmq/rabbitmq-server-2194 ([`218a682f7`](https://github.com/rabbitmq/rabbitmq-server/commit/218a682f75558fb0c5709e318849a0eb0382b188))
* Merge branch 'nyczol-configurable_gc_threshold' ([`3c410ba3c`](https://github.com/rabbitmq/rabbitmq-server/commit/3c410ba3c8cb8f6d0566789cabdd32e0355514e2))
* Git: Sync .gitignore from master ([`b9ebc6750`](https://github.com/rabbitmq/rabbitmq-server/commit/b9ebc67504308c46a410b79d13cd998603f0d6d0))
* Update rabbitmq-components.mk ([`e77507fc2`](https://github.com/rabbitmq/rabbitmq-server/commit/e77507fc2dce4f12f6d694cc7402f91b3e3d1500))
* Merge pull request #2181 from rabbitmq/rabbitmq-server-2044 ([`6bb89ad97`](https://github.com/rabbitmq/rabbitmq-server/commit/6bb89ad975f8acc53dbf8e707886e5044d930d30))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`82c5b27`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/82c5b2720b576db557ebaaaa0aeadd2582116f30))
* Update rabbitmq-components.mk ([`2fa89c9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/2fa89c9e081af8f2a1772c991384f0f63d709e43))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.23`:

* Disable OTP 23 warnings for xref, too ([`13fa0ed`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/13fa0ed78dc503f91da145edb4b1a5e3dc4f1303))
* Exclude http_uri:parse/2, too ([`7b194eb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/7b194ebcef54de15118f3851b14515d204bf1b33))
* Silence new deprecation warnings on OTP 23 ([`e68c992`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/e68c9924912503d83dfd43e541bd18e544e692ee))
* Git: Sync .gitignore from master ([`6457afa`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6457afa3b02246ffe0d1b9a4ebe4f894413c6784))
* Update rabbitmq-components.mk ([`42613de`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/42613de5ae0c6ca11b24cb7fc2a57e40a0e98f2e))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`00be389`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/00be3890f7f425b36b3aaf87b3d38b4a1cb9174a))
* Update rabbitmq-components.mk ([`110f66b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/110f66b11a3d8b34c38e764aa1a3acfa31b73f0e))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`d0fdd86`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d0fdd861c86bf4afa4d549cc1a6e8b935fb31aaf))
* Update rabbitmq-components.mk ([`c35406e`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c35406e543dc170f71b5efe6d27f3665f5e2dbd5))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`47c16dd`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/47c16dd9e6dd0d0061839b7cd5054bab86fa7edf))
* Update rabbitmq-components.mk ([`8615353`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/86153534842ffd0f83277e0d28b8d8e3a261c972))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`b3f4136`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b3f4136e29a244f3a482dc1913b8c7f6cacc575c))
* Update rabbitmq-components.mk ([`354d9b4`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/354d9b42a60d551a5b5625b56c6c78928df9b263))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`677933c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/677933ce64a11925507a577827989954a678924c))
* Update rabbitmq-components.mk ([`9f0f6cd`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/9f0f6cd3ed6c74b659cab27db0a8ec078a8f5ba2))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`826f1d5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/826f1d5097b9f037ee13ede41bd61838c4651b26))
* Update rabbitmq-components.mk ([`b1098ad`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b1098ad32b1ac9c2d9be5c9b71bce24ce41b9982))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`7b832c5`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7b832c5d6d6887849a94390acf446c7facf35f13))
* Update rabbitmq-components.mk ([`9503042`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9503042361d06693794d1350a337b8d15db6b7db))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.23`:

* Make #amqqueue{} a private record ([`d877e20`](https://github.com/rabbitmq/rabbitmq-federation/commit/d877e20db28b5d7ec2c2a5589b047d3302dbaffe))
* Git: Sync .gitignore from master ([`7e9f7fc`](https://github.com/rabbitmq/rabbitmq-federation/commit/7e9f7fcc2b524484c89f81a05e8155f0823d0d1a))
* Update rabbitmq-components.mk ([`a9a4fbd`](https://github.com/rabbitmq/rabbitmq-federation/commit/a9a4fbd509c35fa275a7a59232de5db1b1ab02a7))
* Merge branch 'lrb-delete-federation-exchange' ([`8da34ed`](https://github.com/rabbitmq/rabbitmq-federation/commit/8da34ed43b43ef9ede45d3edcdeabaeffa91f90c))
* Merge pull request #99 from rabbitmq/delete-federation-exchange ([`365e712`](https://github.com/rabbitmq/rabbitmq-federation/commit/365e7128f1650e6eb14b8b0183526b6aff607f4c))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`ae1f857`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/ae1f8570aab476b0fd3c4f90c6ff6c8ed0411c6e))
* Update rabbitmq-components.mk ([`7047c83`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7047c835daffcdfc5c55cbd13a807e2d2f47babb))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`cbe7cfd`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cbe7cfdb1f2e11b0ae2df73472f30585747c843c))
* Update rabbitmq-components.mk ([`25ac891`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/25ac89129c785d8cf98a7e9f3af4d63e4477517c))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`fdeb397`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/fdeb397a40fb323580b052e17d58cb2ec506835c))
* Update rabbitmq-components.mk ([`e0fc36f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/e0fc36f6e941ba5a4202202830d056461423807a))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`1bd2e42`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/1bd2e425da271515e2336636fe2387be36e5498a))
* Update rabbitmq-components.mk ([`4278a46`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/4278a464a1e62005d92ae2f74baaf62935245969))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`ebd4ad8`](https://github.com/rabbitmq/rabbitmq-sharding/commit/ebd4ad8f4671d78e1da870b3373557e145eac1e3))
* Update rabbitmq-components.mk ([`d1bc1ff`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d1bc1ffd8e98e7ae8eb36d994a6c4e6af76f0511))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`739cfa4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/739cfa47a05ce14308ed92d52e3b0e33df244a40))
* Update rabbitmq-components.mk ([`8bb7376`](https://github.com/rabbitmq/rabbitmq-shovel/commit/8bb73769649f902462dae0d401455d9543abf5f8))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`a3127b5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a3127b56683dda301ffe8410631f6956f41d116e))
* Update rabbitmq-components.mk ([`d77976b`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d77976bd2b7a535a2177c5b48b88e517a873136a))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`736ea9d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/736ea9d0c93a8570d45ac690cb59eee4bf1a4bfb))
* Update rabbitmq-components.mk ([`47aef8e`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/47aef8e6679db28b63599a1bc1f80c4b1582915e))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.23`:

* Revert "Merge pull request #42 from rabbitmq/rabbitmq-management-760" ([`6387535`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/63875357abf430c12a0364a20bd6a0e84bb7338a))
* Merge pull request #42 from rabbitmq/rabbitmq-management-760 ([`64fb5e5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/64fb5e53ffc8aaa89f2d1b5aa3fc1176a5ec26dc))
* Git: Sync .gitignore from master ([`e5c04d6`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/e5c04d6a1a272f120bebd436385527bdc6a27c97))
* Update rabbitmq-components.mk ([`2c381df`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/2c381df8bad3218b1f7b2e28783f87a0831db223))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.23`:

* Merge pull request #91 from rabbitmq/rabbitmq-management-agent-90-reduce-log-spam ([`88bce2b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/88bce2b3d4216c2c4db6d8ae914411f24768c659))
* Log missing handle.exe warnings as such, closes #90 ([`d849756`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d849756ca3e124a9cdb7c8b2e60d5bf8259bc82c))
* Git: Sync .gitignore from master ([`449cad5`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/449cad5ffac40ed80e4649ded606e24db7cb84b6))
* Update rabbitmq-components.mk ([`b9f4fc8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b9f4fc8ec3d097f8576f7882596970fb4f4e1e04))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.23`:

* Revert "Fixes a function_clause in httpc:request/5" ([`677ca591`](https://github.com/rabbitmq/rabbitmq-management/commit/677ca5910d9f4368ac46e7894017b1227fd813bf))
* Merge pull request #768 from rabbitmq/rabbitmq-management-767 ([`6746b669`](https://github.com/rabbitmq/rabbitmq-management/commit/6746b669613d1dc1a3374f7e8ed20bd3beb281bd))
* Allow ;charset=utf-8 in content-type header ([`1d338c6c`](https://github.com/rabbitmq/rabbitmq-management/commit/1d338c6c725f2ed59a7e907c50ff9de7469278b8))
* Always allow OPTIONS for /api/login ([`b305eb9f`](https://github.com/rabbitmq/rabbitmq-management/commit/b305eb9f7a9a7180518afac4548e42d4aa32fbda))
* Merge pull request #765 from rabbitmq/post-login-endpoint ([`ceb84cd6`](https://github.com/rabbitmq/rabbitmq-management/commit/ceb84cd618a347d2c6423525df0ab379a087345b))
* Git: Sync .gitignore from master ([`dd5b6579`](https://github.com/rabbitmq/rabbitmq-management/commit/dd5b657952d67efe65a22d37da1c956e64240993))
* Update rabbitmq-components.mk ([`e5c6c624`](https://github.com/rabbitmq/rabbitmq-management/commit/e5c6c624b63a3169aa6667065b4e0a0e01b9f975))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`32e1698`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/32e1698697cdbd83a85fd340f90549c745b5c1eb))
* Update rabbitmq-components.mk ([`cd49f1b`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/cd49f1b9996acbb266cb85fb3041d30dc4d29e29))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`eba3830`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/eba38300966136b58c2af995beca9203f271cd90))
* Update rabbitmq-components.mk ([`6cd7ee5`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/6cd7ee5926d7f8c44dd5d16430202291adb3cfda))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`884ff8d`](https://github.com/rabbitmq/rabbitmq-top/commit/884ff8d040bf82d04c7889a43ae4cd9c9cfdd6b2))
* Update rabbitmq-components.mk ([`a4f73fa`](https://github.com/rabbitmq/rabbitmq-top/commit/a4f73fad18bb30d3ba1a3b9711b81c83312f42f4))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`159a3f1`](https://github.com/rabbitmq/rabbitmq-tracing/commit/159a3f13f355dbe3544d0668ae5a44fbaebf43a5))
* Update rabbitmq-components.mk ([`3ce90f7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3ce90f73808b9a05fdd86550721945f204910a4d))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`ff1d3f4`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff1d3f480fb72757a434a712fecc5c5f5c80b6f1))
* Update rabbitmq-components.mk ([`83a48cb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/83a48cb546fec2f8abbd2a51bf6fc28ec206c4f7))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.23`:

* Merge pull request #3 from nopjia/master ([`cc0b30c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/cc0b30c3e9b900da8fb794374f218886293432fa))
* Git: Sync .gitignore from master ([`9cc53f8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/9cc53f853cdbe7adce1da9507fe7b86260449c92))
* Update rabbitmq-components.mk ([`f9f004b`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/f9f004b69188da00b53bcd3855adfc21911edbf1))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`863746c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/863746cbd308635cac06d6323afbc0484a362ac1))
* Update rabbitmq-components.mk ([`33609f3`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/33609f3e2fa9a4581dc044f2967a0d8129384374))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`bb883b4`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/bb883b43423531660d16bda9ad96e5643779baa3))
* Update rabbitmq-components.mk ([`12b672f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/12b672f40033998a675399e65e0ef040d899764f))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.23`:

* Ignore xrefr ([`5ca8792`](https://github.com/rabbitmq/rabbitmq-aws/commit/5ca8792f54eb048327d7445559eae8237acfb8cb))
* Disable OTP 23 warnings for xref, too ([`6a4de40`](https://github.com/rabbitmq/rabbitmq-aws/commit/6a4de4093f0dee09a0c59fd40c6fc0d0fd0f38b7))
* Silence one more deprecation warning new in OTP 23 ([`0a18a77`](https://github.com/rabbitmq/rabbitmq-aws/commit/0a18a7757904279f72373e1cd775e9a919caa4a4))
* Silence new deprecation warnings on OTP 23 ([`75e1668`](https://github.com/rabbitmq/rabbitmq-aws/commit/75e1668f974e39836dcaeddac8a725b137a996b6))
* Pass xref on OTP 23 [master] ([`b9d94eb`](https://github.com/rabbitmq/rabbitmq-aws/commit/b9d94eb9d132ca427397e45d98038161d22f3afa))
* Compile on OTP 23 [master] ([`e57ccee`](https://github.com/rabbitmq/rabbitmq-aws/commit/e57cceeed590f6ffaa22c3e039e780cc58789b43))
* Git: Sync .gitignore from master ([`82e7a1b`](https://github.com/rabbitmq/rabbitmq-aws/commit/82e7a1b42387e9df2e015a84a1d9bd3b4f77024f))
* Update rabbitmq-components.mk ([`918e854`](https://github.com/rabbitmq/rabbitmq-aws/commit/918e8548750db0bfe0d47848ec342c66822c2d01))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.23`:

* Disable OTP 23 warnings for xref, too ([`f6c5c0c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f6c5c0cf806fb80367fe4c9ddbdc1a5f6a4a027e))
* Silence new deprecation warnings on OTP 23 ([`b377979`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b3779793c6371cef986337cd166148ec40df1599))
* Git: Sync .gitignore from master ([`4115741`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4115741bea922decfc0d2b46852c0764e2dee2a6))
* Update rabbitmq-components.mk ([`3f0979a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3f0979a9874325e295a4193b891d7ff87a558b73))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`e06eddc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e06eddc460242a05787b06783348431683acec99))
* Update rabbitmq-components.mk ([`fe0a7ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/fe0a7ce2bc2e7766aeb64529c31dc6099fc6e8f3))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`0de7774`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0de7774013bc45aef17557f2be5cbe672cd5cb42))
* Update rabbitmq-components.mk ([`d6f3279`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d6f3279edd6eb74321278efb14769e3feb5f6e3c))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`09242d4`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/09242d4162519ce88a154c3364f8c99011b907da))
* Update rabbitmq-components.mk ([`0d9a6dc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/0d9a6dcd502df9d36aa9ede0ceeca65f9cb98cee))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.23`:

* Git: Sync .gitignore from master ([`a9e00c7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a9e00c79121e81c71df2d4accb8a385e3ba971c7))
* Update rabbitmq-components.mk ([`5bb2c65`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/5bb2c6551664cfe485324c42f7ae6a617cb8ea18))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.23`:

* Add package changelog entries for 3.7.24-rc.1 ([`1962b1a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1962b1a1511a9de586d83afc33a5af91a2f3bfb2))
* Merge pull request #114 from bogdando/fix_ci ([`54d7660`](https://github.com/rabbitmq/rabbitmq-server-release/commit/54d7660b189d0ee720c58132eb5dcddf3e59a7bc))
* Add package changelog entries for 3.7.24-beta.1 ([`9af5624`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9af5624ab56b034b04714e0d9be93b54b690f71a))
* Git: Sync .gitignore from master ([`c940be4`](https://github.com/rabbitmq/rabbitmq-server-release/commit/c940be4607121c10d633418ffbefb1f973351316))
* Update rabbitmq-components.mk ([`a7bc7b2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a7bc7b2ed6219e74e06522b161a546645fccd7f4))
