# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3-rc.1`:

* Travis CI: Set $base_rmq_ref to `v3.8.x` ([`10a9337`](https://github.com/rabbitmq/rabbitmq-common/commit/10a9337bbd44eb125b435e562376613cdf4d6435))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`5c4aaca`](https://github.com/rabbitmq/rabbitmq-common/commit/5c4aacaf37b2cbd01ed6117164ddcbec6c6901c7))
* Travis CI: Ensure Elixir is installed ([`39b5464`](https://github.com/rabbitmq/rabbitmq-common/commit/39b5464f721ec683334ff0b0285363280f1ff4ac))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`6afeb7c`](https://github.com/rabbitmq/rabbitmq-common/commit/6afeb7c28567bbc4d9101e7528823354cbf64fb1))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`96b9661`](https://github.com/rabbitmq/rabbitmq-common/commit/96b966136b806ac3b54935de99adc4e044e8cc18))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`4539d06`](https://github.com/rabbitmq/rabbitmq-common/commit/4539d06680275b20391dc544aa90ad491d83d78f))
* Ra 1.0.8 ([`8e54173`](https://github.com/rabbitmq/rabbitmq-common/commit/8e5417370ff72ac4047d576414a147a3bc8c4e20))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3-rc.2`:

* Merge pull request #2268 from rabbitmq/rabbitmq-management-782 ([`486f3adb6`](https://github.com/rabbitmq/rabbitmq-server/commit/486f3adb6bab6ec19c312828c2746ffd69c07a4f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.3-rc.2`:

* Travis CI: Update config from rabbitmq-common ([`41c4597`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/41c459759b9f019f95c4103e05e81b55a7da987b))
* Update erlang.mk ([`91a861f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91a861f87cfdf2add734b32c842558831c27db15))
* Update rabbitmq-components.mk ([`1e5ca41`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/1e5ca4139efd0e634e267a4f6d64732ab5392db9))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`6480fa4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6480fa4a0c6a56337c91af74c3bddd2128d411ae))
* Makefile: Include Erlang.mk plugins ([`60a533f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/60a533fc23cbacc55dd3bededfd9a25b4036e3ee))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`c555117`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c555117dcf50752a45626605d5dc8c6cb2fc1346))
* Update rabbitmq-components.mk ([`06bb29c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/06bb29ce4fe57402bc041c96f6f0bfaea587ecfa))
* Remove RabbitMQ from HTTP listener registry log warning ([`59d2ef3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/59d2ef36067fb7543e4edab6f5d788fc8c46d1b9))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3-rc.1`:

* Travis CI: Update config from rabbitmq-common ([`6eaf8ff`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6eaf8ff7885b4b5f03e68c27d1c18ea12e754b2e))
* Update rabbitmq-components.mk ([`ced5837`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ced583713374a9d585d1750dd984788f9f62d3bc))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3-rc.1`:

* Update rabbitmq-components.mk ([`74bb4d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/74bb4d1c54c84e5ff5f0d339c32472f8586819bd))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))

# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.2`:

* Travis CI: Set $base_rmq_ref to `v3.8.x` ([`10a9337`](https://github.com/rabbitmq/rabbitmq-common/commit/10a9337bbd44eb125b435e562376613cdf4d6435))
* Travis CI: Set $current_rmq_ref based on Travis variables ([`5c4aaca`](https://github.com/rabbitmq/rabbitmq-common/commit/5c4aacaf37b2cbd01ed6117164ddcbec6c6901c7))
* Travis CI: Ensure Elixir is installed ([`39b5464`](https://github.com/rabbitmq/rabbitmq-common/commit/39b5464f721ec683334ff0b0285363280f1ff4ac))
* rabbitmq-tools.mk: Only update `.travis.yml` if branches match ([`6afeb7c`](https://github.com/rabbitmq/rabbitmq-common/commit/6afeb7c28567bbc4d9101e7528823354cbf64fb1))
* rabbitmq-tools.mk: Don't add .travis.yml is there none in the first place ([`96b9661`](https://github.com/rabbitmq/rabbitmq-common/commit/96b966136b806ac3b54935de99adc4e044e8cc18))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`4539d06`](https://github.com/rabbitmq/rabbitmq-common/commit/4539d06680275b20391dc544aa90ad491d83d78f))
* Ra 1.0.8 ([`8e54173`](https://github.com/rabbitmq/rabbitmq-common/commit/8e5417370ff72ac4047d576414a147a3bc8c4e20))
* Bump prometheus.erl & observer_cli to latest ([`2409600`](https://github.com/rabbitmq/rabbitmq-common/commit/240960075624d315d7b0e45ede1181175a19a83a))
* Depend on Ra 1.0.7 ([`848692b`](https://github.com/rabbitmq/rabbitmq-common/commit/848692b446a0a0de860fcc09367218ea1df24ceb))
* Transitonal step for OTP 23 [master] compat ([`e73b091`](https://github.com/rabbitmq/rabbitmq-common/commit/e73b09166c9ad0c4e9b8ae619aac580fee226953))
* rabbit_misc:sort_field_table/1: support map arguments ([`f968b20`](https://github.com/rabbitmq/rabbitmq-common/commit/f968b20a6d238525ccc0f79e558d2c99e3e823a5))
* Ra: 1.0.6 ([`724031b`](https://github.com/rabbitmq/rabbitmq-common/commit/724031b849f4602655cd97df324eacd7099bbc6e))
* (c) bump ([`216bfce`](https://github.com/rabbitmq/rabbitmq-common/commit/216bfcebf62bbed9dc88e913beee873f40c7ce05))
* rabbit_writer state: gc_threshold => writer_gc_threshold, references #343 ([`de6a468`](https://github.com/rabbitmq/rabbitmq-common/commit/de6a4680d68f1af145e2b08497a0b53acf026f6d))
* Merge branch 'nyczol-configurable_gc_threshold' ([`8bae766`](https://github.com/rabbitmq/rabbitmq-common/commit/8bae766f470473bb56acb661feceb8ecd9788383))
* Git: Sync .gitignore from master ([`1d1d401`](https://github.com/rabbitmq/rabbitmq-common/commit/1d1d401a34b9e9ac03a077505f8f5cee6a441c1d))
* rabbitmq-tools.mk: Add `sync-gitignore-from-master` helper ([`7b30384`](https://github.com/rabbitmq/rabbitmq-common/commit/7b30384c17b017d1d1a0a7d8201e38c74c69503d))
* rabbitmq-components.mk: Locate Umbrella relative to $(APPS_DIR)/my_app as well ([`47e72b1`](https://github.com/rabbitmq/rabbitmq-common/commit/47e72b1b1b1f6f589b8387e06c37891bfa5815af))
* rabbit_misc:append_rpc_all_nodes/4: wrap non-list return values ([`01c313a`](https://github.com/rabbitmq/rabbitmq-common/commit/01c313ad0865376c933f1916f27a5029c5eb4880))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.2`:

* Merge pull request #2268 from rabbitmq/rabbitmq-management-782 ([`486f3adb6`](https://github.com/rabbitmq/rabbitmq-server/commit/486f3adb6bab6ec19c312828c2746ffd69c07a4f))
* README.md: Add Travis CI build status (v3.8.x branch) ([`d3ca25bfe`](https://github.com/rabbitmq/rabbitmq-server/commit/d3ca25bfec0e307b19167bac5f27824b95cbbbbc))
* Travis CI: Update config from rabbitmq-common ([`d94b4208a`](https://github.com/rabbitmq/rabbitmq-server/commit/d94b4208a5b61ef658d901ad4de76337b67d6e0b))
* Travis CI: Refresh config patch ([`164f785e7`](https://github.com/rabbitmq/rabbitmq-server/commit/164f785e76ba31bf8ea504b55571d710beadff7b))
* Travis CI: Add config patch to ensure we use `make ct-fast` ([`1e3c1aacd`](https://github.com/rabbitmq/rabbitmq-server/commit/1e3c1aacd7055e6f976559583865cb54515d7089))
* Conditionally start rabbit_os_signal_handler ([`1f0c952a8`](https://github.com/rabbitmq/rabbitmq-server/commit/1f0c952a835289a9cd8126f77331dfde6159cc89))
* product_info_SUITE: New testsuite to check product name & version overrides ([`58deeb254`](https://github.com/rabbitmq/rabbitmq-server/commit/58deeb2541573f6ac779f34ebe6e106dc9e3a434))
* Add ability to customize product name, version & banner ([`e5a4e9bef`](https://github.com/rabbitmq/rabbitmq-server/commit/e5a4e9bef47cb6e81c215ffa99145d126e4b0d61))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`8053db65c`](https://github.com/rabbitmq/rabbitmq-server/commit/8053db65c6927f23e710e70efd4d6b47cd4b1a0d))
* lower size of property test ([`7620c545c`](https://github.com/rabbitmq/rabbitmq-server/commit/7620c545cd4c60c1068f75cbee0d28b4348b62b0))
* rabbit_fifo: release cursor effect ordering ([`bddcc26d2`](https://github.com/rabbitmq/rabbitmq-server/commit/bddcc26d2a407ba49140916a27e570c6eeb5fc56))
* quorum_queue suite: remove a couple of stray comments ([`3098d0655`](https://github.com/rabbitmq/rabbitmq-server/commit/3098d0655febb0d62b7ac2c176087ee19c015d3d))
* Split QQ remove member into two operations ([`977eb3045`](https://github.com/rabbitmq/rabbitmq-server/commit/977eb30455ef3fdfd77c91987f19691cc196c5d0))
* Take snapshots when messages are returned ([`1ecf6cc45`](https://github.com/rabbitmq/rabbitmq-server/commit/1ecf6cc45c0dacc4b9d454954b4576a2bbc5ab83))
* min length validator: handle passwordless users gracefully ([`cb02717ed`](https://github.com/rabbitmq/rabbitmq-server/commit/cb02717ed24e36fe5dc743e68c9e96bfb2336e7e))
* Fix QQ dead letter crash ([`4bc649e77`](https://github.com/rabbitmq/rabbitmq-server/commit/4bc649e77fd92b796e44955ddf49d5f76b9b06e8))
* Avoid using erlang:get_stacktrace/0 for improved OTP 23/24 compat ([`a96471640`](https://github.com/rabbitmq/rabbitmq-server/commit/a964716402c7668c781f60c9e2ab8340ff05f968))
* Update rabbitmq-components.mk ([`59d5800a2`](https://github.com/rabbitmq/rabbitmq-server/commit/59d5800a2e3ae067c6c632d5a86712f1b1831aa5))
* Merge pull request #2260 from rabbitmq/optimise-qq-recovery ([`c68b28fd2`](https://github.com/rabbitmq/rabbitmq-server/commit/c68b28fd29424be54d43049b9607e199423d7204))
* Fix QQ crash recovery bug ([`1d229ea08`](https://github.com/rabbitmq/rabbitmq-server/commit/1d229ea0837864aa7d109c1b6ccb631ddfc75846))
* rabbit_os_signal_handler: Change which signals are handled ([`9348d84e8`](https://github.com/rabbitmq/rabbitmq-server/commit/9348d84e8589747fc40788787738b827a217e197))
* Merge pull request #2246 from Ayanda-D/speedup-bootsteps ([`bdad2b3dc`](https://github.com/rabbitmq/rabbitmq-server/commit/bdad2b3dc5d1c26802ea655b5770a523b04cf033))
* Update rabbitmq-components.mk ([`6b1eb59b4`](https://github.com/rabbitmq/rabbitmq-server/commit/6b1eb59b425d1286bd3d3e7d729382bbadf7bc40))
* Delist internal stats mode from rabbitmq.conf.example ([`d29be28df`](https://github.com/rabbitmq/rabbitmq-server/commit/d29be28dfbbce3922fe4db65df252abff2603bbd))
* rabbitmq.conf.example: this should be a comment line ([`205b6bbdb`](https://github.com/rabbitmq/rabbitmq-server/commit/205b6bbdbbade273d68aea0d35bbdb97d665757e))
* Add management.path_prefix to rabbitmq.conf.example ([`c03f4bfbd`](https://github.com/rabbitmq/rabbitmq-server/commit/c03f4bfbd65701d8f96b5dc08a1a7cb4d32359a7))
* Update rabbitmq-components.mk ([`771bff2ec`](https://github.com/rabbitmq/rabbitmq-server/commit/771bff2eced2a40e0c4c91a8cf63fa6679033550))
* Merge pull request #2233 from Ayanda-D/handle-absent-alive-queues ([`a3556d90e`](https://github.com/rabbitmq/rabbitmq-server/commit/a3556d90e9d79ddd23eb627653428ca159490833))
* Wording ([`accf6f40a`](https://github.com/rabbitmq/rabbitmq-server/commit/accf6f40a3fb44d2340c0803535ca37e73f0e79e))
* improve handling of absent queues assumed to be alive ([`fd9ddaa74`](https://github.com/rabbitmq/rabbitmq-server/commit/fd9ddaa7488bbb3d06cea8a88dd0e5559d145751))
* rabbit_binding: a few helpers to make it easier to delete bindings ([`7eddadbee`](https://github.com/rabbitmq/rabbitmq-server/commit/7eddadbee3ecc10143e1320a411d7cbf4ee0f5d0))
* Fix rabbit_fifo tests after aux eval/tick changes ([`9f82ac8bd`](https://github.com/rabbitmq/rabbitmq-server/commit/9f82ac8bdf4d603c55514204ee9633ca10e17352))
* Update rabbit_fifo with Ra aux changes ([`7c3a1b7ca`](https://github.com/rabbitmq/rabbitmq-server/commit/7c3a1b7cadcdccaa57ea4fa1edee84652c47891e))
* Update rabbitmq-components.mk ([`f30361822`](https://github.com/rabbitmq/rabbitmq-server/commit/f3036182239b4fd2ec575bc1719d950b54891c57))
* quorum_queue_SUITE: squash a warning ([`2b110dcaf`](https://github.com/rabbitmq/rabbitmq-server/commit/2b110dcaf352b645fed93156988f700375e05088))
* Refactor definition import functions to log less ([`05716adbf`](https://github.com/rabbitmq/rabbitmq-server/commit/05716adbf38294331115639b65ec570954ec2b85))
* Introduce rabbit_{exchange,amqqueue}:lookup_many/1 ([`c45b4d758`](https://github.com/rabbitmq/rabbitmq-server/commit/c45b4d758d6072761d0e22b5d875c6f892564ac5))
* rabbit_exchange:lookup/1: support lists of keys ([`b0751511d`](https://github.com/rabbitmq/rabbitmq-server/commit/b0751511d9c28323b240a064ba9207d044206cb8))
* Skip persistent cluster ID test for mixed version clusters ([`0bb9f734d`](https://github.com/rabbitmq/rabbitmq-server/commit/0bb9f734dbc047e7a436e90d5e1a72fbe655d374))
* rabbit_guide:string/2: support binary prefixes ([`6150fc721`](https://github.com/rabbitmq/rabbitmq-server/commit/6150fc7213b25fc1cdd033f758628543ab4d58f6))
* Merge pull request #2228 from rabbitmq/rabbitmq-server-2222-2 ([`8c19bed93`](https://github.com/rabbitmq/rabbitmq-server/commit/8c19bed93c713cf55a186b2fdace6113ee2dad00))
* Merge pull request #2227 from rabbitmq/rabbitmq-server-2222 ([`5038f93b3`](https://github.com/rabbitmq/rabbitmq-server/commit/5038f93b386faf2a6c8798981cc8da12a487241c))
* Merge pull request #2226 from rabbitmq/mk-persistent-internal-cluster-id ([`da8a6e217`](https://github.com/rabbitmq/rabbitmq-server/commit/da8a6e2171de24f1d1ef5ae37f1f2e8d8cff8c0e))
* rabbit_definitions: introduce a few types ([`4c2647621`](https://github.com/rabbitmq/rabbitmq-server/commit/4c264762142e281f5457a0f627cd66a385f92f89))
* Makefile: Expand the list of slow testsuites ([`c962a6c26`](https://github.com/rabbitmq/rabbitmq-server/commit/c962a6c2686d2f3bd897e98ffa117cdf88263aaa))
* Merge pull request #2221 from loguntsov/patch-1 ([`6c24398fc`](https://github.com/rabbitmq/rabbitmq-server/commit/6c24398fc657a6bda8d74e8129a236c68f4de4cb))
* fix decrypt_start_app_wrong_passphrase in unit_SUITE ([`45406a59f`](https://github.com/rabbitmq/rabbitmq-server/commit/45406a59fbca0cec0fdc41fe497f5f2463666fe9))
* unit_SUITE: Declare test plugins' dependencies ([`7295cf9c4`](https://github.com/rabbitmq/rabbitmq-server/commit/7295cf9c41fb514b5de3dcf9a1afa432d65831af))
* unit_SUITE: Fix test plugin's dependencies ([`705dccfcc`](https://github.com/rabbitmq/rabbitmq-server/commit/705dccfcc4f4ac6fcfe51335e83f71b19de69734))
* rabbit_plugins: Filter non-plugins out ([`c4352f42f`](https://github.com/rabbitmq/rabbitmq-server/commit/c4352f42f8fa62d4593f958c050f6cbee9f6154e))
* Merge pull request #2218 from Gsantomaggio/rabbitmq_server_2214 ([`1a58f8abf`](https://github.com/rabbitmq/rabbitmq-server/commit/1a58f8abfaa535a1e2863ec63506d2e30c451095))
* Acting user not used in qq queue.delete with flags ([`13c146331`](https://github.com/rabbitmq/rabbitmq-server/commit/13c146331d2067c6afe03693e5ccf8d3efc8a90e))
* Unsupported if_empty and if_unused flags for delete quorum queues ([`1e22fbd3d`](https://github.com/rabbitmq/rabbitmq-server/commit/1e22fbd3d6fdb215fb6e01cebda0efa84e559556))
* Merge pull request #2210 from rabbitmq/filter-applicable-policies ([`e3ae38650`](https://github.com/rabbitmq/rabbitmq-server/commit/e3ae38650754a4b1fe9ca3c932913ffe472e202c))
* Merge pull request #2209 from rabbitmq/tomyouyou-tomyouyou-autoheal-l ([`715c65bdf`](https://github.com/rabbitmq/rabbitmq-server/commit/715c65bdfcd0b3ab86ab205acc90bf6ac6e32b07))
* rabbit_definitions: ditto for global parameters ([`007fc9d90`](https://github.com/rabbitmq/rabbitmq-server/commit/007fc9d90e9d82e7afe37a8a2e37a8f4e0d73c0c))
* rabbit_definitions: ditto for permissions ([`f4b434618`](https://github.com/rabbitmq/rabbitmq-server/commit/f4b434618206a09c0addf180ee3a2e6c83743207))
* rabbit_definitions:list_users/0: make key type match other similar fns ([`e162d6dfd`](https://github.com/rabbitmq/rabbitmq-server/commit/e162d6dfdd269ea8fef24ac0fd3663902855a31a))
* rabbit_feature_flags: Remove module part in local function calls ([`71a7e192b`](https://github.com/rabbitmq/rabbitmq-server/commit/71a7e192b05e53c4a6d4c641ba6770605f290c0a))
* This feature flag log message should be a debug one ([`08650d1ff`](https://github.com/rabbitmq/rabbitmq-server/commit/08650d1ff1afcffd3ab8bd032b664434e5835723))
* rabbit_definitions: export more functions ([`c61f3fd73`](https://github.com/rabbitmq/rabbitmq-server/commit/c61f3fd73a8ef5e13ecb484339d689c98709046d))
* Merge pull request #2204 from rabbitmq/vesc-959-change-msg-to-debug ([`7c139b3e3`](https://github.com/rabbitmq/rabbitmq-server/commit/7c139b3e35c1cea66b943526d778409ceb6ae28f))
* rabbit_variable_queue: Adapt to new rabbit_recovery_terms:open_table/1 ([`ace740da2`](https://github.com/rabbitmq/rabbitmq-server/commit/ace740da2d5f49043fa771b01b61f371946cce2b))
* rabbit_variable_queue: Normalize indentation ([`27c85e19f`](https://github.com/rabbitmq/rabbitmq-server/commit/27c85e19fb8823fae80b04c4c06c583a03474101))
* Reformatted #2197 by @nyczol, references #2199 ([`35bdc89d7`](https://github.com/rabbitmq/rabbitmq-server/commit/35bdc89d7e8e0793868406560b3ac5b5662b6b25))
* More links in README ([`cb041f08d`](https://github.com/rabbitmq/rabbitmq-server/commit/cb041f08dd3f882d9d4e536e77514f2be12f35c4))
* (c) bump ([`a28e8bc80`](https://github.com/rabbitmq/rabbitmq-server/commit/a28e8bc8061bcede9da9312eef7766f2846912b7))
* Remove an assertion that doesn't make much sense post-#2195 ([`e05ffe4ac`](https://github.com/rabbitmq/rabbitmq-server/commit/e05ffe4ac0e82eaf4ba2f030a816389106dbc851))
* Wait for virtual host recovery longer, ref #2195 ([`5f2e44b72`](https://github.com/rabbitmq/rabbitmq-server/commit/5f2e44b722fc99bcfba49b17e67b1f85096a08ee))
* vhost_SUITE: update expectations post-#2195 ([`57309e3f6`](https://github.com/rabbitmq/rabbitmq-server/commit/57309e3f6c2294c9c14eb007288fd7c4ef4e4477))
* Merge pull request #2195 from rabbitmq/rabbitmq-server-2194 ([`4e96b6c6a`](https://github.com/rabbitmq/rabbitmq-server/commit/4e96b6c6a6b9519ed3bdff4fecdb93b11d9a692a))
* Cuttlefish schema: introduce socket_writer.gc_threshold ([`934434468`](https://github.com/rabbitmq/rabbitmq-server/commit/934434468b5f38fb692f59a43e04ff57cacd7a36))
* rabbit.gc_threshold => rabbit.writer_gc_threshold, references #2182 ([`3741b84fe`](https://github.com/rabbitmq/rabbitmq-server/commit/3741b84fe1302b308ef4674bcb11b254ecf61d90))
* Merge branch 'nyczol-configurable_gc_threshold' ([`fcaf9a8a7`](https://github.com/rabbitmq/rabbitmq-server/commit/fcaf9a8a77190f7914684a5ac17fdc5440e3d207))
* Merge pull request #2188 from rabbitmq/rabbitmq-cli-389-part2 ([`dd6e8ba46`](https://github.com/rabbitmq/rabbitmq-server/commit/dd6e8ba46bd90581bb33f763b6d5fa6ed846299b))
* Git: Sync .gitignore from master ([`4735a410c`](https://github.com/rabbitmq/rabbitmq-server/commit/4735a410cbb7a197d1e3bdea0fc0b59e7c3b73de))
* Update rabbitmq-components.mk ([`724943365`](https://github.com/rabbitmq/rabbitmq-server/commit/72494336517ded4c58c600cf85379ac939b329d8))
* quorum_queue_SUITE: Verify rabbit_ct_helpers:run_steps() return value ([`ac06d8ec4`](https://github.com/rabbitmq/rabbitmq-server/commit/ac06d8ec44553717201f66837dc4eb723bc33a3d))
* Merge pull request #2183 from rabbitmq/rabbitmq-cli-389-part1 ([`0cfacd99b`](https://github.com/rabbitmq/rabbitmq-server/commit/0cfacd99b35d280a2a3ca7e2780b1f5e4496da79))
* Merge pull request #2181 from rabbitmq/rabbitmq-server-2044 ([`e00b95410`](https://github.com/rabbitmq/rabbitmq-server/commit/e00b95410e4c701255c67b3ddc92933870d7dfab))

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

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`b370e97`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b370e97b2a6304fbef3c2ad21b69ac7a409fe42f))
* Travis CI: Refresh config patch ([`dd2c488`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/dd2c48880ba99c359b097d005cb5a99c44b6ec81))
* Update rabbitmq-components.mk ([`159b4da`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/159b4da1c6693dbf8faef5c9f6ad34777053698f))
* Update rabbitmq-components.mk ([`31f7ec5`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/31f7ec5318479a212e2298d5eceb727bca39f321))
* Update rabbitmq-components.mk ([`9da5a8b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/9da5a8b110c82e39fa68fec883d91182ce595159))
* Update rabbitmq-components.mk ([`969ac20`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/969ac20c0565aae487f7ed0487eb2d7c7cea1dec))
* (c) bump ([`07a9bda`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/07a9bdaadd214706f6714adf4484794d278b2ae2))
* Git: Sync .gitignore from master ([`052004a`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/052004a52130320868c5f75490c321cb08730c08))
* Update rabbitmq-components.mk ([`36a902b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/36a902bd8699a8b075623ffecbbe48c17bfcbd46))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`c555117`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c555117dcf50752a45626605d5dc8c6cb2fc1346))
* Update rabbitmq-components.mk ([`06bb29c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/06bb29ce4fe57402bc041c96f6f0bfaea587ecfa))
* Remove RabbitMQ from HTTP listener registry log warning ([`59d2ef3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/59d2ef36067fb7543e4edab6f5d788fc8c46d1b9))
* Update rabbitmq-components.mk ([`1190867`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/1190867204837cf7443701d1a1ca5c02af84aa04))
* Update rabbitmq-components.mk ([`ec0335d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/ec0335d0caf538350f9fc7fa50a71e5ed1d3882b))
* Update rabbitmq-components.mk ([`3105d56`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3105d567d99164ff72167a0040b67f6190bed93f))
* Merge pull request #42 from rabbitmq/rabbitmq-management-760 ([`a64166a`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a64166a663e12a779b551cebae4292202d69fdb7))
* (c) bump ([`dabb3d3`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/dabb3d3190c32e05d8fb485fccf6fea87033f20d))
* Git: Sync .gitignore from master ([`eb7766e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/eb7766ee0cdf22cbbe1dee0f663d21231e1092d5))
* Update rabbitmq-components.mk ([`b2c2a4a`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b2c2a4aa1dfe65fd117cd992604bc632b69b134d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`6eaf8ff`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/6eaf8ff7885b4b5f03e68c27d1c18ea12e754b2e))
* Update rabbitmq-components.mk ([`ced5837`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/ced583713374a9d585d1750dd984788f9f62d3bc))
* Update rabbitmq-components.mk ([`b97d01b`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b97d01b0503c22ff2a3406ae5f022d6e7fb2201d))
* Transitionary step for OTP 23 [master] compatibility ([`c22ca5e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c22ca5e65da347499e991f047c8d5a8053ca48a5))
* Update rabbitmq-components.mk ([`775e22a`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/775e22a96403cbd7db6c5702537054e8652180e3))
* Update rabbitmq-components.mk ([`28a3d47`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/28a3d4711d7b65a1b52d1ae9c1040c48854d335b))
* Merge pull request #91 from rabbitmq/rabbitmq-management-agent-90-reduce-log-spam ([`c729f04`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c729f0404c0e1ed0f534b2ec35f11e00e0f2910e))
* Log missing handle.exe warnings as such, closes #90 ([`64cccd7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/64cccd7a74e81b9fc733e37006a70ede17d834c6))
* (c) bump ([`6809698`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/68096988fc8a77d6598184e278bd1f255ed83ac8))
* Git: Sync .gitignore from master ([`20183d7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/20183d77f35c09cf3e80cb0807ba555b69d293a6))
* Update rabbitmq-components.mk ([`032335c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/032335cc63c36e70aece94dd55a9d3fa60929634))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.2`:

* Update rabbitmq-components.mk ([`74bb4d1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/74bb4d1c54c84e5ff5f0d339c32472f8586819bd))
* Update rabbitmq-components.mk ([`87470a0`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/87470a08034ed37e13bcb5c31ba3660dd26834c5))
* Bump to latest unverified generic-unix 3.8 dev build ([`2134125`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/213412512deb129ea5167f687b0feb8ac3675716))
* Use unverified generic-unix build for the Docker image ([`f4dc1e0`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/f4dc1e0b7af88ded2905605bb6656f9fd9f6528f))
* Clean up NODES table on RabbitMQ-Overview ([`4b7544c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4b7544c6b5157da35939965e697c3c3ebe8c01b5))
* Use publisher confirms for Quorum Queue workload ([`eead62a`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/eead62a24892a0d35e7d35e91abc1c47fd245281))
* Improve config for returning metrics per object ([`2f627ba`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/2f627ba1b018b543d45506c9874727a00fcf886f))
* Bump Grafana & Prometheus to latest ([`e9551c6`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e9551c6f7d1c6a4c6e309ccdf821fe925ce4f4f1))
* Fix 0/0 and enable all tests ([`10f779f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/10f779ffa96080f5e4b66d51e84c32b687a4a842))
* Aggregate metrics by default ([`ad36ba9`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/ad36ba90e7b7767f2b18cfd043da33daa9c64cea))
* Update rabbitmq-components.mk ([`aec79f6`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/aec79f65c7a794cee432ad1c83d3bdc2eb74a29e))
* Bump Docker image to latest ([`1aff646`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1aff64601c3721cf31110537ab7d77faca9a96ea))
* Add enable_metrics_aggregation to overview & qq configs ([`b858e29`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b858e29c7ff9441d631b905dfdfc6f7d1e120f41))
* Replace histogram type with gauge for raft_entry_commit_latency_seconds ([`86926de`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/86926def0f1e4dac8411116f778e10711f50f18a))
* Update rabbitmq-components.mk ([`246d0cd`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/246d0cdb2fd486a86056ca7b6f65427871ed5753))
* Bump Docker image to latest OTP version, v22.2.6 ([`b471d83`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b471d834cf34c30ff97726cc96b5486ad44df3cf))
* Revert rabbitmq_raft_entry_commit_latency to gauge & fix conversion ([`5caa419`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5caa4198b17099d87df5e7ce5faa0b8ae6edd42d))
* Remove K8S config related to rabbitmq/rabbitmq-prometheus#24 ([`413d26d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/413d26da5450d2e3a5ef672e2d5f7e366b520e88))
* Merge pull request #28 from rabbitmq/metrics-aggregation ([`5e794d4`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5e794d42ded187595aa0ad18e90cdef5ed046702))
* Fix QQ PerfTest instance name in Prometheus config ([`fe3c860`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fe3c8605fba36e1e446010596a691b8799cbcb80))
* Use $(JQ) instead of jq to reference the cli ([`ce658dc`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/ce658dcbbf2a59137acc0b8347a35f34bd74c1ac))
* Bump grafana version to latest stable since flant-statusmap-panel v0.2.0 ([`537b33c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/537b33cd6173017304fa3cc577284a91add086c5))
* Move the __inputs partial out of the Grafan dashboards dir ([`3a21abb`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3a21abb97ea1a12940bea23507b659f3d70792bb))
* Publish Erlang-Distribution Grafana dashboard to grafana.com ([`637d035`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/637d0357cacabed009b0d38599094a573bbe26b5))
* Drop Visualise in Erlang-Memory-Allocators dashboard description ([`efa9758`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/efa9758e1e689f1e959071fa668d234cd8834060))
* Publish Erlang-Memory-Allocators Grafana dashboard to grafana.com ([`015dd6e`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/015dd6ed0dc6a9aa3bb2c686bdbd56d0d40f8f4e))
* Publish RabbitMQ-Quorum-Queues-Raft Grafana dashboard to grafana.com ([`c83eeb2`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/c83eeb204de65238ecb170df642430a7237b090a))
* Decrease load on qq deployment ([`965b792`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/965b792a79bf8d72a3302e2a396106106aa21cd9))
* Update Prometheus & Grafana to latest stable ([`09ee779`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/09ee779e9d2d86d74e90240f73a69174fb2b3eaf))
* Use pgpkeys.uk instead of pgpkeys.eu ([`e0be4db`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e0be4db458b5cba056d65cae7087a9968a8ea86d))
* If one of the OpenSSL GPG keys does not load, do not fail ([`afe99ea`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/afe99ea0754b54e2d59e244a30619775b62cc848))
* Update README.md ([`03732c1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/03732c130d37d78d637c8c8525fe240c8eb8a8fb))
* Merge branch 'rabbitmq-prometheus-8' ([`2ad81b7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/2ad81b74bab05afc34770c3f70dfc6977ad60576))
* Update README.md ([`733a479`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/733a4793937c292125118fb7ba80155719125b59))
* Bump to latest v3.8.3 dev version, alpha.82 ([`3af15b2`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3af15b25948951444bd235d1d44cddb0d2cb2b2a))
* Use latest RabbitMQ 3.8.x alpha in all Docker containers ([`1f7b86f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1f7b86f02029b0144b77c077565c8489a1df91b5))
* (c) bump ([`1e2a1ca`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1e2a1caf447c901aebbe34175bf4aab25407a60a))
* Git: Sync .gitignore from master ([`e54574b`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/e54574bcda8d614d65daa6ff88f70ab9cf0f6aa8))
* Update rabbitmq-components.mk ([`a6ee354`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a6ee354bc89e623ec688bfceb16de764245f3660))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))
