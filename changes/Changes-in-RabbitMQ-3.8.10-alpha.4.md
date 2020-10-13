# Changes since RabbitMQ 3.8.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.9`:

* Merge pull request #416 from nicocaille/master ([`dea70e4`](https://github.com/rabbitmq/rabbitmq-common/commit/dea70e476999a2136883e1b4df89827811863e80))
* Merge pull request #412 from rabbitmq/lrb-update-mix_task_archive_deps ([`c159e40`](https://github.com/rabbitmq/rabbitmq-common/commit/c159e406c056cbdc584ce7886c78c5717d26d760))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`3bbe26f`](https://github.com/rabbitmq/rabbitmq-common/commit/3bbe26fed31b2c13348f4533a5499813db77c3ba))
* rpc module calls can return a {badrpc, term()} ([`04c9531`](https://github.com/rabbitmq/rabbitmq-common/commit/04c95318379ef5a2c0ef6cb6df2aeafd1a67464d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.9`:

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

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.9`:

* Correct upstream URIs in this test ([`05fed55`](https://github.com/rabbitmq/rabbitmq-federation/commit/05fed55e272a87f0949c609df41e353fb8fb7593))
* Merge pull request #118 from rabbitmq/queue-suite-flake ([`ba92e10`](https://github.com/rabbitmq/rabbitmq-federation/commit/ba92e108b143608944bd763bb3669079e5848254))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.9`:

* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`60f1828`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/60f182865a598b62dd2db923ca2dbaf952d04217))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.9`:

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

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.9`:

* Merge pull request #40 from rabbitmq/rabbitmq-peer-discovery-aws-39 ([`720b193`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/720b1933044b913613273ba038a3a9c8bf0d77e2))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.9`:

* Debian: Bump minimum required Elixir to 1.10.4 ([`86685cd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/86685cd1d0814d7bc8423e2e1bea6310fee22ecd))
* Small changes to follow name and quote style. ([`dd55dc3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dd55dc31936d845e691a7995dd5846739b1ceb43))
* Capture and return rabbitmq-plugins exit code in rabbitmq-script-wrapper ([`160094e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/160094eb297a678985adab01acecc2dfe8a8928b))

# Changes since RabbitMQ 3.8.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.9`:

* Merge pull request #416 from nicocaille/master ([`dea70e4`](https://github.com/rabbitmq/rabbitmq-common/commit/dea70e476999a2136883e1b4df89827811863e80))
* Merge pull request #412 from rabbitmq/lrb-update-mix_task_archive_deps ([`c159e40`](https://github.com/rabbitmq/rabbitmq-common/commit/c159e406c056cbdc584ce7886c78c5717d26d760))
* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`3bbe26f`](https://github.com/rabbitmq/rabbitmq-common/commit/3bbe26fed31b2c13348f4533a5499813db77c3ba))
* rpc module calls can return a {badrpc, term()} ([`04c9531`](https://github.com/rabbitmq/rabbitmq-common/commit/04c95318379ef5a2c0ef6cb6df2aeafd1a67464d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.9`:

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

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.9`:

* Correct upstream URIs in this test ([`05fed55`](https://github.com/rabbitmq/rabbitmq-federation/commit/05fed55e272a87f0949c609df41e353fb8fb7593))
* Merge pull request #118 from rabbitmq/queue-suite-flake ([`ba92e10`](https://github.com/rabbitmq/rabbitmq-federation/commit/ba92e108b143608944bd763bb3669079e5848254))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.9`:

* Merge branch 'Ayanda-D-rabbitmq-per-user-connection-channel-limits' ([`60f1828`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/60f182865a598b62dd2db923ca2dbaf952d04217))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.9`:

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

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.9`:

* Merge pull request #40 from rabbitmq/rabbitmq-peer-discovery-aws-39 ([`720b193`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/720b1933044b913613273ba038a3a9c8bf0d77e2))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.9`:

* Debian: Bump minimum required Elixir to 1.10.4 ([`86685cd`](https://github.com/rabbitmq/rabbitmq-server-release/commit/86685cd1d0814d7bc8423e2e1bea6310fee22ecd))
* Small changes to follow name and quote style. ([`dd55dc3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dd55dc31936d845e691a7995dd5846739b1ceb43))
* Capture and return rabbitmq-plugins exit code in rabbitmq-script-wrapper ([`160094e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/160094eb297a678985adab01acecc2dfe8a8928b))
