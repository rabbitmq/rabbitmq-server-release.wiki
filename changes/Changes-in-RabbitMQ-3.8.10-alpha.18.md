# Changes since RabbitMQ 3.8.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.9`:

* Merge pull request #422 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`fb35602`](https://github.com/rabbitmq/rabbitmq-common/commit/fb35602affbda499a560441315e1c233ddb10d30))
* Merge pull request #420 from rabbitmq/rabbitmq-server-2473 ([`d35c8fd`](https://github.com/rabbitmq/rabbitmq-common/commit/d35c8fdbfa33e47bbb4981a5628aa84a12666277))
* rabbit_env: Fix parsing of $CONF_ENV_FILE output ([`d59db9e`](https://github.com/rabbitmq/rabbitmq-common/commit/d59db9e033a58e1e7cd23ccf4499c4d190f17ede))
* Update Cowboy to 2.8.0 ([`bcf498a`](https://github.com/rabbitmq/rabbitmq-common/commit/bcf498a5e740388aa431498e30ecba71d4f4d7f6))
* Merge pull request #418 from rabbitmq/lrb-handle-undefined-get ([`a2a96d0`](https://github.com/rabbitmq/rabbitmq-common/commit/a2a96d0a0ae89d21c19a7ca325166c3ebd2c1b2f))
* Merge pull request #409 from rabbitmq/auth-attempt-metrics ([`f243046`](https://github.com/rabbitmq/rabbitmq-common/commit/f24304667102bba79dabe2b951444516b4e6cdb9))
* Merge pull request #416 from nicocaille/master ([`dea70e4`](https://github.com/rabbitmq/rabbitmq-common/commit/dea70e476999a2136883e1b4df89827811863e80))
* Merge pull request #412 from rabbitmq/lrb-update-mix_task_archive_deps ([`c159e40`](https://github.com/rabbitmq/rabbitmq-common/commit/c159e406c056cbdc584ce7886c78c5717d26d760))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`3bbe26f`](https://github.com/rabbitmq/rabbitmq-common/commit/3bbe26fed31b2c13348f4533a5499813db77c3ba))
* rpc module calls can return a {badrpc, term()} ([`04c9531`](https://github.com/rabbitmq/rabbitmq-common/commit/04c95318379ef5a2c0ef6cb6df2aeafd1a67464d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.9`:

* Merge pull request #2494 from rabbitmq/rabbitmq-server-2493 ([`bb1f9974b`](https://github.com/rabbitmq/rabbitmq-server/commit/bb1f9974ba2d6de2cef2974e2ece01facbc642b5))
* Merge pull request #2489 from rabbitmq/rabbitmq-server-2488 ([`333a4959a`](https://github.com/rabbitmq/rabbitmq-server/commit/333a4959adeeda95e4932b41c6d3b6327b76eaa7))
* publisher_confirms_parallel_SUITE: Don't run `confirm_minority` in parallel ([`cdcf30380`](https://github.com/rabbitmq/rabbitmq-server/commit/cdcf303804586424aaa9c553ca310f4281bb79f5))
* Merge pull request #2491 from rabbitmq/dialyzer-type-fixes ([`6e52eea1a`](https://github.com/rabbitmq/rabbitmq-server/commit/6e52eea1ac24957f877b708ac3049db62e3e7f0d))
* Merge pull request #2487 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`c79c58858`](https://github.com/rabbitmq/rabbitmq-server/commit/c79c588588049d0ef8a2f6538b5a9f6ff74fd657))
* Improved wording ([`b484b4dcf`](https://github.com/rabbitmq/rabbitmq-server/commit/b484b4dcf7cb158b52288c979c8a2a5eea2790a3))
* Merge pull request #2478 from rabbitmq/rabbitmq-server-2473 ([`6e95b371b`](https://github.com/rabbitmq/rabbitmq-server/commit/6e95b371b3e58d25674950d2142abd15f814b472))
* Switch per_user suite to query feature flag ([`1581dd113`](https://github.com/rabbitmq/rabbitmq-server/commit/1581dd113059a0e4546c9bdb366e41df23040a7c))
* Ignore some tests when for mixed versions ([`b160c4019`](https://github.com/rabbitmq/rabbitmq-server/commit/b160c40195e323f40f102e5bccd6b714d7032a1e))
* per_user_connection_channel_limit_SUITE: Wait for channel/connection to terminate ([`50551497a`](https://github.com/rabbitmq/rabbitmq-server/commit/50551497ab464739ef59a270cd88a6e62631bb38))
* Switch per_user suite to query feature flag ([`06fb63857`](https://github.com/rabbitmq/rabbitmq-server/commit/06fb638576c9e08a6c3cdf0c07084c688c10b1ad))
* Update rabbitmq-components.mk ([`f943efe70`](https://github.com/rabbitmq/rabbitmq-server/commit/f943efe70a732960d6d7e0731a6a9c8ff5f682c7))
* rabbitmqctl(8): remove deprecated node_health_check ([`bcd3dcadc`](https://github.com/rabbitmq/rabbitmq-server/commit/bcd3dcadc0361b9c98465d0e0b5839fa46f98ea6))
* Merge pull request #2476 from rabbitmq/rabbitmq-server-2474 ([`769a4220a`](https://github.com/rabbitmq/rabbitmq-server/commit/769a4220ace2d1fa26b3771df8c53eae5e3fef32))
* Merge pull request #2436 from rabbitmq/auth-attempt-metrics ([`f0c5f04f3`](https://github.com/rabbitmq/rabbitmq-server/commit/f0c5f04f30d3dc7e53baefa2826b67ac6059e61a))
* Merge pull request #2468 from rabbitmq/avoid-double-channel-count-decrease ([`d1be2176e`](https://github.com/rabbitmq/rabbitmq-server/commit/d1be2176ee487acba1dd27881083d4d7c0737138))
* Merge pull request #2470 from Ayanda-D/deprecated-kernel-poll-option ([`a0ddebe8f`](https://github.com/rabbitmq/rabbitmq-server/commit/a0ddebe8fbe8f8faabc7ff5f16f35c2f58c84efc))
* Set lower poll_interval in quroum_queue_SUITE ([`59006c424`](https://github.com/rabbitmq/rabbitmq-server/commit/59006c424f63e0e76f46c090efbc760e3480e01d))
* Merge pull request #2462 from rabbitmq/rabbitmq-management-844 ([`5d7e3eba0`](https://github.com/rabbitmq/rabbitmq-server/commit/5d7e3eba09c283d6554df81f872d552923d2bf9e))
* Workaround for dialyzer error ([`88f934d32`](https://github.com/rabbitmq/rabbitmq-server/commit/88f934d3283ea9ca2a3a4b0d9e3931251fed0c8c))
* Revert "Merge pull request #2441 from rabbitmq/erlang-22" ([`df1425741`](https://github.com/rabbitmq/rabbitmq-server/commit/df1425741b0218f0923dcf11ac9eba16538eb693))
* Merge pull request #2456 from rabbitmq/lrb-fix-syslog-logging ([`d39aa4eed`](https://github.com/rabbitmq/rabbitmq-server/commit/d39aa4eedf8e970f4d1a4e83694cb0c029ff936e))
* Merge pull request #2451 from rabbitmq/qq-consumer-priorities ([`1575085e1`](https://github.com/rabbitmq/rabbitmq-server/commit/1575085e1e96e58b9db4b1aecf15e20fd6d5c056))
* Merge pull request #2453 from rabbitmq/shrink-when-down ([`27a6f81b8`](https://github.com/rabbitmq/rabbitmq-server/commit/27a6f81b84e79ba4ae9a2fdff618a9423d0b4b5b))
* Merge pull request #2441 from rabbitmq/erlang-22 ([`e6c658b27`](https://github.com/rabbitmq/rabbitmq-server/commit/e6c658b270cf33ccb5ea21b77fa7d643dc78d08a))
* Merge pull request #2447 from rabbitmq/qq-peek-command ([`38fbc8245`](https://github.com/rabbitmq/rabbitmq-server/commit/38fbc8245157d0f99dc15d7dcbf2a3e61ca98e5b))
* Fix one more timing-sensitive per_user_connection_channel_limit suite test ([`005220918`](https://github.com/rabbitmq/rabbitmq-server/commit/0052209189517ddae43b735fc8f8c58c9492c958))
* per_user_connection_channel_limit_SUITE: Wait for channel/connection to terminate ([`12f18d0e3`](https://github.com/rabbitmq/rabbitmq-server/commit/12f18d0e3f52e71fb257a6a0024939bce5b0f62b))
* Adjustments for test flakes ([`5b86a23f7`](https://github.com/rabbitmq/rabbitmq-server/commit/5b86a23f7c0741dc384473b321d1abe9a833f509))
* per_vhost_connection_limit_SUITE: Use rabbit_connection_tracking:clear_tracked_connection_tables_for_this_node/0 ([`52c1ae876`](https://github.com/rabbitmq/rabbitmq-server/commit/52c1ae876c66a21f34fcbb50d79bd27d01734ad6))
* 'make dialyze' passes past the per-user limit changes ([`235702251`](https://github.com/rabbitmq/rabbitmq-server/commit/2357022515ab9d5762d9d291601db117f9e4017f))
* Correct typos detected by xref ([`4b44baf74`](https://github.com/rabbitmq/rabbitmq-server/commit/4b44baf74c3447a5b65da0dd928a0fa916d2ca19))
* Rework a flaky test ([`a8af30737`](https://github.com/rabbitmq/rabbitmq-server/commit/a8af3073714c069f34bd66d027cb1508c3d4dee5))
* More per_user_connection_channel_limit suite massaging ([`783095365`](https://github.com/rabbitmq/rabbitmq-server/commit/7830953652677b637e3bc15ff170bda0481ad37a))
* Cleanly close connections in this test ([`a2d4703a8`](https://github.com/rabbitmq/rabbitmq-server/commit/a2d4703a88058cb00981a569218ff895664a2fcc))
* Try to address more of per_user_connection_channel_limit suite test flakes ([`f7b55fe23`](https://github.com/rabbitmq/rabbitmq-server/commit/f7b55fe23af509bac07c98e1a8c272ddea776161))
* Use rabbit_ct_helpers:await_condition/1 for assertions ([`e41bdf684`](https://github.com/rabbitmq/rabbitmq-server/commit/e41bdf684b5765ae8f08ebc0772d95ddbfa9ce14))
* Refer to running nodes using rabbit_nodes:all_running/0 ([`7613ed9ae`](https://github.com/rabbitmq/rabbitmq-server/commit/7613ed9ae5555225e8b4d5ea6d156b0e8eed5d51))
* Minor improvements to log message formatting ([`bc5ee263e`](https://github.com/rabbitmq/rabbitmq-server/commit/bc5ee263e75ada1e8e513ac8d19f4e2a42f5a370))
* A typo ([`98cbda993`](https://github.com/rabbitmq/rabbitmq-server/commit/98cbda993876e5706084c56864f05b10b05d30a1))
* set_user_limits/3: return an error if feature flag is disabled ([`d5875e3e8`](https://github.com/rabbitmq/rabbitmq-server/commit/d5875e3e877419176d42e6187776e1ab40b137ba))
* Naming ([`9b67fb3d8`](https://github.com/rabbitmq/rabbitmq-server/commit/9b67fb3d855a079b4ad1e64a7fab43aa4c4a145a))
* Bump tracking execution timeout to 15s ([`14012d9a5`](https://github.com/rabbitmq/rabbitmq-server/commit/14012d9a5a393b7aa9539cf77561fda663de83ac))
* Add events & include acting-user in user-limit operations ([`4da8408b8`](https://github.com/rabbitmq/rabbitmq-server/commit/4da8408b84fdf2c8000b5a8739fe1561bc10521b))
* New function to list limits for all users ([`7e70ff935`](https://github.com/rabbitmq/rabbitmq-server/commit/7e70ff935e669c0e291e55de88525fd3b35802b9))
* Switch to Mozilla Public License 2.0 (MPL 2.0) ([`5dc9beac6`](https://github.com/rabbitmq/rabbitmq-server/commit/5dc9beac6e7c4d69a58575b3ba32f94f9fb45623))
* Remove unused functions in vhost connection limit partitions test suite ([`f86136600`](https://github.com/rabbitmq/rabbitmq-server/commit/f86136600f44d92a6362869cdfac20827ceb3922))
* Added new user_limits feature flag ([`255ffbe47`](https://github.com/rabbitmq/rabbitmq-server/commit/255ffbe47ddde67d95f0a663b569f85b160df90b))
* Updated internal_user record access to use new APIs ([`a00607e19`](https://github.com/rabbitmq/rabbitmq-server/commit/a00607e1982fc2146122e8da161a31668ddd57fd))
* Added new internal_user_v1 record api ([`6343f5431`](https://github.com/rabbitmq/rabbitmq-server/commit/6343f54314e74cda6a6d638cf3a15f2061ee6b36))
* Added new internal_user_v2 record api ([`eb412937e`](https://github.com/rabbitmq/rabbitmq-server/commit/eb412937ec92e89a986db7f2910fe6131a348591))
* Add per_user_connection_channel_limit_partitions test ([`0ad91de14`](https://github.com/rabbitmq/rabbitmq-server/commit/0ad91de1421a331a3ea2617679fd522fcf11a54b))
* Make formatting of user channel-limit exceeded consistent ([`d8d1d421a`](https://github.com/rabbitmq/rabbitmq-server/commit/d8d1d421ad68d84498d37b8869def68aa94f31e2))
* Add per_user_connection_channel_limit test suite Ensure channel tracking tables are cleared in tracking tests Use new counting API in vhost test suites ([`05d80e410`](https://github.com/rabbitmq/rabbitmq-server/commit/05d80e4103c74c22de2e99577656020ba3fee7d6))
* Update formatting and cosmetics for user-limit error messages ([`af7ccfe3c`](https://github.com/rabbitmq/rabbitmq-server/commit/af7ccfe3c3ec70e018547ee1982292d5f3a615ce))
* Added function clause to clear all limits for given user ([`093f2691d`](https://github.com/rabbitmq/rabbitmq-server/commit/093f2691d815da6ba408ff0b1075dea08215c5f8))
* Introduce per-user channel tracking ([`d623ce0de`](https://github.com/rabbitmq/rabbitmq-server/commit/d623ce0def6fe2ce06399fbf2c4a152838523117))
* Update connection/channel limit context and error messages in rabbit_direct ([`8d039d589`](https://github.com/rabbitmq/rabbitmq-server/commit/8d039d589eb62f684b242fa4b1fd8be6928d7f5b))
* User connection/channel limit for direct connections ([`be697866e`](https://github.com/rabbitmq/rabbitmq-server/commit/be697866ee8402d1083d5dae1f8312be122446f9))
* Use count_tracked_items_in ([`f6ca820c2`](https://github.com/rabbitmq/rabbitmq-server/commit/f6ca820c27dddb1fae4a71bfc1a617abdb39ae62))
* Checking allowed channel count for user before channel creation ([`914e313be`](https://github.com/rabbitmq/rabbitmq-server/commit/914e313be4e5e2b16f16385c88cc7d5da1440f60))
* Add rabbit_auth_backend_internal:exists/1 predicate ([`373450fb4`](https://github.com/rabbitmq/rabbitmq-server/commit/373450fb497baeb78befffc80da66f642f251238))
* Update per-vhost connection count references to new API ([`f33a26add`](https://github.com/rabbitmq/rabbitmq-server/commit/f33a26adde1aec4e5f2600bf29eaca4b7ab72ec3))
* Checking user connection limit before starting connection ([`70ed4c13a`](https://github.com/rabbitmq/rabbitmq-server/commit/70ed4c13a111604da6a45bc72729b861b216d117))
* Setting connection/channel limits for user ([`32d62e3ad`](https://github.com/rabbitmq/rabbitmq-server/commit/32d62e3ad8671ced1b82592d0f09a84152a2de02))
* Add rabbit_tracking behaviour ([`45b394afc`](https://github.com/rabbitmq/rabbitmq-server/commit/45b394afcda0a785f5eab54cf606b24d906459c3))
* Introduce per-user connection tracking ([`b72bbea37`](https://github.com/rabbitmq/rabbitmq-server/commit/b72bbea37110c7d84e983c84a2af9cbb5abac4cd))
* Merge pull request #2448 from rabbitmq/reclaim-qq-memory ([`536fb008a`](https://github.com/rabbitmq/rabbitmq-server/commit/536fb008ae661dec871d9a2bab90fc12d5fb11d4))
* Merge pull request #2407 from rabbitmq/qq-reject-publish ([`1a86d3e70`](https://github.com/rabbitmq/rabbitmq-server/commit/1a86d3e70cc849704c9fd8d5c52c06959c86657b))
* Merge pull request #2455 from rabbitmq/rabbitmq-server-2421 ([`44fc39d74`](https://github.com/rabbitmq/rabbitmq-server/commit/44fc39d743d48e59617b8109fe491701d80c792a))
* Update rabbit_definitions:apply_defs specs to feature returned errors ([`28c343bb6`](https://github.com/rabbitmq/rabbitmq-server/commit/28c343bb6040d7cca1474bc107a0a324799f3e17))
* Make it easy to close all connections on a node ([`6fd5859ee`](https://github.com/rabbitmq/rabbitmq-server/commit/6fd5859eea2d993ba3cb989dacb7d0780fa79720))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`65597f9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/65597f956dfbe79be5d0564fa05a800ad4d2b0c4))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6616b91`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6616b910f5cd1413c29aecd08ab11f7f6c4e4f09))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`2d11958`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2d1195844909dea2338e39c5401547f701bbf7a0))
* Merge pull request #100 from rabbitmq/auth-attempt-metrics ([`2c00bae`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c00bae1bf5e1b8f05d39213b5526cf5aaff62f6))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`3709abc`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3709abc1c97e3062b472208e9c5b003e57402e53))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d1b6587`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d1b6587eaf4be47cf9598a2774c8578bcb3681bd))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`dde7feb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/dde7febcd52cc558eb135c149f20dd25f6def344))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`56d3cc3`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/56d3cc3d4b626f3cb4ee3cb48a84fb3e9f67b31b))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.9`:

* Merge pull request #13 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`9388a78`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/9388a7866985c43526ee6b4e54f6c2ec47db15b6))
* Update rabbitmq-components.mk ([`aa121d1`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/aa121d19595de16a712002c720ee73296d5f8622))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`44ef6c5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/44ef6c54094513f1b4c07931b4ebf8ae94b3141d))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`5d50cc1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5d50cc11749e7159e295e1b15b428e2a666a3e2f))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.9`:

* Increase rabbitmq_federation test timeouts ([`59696dc`](https://github.com/rabbitmq/rabbitmq-federation/commit/59696dc0d57c9c33f233566769e07cd05d069c52))
* Update rabbitmq-components.mk ([`17a0e8a`](https://github.com/rabbitmq/rabbitmq-federation/commit/17a0e8a4614f8597cec16c03c0ab884eab2dc37b))
* rabbitmq_federation: use dynamic waits where possible ([`31c5532`](https://github.com/rabbitmq/rabbitmq-federation/commit/31c553210e77eba680562a02c1d0102cfe11e751))
* Rework two more tests ([`0d8ebbe`](https://github.com/rabbitmq/rabbitmq-federation/commit/0d8ebbe45a910cb8257dcd059b1bddebbb1c7a17))
* Correct status suite expectations ([`ee6d484`](https://github.com/rabbitmq/rabbitmq-federation/commit/ee6d4846419dd96b2e7c0748ce225cb2c8f83307))
* Merge pull request #119 from Ayanda-D/horrible-connection-and-channel-leaks-on-link-failure ([`1720875`](https://github.com/rabbitmq/rabbitmq-federation/commit/17208756b8a3013a225baa2a8860903717d875b1))
* Correct upstream URIs in this test ([`05fed55`](https://github.com/rabbitmq/rabbitmq-federation/commit/05fed55e272a87f0949c609df41e353fb8fb7593))
* Merge pull request #118 from rabbitmq/queue-suite-flake ([`ba92e10`](https://github.com/rabbitmq/rabbitmq-federation/commit/ba92e108b143608944bd763bb3669079e5848254))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`7decd52`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7decd529504d850964d73f74ec12c9c905ad78ce))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`438dedb`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/438dedb41eb1eb06f5295dd9907eba5493fe8d4f))
* Merge pull request #238 from rabbitmq/auth-attempt-metrics ([`972f390`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/972f39014df49260202d1d28a55d6cc107053e90))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`f620794`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/f620794c17f9715c1b7463055e4765e74c8ed03d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`0164842`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/01648425e3879281096e49d78ec360018d01280a))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`90f63aa`](https://github.com/rabbitmq/rabbitmq-sharding/commit/90f63aa8939040b09b7f092445fdbbe03e6cf97a))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`10f3b63`](https://github.com/rabbitmq/rabbitmq-shovel/commit/10f3b631f4ed86ae8fff212da7377d973731be97))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`b42c81f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b42c81ffb603b21b2afa573dfded0a5274d642ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.9`:

* Update README.md ([`c24a214`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c24a21453ae067bf90cb51bcd05f05b8b19b1438))
* Update README.md ([`ee8ce52`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ee8ce5204f057de8fbfa7671a538740ef4e9da7f))
* Revert drop of Exhibit B on MPL 2.0 ([`3ca3f0c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3ca3f0c70143aa11f8e675557a5892876391b1c1))
* Merge pull request #78 from rabbitmq/switch-to-MPL2 ([`ba2bc97`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ba2bc978e39e51d72e51608870bc4166f6891b43))
* Merge pull request #81 from rabbitmq/rabbitmq-trust-store-80 ([`d6af348`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d6af3485c1dd500a3106d58659c05c7153a38856))
* Update rabbitmq-components.mk ([`03bd5d1`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/03bd5d1146e9f12a32b3c5b3a96bb0af06904963))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`8953625`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/89536253261efbb84c50bf929ace925e0a861a98))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`f333c66`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f333c6679b5628a472ba66a5488ac3c8d6b5cbc9))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`60f1828`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/60f182865a598b62dd2db923ca2dbaf952d04217))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.9`:

* rabbit_mgmt_http_health_checks_SUITE: Remove trailing whitespaces ([`f0ae7ca6`](https://github.com/rabbitmq/rabbitmq-management/commit/f0ae7ca6ef53112314ab448c2f1b45afb6862ca4))
* rabbit_mgmt_http_health_checks_SUITE: Don't import unused functions ([`1897a5b9`](https://github.com/rabbitmq/rabbitmq-management/commit/1897a5b9d38c37f033b00259b6826412ae3c71a3))
* rabbit_mgmt_http_health_checks_SUITE: Pay attention to rabbit_ct_broker_helpers:enable_feature_flag() return value ([`f9ccb4a6`](https://github.com/rabbitmq/rabbitmq-management/commit/f9ccb4a6dc4c027d5cd642e6075dbe8a7d7f91eb))
* Update rabbitmq-components.mk ([`8e7cf563`](https://github.com/rabbitmq/rabbitmq-management/commit/8e7cf563bb034b01a0a90f32c8694aefa7fc2dc3))
* Merge pull request #859 from rabbitmq/rabbitmq-management-857 ([`129cd699`](https://github.com/rabbitmq/rabbitmq-management/commit/129cd6997058925145bcee886f469efde558b76e))
* Merge pull request #858 from rabbitmq/document-health-checks ([`cd91b095`](https://github.com/rabbitmq/rabbitmq-management/commit/cd91b0951cbf2df3dd27d9fb9409170e5923a879))
* Merge pull request #856 from rabbitmq/rabbitmq-management-855 ([`97c64a48`](https://github.com/rabbitmq/rabbitmq-management/commit/97c64a48defe8324d01a8f9c241be5d8a5061b10))
* Merge pull request #838 from rabbitmq/auth-attempt-metrics ([`cee032cc`](https://github.com/rabbitmq/rabbitmq-management/commit/cee032cc20f5b006a16253cdc5b0f0560d550b0b))
* Merge pull request #854 from rabbitmq/rabbitmq-management-844 ([`77fdf56e`](https://github.com/rabbitmq/rabbitmq-management/commit/77fdf56e5f7d8d17e687f1b62ca9d6592e13f495))
* Restore the pre 23.1 behavour of lists:sublist/3 ([`4d148c84`](https://github.com/rabbitmq/rabbitmq-management/commit/4d148c8441e2384f369a90508760dcf099f024e2))
* Extract user limits FF tests into its own group ([`f40ea674`](https://github.com/rabbitmq/rabbitmq-management/commit/f40ea67421eb5c2282bb6be96a9cf277ab6f4195))
* Use await_condition in this timing-sensitive test ([`9bb0995f`](https://github.com/rabbitmq/rabbitmq-management/commit/9bb0995f337e5510552610895472b9154ea06f99))
* Refer to running nodes using rabbit_nodes:all_running/0 ([`13bbbdcc`](https://github.com/rabbitmq/rabbitmq-management/commit/13bbbdcc1f1127049dabc3c59cfe7dcce1c0bc25))
* Wording ([`825897e7`](https://github.com/rabbitmq/rabbitmq-management/commit/825897e7fbfe9c3bd02a466530ee085bfaa6c04c))
* Naming and cosmetics ([`54899b4c`](https://github.com/rabbitmq/rabbitmq-management/commit/54899b4c31bdf2074d09ede5d0aabc7a768a855b))
* Avoid using deprecated http_uri:encode/1 ([`8742bdba`](https://github.com/rabbitmq/rabbitmq-management/commit/8742bdbadebf15cf83b26febb0207cd190bbba93))
* Per-user limits preload users select list ([`a54b09a0`](https://github.com/rabbitmq/rabbitmq-management/commit/a54b09a03999964e7162c95c35a31ca463aaf56c))
* Per user-limits API documentation ([`b6f3c17e`](https://github.com/rabbitmq/rabbitmq-management/commit/b6f3c17ea649361599600fc074b2a52e04908125))
* Per user-limits tests ([`2697d68c`](https://github.com/rabbitmq/rabbitmq-management/commit/2697d68ca2016801d857a07bb8d630da81f5cfba))
* Per user-limits dispatcher & route handlers ([`734d0135`](https://github.com/rabbitmq/rabbitmq-management/commit/734d013598a65f4b1e6f17cfce3163c92471401a))
* Per user-limits frontend UI ([`67bbfbd5`](https://github.com/rabbitmq/rabbitmq-management/commit/67bbfbd5cb76f71fd9b2a03d15c74e7b4b4ca34b))
* New field limits for internal_user record ([`c6c1a062`](https://github.com/rabbitmq/rabbitmq-management/commit/c6c1a0628cc56a484ac879c34981d7ed76d81f1b))
* Extract user limits FF tests into its own group ([`551bcd0f`](https://github.com/rabbitmq/rabbitmq-management/commit/551bcd0f87250223ff14c58a6964dfe4e3f321ff))
* Merge pull request #828 from rabbitmq/qq-reject-publish ([`ed35c4f3`](https://github.com/rabbitmq/rabbitmq-management/commit/ed35c4f32f6dcc8e19e938cf8ff8de1cd9101301))
* Merge pull request #850 from rabbitmq/mk-dialyzer-fixes ([`e9786d46`](https://github.com/rabbitmq/rabbitmq-management/commit/e9786d46976ca7258831ede37d68398190e34821))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6baf7fc`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/6baf7fc59bc1a5da4808981a52e2e49ed6f977cc))
* Merge pull request #58 from rabbitmq/auth-attempt-metrics ([`01b00d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/01b00d197019c4187e7286cc77a88b6ba0488343))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`41a8100`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/41a8100bbcba30c7ca17938a155ff243b0f3607a))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`776b76d`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/776b76df9878f37e928c42edc66c64defd6edb68))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`8f43419`](https://github.com/rabbitmq/rabbitmq-top/commit/8f4341993258ca6eaa471898a13e807ea927eb6c))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`16b0cfe`](https://github.com/rabbitmq/rabbitmq-tracing/commit/16b0cfe32543bb5808a86a17639dc13b337f4652))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`612ca88`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/612ca8875d614f442b31ddb51acdd6a7d26fab02))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`b8b8121`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b8b81214e6cfa1e3b286f090ef6bbc9a5d7e201c))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`38f117c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/38f117cd41d54b638da254f131aa2804298e951e))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`dc8f91b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/dc8f91bae1184bfcdb0a78d1a87393e7b8ace169))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`9660981`](https://github.com/rabbitmq/rabbitmq-aws/commit/9660981368049302780d2606fcd5de173120f673))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`80d7fca`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/80d7fca4b54c5536fa099f5d2834babdd38b80d0))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d7a059c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d7a059ccf37e30d16a14ebfc0c1e4d8b8478d9cb))
* Merge pull request #40 from rabbitmq/rabbitmq-peer-discovery-aws-39 ([`720b193`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/720b1933044b913613273ba038a3a9c8bf0d77e2))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d63fd7a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d63fd7ab7066a2df7f0069b05089f720d0b0959e))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`bde4c6b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bde4c6b83c2e977f27dc865663f3f308b78b9e56))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6021ac0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/6021ac02fdeb532f7ef2ea66732e76e3a6f25b53))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.9`:

* Add package changelog entries for 3.8.10-beta.1 ([`12a7681`](https://github.com/rabbitmq/rabbitmq-server-release/commit/12a7681f406757443f262e5849e3aa30a699d66f))
* RPM: Use same build & runtime dependencies for all RPM-based distributions ([`3235212`](https://github.com/rabbitmq/rabbitmq-server-release/commit/323521236a16000a5992c35a9f743babf307a5d6))
* RPM: Do not depend on `epmd` ([`719f64d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/719f64d7dbb5c6415904d1e1538fbba928aecc96))
* Update rabbitmq-components.mk ([`1d1aafb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1d1aafb58ae8ada4bc1f8adfe02763a5c8d74a04))
* Debian: Bump minimum required Elixir to 1.10.4 ([`86685cd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/86685cd1d0814d7bc8423e2e1bea6310fee22ecd))
* Small changes to follow name and quote style. ([`dd55dc3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dd55dc31936d845e691a7995dd5846739b1ceb43))
* Capture and return rabbitmq-plugins exit code in rabbitmq-script-wrapper ([`160094e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/160094eb297a678985adab01acecc2dfe8a8928b))

# Changes since RabbitMQ 3.8.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.9`:

* Merge pull request #422 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`fb35602`](https://github.com/rabbitmq/rabbitmq-common/commit/fb35602affbda499a560441315e1c233ddb10d30))
* Merge pull request #420 from rabbitmq/rabbitmq-server-2473 ([`d35c8fd`](https://github.com/rabbitmq/rabbitmq-common/commit/d35c8fdbfa33e47bbb4981a5628aa84a12666277))
* rabbit_env: Fix parsing of $CONF_ENV_FILE output ([`d59db9e`](https://github.com/rabbitmq/rabbitmq-common/commit/d59db9e033a58e1e7cd23ccf4499c4d190f17ede))
* Update Cowboy to 2.8.0 ([`bcf498a`](https://github.com/rabbitmq/rabbitmq-common/commit/bcf498a5e740388aa431498e30ecba71d4f4d7f6))
* Merge pull request #418 from rabbitmq/lrb-handle-undefined-get ([`a2a96d0`](https://github.com/rabbitmq/rabbitmq-common/commit/a2a96d0a0ae89d21c19a7ca325166c3ebd2c1b2f))
* Merge pull request #409 from rabbitmq/auth-attempt-metrics ([`f243046`](https://github.com/rabbitmq/rabbitmq-common/commit/f24304667102bba79dabe2b951444516b4e6cdb9))
* Merge pull request #416 from nicocaille/master ([`dea70e4`](https://github.com/rabbitmq/rabbitmq-common/commit/dea70e476999a2136883e1b4df89827811863e80))
* Merge pull request #412 from rabbitmq/lrb-update-mix_task_archive_deps ([`c159e40`](https://github.com/rabbitmq/rabbitmq-common/commit/c159e406c056cbdc584ce7886c78c5717d26d760))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`3bbe26f`](https://github.com/rabbitmq/rabbitmq-common/commit/3bbe26fed31b2c13348f4533a5499813db77c3ba))
* rpc module calls can return a {badrpc, term()} ([`04c9531`](https://github.com/rabbitmq/rabbitmq-common/commit/04c95318379ef5a2c0ef6cb6df2aeafd1a67464d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.9`:

* Merge pull request #2494 from rabbitmq/rabbitmq-server-2493 ([`bb1f9974b`](https://github.com/rabbitmq/rabbitmq-server/commit/bb1f9974ba2d6de2cef2974e2ece01facbc642b5))
* Merge pull request #2489 from rabbitmq/rabbitmq-server-2488 ([`333a4959a`](https://github.com/rabbitmq/rabbitmq-server/commit/333a4959adeeda95e4932b41c6d3b6327b76eaa7))
* publisher_confirms_parallel_SUITE: Don't run `confirm_minority` in parallel ([`cdcf30380`](https://github.com/rabbitmq/rabbitmq-server/commit/cdcf303804586424aaa9c553ca310f4281bb79f5))
* Merge pull request #2491 from rabbitmq/dialyzer-type-fixes ([`6e52eea1a`](https://github.com/rabbitmq/rabbitmq-server/commit/6e52eea1ac24957f877b708ac3049db62e3e7f0d))
* Merge pull request #2487 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`c79c58858`](https://github.com/rabbitmq/rabbitmq-server/commit/c79c588588049d0ef8a2f6538b5a9f6ff74fd657))
* Improved wording ([`b484b4dcf`](https://github.com/rabbitmq/rabbitmq-server/commit/b484b4dcf7cb158b52288c979c8a2a5eea2790a3))
* Merge pull request #2478 from rabbitmq/rabbitmq-server-2473 ([`6e95b371b`](https://github.com/rabbitmq/rabbitmq-server/commit/6e95b371b3e58d25674950d2142abd15f814b472))
* Switch per_user suite to query feature flag ([`1581dd113`](https://github.com/rabbitmq/rabbitmq-server/commit/1581dd113059a0e4546c9bdb366e41df23040a7c))
* Ignore some tests when for mixed versions ([`b160c4019`](https://github.com/rabbitmq/rabbitmq-server/commit/b160c40195e323f40f102e5bccd6b714d7032a1e))
* per_user_connection_channel_limit_SUITE: Wait for channel/connection to terminate ([`50551497a`](https://github.com/rabbitmq/rabbitmq-server/commit/50551497ab464739ef59a270cd88a6e62631bb38))
* Switch per_user suite to query feature flag ([`06fb63857`](https://github.com/rabbitmq/rabbitmq-server/commit/06fb638576c9e08a6c3cdf0c07084c688c10b1ad))
* Update rabbitmq-components.mk ([`f943efe70`](https://github.com/rabbitmq/rabbitmq-server/commit/f943efe70a732960d6d7e0731a6a9c8ff5f682c7))
* rabbitmqctl(8): remove deprecated node_health_check ([`bcd3dcadc`](https://github.com/rabbitmq/rabbitmq-server/commit/bcd3dcadc0361b9c98465d0e0b5839fa46f98ea6))
* Merge pull request #2476 from rabbitmq/rabbitmq-server-2474 ([`769a4220a`](https://github.com/rabbitmq/rabbitmq-server/commit/769a4220ace2d1fa26b3771df8c53eae5e3fef32))
* Merge pull request #2436 from rabbitmq/auth-attempt-metrics ([`f0c5f04f3`](https://github.com/rabbitmq/rabbitmq-server/commit/f0c5f04f30d3dc7e53baefa2826b67ac6059e61a))
* Merge pull request #2468 from rabbitmq/avoid-double-channel-count-decrease ([`d1be2176e`](https://github.com/rabbitmq/rabbitmq-server/commit/d1be2176ee487acba1dd27881083d4d7c0737138))
* Merge pull request #2470 from Ayanda-D/deprecated-kernel-poll-option ([`a0ddebe8f`](https://github.com/rabbitmq/rabbitmq-server/commit/a0ddebe8fbe8f8faabc7ff5f16f35c2f58c84efc))
* Set lower poll_interval in quroum_queue_SUITE ([`59006c424`](https://github.com/rabbitmq/rabbitmq-server/commit/59006c424f63e0e76f46c090efbc760e3480e01d))
* Merge pull request #2462 from rabbitmq/rabbitmq-management-844 ([`5d7e3eba0`](https://github.com/rabbitmq/rabbitmq-server/commit/5d7e3eba09c283d6554df81f872d552923d2bf9e))
* Workaround for dialyzer error ([`88f934d32`](https://github.com/rabbitmq/rabbitmq-server/commit/88f934d3283ea9ca2a3a4b0d9e3931251fed0c8c))
* Revert "Merge pull request #2441 from rabbitmq/erlang-22" ([`df1425741`](https://github.com/rabbitmq/rabbitmq-server/commit/df1425741b0218f0923dcf11ac9eba16538eb693))
* Merge pull request #2456 from rabbitmq/lrb-fix-syslog-logging ([`d39aa4eed`](https://github.com/rabbitmq/rabbitmq-server/commit/d39aa4eedf8e970f4d1a4e83694cb0c029ff936e))
* Merge pull request #2451 from rabbitmq/qq-consumer-priorities ([`1575085e1`](https://github.com/rabbitmq/rabbitmq-server/commit/1575085e1e96e58b9db4b1aecf15e20fd6d5c056))
* Merge pull request #2453 from rabbitmq/shrink-when-down ([`27a6f81b8`](https://github.com/rabbitmq/rabbitmq-server/commit/27a6f81b84e79ba4ae9a2fdff618a9423d0b4b5b))
* Merge pull request #2441 from rabbitmq/erlang-22 ([`e6c658b27`](https://github.com/rabbitmq/rabbitmq-server/commit/e6c658b270cf33ccb5ea21b77fa7d643dc78d08a))
* Merge pull request #2447 from rabbitmq/qq-peek-command ([`38fbc8245`](https://github.com/rabbitmq/rabbitmq-server/commit/38fbc8245157d0f99dc15d7dcbf2a3e61ca98e5b))
* Fix one more timing-sensitive per_user_connection_channel_limit suite test ([`005220918`](https://github.com/rabbitmq/rabbitmq-server/commit/0052209189517ddae43b735fc8f8c58c9492c958))
* per_user_connection_channel_limit_SUITE: Wait for channel/connection to terminate ([`12f18d0e3`](https://github.com/rabbitmq/rabbitmq-server/commit/12f18d0e3f52e71fb257a6a0024939bce5b0f62b))
* Adjustments for test flakes ([`5b86a23f7`](https://github.com/rabbitmq/rabbitmq-server/commit/5b86a23f7c0741dc384473b321d1abe9a833f509))
* per_vhost_connection_limit_SUITE: Use rabbit_connection_tracking:clear_tracked_connection_tables_for_this_node/0 ([`52c1ae876`](https://github.com/rabbitmq/rabbitmq-server/commit/52c1ae876c66a21f34fcbb50d79bd27d01734ad6))
* 'make dialyze' passes past the per-user limit changes ([`235702251`](https://github.com/rabbitmq/rabbitmq-server/commit/2357022515ab9d5762d9d291601db117f9e4017f))
* Correct typos detected by xref ([`4b44baf74`](https://github.com/rabbitmq/rabbitmq-server/commit/4b44baf74c3447a5b65da0dd928a0fa916d2ca19))
* Rework a flaky test ([`a8af30737`](https://github.com/rabbitmq/rabbitmq-server/commit/a8af3073714c069f34bd66d027cb1508c3d4dee5))
* More per_user_connection_channel_limit suite massaging ([`783095365`](https://github.com/rabbitmq/rabbitmq-server/commit/7830953652677b637e3bc15ff170bda0481ad37a))
* Cleanly close connections in this test ([`a2d4703a8`](https://github.com/rabbitmq/rabbitmq-server/commit/a2d4703a88058cb00981a569218ff895664a2fcc))
* Try to address more of per_user_connection_channel_limit suite test flakes ([`f7b55fe23`](https://github.com/rabbitmq/rabbitmq-server/commit/f7b55fe23af509bac07c98e1a8c272ddea776161))
* Use rabbit_ct_helpers:await_condition/1 for assertions ([`e41bdf684`](https://github.com/rabbitmq/rabbitmq-server/commit/e41bdf684b5765ae8f08ebc0772d95ddbfa9ce14))
* Refer to running nodes using rabbit_nodes:all_running/0 ([`7613ed9ae`](https://github.com/rabbitmq/rabbitmq-server/commit/7613ed9ae5555225e8b4d5ea6d156b0e8eed5d51))
* Minor improvements to log message formatting ([`bc5ee263e`](https://github.com/rabbitmq/rabbitmq-server/commit/bc5ee263e75ada1e8e513ac8d19f4e2a42f5a370))
* A typo ([`98cbda993`](https://github.com/rabbitmq/rabbitmq-server/commit/98cbda993876e5706084c56864f05b10b05d30a1))
* set_user_limits/3: return an error if feature flag is disabled ([`d5875e3e8`](https://github.com/rabbitmq/rabbitmq-server/commit/d5875e3e877419176d42e6187776e1ab40b137ba))
* Naming ([`9b67fb3d8`](https://github.com/rabbitmq/rabbitmq-server/commit/9b67fb3d855a079b4ad1e64a7fab43aa4c4a145a))
* Bump tracking execution timeout to 15s ([`14012d9a5`](https://github.com/rabbitmq/rabbitmq-server/commit/14012d9a5a393b7aa9539cf77561fda663de83ac))
* Add events & include acting-user in user-limit operations ([`4da8408b8`](https://github.com/rabbitmq/rabbitmq-server/commit/4da8408b84fdf2c8000b5a8739fe1561bc10521b))
* New function to list limits for all users ([`7e70ff935`](https://github.com/rabbitmq/rabbitmq-server/commit/7e70ff935e669c0e291e55de88525fd3b35802b9))
* Switch to Mozilla Public License 2.0 (MPL 2.0) ([`5dc9beac6`](https://github.com/rabbitmq/rabbitmq-server/commit/5dc9beac6e7c4d69a58575b3ba32f94f9fb45623))
* Remove unused functions in vhost connection limit partitions test suite ([`f86136600`](https://github.com/rabbitmq/rabbitmq-server/commit/f86136600f44d92a6362869cdfac20827ceb3922))
* Added new user_limits feature flag ([`255ffbe47`](https://github.com/rabbitmq/rabbitmq-server/commit/255ffbe47ddde67d95f0a663b569f85b160df90b))
* Updated internal_user record access to use new APIs ([`a00607e19`](https://github.com/rabbitmq/rabbitmq-server/commit/a00607e1982fc2146122e8da161a31668ddd57fd))
* Added new internal_user_v1 record api ([`6343f5431`](https://github.com/rabbitmq/rabbitmq-server/commit/6343f54314e74cda6a6d638cf3a15f2061ee6b36))
* Added new internal_user_v2 record api ([`eb412937e`](https://github.com/rabbitmq/rabbitmq-server/commit/eb412937ec92e89a986db7f2910fe6131a348591))
* Add per_user_connection_channel_limit_partitions test ([`0ad91de14`](https://github.com/rabbitmq/rabbitmq-server/commit/0ad91de1421a331a3ea2617679fd522fcf11a54b))
* Make formatting of user channel-limit exceeded consistent ([`d8d1d421a`](https://github.com/rabbitmq/rabbitmq-server/commit/d8d1d421ad68d84498d37b8869def68aa94f31e2))
* Add per_user_connection_channel_limit test suite Ensure channel tracking tables are cleared in tracking tests Use new counting API in vhost test suites ([`05d80e410`](https://github.com/rabbitmq/rabbitmq-server/commit/05d80e4103c74c22de2e99577656020ba3fee7d6))
* Update formatting and cosmetics for user-limit error messages ([`af7ccfe3c`](https://github.com/rabbitmq/rabbitmq-server/commit/af7ccfe3c3ec70e018547ee1982292d5f3a615ce))
* Added function clause to clear all limits for given user ([`093f2691d`](https://github.com/rabbitmq/rabbitmq-server/commit/093f2691d815da6ba408ff0b1075dea08215c5f8))
* Introduce per-user channel tracking ([`d623ce0de`](https://github.com/rabbitmq/rabbitmq-server/commit/d623ce0def6fe2ce06399fbf2c4a152838523117))
* Update connection/channel limit context and error messages in rabbit_direct ([`8d039d589`](https://github.com/rabbitmq/rabbitmq-server/commit/8d039d589eb62f684b242fa4b1fd8be6928d7f5b))
* User connection/channel limit for direct connections ([`be697866e`](https://github.com/rabbitmq/rabbitmq-server/commit/be697866ee8402d1083d5dae1f8312be122446f9))
* Use count_tracked_items_in ([`f6ca820c2`](https://github.com/rabbitmq/rabbitmq-server/commit/f6ca820c27dddb1fae4a71bfc1a617abdb39ae62))
* Checking allowed channel count for user before channel creation ([`914e313be`](https://github.com/rabbitmq/rabbitmq-server/commit/914e313be4e5e2b16f16385c88cc7d5da1440f60))
* Add rabbit_auth_backend_internal:exists/1 predicate ([`373450fb4`](https://github.com/rabbitmq/rabbitmq-server/commit/373450fb497baeb78befffc80da66f642f251238))
* Update per-vhost connection count references to new API ([`f33a26add`](https://github.com/rabbitmq/rabbitmq-server/commit/f33a26adde1aec4e5f2600bf29eaca4b7ab72ec3))
* Checking user connection limit before starting connection ([`70ed4c13a`](https://github.com/rabbitmq/rabbitmq-server/commit/70ed4c13a111604da6a45bc72729b861b216d117))
* Setting connection/channel limits for user ([`32d62e3ad`](https://github.com/rabbitmq/rabbitmq-server/commit/32d62e3ad8671ced1b82592d0f09a84152a2de02))
* Add rabbit_tracking behaviour ([`45b394afc`](https://github.com/rabbitmq/rabbitmq-server/commit/45b394afcda0a785f5eab54cf606b24d906459c3))
* Introduce per-user connection tracking ([`b72bbea37`](https://github.com/rabbitmq/rabbitmq-server/commit/b72bbea37110c7d84e983c84a2af9cbb5abac4cd))
* Merge pull request #2448 from rabbitmq/reclaim-qq-memory ([`536fb008a`](https://github.com/rabbitmq/rabbitmq-server/commit/536fb008ae661dec871d9a2bab90fc12d5fb11d4))
* Merge pull request #2407 from rabbitmq/qq-reject-publish ([`1a86d3e70`](https://github.com/rabbitmq/rabbitmq-server/commit/1a86d3e70cc849704c9fd8d5c52c06959c86657b))
* Merge pull request #2455 from rabbitmq/rabbitmq-server-2421 ([`44fc39d74`](https://github.com/rabbitmq/rabbitmq-server/commit/44fc39d743d48e59617b8109fe491701d80c792a))
* Update rabbit_definitions:apply_defs specs to feature returned errors ([`28c343bb6`](https://github.com/rabbitmq/rabbitmq-server/commit/28c343bb6040d7cca1474bc107a0a324799f3e17))
* Make it easy to close all connections on a node ([`6fd5859ee`](https://github.com/rabbitmq/rabbitmq-server/commit/6fd5859eea2d993ba3cb989dacb7d0780fa79720))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`65597f9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/65597f956dfbe79be5d0564fa05a800ad4d2b0c4))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6616b91`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6616b910f5cd1413c29aecd08ab11f7f6c4e4f09))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`2d11958`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2d1195844909dea2338e39c5401547f701bbf7a0))
* Merge pull request #100 from rabbitmq/auth-attempt-metrics ([`2c00bae`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c00bae1bf5e1b8f05d39213b5526cf5aaff62f6))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`3709abc`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3709abc1c97e3062b472208e9c5b003e57402e53))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d1b6587`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d1b6587eaf4be47cf9598a2774c8578bcb3681bd))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`dde7feb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/dde7febcd52cc558eb135c149f20dd25f6def344))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`56d3cc3`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/56d3cc3d4b626f3cb4ee3cb48a84fb3e9f67b31b))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.9`:

* Merge pull request #13 from rabbitmq/mk-rabbitmq-auth-mechanism-ssl-12 ([`9388a78`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/9388a7866985c43526ee6b4e54f6c2ec47db15b6))
* Update rabbitmq-components.mk ([`aa121d1`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/aa121d19595de16a712002c720ee73296d5f8622))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`44ef6c5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/44ef6c54094513f1b4c07931b4ebf8ae94b3141d))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`5d50cc1`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5d50cc11749e7159e295e1b15b428e2a666a3e2f))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.9`:

* Increase rabbitmq_federation test timeouts ([`59696dc`](https://github.com/rabbitmq/rabbitmq-federation/commit/59696dc0d57c9c33f233566769e07cd05d069c52))
* Update rabbitmq-components.mk ([`17a0e8a`](https://github.com/rabbitmq/rabbitmq-federation/commit/17a0e8a4614f8597cec16c03c0ab884eab2dc37b))
* rabbitmq_federation: use dynamic waits where possible ([`31c5532`](https://github.com/rabbitmq/rabbitmq-federation/commit/31c553210e77eba680562a02c1d0102cfe11e751))
* Rework two more tests ([`0d8ebbe`](https://github.com/rabbitmq/rabbitmq-federation/commit/0d8ebbe45a910cb8257dcd059b1bddebbb1c7a17))
* Correct status suite expectations ([`ee6d484`](https://github.com/rabbitmq/rabbitmq-federation/commit/ee6d4846419dd96b2e7c0748ce225cb2c8f83307))
* Merge pull request #119 from Ayanda-D/horrible-connection-and-channel-leaks-on-link-failure ([`1720875`](https://github.com/rabbitmq/rabbitmq-federation/commit/17208756b8a3013a225baa2a8860903717d875b1))
* Correct upstream URIs in this test ([`05fed55`](https://github.com/rabbitmq/rabbitmq-federation/commit/05fed55e272a87f0949c609df41e353fb8fb7593))
* Merge pull request #118 from rabbitmq/queue-suite-flake ([`ba92e10`](https://github.com/rabbitmq/rabbitmq-federation/commit/ba92e108b143608944bd763bb3669079e5848254))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`7decd52`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7decd529504d850964d73f74ec12c9c905ad78ce))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`438dedb`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/438dedb41eb1eb06f5295dd9907eba5493fe8d4f))
* Merge pull request #238 from rabbitmq/auth-attempt-metrics ([`972f390`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/972f39014df49260202d1d28a55d6cc107053e90))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`f620794`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/f620794c17f9715c1b7463055e4765e74c8ed03d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`0164842`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/01648425e3879281096e49d78ec360018d01280a))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`90f63aa`](https://github.com/rabbitmq/rabbitmq-sharding/commit/90f63aa8939040b09b7f092445fdbbe03e6cf97a))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`10f3b63`](https://github.com/rabbitmq/rabbitmq-shovel/commit/10f3b631f4ed86ae8fff212da7377d973731be97))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`b42c81f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b42c81ffb603b21b2afa573dfded0a5274d642ed))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.9`:

* Update README.md ([`c24a214`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c24a21453ae067bf90cb51bcd05f05b8b19b1438))
* Update README.md ([`ee8ce52`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ee8ce5204f057de8fbfa7671a538740ef4e9da7f))
* Revert drop of Exhibit B on MPL 2.0 ([`3ca3f0c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3ca3f0c70143aa11f8e675557a5892876391b1c1))
* Merge pull request #78 from rabbitmq/switch-to-MPL2 ([`ba2bc97`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ba2bc978e39e51d72e51608870bc4166f6891b43))
* Merge pull request #81 from rabbitmq/rabbitmq-trust-store-80 ([`d6af348`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d6af3485c1dd500a3106d58659c05c7153a38856))
* Update rabbitmq-components.mk ([`03bd5d1`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/03bd5d1146e9f12a32b3c5b3a96bb0af06904963))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`8953625`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/89536253261efbb84c50bf929ace925e0a861a98))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`f333c66`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f333c6679b5628a472ba66a5488ac3c8d6b5cbc9))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`60f1828`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/60f182865a598b62dd2db923ca2dbaf952d04217))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.9`:

* rabbit_mgmt_http_health_checks_SUITE: Remove trailing whitespaces ([`f0ae7ca6`](https://github.com/rabbitmq/rabbitmq-management/commit/f0ae7ca6ef53112314ab448c2f1b45afb6862ca4))
* rabbit_mgmt_http_health_checks_SUITE: Don't import unused functions ([`1897a5b9`](https://github.com/rabbitmq/rabbitmq-management/commit/1897a5b9d38c37f033b00259b6826412ae3c71a3))
* rabbit_mgmt_http_health_checks_SUITE: Pay attention to rabbit_ct_broker_helpers:enable_feature_flag() return value ([`f9ccb4a6`](https://github.com/rabbitmq/rabbitmq-management/commit/f9ccb4a6dc4c027d5cd642e6075dbe8a7d7f91eb))
* Update rabbitmq-components.mk ([`8e7cf563`](https://github.com/rabbitmq/rabbitmq-management/commit/8e7cf563bb034b01a0a90f32c8694aefa7fc2dc3))
* Merge pull request #859 from rabbitmq/rabbitmq-management-857 ([`129cd699`](https://github.com/rabbitmq/rabbitmq-management/commit/129cd6997058925145bcee886f469efde558b76e))
* Merge pull request #858 from rabbitmq/document-health-checks ([`cd91b095`](https://github.com/rabbitmq/rabbitmq-management/commit/cd91b0951cbf2df3dd27d9fb9409170e5923a879))
* Merge pull request #856 from rabbitmq/rabbitmq-management-855 ([`97c64a48`](https://github.com/rabbitmq/rabbitmq-management/commit/97c64a48defe8324d01a8f9c241be5d8a5061b10))
* Merge pull request #838 from rabbitmq/auth-attempt-metrics ([`cee032cc`](https://github.com/rabbitmq/rabbitmq-management/commit/cee032cc20f5b006a16253cdc5b0f0560d550b0b))
* Merge pull request #854 from rabbitmq/rabbitmq-management-844 ([`77fdf56e`](https://github.com/rabbitmq/rabbitmq-management/commit/77fdf56e5f7d8d17e687f1b62ca9d6592e13f495))
* Restore the pre 23.1 behavour of lists:sublist/3 ([`4d148c84`](https://github.com/rabbitmq/rabbitmq-management/commit/4d148c8441e2384f369a90508760dcf099f024e2))
* Extract user limits FF tests into its own group ([`f40ea674`](https://github.com/rabbitmq/rabbitmq-management/commit/f40ea67421eb5c2282bb6be96a9cf277ab6f4195))
* Use await_condition in this timing-sensitive test ([`9bb0995f`](https://github.com/rabbitmq/rabbitmq-management/commit/9bb0995f337e5510552610895472b9154ea06f99))
* Refer to running nodes using rabbit_nodes:all_running/0 ([`13bbbdcc`](https://github.com/rabbitmq/rabbitmq-management/commit/13bbbdcc1f1127049dabc3c59cfe7dcce1c0bc25))
* Wording ([`825897e7`](https://github.com/rabbitmq/rabbitmq-management/commit/825897e7fbfe9c3bd02a466530ee085bfaa6c04c))
* Naming and cosmetics ([`54899b4c`](https://github.com/rabbitmq/rabbitmq-management/commit/54899b4c31bdf2074d09ede5d0aabc7a768a855b))
* Avoid using deprecated http_uri:encode/1 ([`8742bdba`](https://github.com/rabbitmq/rabbitmq-management/commit/8742bdbadebf15cf83b26febb0207cd190bbba93))
* Per-user limits preload users select list ([`a54b09a0`](https://github.com/rabbitmq/rabbitmq-management/commit/a54b09a03999964e7162c95c35a31ca463aaf56c))
* Per user-limits API documentation ([`b6f3c17e`](https://github.com/rabbitmq/rabbitmq-management/commit/b6f3c17ea649361599600fc074b2a52e04908125))
* Per user-limits tests ([`2697d68c`](https://github.com/rabbitmq/rabbitmq-management/commit/2697d68ca2016801d857a07bb8d630da81f5cfba))
* Per user-limits dispatcher & route handlers ([`734d0135`](https://github.com/rabbitmq/rabbitmq-management/commit/734d013598a65f4b1e6f17cfce3163c92471401a))
* Per user-limits frontend UI ([`67bbfbd5`](https://github.com/rabbitmq/rabbitmq-management/commit/67bbfbd5cb76f71fd9b2a03d15c74e7b4b4ca34b))
* New field limits for internal_user record ([`c6c1a062`](https://github.com/rabbitmq/rabbitmq-management/commit/c6c1a0628cc56a484ac879c34981d7ed76d81f1b))
* Extract user limits FF tests into its own group ([`551bcd0f`](https://github.com/rabbitmq/rabbitmq-management/commit/551bcd0f87250223ff14c58a6964dfe4e3f321ff))
* Merge pull request #828 from rabbitmq/qq-reject-publish ([`ed35c4f3`](https://github.com/rabbitmq/rabbitmq-management/commit/ed35c4f32f6dcc8e19e938cf8ff8de1cd9101301))
* Merge pull request #850 from rabbitmq/mk-dialyzer-fixes ([`e9786d46`](https://github.com/rabbitmq/rabbitmq-management/commit/e9786d46976ca7258831ede37d68398190e34821))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6baf7fc`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/6baf7fc59bc1a5da4808981a52e2e49ed6f977cc))
* Merge pull request #58 from rabbitmq/auth-attempt-metrics ([`01b00d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/01b00d197019c4187e7286cc77a88b6ba0488343))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`41a8100`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/41a8100bbcba30c7ca17938a155ff243b0f3607a))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`776b76d`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/776b76df9878f37e928c42edc66c64defd6edb68))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`8f43419`](https://github.com/rabbitmq/rabbitmq-top/commit/8f4341993258ca6eaa471898a13e807ea927eb6c))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`16b0cfe`](https://github.com/rabbitmq/rabbitmq-tracing/commit/16b0cfe32543bb5808a86a17639dc13b337f4652))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`612ca88`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/612ca8875d614f442b31ddb51acdd6a7d26fab02))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`b8b8121`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b8b81214e6cfa1e3b286f090ef6bbc9a5d7e201c))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`38f117c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/38f117cd41d54b638da254f131aa2804298e951e))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`dc8f91b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/dc8f91bae1184bfcdb0a78d1a87393e7b8ace169))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`9660981`](https://github.com/rabbitmq/rabbitmq-aws/commit/9660981368049302780d2606fcd5de173120f673))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`80d7fca`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/80d7fca4b54c5536fa099f5d2834babdd38b80d0))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d7a059c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d7a059ccf37e30d16a14ebfc0c1e4d8b8478d9cb))
* Merge pull request #40 from rabbitmq/rabbitmq-peer-discovery-aws-39 ([`720b193`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/720b1933044b913613273ba038a3a9c8bf0d77e2))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`d63fd7a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d63fd7ab7066a2df7f0069b05089f720d0b0959e))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`bde4c6b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bde4c6b83c2e977f27dc865663f3f308b78b9e56))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.9`:

* Update rabbitmq-components.mk ([`6021ac0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/6021ac02fdeb532f7ef2ea66732e76e3a6f25b53))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.9`:

* Add package changelog entries for 3.8.10-beta.1 ([`12a7681`](https://github.com/rabbitmq/rabbitmq-server-release/commit/12a7681f406757443f262e5849e3aa30a699d66f))
* RPM: Use same build & runtime dependencies for all RPM-based distributions ([`3235212`](https://github.com/rabbitmq/rabbitmq-server-release/commit/323521236a16000a5992c35a9f743babf307a5d6))
* RPM: Do not depend on `epmd` ([`719f64d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/719f64d7dbb5c6415904d1e1538fbba928aecc96))
* Update rabbitmq-components.mk ([`1d1aafb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1d1aafb58ae8ada4bc1f8adfe02763a5c8d74a04))
* Debian: Bump minimum required Elixir to 1.10.4 ([`86685cd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/86685cd1d0814d7bc8423e2e1bea6310fee22ecd))
* Small changes to follow name and quote style. ([`dd55dc3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dd55dc31936d845e691a7995dd5846739b1ceb43))
* Capture and return rabbitmq-plugins exit code in rabbitmq-script-wrapper ([`160094e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/160094eb297a678985adab01acecc2dfe8a8928b))
