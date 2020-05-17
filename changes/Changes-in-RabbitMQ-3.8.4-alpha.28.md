# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3`:

* Bump prometheus.erl & ra to latest ([`5c3c1bf`](https://github.com/rabbitmq/rabbitmq-common/commit/5c3c1bf5ca18d8d90c6a4f10b47ae41ac912ebe0))
* Avoid the dependency on rabbit_ct_helpers in worker_pool_SUITE ([`8cd3598`](https://github.com/rabbitmq/rabbitmq-common/commit/8cd35982317a2693d0a97e33af04b67ff7056026))
* Move over worker_pool_SUITE from rabbitmq-server ([`98e07ea`](https://github.com/rabbitmq/rabbitmq-common/commit/98e07ea8a9b55b1216cf04e9c8df68c54587a95c))
* use is_process_alive for a cleaner test ([`4f4914c`](https://github.com/rabbitmq/rabbitmq-common/commit/4f4914ce2adac62de06102303547c5b319198c93))
* Add worker_pool:dispatch_sync funtion ([`60017db`](https://github.com/rabbitmq/rabbitmq-common/commit/60017dbab39925eef7e905402ea3e5f9917ca341))
* Merge pull request #386 from rabbitmq/add-get_used_env_vars ([`97b024f`](https://github.com/rabbitmq/rabbitmq-common/commit/97b024fa529e2175ed3917887c246188fca82261))
* rabbitmq-tools.mk: Add project name & commit hash as a comment in rabbitmq-deps.mk ([`8d723de`](https://github.com/rabbitmq/rabbitmq-common/commit/8d723ded3d168df3e2ae26a5782fca315d1ddab2))
* rabbitmq-tools.mk: New `rabbitmq-deps.mk` target ([`3f4da18`](https://github.com/rabbitmq/rabbitmq-common/commit/3f4da18e51facaf3d97aa7f3774192c4202f0d8a))
* Ra 1.1.1 ([`14c7c23`](https://github.com/rabbitmq/rabbitmq-common/commit/14c7c23c641b1af637b2b449965c474eebdd1566))
* rabbit_env: Add $RABBITMQ_{PRODUCT_NAME,PRODUCT_VERSION,MOTD_FILE} ([`613d241`](https://github.com/rabbitmq/rabbitmq-common/commit/613d241b4ed974a5c2aea6c9acfcbd8e3fe4a6e6))
* Merge pull request #377 from rabbitmq/mk-rabbit-event-accepts-maps ([`25e55a0`](https://github.com/rabbitmq/rabbitmq-common/commit/25e55a067c7e8238747dab468aad286e8f3f845c))
* Use PLATFORM to determine hostname command ([`f36881c`](https://github.com/rabbitmq/rabbitmq-common/commit/f36881c97e83788b5d30a65b0b260db94d63b9a9))
* Use "hostname -s" only on Darwin ([`69cd002`](https://github.com/rabbitmq/rabbitmq-common/commit/69cd0020adacffbba2f355ef077edf95878dbed0))
* rabbitmq-dist.mk: Fix incorrect quoting in install-cli-scripts ([`1f2953a`](https://github.com/rabbitmq/rabbitmq-common/commit/1f2953aa4097aa0ca631c0f341e7a44939339dad))
* rabbitmq-run.mk: Replace two CLI calls with fast equivalents ([`614310a`](https://github.com/rabbitmq/rabbitmq-common/commit/614310a9ae4738b2188878e5727873a46fc84f20))
* rabbitmq-dist.mk: Defer computation of `$rabbit_scripts_dir` to install-cli-scripts recipe ([`315275f`](https://github.com/rabbitmq/rabbitmq-common/commit/315275f2dd72c7b399cfd73721656fcf96d00ade))
* rabbitmq-dist.mk: Fix `install-cli-scripts` when rabbit is top-level ([`c699a04`](https://github.com/rabbitmq/rabbitmq-common/commit/c699a04444313615bf8b4490337038c641423c3e))
* Bump Ra to 1.1.0 ([`dd08399`](https://github.com/rabbitmq/rabbitmq-common/commit/dd08399083085e590f0b6392430ac27d1ea69197))
* rabbit_misc: Use PowerShell to check process aliveness on Windows ([`a6b40a9`](https://github.com/rabbitmq/rabbitmq-common/commit/a6b40a92c1ab11204a2db541df50dd8813d3b8d4))
* rabbit_misc: Add `rabbitmq_related_module_attributes/0` ([`a851ffc`](https://github.com/rabbitmq/rabbitmq-common/commit/a851ffc2fcb0ef1a45d4d566368b9bba90de292a))
* rabbitmq-run.mk: Set console log level to debug ([`5c15716`](https://github.com/rabbitmq/rabbitmq-common/commit/5c15716b3b83b4973bf23f9c5fed55b4e70ba63e))
* rabbitmq-dist.mk: Ensure `make test-dist` is not always out-of-date ([`87031a5`](https://github.com/rabbitmq/rabbitmq-common/commit/87031a5e0f6ce58bd4858a886d3f0b61a6d8e105))
* rabbitmq-run.mk: Skip builds in `make run-broker NOBUILD=1` ([`de72fcb`](https://github.com/rabbitmq/rabbitmq-common/commit/de72fcb1ee8fdf8bab11601197277dd86151f43e))
* rabbitmq-run.mk: Remove uses of $RABBITMQ_SCHEMA_DIR ([`50f30d0`](https://github.com/rabbitmq/rabbitmq-common/commit/50f30d04eb7c011daff65f836042f425da729515))
* rabbitmq-run.mk: Set Ra's wal_sync_method to `sync` ([`edce1b1`](https://github.com/rabbitmq/rabbitmq-common/commit/edce1b1a2a49d16abbe489491b8c72976acb21b5))
* rabbitmq-dist.mk: Change the condition again to match $(PORJECT) instead ([`6b31d1a`](https://github.com/rabbitmq/rabbitmq-common/commit/6b31d1a414700ecc367d4b8bdd19ea40c786570d))
* rabbitmq-dist.mk: Consider $TEST_DEPS when installing CLI (or not) ([`60db68b`](https://github.com/rabbitmq/rabbitmq-common/commit/60db68b5f336b07e5d9cc08f95207c11382c5e3d))
* rabbitmq-dist.mk: Don't install CLI if the project dost not depend on `rabbit` ([`aa5dc6c`](https://github.com/rabbitmq/rabbitmq-common/commit/aa5dc6ccdac256daa9893ec0be83c8c40e1a4246))
* rabbit_env: Add `$RABBITMQ_CONFIG_FILES` ([`3b2d5ca`](https://github.com/rabbitmq/rabbitmq-common/commit/3b2d5ca9093b3a71fd5f7a25d36c0ce1786fad6a))
* Remove systemd_notify_socket ([`65f2892`](https://github.com/rabbitmq/rabbitmq-common/commit/65f289231c5e9cd12345a9605c6a1c8f42cb3b29))
* rabbit_env_SUITE: Check if $RABBITMQ_FEATURE_FLAGS is overridden ([`ab47036`](https://github.com/rabbitmq/rabbitmq-common/commit/ab47036c1da9128203e0904ee4f11229c731788b))
* rabbit_env: Set $RABBITMQ_ENABLED_PLUGINS to an empty string to disable all plugins ([`18956c0`](https://github.com/rabbitmq/rabbitmq-common/commit/18956c0771ed7c293219efcf7c437bc415002740))
* rabbit_nodes_common: New name_type/1 function ([`9ca4588`](https://github.com/rabbitmq/rabbitmq-common/commit/9ca458875044c18336bceceff5166d9d6d91d274))
* rabbit_env: Improve how we locate the plugins directory ([`d4cdba9`](https://github.com/rabbitmq/rabbitmq-common/commit/d4cdba9adea97659ac3a5c6ec61c9802e2759c79))
* rabbit_env: Record variables' origin ([`f5edd13`](https://github.com/rabbitmq/rabbitmq-common/commit/f5edd1350005d84bf9bb6cabfd74e0e6ce51caea))
* rabbit_env: Fix an error reported by Dialyzer ([`02cc429`](https://github.com/rabbitmq/rabbitmq-common/commit/02cc42928d01c3e195355c798e2696c385dbc631))
* rabbitmq-dist.mk: Don't install CLI when testing rabbitmq-common ([`b4e5898`](https://github.com/rabbitmq/rabbitmq-common/commit/b4e5898047a7779aef9941bf26e1ed0a7dfd5b63))
* include/rabbit.hrl: Plugins' dependencies are a list of atom() ([`4e34862`](https://github.com/rabbitmq/rabbitmq-common/commit/4e34862ccd3c6b752c29c867b5163460110b5457))
* Sort feature_flags/federation log categories alphabetically ([`b65cb45`](https://github.com/rabbitmq/rabbitmq-common/commit/b65cb45c8f19dc1c582b1c0518d73611fa509f86))
* Add `rabbit_log_feature_flags` log category ([`d696395`](https://github.com/rabbitmq/rabbitmq-common/commit/d6963951f949fc33b4d2318f8fdcbdf09bde9f93))
* Remove RABBITMQ_GENERATED_CONFIG_DIR ([`2920365`](https://github.com/rabbitmq/rabbitmq-common/commit/2920365e3995f8cf61975e3d16860a510f649df2))
* rabbit_env: Fix typo in comment about Dialyzer ([`9057f1c`](https://github.com/rabbitmq/rabbitmq-common/commit/9057f1cea73987929ba876873176d1472308365e))
* rabbit_env: Fix Dialyzer warnings ([`be18d98`](https://github.com/rabbitmq/rabbitmq-common/commit/be18d98702dd79df02b4fc140cf162dcf64aad95))
* include/rabbit.hrl: Move Erlang/OTP required versions to `rabbitmq_prelaunch` ([`6cfb539`](https://github.com/rabbitmq/rabbitmq-common/commit/6cfb53945a37c98a34790a3800ff78fdfe308807))
* rabbitmq-dist.mk: Empty `$(DIST_AS_EZS)` to distribute plugins as dirs ([`77eb516`](https://github.com/rabbitmq/rabbitmq-common/commit/77eb5161d078047ad1ba7ed28cc8001b3e9ace4a))
* rabbitmq-dist.mk: Fix concurrent runs of `make {,test-}dist` and `make install-cli` ([`894d47c`](https://github.com/rabbitmq/rabbitmq-common/commit/894d47c36379efb8e682201648394b46c645d80f))
* rabbitmq-dist.mk: Create an .ez archive for `rabbit` too ([`98daf78`](https://github.com/rabbitmq/rabbitmq-common/commit/98daf781b1358cc07534a712844b45700cfafa74))
* rabbitmq-run.mk: Don't run rabbitmq-plugins(8) to enable plugins ([`74091d6`](https://github.com/rabbitmq/rabbitmq-common/commit/74091d67b7d24a344d196f42ec38c2d39f9acbf9))
* rabbitmq-dist.mk, rabbitmq-run.mk: Copy scripts & escripts ([`216f649`](https://github.com/rabbitmq/rabbitmq-common/commit/216f6499c393abf03b8f08acd893df21c713dd1f))
* Add `rabbit_log_prelaunch` log category ([`93204a4`](https://github.com/rabbitmq/rabbitmq-common/commit/93204a450f4ad4493d175c2c83da3049285d7ff3))
* rabbit_env: New module to prepare context based on environment ([`2aa384d`](https://github.com/rabbitmq/rabbitmq-common/commit/2aa384d16f5996aa97e685d86d4036bcb0dddca0))
* Default TAR to tar, use gtar on FreeBSD & Darwin ([`0583bfd`](https://github.com/rabbitmq/rabbitmq-common/commit/0583bfd12b64f136dcdee9f898d9aa71195355b3))
* rabbitmq-tools.mk: Exclude nodes' `mnesia` directory form archive ([`7e3d1e4`](https://github.com/rabbitmq/rabbitmq-common/commit/7e3d1e41aed096bdf04293cffbf9a179ebb86418))
* rabbitmq-tools.mk: Add compress-ct-logs target ([`82f8d66`](https://github.com/rabbitmq/rabbitmq-common/commit/82f8d6623674e009cb166bb0a40e07f434ddb946))
* rabbitmq-run.mk: Build RabbitMQ once when using start-{brokers,cluster} ([`d24640d`](https://github.com/rabbitmq/rabbitmq-common/commit/d24640d349c49c8ece7eb9a4364de9452c045d1d))
* rabbitmq-run.mk: Use := instead of ?= in target-specific var. assignment ([`d874c90`](https://github.com/rabbitmq/rabbitmq-common/commit/d874c9063bc6c95235cd766cd7c4dcd9dd9a3f3b))
* rabbitmq-run.mk: Re-use $(comma) from Erlang.mk ([`d545198`](https://github.com/rabbitmq/rabbitmq-common/commit/d54519841364f5fa9fc480c2c069191841760593))
* rabbitmq-build.mk: Don't add Elixir lib dir to `$ERL_LIBS` ([`99e5008`](https://github.com/rabbitmq/rabbitmq-common/commit/99e5008d199729d58d2d394f29807179af0052f2))
* Add MQTT and STOMP port calc to start-cluster ([`11bbda1`](https://github.com/rabbitmq/rabbitmq-common/commit/11bbda145e63989bf78323f72105850572b1ca83))
* (c) updates for 2020 ([`a7b2465`](https://github.com/rabbitmq/rabbitmq-common/commit/a7b246598c29e122157051e95dfe803ddc89a814))
* rabbit_nodes_common:make/1: support node parts that are not strings ([`a00588d`](https://github.com/rabbitmq/rabbitmq-common/commit/a00588d29e75600ddc71edbe0f5c6bae9aad1cde))
* Merge pull request #363 from rabbitmq/lrb-fix-color-formatting ([`ae8237d`](https://github.com/rabbitmq/rabbitmq-common/commit/ae8237d3a5e7f920db9577fc501877d7844bc311))
* Use a better colour for all debug logs ([`fcbadfb`](https://github.com/rabbitmq/rabbitmq-common/commit/fcbadfb54e5b9793d880550e41918887b69f7922))
* Keep test_rabbitmq_config_with_tls in sync with the default one ([`1160f9f`](https://github.com/rabbitmq/rabbitmq-common/commit/1160f9fa79f8fe24ddacab14f3c5258f4c1379f6))
* Enable colourful debug logging by default ([`7486f07`](https://github.com/rabbitmq/rabbitmq-common/commit/7486f07b06b82d7e367baf19f7b1724e4683aa8d))
* Merge pull request #359 from rabbitmq/erlang-mk-query-deps ([`a392950`](https://github.com/rabbitmq/rabbitmq-common/commit/a3929507d4e9e0ce52e6fbc5b15c44ff8a0e400a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f8faae74f`](https://github.com/rabbitmq/rabbitmq-server/commit/f8faae74f401351f1acc22c9219e18b92ab08251))
* rabbit_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`312b4c3e4`](https://github.com/rabbitmq/rabbitmq-server/commit/312b4c3e4118a7c70f5cbdff90eaeaebe646da09))
* Merge pull request #2342 from rabbitmq/rabbitmq-server-2341 ([`360c892dd`](https://github.com/rabbitmq/rabbitmq-server/commit/360c892dd2028502209c95307c6c0df32f830ced))
* rabbit_vhost: Vhost limits are never `undefined` ([`03686ed5a`](https://github.com/rabbitmq/rabbitmq-server/commit/03686ed5a1bc6354fb0c6388f69a0434a08565b7))
* rabbit_ssl: Fix return value of `get_highest_protocol_version/0` ([`87285fecb`](https://github.com/rabbitmq/rabbitmq-server/commit/87285fecb665d795a759b41692e17ab08f1f4cd3))
* rabbit_quorum_queue: Fix type spec ([`4d3846a5d`](https://github.com/rabbitmq/rabbitmq-server/commit/4d3846a5da62e1b06aa15b63a248aa4f8eafdf6a))
* rabbit_peer_discovery: Fix type spec of lock/0 ([`6546b6feb`](https://github.com/rabbitmq/rabbitmq-server/commit/6546b6feba7180a68e9119c01707a8c8231db42c))
* rabbit_feature_flags: Fix type specs ([`65a2d83ae`](https://github.com/rabbitmq/rabbitmq-server/commit/65a2d83ae674f13df351ffb22cee153f9103b14b))
* rabbit_definitions: Use maps:update_with/4 directly ([`a3659334f`](https://github.com/rabbitmq/rabbitmq-server/commit/a3659334f8f6ff34ac1ec0b0de288783e76c13c8))
* rabbit_connection_tracking: Disable `race_conditions` check for register_connection/1 ([`ce6c65594`](https://github.com/rabbitmq/rabbitmq-server/commit/ce6c65594271c1c42d57ab155e61e8d223a4ffd5))
* rabbit_auth_backend_internal: Removed never used case clause ([`e84b59a34`](https://github.com/rabbitmq/rabbitmq-server/commit/e84b59a34a4e9ad03da4e3de9e220e217b376239))
* rabbit_amqqueue: Fix spec of list_local_mirrored_classic_without_synchronised_mirrors_for_cli/0 ([`da7e4a869`](https://github.com/rabbitmq/rabbitmq-server/commit/da7e4a8697cee9897489589d47a0dcc7da0d02d6))
* Remove unused old `check_xref` and `quickcheck` scripts ([`ae8ddd94b`](https://github.com/rabbitmq/rabbitmq-server/commit/ae8ddd94baaee70a24b2ec09da58dd20cdc74446))
* rabbitmq-env: Fix indentation ([`3f77d1693`](https://github.com/rabbitmq/rabbitmq-server/commit/3f77d16931ec6835ecd0ec5a2769ed4f6a076466))
* Ensure powershell.exe runs without profile ([`03fa6c7cd`](https://github.com/rabbitmq/rabbitmq-server/commit/03fa6c7cd0477fc34736621ba19aa14c5b64d86b))
* scripts/rabbitmq-env.bat: Replace `where.exe` by a PowerShell command ([`b9111ae80`](https://github.com/rabbitmq/rabbitmq-server/commit/b9111ae802b871d2addde1520f1acc7a04733038))
* Log if definitions are imported sequentially vs concurrently ([`533f812ca`](https://github.com/rabbitmq/rabbitmq-server/commit/533f812ca7c7840a1be48839f82c5bea8a0ea3a5))
* Express connection count assertion more generally ([`afd1b6a56`](https://github.com/rabbitmq/rabbitmq-server/commit/afd1b6a5667ad664eb8b9a7438cae897261736f9))
* dynamic_ha_SUITE: decrement the number of attempts left ([`5bfeac4cc`](https://github.com/rabbitmq/rabbitmq-server/commit/5bfeac4cc1bdad9d3c4920f90376bc96a9150239))
* Only run dynamic_ha CT suite ([`51a04549b`](https://github.com/rabbitmq/rabbitmq-server/commit/51a04549b88f4a1fa61eec6e0f5f5dff260a0122))
* Refactor to include retries ([`74c96f33f`](https://github.com/rabbitmq/rabbitmq-server/commit/74c96f33f24568bcb2ec2b12f9306e07d5a33390))
* Revert "Remove publisher_confirms & confirm_nack from mirrored_queue tests" ([`65aff3837`](https://github.com/rabbitmq/rabbitmq-server/commit/65aff38373b7de282799feccf64e79ed7896a7da))
* Revert "Remove rejects_survive test flake" ([`1d17300f7`](https://github.com/rabbitmq/rabbitmq-server/commit/1d17300f7bd548db115fc40416b021e7adb513d1))
* Revert "Remove tests from ct-simple_ha that fail frequently" ([`1687dc346`](https://github.com/rabbitmq/rabbitmq-server/commit/1687dc346441d4c81e879efb3fbbd32446c70323))
* Revert "Remove variable_queue_fold test flake" ([`ded0b82c4`](https://github.com/rabbitmq/rabbitmq-server/commit/ded0b82c4b5f2632517b8ed2d2361a8710a24ae3))
* Revert "Remove calculate_client_local test flake" ([`590223569`](https://github.com/rabbitmq/rabbitmq-server/commit/590223569af18a87a477f3ae6e1e096837fb9c9f))
* Revert "Remove mixed_dead_alive_queues_reject test flake" ([`c2b960631`](https://github.com/rabbitmq/rabbitmq-server/commit/c2b960631bad744b80c5622a36f03e9e60e23d48))
* Revert "Remove member_death test flake" ([`b13d87d81`](https://github.com/rabbitmq/rabbitmq-server/commit/b13d87d813dfe314faeeb1ed63ac93353e39fcb4))
* Compile from scratch ([`2daf44877`](https://github.com/rabbitmq/rabbitmq-server/commit/2daf4487779bfab9e8e26f92b7c590b3b88e0e6b))
* Move worker_pool_SUITE to rabbitmq-common ([`be4da06e8`](https://github.com/rabbitmq/rabbitmq-server/commit/be4da06e83cb4b8f9988f2ab3c00ccbc2433fe60))
* Fail vhost startup if index workers are queued unsuccessfully ([`92c2851a4`](https://github.com/rabbitmq/rabbitmq-server/commit/92c2851a41acbe15ddeea25b32c456e921b170af))
* Improve worker_pool worker utilization ([`71271952a`](https://github.com/rabbitmq/rabbitmq-server/commit/71271952a4fdb1a737ac9816cc131ecd99f895a3))
* Reduce memory usage during startup ([`78a09cada`](https://github.com/rabbitmq/rabbitmq-server/commit/78a09cada113e4661db4e39d31a64b915a568500))
* More logging around peer discovery backend initialisation ([`efdb385ae`](https://github.com/rabbitmq/rabbitmq-server/commit/efdb385ae72b4df5fd503c0ebfdbcbc85b0a5738))
* rabbit_fifo: set timer when publish rejected ([`c63a4c9fc`](https://github.com/rabbitmq/rabbitmq-server/commit/c63a4c9fcafb65c3ae8ff4c56e10c6d8f1981fe1))
* Log full GC sweep as debug, not info ([`479053ed6`](https://github.com/rabbitmq/rabbitmq-server/commit/479053ed6bf4ff8ef43c54b820bdbce49f25c126))
* rabbit_fifo: force gc when queue is empty ([`72c76ba6e`](https://github.com/rabbitmq/rabbitmq-server/commit/72c76ba6e17340c8d7e59a73493faf40edef9c56))
* Attempt to make unit_log_managment_SUITE less flaky ([`d34ed069d`](https://github.com/rabbitmq/rabbitmq-server/commit/d34ed069d6b1648827835b930e86ece3bb524220))
* upgrade_preparation_SUITE: Skip test if quorum queues are unsupported ([`2b3271b81`](https://github.com/rabbitmq/rabbitmq-server/commit/2b3271b81a339465ef28af66b7815fc6314dfce3))
* Merge pull request #2340 from rabbitmq/mk-missing-license-headers ([`39ff9645b`](https://github.com/rabbitmq/rabbitmq-server/commit/39ff9645b0874ebcb3e045e7c84055ae8a25d660))
* rabbit_config: Deprecate schema_dir/0 ([`e64321c63`](https://github.com/rabbitmq/rabbitmq-server/commit/e64321c63face9832f29024ca50eeb0120a33597))
* rabbit_prelaunch_conf: Always handle config. files with Cuttlefish ([`8a72a8d0a`](https://github.com/rabbitmq/rabbitmq-server/commit/8a72a8d0a9d64258e760ed017868fc7a226eda9d))
* Update rabbitmq-components.mk ([`2cc4e5a4e`](https://github.com/rabbitmq/rabbitmq-server/commit/2cc4e5a4e879b9a45c07460930cd03afcda5c1e1))
* rabbit: Use `rabbit_env` to get motd filename ([`df2546135`](https://github.com/rabbitmq/rabbitmq-server/commit/df2546135665b74b52b9fda5f719ea1aada74ff7))
* rabbit: Include base product name & version in "Starting" logged message ([`5fefd5daa`](https://github.com/rabbitmq/rabbitmq-server/commit/5fefd5daa7afa54dac4920560fbd88f25b6b21dd))
* rabbit: Report base and overridden product info separately ([`081bfd207`](https://github.com/rabbitmq/rabbitmq-server/commit/081bfd207d8952318d349a69cb70c2d859a5fdb9))
* rabbit: Export product info in `status()` ([`cd891fd80`](https://github.com/rabbitmq/rabbitmq-server/commit/cd891fd8042a4adf0b9ee3b825c86780deb8cba4))
* Merge pull request #2334 from rabbitmq/change-quorum-defaults ([`fb4534062`](https://github.com/rabbitmq/rabbitmq-server/commit/fb45340625d6deda72457fce297a60a3944e5353))
* Revert "Merge pull request #2325 from rabbitmq/revert-rabbitmq-server-2308-dead_queue_rejects" ([`fdc0f47af`](https://github.com/rabbitmq/rabbitmq-server/commit/fdc0f47afcca1fab9f5e3180bbcfcf8aaa787888))
* Merge pull request #2332 from rabbitmq/lrb-handle-closed-from-port_please ([`afcca4ef1`](https://github.com/rabbitmq/rabbitmq-server/commit/afcca4ef14ab657fbd4e00021f65f127d5f8a781))
* Merge pull request #2330 from rabbitmq/qq-delivery-limit-bug ([`8d9359ee5`](https://github.com/rabbitmq/rabbitmq-server/commit/8d9359ee503ea877fa5084252a97eb837474037f))
* Merge pull request #2325 from rabbitmq/revert-rabbitmq-server-2308-dead_queue_rejects ([`9b80b9c1c`](https://github.com/rabbitmq/rabbitmq-server/commit/9b80b9c1ccc22eeaa8842c1ac89f931a45676b1e))
* rabbit_runtime_parameters:set_globa/3: add debug logging ([`7de0c37f9`](https://github.com/rabbitmq/rabbitmq-server/commit/7de0c37f923f811cd59dd4f5eb60d673b96dec6a))
* Merge pull request #2323 from rabbitmq/rabbitmq-server-2322 ([`d1adcf570`](https://github.com/rabbitmq/rabbitmq-server/commit/d1adcf5704ff57c570391d9cd982f7fc19ce241a))
* Merge pull request #2320 from rabbitmq/rabbitmq-cli-408 ([`1213dc8e5`](https://github.com/rabbitmq/rabbitmq-server/commit/1213dc8e5859e9d35c0d0dcd3d5d94a293aee8a2))
* unit_log_management_SUITE: Simplify code of `log_file_fails_to_initialise_during_startup` ([`94516281c`](https://github.com/rabbitmq/rabbitmq-server/commit/94516281c977de74d1d78675a7fc312d03797094))
* Rename one more test suite ([`4d142f593`](https://github.com/rabbitmq/rabbitmq-server/commit/4d142f593dcf15de9257d1e7388cf5a6481b7e04))
* Bump test timeouts ([`aac95a2e1`](https://github.com/rabbitmq/rabbitmq-server/commit/aac95a2e191686805cd497656d021d1ff2562b76))
* rabbit_fifo: change release cursor calculation ([`f03bd91dd`](https://github.com/rabbitmq/rabbitmq-server/commit/f03bd91ddc3745fd263f051b59c9046e8cced11d))
* rabbit_fifo_prop: revert config change ([`e32cad7d8`](https://github.com/rabbitmq/rabbitmq-server/commit/e32cad7d8ec893afec4287d8c20e1a51079f903e))
* rabbit_fifo_props: add tests that tests config changes ([`0f0bd35fa`](https://github.com/rabbitmq/rabbitmq-server/commit/0f0bd35fa73356cd480bd3694b5422ee48240c4d))
* rabbit_fifo_SUITE mock log better ([`54dab4090`](https://github.com/rabbitmq/rabbitmq-server/commit/54dab4090eec17afe531b3363352db2cf5077b31))
* dynamic_ha_SUITE: Ensure conditions for `rebalance_exactly` are met ([`261c2742d`](https://github.com/rabbitmq/rabbitmq-server/commit/261c2742d17ff8bc377c7479a2855641944a0dd5))
* *_SUITE: Use the new API for inet_tcp_proxy_dist ([`bea5681c5`](https://github.com/rabbitmq/rabbitmq-server/commit/bea5681c530948849224fbbd06510c549ded31ac))
* *_SUITE: Don't setup dist module when not needed ([`058afd8b5`](https://github.com/rabbitmq/rabbitmq-server/commit/058afd8b541b2c65cd8727f96ec99ca57bf4c566))
* feature_flags_SUITE: Work around CLI/rabbitmq-server circular dependency ([`13c2fa827`](https://github.com/rabbitmq/rabbitmq-server/commit/13c2fa827a9beddcaa49eb2a8444931dbe453a27))
* rabbit_feature_flags: Improve timeout computation in `mark_as_enabled_remotely()` ([`b91cf8318`](https://github.com/rabbitmq/rabbitmq-server/commit/b91cf83185f10cf0c0ee0ddf53199c71f872e0f7))
* rabbit_feature_flags: Add a FIXME to try_to_write_enabled_feature_flags_list() ([`4eba8024c`](https://github.com/rabbitmq/rabbitmq-server/commit/4eba8024c286aba0c81de5d3f8a29c73a5ae6a08))
* rabbit_feature_flags: Restart registry regen if it changed meanwhile ([`f891f01e2`](https://github.com/rabbitmq/rabbitmq-server/commit/f891f01e2fcd8748839d889df2cae1f845e3d5ac))
* rabbit_feature_flags: Fix concurrent registry module reload ([`be2924959`](https://github.com/rabbitmq/rabbitmq-server/commit/be2924959403be8f400f2f70ddd0f45b4f9ac6f0))
* rabbit_feature_flags: Log more details during registry reloading ([`283fe6089`](https://github.com/rabbitmq/rabbitmq-server/commit/283fe6089b029bfb714c0172e97856ab99625740))
* feature_flags_SUITE: Fix Lager configuration ([`3d4dec3ce`](https://github.com/rabbitmq/rabbitmq-server/commit/3d4dec3cee0ab113f7043f78ba08c4f32dec5a17))
* feature_flags_SUITE: New testcase to test concurrent registry loading ([`e10fd1c73`](https://github.com/rabbitmq/rabbitmq-server/commit/e10fd1c73d73beebfc16182821bb3fee56c1f69f))
* rabbit_feature_flags: Translate a comment to English ([`6d5db0d4b`](https://github.com/rabbitmq/rabbitmq-server/commit/6d5db0d4be3d00cc3f5a99b4d403d81cb14bdd7d))
* rabbit_feature_flags: Don't re-initiliaze registry if no feature flags ([`6b64c6ef6`](https://github.com/rabbitmq/rabbitmq-server/commit/6b64c6ef6c68e288bd94311bfdb068deb155ce49))
* Merge pull request #2316 from rabbitmq/lrb-fixup-schema-sync ([`f902f5159`](https://github.com/rabbitmq/rabbitmq-server/commit/f902f5159fc6add77912d70ccc8dc78d2a549be7))
* Remove a couple of highly timing-sensitive tests ([`f60f834c9`](https://github.com/rabbitmq/rabbitmq-server/commit/f60f834c9445e048cef2d888b113ed6c75082a6e))
* dynamic_ha_SUITE: make some tests less timing-dependent ([`221b6727d`](https://github.com/rabbitmq/rabbitmq-server/commit/221b6727d109303393ac9ad87932f4698d971c54))
* Simplify a flaky test that overlaps with other tests and suites ([`96b159089`](https://github.com/rabbitmq/rabbitmq-server/commit/96b159089fe123c4eb1806b070a25de9870332a1))
* Update rabbitmq-components.mk ([`5c353ba34`](https://github.com/rabbitmq/rabbitmq-server/commit/5c353ba34fb2a5d1bddb0f99b3a0bedf5cc44da3))
* Merge pull request #2308 from rabbitmq/remove-flaky-tests ([`a674dc74a`](https://github.com/rabbitmq/rabbitmq-server/commit/a674dc74a5d9b01552c4f8b9344dcc9c4fba3775))
* Merge pull request #2311 from rabbitmq/rabbitmq-cli-389-docs ([`26f069f20`](https://github.com/rabbitmq/rabbitmq-server/commit/26f069f209fb92e2a1cf6ecaaab6ac1c2ac846d0))
* Attempt to correct a test ([`9f00f6460`](https://github.com/rabbitmq/rabbitmq-server/commit/9f00f6460063f19073c98d457bcf9157c6e7aefb))
* Merge pull request #2310 from rabbitmq/t-list-queues-online-and-offline ([`6a59c8ece`](https://github.com/rabbitmq/rabbitmq-server/commit/6a59c8ece11253a20cdba7292f14b8446c48d24d))
* Remove all ct-partition test flakes ([`e1e13c5e1`](https://github.com/rabbitmq/rabbitmq-server/commit/e1e13c5e11acd7506c1c31245e48f4a5b773c0cf))
* Merge pull request #2305 from rabbitmq/test-rabbit-fifo-int ([`f4ffcc04a`](https://github.com/rabbitmq/rabbitmq-server/commit/f4ffcc04ae9270618b11a3535906d751fd70cd8c))
* Merge pull request #2306 from rabbitmq/test-unit-connection-tracking ([`e0b555bde`](https://github.com/rabbitmq/rabbitmq-server/commit/e0b555bde17dc03e822cc6b48045dd65ebb4826a))
* Remove a few integration tests that rely on sigkill ([`8acde5988`](https://github.com/rabbitmq/rabbitmq-server/commit/8acde59887c2a29497e502afc8564480462ce878))
* Merge pull request #2303 from rabbitmq/handle-deadlocks-in-peer_discovery_classic_config_SUITE ([`8869377ab`](https://github.com/rabbitmq/rabbitmq-server/commit/8869377ab18545cb2013962865a36caafacbbeb2))
* Merge pull request #2301 from rabbitmq/lrb-fix-flaky-peer_discovery_classic_config-test ([`36cbcb49a`](https://github.com/rabbitmq/rabbitmq-server/commit/36cbcb49addc155ae0103a9e99937693f69ddf2d))
* clustering_management_SUITE: No need to stop node after start_app failure ([`fd9c681ed`](https://github.com/rabbitmq/rabbitmq-server/commit/fd9c681ed263b35b97f4736fb9fa890295d1781e))
* Reduce randomized startup delay range for this test ([`56d052c76`](https://github.com/rabbitmq/rabbitmq-server/commit/56d052c760d8fbcc390291f5d455def48c43891d))
* Wait for up to 90s in this test ([`be242fe70`](https://github.com/rabbitmq/rabbitmq-server/commit/be242fe7011cce41a37564f19ce9698dbaee3bc9))
* Await cluster formation for 40s ([`1d25855a2`](https://github.com/rabbitmq/rabbitmq-server/commit/1d25855a24dc4585684b3cfcd668cdcaeb0e4023))
* More debug logging around peer discovery locking ([`74b9b88c2`](https://github.com/rabbitmq/rabbitmq-server/commit/74b9b88c204ebeca5adad86fe0071f735650954b))
* Rename one more test suite ([`352e76985`](https://github.com/rabbitmq/rabbitmq-server/commit/352e769852257f54f06578aa836059418700443c))
* Rename one more test suite ([`2ea8c6825`](https://github.com/rabbitmq/rabbitmq-server/commit/2ea8c68251372fb66104c1f9fcf89adcc1babaf9))
* peer_discovery_classic_config_SUITE: re-evaluate cluster formation condition for up to N seconds ([`b7c7b5f48`](https://github.com/rabbitmq/rabbitmq-server/commit/b7c7b5f48d9f51fb5b10e1ecdd58e1df773dfb1b))
* Rename a test suite ([`75e34d4ea`](https://github.com/rabbitmq/rabbitmq-server/commit/75e34d4eae92685c832e8c892fba3cb509d0b47f))
* Merge pull request #2293 from rabbitmq/fix-rabbit-channel-record ([`97a355863`](https://github.com/rabbitmq/rabbitmq-server/commit/97a35586376ba424cf51b0c74027a9f2b3eda128))
* unit_log_management_SUITE: handle erofs returned on macOS ([`d6e141945`](https://github.com/rabbitmq/rabbitmq-server/commit/d6e141945ca094e5e5eeb99bcb7941eb0990ce8f))
* Merge pull request #2292 from rabbitmq/rabbit_fifo_int_tweaks ([`e34772bbd`](https://github.com/rabbitmq/rabbitmq-server/commit/e34772bbd2c199791ea36a860c17baf4bca206c7))
* Remove a test suite split artifact ([`f9c2755d1`](https://github.com/rabbitmq/rabbitmq-server/commit/f9c2755d1b268b0bcbfa205338b347413206ffa8))
* Finish splitting unit_*_SUITE suites ([`0f804a5ea`](https://github.com/rabbitmq/rabbitmq-server/commit/0f804a5eadb36e7dc0201d6c2ae083cc3c804176))
* Rename a suite to group better together with unit_access_control ([`f4c395077`](https://github.com/rabbitmq/rabbitmq-server/commit/f4c3950776016c6925ef93c5dc485ba862d9a164))
* Continue splitting unit_*_SUITE suites ([`5de5768ab`](https://github.com/rabbitmq/rabbitmq-server/commit/5de5768abe35a567a9d113729035cc798cd1beb3))
* Extract several more focused test suites ([`566269632`](https://github.com/rabbitmq/rabbitmq-server/commit/566269632dc9c6d0eda34196559f55d51ac6d308))
* unit_SUITE: extract tests for memory monitor and pg_local ([`c82e9895a`](https://github.com/rabbitmq/rabbitmq-server/commit/c82e9895ad315e379ea5d35d3a8ba87b46e80eae))
* Move VM memory monitor unit tests into their own suite ([`3b34ac3fc`](https://github.com/rabbitmq/rabbitmq-server/commit/3b34ac3fce9e8aa865aa3b5f287c4cd05b59bec3))
* Split the rest of unit_inbroker_non_parallel_SUITE ([`71a2bb3d2`](https://github.com/rabbitmq/rabbitmq-server/commit/71a2bb3d22cc742d19d678afd5ba3a82053e0cec))
* Move app management unit tests into their own suite ([`92a46667f`](https://github.com/rabbitmq/rabbitmq-server/commit/92a46667f5cea1089e364abbce6a6ee5b1f04939))
* Move disk space monitor tests into their own suite ([`364e2372d`](https://github.com/rabbitmq/rabbitmq-server/commit/364e2372d4921b5c2709c88786254518c2edcf3f))
* Move file handle cache tests into their own suite ([`290d7a027`](https://github.com/rabbitmq/rabbitmq-server/commit/290d7a027634dca85bf7f94de05f72e38a989a66))
* Move log management tests into their own suite ([`b921da7ac`](https://github.com/rabbitmq/rabbitmq-server/commit/b921da7ac20fcc6372e3d83689aba5b532de33c4))
* feature_flags_SUITE: Make sure `rabbit` is not recompiled ([`4a47df47d`](https://github.com/rabbitmq/rabbitmq-server/commit/4a47df47d640bebad0f843b842c8453ffd2a3b6e))
* rabbit_feature_flags: Lookup feature flags in RabbitMQ-related applications only ([`8768fe700`](https://github.com/rabbitmq/rabbitmq-server/commit/8768fe700fb080eee48254eb4142f8397cea5f96))
* product_info_SUITE: Try to grep several times ([`c5262b2ff`](https://github.com/rabbitmq/rabbitmq-server/commit/c5262b2ffbc6961f8a0eab978a7d1c7b52e6dcd3))
* feature_flags_SUITE: Adapt `registry` test ([`f6156f8cd`](https://github.com/rabbitmq/rabbitmq-server/commit/f6156f8cdbb9383ae1bd3254b24ee26dc383b449))
* rabbit_feature_flags: Wait for old registry to be purged ([`c051f4cae`](https://github.com/rabbitmq/rabbitmq-server/commit/c051f4caef9959fbe6ced79dbc45de1bbb86ccd8))
* rabbit_feature_flags: Add an API for testsuites to add their own feature flags ([`c0c1816f3`](https://github.com/rabbitmq/rabbitmq-server/commit/c0c1816f381a301ae556ad78928d6e0e8e18c2dd))
* rabbit_mnesia: Do not include `rabbit.hrl` ([`6c6a01c95`](https://github.com/rabbitmq/rabbitmq-server/commit/6c6a01c95d7d7f01f2da110094ff1ce6d854dd09))
* rabbit_mnesia: Be more flexible in is_virgin_node() ([`858c94726`](https://github.com/rabbitmq/rabbitmq-server/commit/858c94726e91acdf306aa44074b796d1205624ae))
* rabbit_feature_flags: Use new `feature_flags` log category ([`c2d1b63b1`](https://github.com/rabbitmq/rabbitmq-server/commit/c2d1b63b1069859e6157947b5d95e3a4e93fa1df))
* unit_log_config_SUITE: Adapt after fixes to rabbit_lager ([`daad4561b`](https://github.com/rabbitmq/rabbitmq-server/commit/daad4561b0a3d4b2f6e3d2644204c1cad3f6f69e))
* unit_log_config_SUITE: Take new `feature_flags` category into account ([`1aa650af6`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa650af626cdab3c73f1630ddafd6b7a5b0b866))
* unit_inbroker_non_parallel_SUITE: Skip log file test if dir writable ([`b2d75d84e`](https://github.com/rabbitmq/rabbitmq-server/commit/b2d75d84ef97930e79ad4d985ad6eff223e35767))
* Revert "unit_SUITE: Fix test plugin's dependencies" ([`a1587257f`](https://github.com/rabbitmq/rabbitmq-server/commit/a1587257fef50dd4feecd5ec3df680667c562914))
* rabbitmq_prelaunch: Skip signal handler on Windows ([`e4ec8ff9f`](https://github.com/rabbitmq/rabbitmq-server/commit/e4ec8ff9fd2fbf93375f448589278fcebf0344bb))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`9c97da168`](https://github.com/rabbitmq/rabbitmq-server/commit/9c97da1680d8b3e8ba992af023842bc45c1a8837))
* rabbit_prelaunch_sighandler: Comment out code which is unused ([`6c12ac369`](https://github.com/rabbitmq/rabbitmq-server/commit/6c12ac36982ee21f1924f76ecccc7b6385387953))
* rabbit: Do not load configuration twice ([`8e2f93713`](https://github.com/rabbitmq/rabbitmq-server/commit/8e2f937136da0355c0aa2b80851d307b98a70a03))
* rabbit_prelaunch_conf: Load additional Cuttlefish configuration files ([`d75ae242c`](https://github.com/rabbitmq/rabbitmq-server/commit/d75ae242cc181ff070be6bf6bcc2a349e9a6f602))
* rabbit_prelaunch_conf: Remove out-of-date comment ([`893e2b0ce`](https://github.com/rabbitmq/rabbitmq-server/commit/893e2b0ce697bb08872a74560a0046ac15fc942a))
* Only handle SIGHUP and SIGTSTP ([`78e417f45`](https://github.com/rabbitmq/rabbitmq-server/commit/78e417f45ba55d8a57d8ec65af40f6db1c8ff32e))
* rabbitmq_prelaunch: Fix all warnings reported by Dialyzer ([`c30d81656`](https://github.com/rabbitmq/rabbitmq-server/commit/c30d81656dc4b985a320baa267fd17761448761b))
* rabbit_prelaunch_early_logging: Setup all categories early ([`69685fb4f`](https://github.com/rabbitmq/rabbitmq-server/commit/69685fb4f5838da8fd3a7121f39e370144f12c60))
* Fix setting log level to debug ([`2e328af61`](https://github.com/rabbitmq/rabbitmq-server/commit/2e328af611e417f3878cd944bf7fa196c6fd07ad))
* Convert systemd notification to prelaunch steps ([`bc5824e9b`](https://github.com/rabbitmq/rabbitmq-server/commit/bc5824e9bdcc9d1110a8f6eec4eeb42b511d18a5))
* rabbit: Change boot state to `stopping` in prep_stop/1 ([`725182cba`](https://github.com/rabbitmq/rabbitmq-server/commit/725182cba986c2dbc2e3aa27475715ce0782c6eb))
* rabbit: Merge start_apps/2 and start_loaded_apps/2 ([`194586dea`](https://github.com/rabbitmq/rabbitmq-server/commit/194586deae70ce8201274f14946e74f9293d5ccf))
* rabbit_lager: Fix log level being set from the configuration file ([`5062c0211`](https://github.com/rabbitmq/rabbitmq-server/commit/5062c0211d768c230f41dd9a517208644106417d))
* rabbit_lager: Only use "\r\n" with the console backend ([`e3746f560`](https://github.com/rabbitmq/rabbitmq-server/commit/e3746f5606418bf3c174c2e124a968ce2eb9f142))
* rabbit: Fix plugins' run_boot_steps() vs. start order ([`f36a6c9d0`](https://github.com/rabbitmq/rabbitmq-server/commit/f36a6c9d0e213fc54d9b129b712a974174352551))
* rabbit: Change start_apps/2 to call application:ensure_all_started/2 ([`6439c4c75`](https://github.com/rabbitmq/rabbitmq-server/commit/6439c4c7552084a1a9d7994c160b7bd0068625c7))
* rabbit_mnesia_rename: Use the new rabbit_nodes_common:name_type() function ([`5b42f9cd5`](https://github.com/rabbitmq/rabbitmq-server/commit/5b42f9cd5049e372927175e6f9ee998051150699))
* Move all RabbitMQ-specific environment variables to `rabbit_env` ([`96a4edaa7`](https://github.com/rabbitmq/rabbitmq-server/commit/96a4edaa73cc21f5f1fcd21815f54bdc2258f72b))
* rabbitmq_prelaunch: Run rabbit_prelaunch_conf:setup/1 earlier ([`484f49283`](https://github.com/rabbitmq/rabbitmq-server/commit/484f492834358429cb8b972e4cd6ba3083306e47))
* rabbitmq_prelaunch: Fix xref errors ([`29c435e33`](https://github.com/rabbitmq/rabbitmq-server/commit/29c435e3372fa59a03c1425f82df4b0b9b7401a4))
* unit_inbroker_parallel_SUITE: Fix use of `?config()` ([`45017f1d5`](https://github.com/rabbitmq/rabbitmq-server/commit/45017f1d5398d5175c29833cfa8d720fa482f10a))
* rabbit: Notify systemd after marking RabbitMQ as ready ([`842cca3d7`](https://github.com/rabbitmq/rabbitmq-server/commit/842cca3d77a2c9c232df8ccf2bd675a1d4004fdd))
* clustering_management_SUITE: Adapt behavior to pre-prelaunch nodes ([`e98e3f20c`](https://github.com/rabbitmq/rabbitmq-server/commit/e98e3f20c7793984215a085cfe29dee720baf78f))
* rabbit_lager: Use log levels from prelaunch context ([`0432727f1`](https://github.com/rabbitmq/rabbitmq-server/commit/0432727f1d316072389e37883686bab35ba4a0d0))
* Move most of shell scripts to Erlang code ([`d3bd7d769`](https://github.com/rabbitmq/rabbitmq-server/commit/d3bd7d769be5bc50d029af4832c8b0121bd6b5bf))
* Make the list of discovered nodes unique before using it ([`a83d700c0`](https://github.com/rabbitmq/rabbitmq-server/commit/a83d700c0a65a3896cab07184d14ac1089ea388d))
* Make sure peer discovery module is loaded before initialisation ([`7ef5eef85`](https://github.com/rabbitmq/rabbitmq-server/commit/7ef5eef850a78274632b73a79365a059effcd4e4))
* Make default peer discovery retry settings consistent ([`66204ef50`](https://github.com/rabbitmq/rabbitmq-server/commit/66204ef508396c9216d2bbc87fe99df1ed37633c))
* Retry on [some] peer discovery failures ([`30e0b84bd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e0b84bd5d9c9059fefdbb38b1dd07cf1f646bf))
* Classic config peer discovery: conditionally support registration ([`0d93ebcec`](https://github.com/rabbitmq/rabbitmq-server/commit/0d93ebceccd040e79e5b1a5be5bc2c2fbb001a58))
* rabbit_nodes: introduce make/2 for convenience ([`c1f107b00`](https://github.com/rabbitmq/rabbitmq-server/commit/c1f107b00e8c396ba6b2c21559c4373f96ed66b0))
* Integration tess for classic config peer discovery backend ([`d430525a9`](https://github.com/rabbitmq/rabbitmq-server/commit/d430525a9320df3c76b15cf0d4f1c646bcd38d19))
* Log it when schema tables were successfully synced ([`a5378aa8d`](https://github.com/rabbitmq/rabbitmq-server/commit/a5378aa8dcea5b1879af206b07dcc493fa9e17aa))
* Compiles from scratch ([`c6d2e98a1`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d2e98a195013df72d288580d7ca800f16529c3))
* Add a test case that imports definitions on boot ([`e94292c68`](https://github.com/rabbitmq/rabbitmq-server/commit/e94292c68f298a6e9fbc7ca88ad2864374c6f21a))
* Make sure definition import work pool is started before actual import boot step ([`bdf4e1602`](https://github.com/rabbitmq/rabbitmq-server/commit/bdf4e16029e22c2ccbe586a26d70a5a5037b4095))
* Merge pull request #2248 from rabbitmq/mk-concurrent-definition-import ([`72154747b`](https://github.com/rabbitmq/rabbitmq-server/commit/72154747bc078eb89854dffbbf208f97ac857c51))
* Do not export definitions of built-in exchanges ([`367a4c731`](https://github.com/rabbitmq/rabbitmq-server/commit/367a4c73148a6812078fcfd7a545be6ea34817ed))
* fix crashing queues starting up while other node is not fully running ([`364ced0e8`](https://github.com/rabbitmq/rabbitmq-server/commit/364ced0e8160ef7f2401cf8658bcd4478374eb66))
* dynamic_ha_SUITE: Increase the chance of concurrent rebalances ([`3b1bf444e`](https://github.com/rabbitmq/rabbitmq-server/commit/3b1bf444eb306202b2fbbfca2cd625e496bb0892))
* Update erlang.mk ([`b1711b732`](https://github.com/rabbitmq/rabbitmq-server/commit/b1711b732e109433e8446211f3f0bf880a55922f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6652734`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/66527345e2bc7c76465153634575ffb7aebabf35))
* Update rabbitmq-components.mk ([`db4aaee`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/db4aaee072079f9010a0e619903eaff695fed026))
* Update rabbitmq-components.mk ([`9d23768`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9d23768bc465d393429b36b3842f3e3ea6dc02b6))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`35d5ffc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/35d5ffc57f666bf557fa10869af48537b24757aa))
* Revert "Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader" ([`0daca1f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0daca1fd077b748c92c4a4b9cc035cd0de70859b))
* Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader ([`2fecb54`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2fecb54f040c9fa065841bc7e593ad9be5cf73cd))
* Merge pull request #48 from bougueil/sasl_outcome_failure_codes ([`91fa24b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/91fa24bc3718054482baa4efa7e9b5aecd305ec1))
* Update rabbitmq-components.mk ([`4d108d0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4d108d0dfc6b102552c0cd62eaa32c3fc7e60cfc))
* Merge pull request #47 from rabbitmq/rabbitmq-amqp1.0-client-45-2 ([`4340e0d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4340e0d939f7e4096bb1134e930c86d325821295))
* Merge pull request #46 from rabbitmq/rabbitmq-amqp1.0-client-45 ([`8db0ed6`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8db0ed6aa007ac5c968b73ddbb1c49f1f08cbc17))
* Update rabbitmq-components.mk ([`6e5189e`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6e5189e4bdf0030cefaec7dd10dbe3c6e01e044c))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6e72c9b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6e72c9bb1a09d6ee53389d64bda18e1b7da454bf))
* rabbit_amqp1_0_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`92460dc`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/92460dcee39d4d53fe5762c52bfe405808c52ea5))
* Update rabbitmq-components.mk ([`2cdc8db`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2cdc8dbaf90059df6960de77c88928cb10f725c5))
* Improve handling of errors related to unsiffient permissions ([`92d6534`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/92d653433d4e4e39850140e55d5afde1701669f5))
* Log selected virtual host ([`ef8badd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ef8baddb1d1f62e2b5e3d8718214d0f9c037aae4))
* Update rabbitmq-components.mk ([`576f052`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/576f0522a1e2be993bc069780ebb092d5a577709))
* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`a1cb022`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a1cb022f8c2d59fea27e1277237bdf24e6b4962a))
* Merge pull request #30 from skbenraven/patch-1 ([`9fb2c82`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9fb2c82014acba3c67c19655fd5985181a5d3601))
* Update rabbitmq-components.mk ([`6517ec9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/6517ec9c827c600cd7fcaed568dfb89cd707b1f5))
* Typo fix ([`a2c9bba`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a2c9bba09c0146383d4d710850d5a18774f789ac))
* Update rabbitmq-components.mk ([`bccc2d4`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/bccc2d4bd0e6d0be6c98ccb2b96e750b31430f76))
* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`e1aa25f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e1aa25fdc4ac651f0161cc872c973f74f3ff9493))
* Update rabbitmq-components.mk ([`4941714`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/49417148421b12685c05275baf477956c2eec797))
* Update rabbitmq-components.mk ([`2f7fe1b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/2f7fe1b15b90b34752105cba1428dca3fd639d60))
* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`9ae97b8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9ae97b8542fc7b42d0eb139215ea07f162501700))
* Update rabbitmq-components.mk ([`9285af8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9285af8e824058bd3ab81d96eae775083a696c4c))
* Update rabbitmq-components.mk ([`02998b6`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/02998b6717ed594e1816195ae1179706216f6889))
* Travis CI: Update config from rabbitmq-common ([`9e3fb11`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9e3fb1129a2ea9afe4a26f4d222e2c4d617cb320))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`966c8f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/966c8f238cd6d16961d3d76f29b99978d1a63cac))
* example/README.md: Record the source of those LDIF files ([`839df09`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/839df09ccf44516099efffb0090259edae44c91c))
* rabbit_ldap_seed: Remove trailing whitespace ([`1153005`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/115300550f8dddc3d2c78d8872a4e5e4d5ec5701))
* Explain ([`db4968e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/db4968edbd2be9cf05a7e895b414d95a624dac74))
* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`aa864da`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/aa864da284b611b253607e0ed0d17de838ceeef2))
* Update rabbitmq-components.mk ([`a12e26b`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/a12e26b33eea2f2225b9c4ec82fe13a34045633d))
* Update README.md ([`b4dbce4`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b4dbce4e541cd060d76d51a70795834c28b404d4))
* Update README.md ([`ac32ddd`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/ac32ddd53545a6d01871398762ff3bbb017c234b))
* Update rabbitmq-components.mk ([`b86b3a7`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b86b3a75eaa513f170eb27d00e21b23c31ce0a5d))
* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c3ab7fc`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c3ab7fc801e922a8f445a63c930f92660cfdc33d))
* Update rabbitmq-components.mk ([`cd33c5c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/cd33c5ce0f680fdaedd1378d6bddce8838e56934))
* Update rabbitmq-components.mk ([`2223b2d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/2223b2dfca8d416d8ce6dbdd37add1c734fcc782))
* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`55a1a3e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/55a1a3e13c6455b0004b3c5c54972d7d75d4d9fb))
* Update rabbitmq-components.mk ([`a44ed4e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a44ed4ebd33bff2f6fc1c4c3f106339ce5bc38b5))
* Update rabbitmq-components.mk ([`eae7477`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/eae7477d5bf0c37dd9fc3d7f6d536c54675ed0a0))
* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6bae2e2`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/6bae2e21622fb0f9c726e42d1b167171f969aecf))
* Update rabbitmq-components.mk ([`d58ccd2`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d58ccd254a3f2d02361e58ab844e6bc055dd6c3a))
* Update rabbitmq-components.mk ([`878d9f6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/878d9f6e486d87bd30dfea1d452ae1ee96a195aa))
* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c8992de`](https://github.com/rabbitmq/rabbitmq-federation/commit/c8992de866e5826fa384f81a201a01a8b5d18b6c))
* Update copyright (year 2020) ([`cac4459`](https://github.com/rabbitmq/rabbitmq-federation/commit/cac4459c3f5743ac90e7b75350819ae398520a36))
* Update rabbitmq-components.mk ([`a55c955`](https://github.com/rabbitmq/rabbitmq-federation/commit/a55c955a88a6f44c18b55b048458046109cc2ea5))
* Update rabbitmq-components.mk ([`0a4fef3`](https://github.com/rabbitmq/rabbitmq-federation/commit/0a4fef3e1a32474965d450cdb59458a8cbbff25a))
* Merge pull request #106 from rabbitmq/rabbitmq-federation-105 ([`b41833a`](https://github.com/rabbitmq/rabbitmq-federation/commit/b41833a65c9defb84114a1e2687a07309fc7d20b))
* README.md: Add Travis CI badge ([`ce0094a`](https://github.com/rabbitmq/rabbitmq-federation/commit/ce0094a8a6e4acbb3da7b143258f99d9ebac7d90))
* exchange_SUITE: Remove the `binding_recovery` testcase ([`72a9fef`](https://github.com/rabbitmq/rabbitmq-federation/commit/72a9feffb3e0041ee4173f65fb9cdf9b9ec5367e))
* queue_SUITE: Wait for federation in `dynamic_plugin_stop_start` ([`fa30877`](https://github.com/rabbitmq/rabbitmq-federation/commit/fa308778cafa2bb2c751da4c3c1b9e5e03d22e75))
* exchange_SUITE: Bump wait in several testcases ([`b73e5bb`](https://github.com/rabbitmq/rabbitmq-federation/commit/b73e5bbaa367262449ca1f908e6a6bda7630c663))
* exchange_SUITE: Add a wait condition in `dynamic_plugin_stop_start` ([`9b2fa43`](https://github.com/rabbitmq/rabbitmq-federation/commit/9b2fa4345411ec833249ae7b6e3f403b48cf5b1f))
* exchange_SUITE: Review all wait conditions ([`18d93f9`](https://github.com/rabbitmq/rabbitmq-federation/commit/18d93f95e2f83e9564182ab4af85f7f3ea92dd07))
* exchange_SUITE: Improve wait condition in `binding_recovery` ([`59af87a`](https://github.com/rabbitmq/rabbitmq-federation/commit/59af87ac738c1bde6a234cd0b99be229b9041956))
* exchange_SUITE: Wait for federation on the correct node ([`1ecca34`](https://github.com/rabbitmq/rabbitmq-federation/commit/1ecca34b196c417fe63fd5008964d00066a34768))
* exchange_SUITE: Bump a few more timeouts ([`80b15b5`](https://github.com/rabbitmq/rabbitmq-federation/commit/80b15b5cf6e680e28b019359d22061f5d1100a86))
* exchange_SUITE: Throw an exception if wait_for_federation() times out ([`94c4b2e`](https://github.com/rabbitmq/rabbitmq-federation/commit/94c4b2e74d255408f04b7604e87fd38cc6f83782))
* Update erlang.mk ([`7dcdb1d`](https://github.com/rabbitmq/rabbitmq-federation/commit/7dcdb1d17f9c7e1ee1f8157d930d85cd046b133f))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`109a47c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/109a47c266a9561392f761e2e60a0acea2520a4a))
* Update rabbitmq-components.mk ([`1e18506`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1e1850682d5e020db6a7f7cff616e09c07984c5b))
* Update rabbitmq-components.mk ([`9cd7309`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9cd7309626655c53db907b94043d803be0045434))
* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`86dcca5`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/86dcca55c7e09abdd8ce50b1cd902c92c9f28559))
* Update rabbitmq-components.mk ([`d963b03`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d963b03e0e05287bbf795c8d035e68a4b9a85cf0))
* Update rabbitmq-components.mk ([`99c2a27`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/99c2a279c2d325fa602346eda76e9ccc95472a58))
* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bba72f1`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bba72f15f5cfa57ff399b53997c4d36755404506))
* Update rabbitmq-components.mk ([`bf06ea0`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bf06ea0bb5d5eccec26deeaf955185240615125b))
* Update rabbitmq-components.mk ([`7983e78`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/7983e7814ad90340995822b7cfed7a82caf2281f))
* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`36472f6`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/36472f6ac3327fa6edd20331bf08d22878cdf5e7))
* Update rabbitmq-components.mk ([`c00379d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/c00379d33801b6a9f6e906d5e3fb665d46c34954))
* Update rabbitmq-components.mk ([`f050894`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f050894f9228c1703776285f7eb2627f765f8ce8))
* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`d7f21c4`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d7f21c4c74e254048828acfcd9c1f015b6d17b78))
* Update rabbitmq-components.mk ([`cdac410`](https://github.com/rabbitmq/rabbitmq-sharding/commit/cdac41029855e8fd0ee0d2982a4910eb094b10ba))
* Update rabbitmq-components.mk ([`1397275`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1397275aaeaefbfc106d0c23604db2c70ccf9cd0))
* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`8c276cc`](https://github.com/rabbitmq/rabbitmq-shovel/commit/8c276cc1776181637788938197db7ae513870d75))
* Update rabbitmq-components.mk ([`61a864c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/61a864cd44ff7f6437212db949a5dccb7fd01b0a))
* Merge pull request #73 from rabbitmq/rabbitmq-shovel-72 ([`763919e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/763919e831d8d39dff7b2705365aede3340fbd84))
* Merge pull request #71 from rabbitmq/shovel-issue-70 ([`fd34b1b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fd34b1b0e515afe3c613ce3ea0e0e6e9bd0977d4))
* Update rabbitmq-components.mk ([`67fe6ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/67fe6abf4a38a8df059325610681f7e19ce9b2ba))
* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f1e552d`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f1e552d5e4b0ff43c551835b26a99d5f7bcf89f4))
* Update rabbitmq-components.mk ([`0cede53`](https://github.com/rabbitmq/rabbitmq-stomp/commit/0cede53024b74740daf4902b2b4d8db71efc5d60))
* Update rabbitmq-components.mk ([`737b7de`](https://github.com/rabbitmq/rabbitmq-stomp/commit/737b7de8a894aa5445274f0fa0ede6db67ff08aa))
* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`675ad24`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/675ad241dc6f68b0344f8e60a2f53b40db5bd7b1))
* Merge pull request #76 from mgrafl/patch-2 ([`02bf3fe`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/02bf3fea07c33c30486f5751f191d6012a4c1715))
* Update rabbitmq-components.mk ([`a9c4a0a`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a9c4a0a9377c25350f6d14d486a260f4c8305021))
* Update rabbitmq-components.mk ([`04815ef`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/04815efaf0ba870906a456c1e0aef3dc96a67a39))
* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`cdbf606`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/cdbf60605f972f49ad8f49761bb85fe93902e517))
* Update rabbitmq-components.mk ([`5dca9b1`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5dca9b15bac71c9929cc01e39cc66bc2b0d3ecab))
* Update rabbitmq-components.mk ([`0eb5da7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/0eb5da717710e1554b59a9b25a815b8bc1490307))
* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`b3fa808`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b3fa808c6ddc8ca0f86fdb3c50a8a19acaa8006e))
* Update rabbitmq-components.mk ([`7c01231`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/7c01231f1884c1f341ebd8e81a5cdb7e871d7c2c))
* Update rabbitmq-components.mk ([`38adae7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/38adae7303c382ae632c62c0bbfce183d774c709))
* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f434c791`](https://github.com/rabbitmq/rabbitmq-management/commit/f434c791cad6fd74cc88ffd2452781ce84c86c64))
* rabbit_mgmt_rabbitmqadmin_SUITE: Reset $HOME in end_per_testcase ([`20471273`](https://github.com/rabbitmq/rabbitmq-management/commit/20471273260dd43ee1743672de77d1f9e25bf120))
* rabbit_mgmt_wm_definitions: Adapt call to `rabbit:product_*` ([`71edec03`](https://github.com/rabbitmq/rabbitmq-management/commit/71edec03fe166e2e95d9370ab79e807996d4497e))
* Update rabbitmq-components.mk ([`15aef706`](https://github.com/rabbitmq/rabbitmq-management/commit/15aef706b59eb5aa68344d6c2338891d42d3bf2d))
* Show product info (if available) in the web UI ([`e934c93b`](https://github.com/rabbitmq/rabbitmq-management/commit/e934c93be9851d280408d1aaf43dfab2500e6ef4))
* Merge pull request #805 from rabbitmq/rabbitmq-management-804 ([`c78e3de9`](https://github.com/rabbitmq/rabbitmq-management/commit/c78e3de9aeb670ab24f2997aa80cc0eb34a1e028))
* Merge pull request #803 from rabbitmq/lrb-add-federation-links ([`98112df2`](https://github.com/rabbitmq/rabbitmq-management/commit/98112df27e2264e1d3bdd513f332af235830af52))
* Merge pull request #801 from rabbitmq/rabbitmq-management-800 ([`a5d1fdbd`](https://github.com/rabbitmq/rabbitmq-management/commit/a5d1fdbd967bc7379afe67ab756a16873eb58b35))
* Merge pull request #802 from rabbitmq/lrb-fix-export-python3 ([`3b97821c`](https://github.com/rabbitmq/rabbitmq-management/commit/3b97821c8a319b43cc0ca9faa21ecfaa881a87b5))
* Update rabbitmq-components.mk ([`b01a1111`](https://github.com/rabbitmq/rabbitmq-management/commit/b01a11110ac54bd15ceaea7fd63c48b4a75eee84))
* Use rabbit_ct_helpers:await_condition/2 to detect rate changes ([`4a508e4e`](https://github.com/rabbitmq/rabbitmq-management/commit/4a508e4e8ce0e9ca50c8497d5562e52a0f26a2bc))
* Merge pull request #797 from rabbitmq/rabbitmq-management-794 ([`be748686`](https://github.com/rabbitmq/rabbitmq-management/commit/be7486863d80754aa14829ac61be52b7ab714cba))
* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`17853e3`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/17853e35ad114ee3791cdcd1646845a5da370d86))
* Update rabbitmq-components.mk ([`1c4b5f4`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1c4b5f479fa242e383f1ea4d4023e78805ddd3bd))
* Bump versions across a number of deps ([`0f6e99d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/0f6e99d28690d7638d167fe7dc94b6463744459d))
* Merge pull request #34 from Aakcht/grafana_change_color_labelling ([`0539d90`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/0539d9005920e3e1265b3a14fe760231d736b05b))
* Simplify ([`8680834`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/86808342ef7570e3db7c0100fffbd76f7eddc6a6))
* Explain that the endpoint is at /metrics ([`a578ace`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a578aceed2e9e4885587e4e909b9010273d43e9c))
* Merge pull request #35 from rabbitmq/rabbitmq-management-800 ([`b6d08fb`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b6d08fb49f3fffb5fa13ac293d65eaa90d7028e7))
* Update rabbitmq-components.mk ([`02f84a1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/02f84a1c4ba6afaa30f23f304f5f0b1531aa3f2d))
* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`5d30390`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/5d30390becdd74a64cf906c588805adba8b26c5f))
* Update rabbitmq-components.mk ([`b9454f3`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b9454f3411787d158bb30b8322e5655fd14097fc))
* Update rabbitmq-components.mk ([`28fb3e0`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/28fb3e06a105e54be1d42b3d9d5e5ec6d6402e14))
* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bca11e0`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/bca11e0a0a2587c366455eafa8d1fd3751f43ae3))
* Update rabbitmq-components.mk ([`7872883`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7872883dff423eb3d9ec2aba982de711de483d7f))
* Update rabbitmq-components.mk ([`8307897`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/830789728e1705240cb9240139fcaca7c7ff0094))
* Update copyright (year 2020) ([`7adeac1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7adeac121d34d7d0759377209e7a1c6fa0f4f0df))
* Fix timing sensitive test ([`f49bb50`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f49bb5055f9e0b3b22c955903ffff0dd124532e8))
* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bd0f4ef`](https://github.com/rabbitmq/rabbitmq-top/commit/bd0f4ef83e4af8f9f7891ba9b192d94932f9da00))
* Update rabbitmq-components.mk ([`1e79c7a`](https://github.com/rabbitmq/rabbitmq-top/commit/1e79c7a32d0d31a7183aa50ab4946b6e5faddde8))
* Update rabbitmq-components.mk ([`ef333aa`](https://github.com/rabbitmq/rabbitmq-top/commit/ef333aaa23d1282e7f30f2e9476c47231a2af3a1))
* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`0cd6dfc`](https://github.com/rabbitmq/rabbitmq-tracing/commit/0cd6dfc084e4168d45a561cea616d8293b35e4e7))
* Update rabbitmq-components.mk ([`3374004`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3374004c7c54db1e8b2acf819c88489df9f575ba))
* Update rabbitmq-components.mk ([`88b502a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/88b502af47b43c94839b9829ecd5b3299cb1744a))
* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`a27c334`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a27c33449eb3d6a8ea3651138db810135fda671d))
* Update rabbitmq-components.mk ([`1081685`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/1081685491ce62b753cffb5721d8db4368f1d070))
* Update rabbitmq-components.mk ([`bf1868a`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/bf1868ad5933e476ec418a68f5125817e894c60f))
* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`06d1733`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/06d1733036a9bf794e812a1e27dc1ce00ec3075f))
* Update rabbitmq-components.mk ([`05ce782`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/05ce782bd0a1d552f94b0535ac36b534d3b32ce9))
* Update rabbitmq-components.mk ([`68f3ada`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/68f3ada6c471ae2b4bd601c02149af838bb3b5f6))
* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`1349133`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/134913353b43585dafa786381a026a5704ad3225))
* Update rabbitmq-components.mk ([`28f6b33`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/28f6b33c3d49bb0c177125d48008321f874590c5))
* Update rabbitmq-components.mk ([`69499ad`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/69499ad1d03316842f22628d4a5973e8effd684c))
* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`45cd06e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/45cd06eebf416fde1070a3dc1463c2229a2b5a33))
* Update rabbitmq-components.mk ([`3c03ecd`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3c03ecd4066339031961443d7520afcebf29f946))
* Update rabbitmq-components.mk ([`9e3b253`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/9e3b253fd38a214a7b25fde7fb763a2755daaf92))
* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`5eae0ff`](https://github.com/rabbitmq/rabbitmq-aws/commit/5eae0ff4454e2f1a70b80f1fe9a101707af3d3e7))
* Update rabbitmq-components.mk ([`a9149a8`](https://github.com/rabbitmq/rabbitmq-aws/commit/a9149a88009f059be92b816384d291a768c7f794))
* Update rabbitmq-components.mk ([`648f8bb`](https://github.com/rabbitmq/rabbitmq-aws/commit/648f8bb15283267fe32f694bc1d41a438fb2c235))
* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`04d06a3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/04d06a3a71fd4760c49e1ee48a50ccd6f621ff7d))
* Update rabbitmq-components.mk ([`72cb0f8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/72cb0f821586b8885c9d68fabcc7cc68e3fbb7d5))
* Update rabbitmq-components.mk ([`8f8dffa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/8f8dffad99569bb0984efe370192bd390f246a5c))
* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`8e0064f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/8e0064fddc7602aabe06aa9d9055c7caffbed63b))
* Update rabbitmq-components.mk ([`2b562ff`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/2b562ff5b2cce77cf4331817fe721b8d66fb6c18))
* Update rabbitmq-components.mk ([`042c1a5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/042c1a552321d062eb483e8810cad1ca7e6af05e))
* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`1bfac8e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1bfac8e8eb22fc63a80e6a0fc710f6e7e8e41ea0))
* Update rabbitmq-components.mk ([`81532c8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/81532c8e4b9c226977bd1a21c8e742dd0ec04de7))
* Update rabbitmq-components.mk ([`0876e7e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0876e7e831e3a90700b75851c5d270b2c1f33633))
* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`7b44f1d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b44f1d0d1c23f9b93005518493a5b8aa63e8fa7))
* Update rabbitmq-components.mk ([`279f738`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/279f738f548a1c92c2ce9a34bb58d5cf1647d414))
* Update rabbitmq-components.mk ([`7b91267`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b91267064e7127f7f809c3777487fe59f0e2a24))
* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c332d65`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c332d653d424b7dd8cb3a82e1a2d0b89433a52a6))
* Update rabbitmq-components.mk ([`0c1f4aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/0c1f4aaecc60cbb1fe5b48cdf78dbf6dd5dc50bf))
* Update rabbitmq-components.mk ([`8049090`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/80490907b4fa3ebf2fe0eaa4e94e636cc565147a))
* init-etcd.sh: add /usr/sbin to PATH ([`2fb5ce8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/2fb5ce8fb52af69e757a0850a33cfff0638a5439))
* Remove an outdated example ([`7bdf67a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/7bdf67a9f2a8908d7e33a165b5f95e3632cf889b))
* Merge pull request #25 from rabbitmq/rabbitmq-peer-discovery-etcd-22 ([`b19ce5d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b19ce5dd568efa3aa947271af653ee58058e54f1))
* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Add package changelog entries for 3.8.4-beta.1 ([`3a9e2b8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3a9e2b8636357c2a89cd12d7ce7d02c2cc82f857))
* Update rabbitmq-components.mk ([`901c3b3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/901c3b37524a8a95d90286ce959f4dddcb82dc05))
* Merge pull request #130 from nicolasbock/watch ([`615d95a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/615d95a77bb24d745993e3a5daabd4baf7437698))
* Update rabbitmq-components.mk ([`50a32d9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/50a32d99e3fdfc8ebf0f0980208c160eb1885974))
* Update rabbitmq-components.mk ([`ec86583`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ec865833e299ab9a10b22b1c699eec1a8d1da564))
* Travis CI: Restore correct configuration (3.8.x) ([`a9e987b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9e987b2ffb5acb2397a4fadee602a650bf69449))
* Debian: Bump minimum required Elixir to 1.8.0 ([`1ea0461`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1ea04617b4482966178d123d296f3e6cb2743766))
* packaging: Don't load rabbitmq-env from init scripts ([`7b2eb0f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7b2eb0f60434244cbed4e5d855d10129bcb582aa))
* Makefile: Don't copy rabbit's `ebin` and `priv` dirs to install dir ([`18e8260`](https://github.com/rabbitmq/rabbitmq-server-release/commit/18e8260a33d506f306a3d8e82948893c4de1e72f))
* Makefile: cuttlefish(1) is gone ([`332dd77`](https://github.com/rabbitmq/rabbitmq-server-release/commit/332dd77ace4bd425a5b72703a52f2df491c06a6d))
* Allow operator to disable iptables client blocking ([`e3ebb49`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e3ebb49dd1871a7459f8272eb10395bbca84f7e6))
* Do not use tar flags for reproducible builds on macOS ([`7632806`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7632806ea0df8bc14c995dfa308386013493f30d))
* packaging: Remove standalone package ([`4f7f105`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4f7f1059fc5859c555c8c972e0edde8a3705e684))
* Makefile: Improve Hex cache export ([`7186a11`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7186a1109535a3cf8fa913f839996d890d447dad))
* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))

# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3`:

* Bump prometheus.erl & ra to latest ([`5c3c1bf`](https://github.com/rabbitmq/rabbitmq-common/commit/5c3c1bf5ca18d8d90c6a4f10b47ae41ac912ebe0))
* Avoid the dependency on rabbit_ct_helpers in worker_pool_SUITE ([`8cd3598`](https://github.com/rabbitmq/rabbitmq-common/commit/8cd35982317a2693d0a97e33af04b67ff7056026))
* Move over worker_pool_SUITE from rabbitmq-server ([`98e07ea`](https://github.com/rabbitmq/rabbitmq-common/commit/98e07ea8a9b55b1216cf04e9c8df68c54587a95c))
* use is_process_alive for a cleaner test ([`4f4914c`](https://github.com/rabbitmq/rabbitmq-common/commit/4f4914ce2adac62de06102303547c5b319198c93))
* Add worker_pool:dispatch_sync funtion ([`60017db`](https://github.com/rabbitmq/rabbitmq-common/commit/60017dbab39925eef7e905402ea3e5f9917ca341))
* Merge pull request #386 from rabbitmq/add-get_used_env_vars ([`97b024f`](https://github.com/rabbitmq/rabbitmq-common/commit/97b024fa529e2175ed3917887c246188fca82261))
* rabbitmq-tools.mk: Add project name & commit hash as a comment in rabbitmq-deps.mk ([`8d723de`](https://github.com/rabbitmq/rabbitmq-common/commit/8d723ded3d168df3e2ae26a5782fca315d1ddab2))
* rabbitmq-tools.mk: New `rabbitmq-deps.mk` target ([`3f4da18`](https://github.com/rabbitmq/rabbitmq-common/commit/3f4da18e51facaf3d97aa7f3774192c4202f0d8a))
* Ra 1.1.1 ([`14c7c23`](https://github.com/rabbitmq/rabbitmq-common/commit/14c7c23c641b1af637b2b449965c474eebdd1566))
* rabbit_env: Add $RABBITMQ_{PRODUCT_NAME,PRODUCT_VERSION,MOTD_FILE} ([`613d241`](https://github.com/rabbitmq/rabbitmq-common/commit/613d241b4ed974a5c2aea6c9acfcbd8e3fe4a6e6))
* Merge pull request #377 from rabbitmq/mk-rabbit-event-accepts-maps ([`25e55a0`](https://github.com/rabbitmq/rabbitmq-common/commit/25e55a067c7e8238747dab468aad286e8f3f845c))
* Use PLATFORM to determine hostname command ([`f36881c`](https://github.com/rabbitmq/rabbitmq-common/commit/f36881c97e83788b5d30a65b0b260db94d63b9a9))
* Use "hostname -s" only on Darwin ([`69cd002`](https://github.com/rabbitmq/rabbitmq-common/commit/69cd0020adacffbba2f355ef077edf95878dbed0))
* rabbitmq-dist.mk: Fix incorrect quoting in install-cli-scripts ([`1f2953a`](https://github.com/rabbitmq/rabbitmq-common/commit/1f2953aa4097aa0ca631c0f341e7a44939339dad))
* rabbitmq-run.mk: Replace two CLI calls with fast equivalents ([`614310a`](https://github.com/rabbitmq/rabbitmq-common/commit/614310a9ae4738b2188878e5727873a46fc84f20))
* rabbitmq-dist.mk: Defer computation of `$rabbit_scripts_dir` to install-cli-scripts recipe ([`315275f`](https://github.com/rabbitmq/rabbitmq-common/commit/315275f2dd72c7b399cfd73721656fcf96d00ade))
* rabbitmq-dist.mk: Fix `install-cli-scripts` when rabbit is top-level ([`c699a04`](https://github.com/rabbitmq/rabbitmq-common/commit/c699a04444313615bf8b4490337038c641423c3e))
* Bump Ra to 1.1.0 ([`dd08399`](https://github.com/rabbitmq/rabbitmq-common/commit/dd08399083085e590f0b6392430ac27d1ea69197))
* rabbit_misc: Use PowerShell to check process aliveness on Windows ([`a6b40a9`](https://github.com/rabbitmq/rabbitmq-common/commit/a6b40a92c1ab11204a2db541df50dd8813d3b8d4))
* rabbit_misc: Add `rabbitmq_related_module_attributes/0` ([`a851ffc`](https://github.com/rabbitmq/rabbitmq-common/commit/a851ffc2fcb0ef1a45d4d566368b9bba90de292a))
* rabbitmq-run.mk: Set console log level to debug ([`5c15716`](https://github.com/rabbitmq/rabbitmq-common/commit/5c15716b3b83b4973bf23f9c5fed55b4e70ba63e))
* rabbitmq-dist.mk: Ensure `make test-dist` is not always out-of-date ([`87031a5`](https://github.com/rabbitmq/rabbitmq-common/commit/87031a5e0f6ce58bd4858a886d3f0b61a6d8e105))
* rabbitmq-run.mk: Skip builds in `make run-broker NOBUILD=1` ([`de72fcb`](https://github.com/rabbitmq/rabbitmq-common/commit/de72fcb1ee8fdf8bab11601197277dd86151f43e))
* rabbitmq-run.mk: Remove uses of $RABBITMQ_SCHEMA_DIR ([`50f30d0`](https://github.com/rabbitmq/rabbitmq-common/commit/50f30d04eb7c011daff65f836042f425da729515))
* rabbitmq-run.mk: Set Ra's wal_sync_method to `sync` ([`edce1b1`](https://github.com/rabbitmq/rabbitmq-common/commit/edce1b1a2a49d16abbe489491b8c72976acb21b5))
* rabbitmq-dist.mk: Change the condition again to match $(PORJECT) instead ([`6b31d1a`](https://github.com/rabbitmq/rabbitmq-common/commit/6b31d1a414700ecc367d4b8bdd19ea40c786570d))
* rabbitmq-dist.mk: Consider $TEST_DEPS when installing CLI (or not) ([`60db68b`](https://github.com/rabbitmq/rabbitmq-common/commit/60db68b5f336b07e5d9cc08f95207c11382c5e3d))
* rabbitmq-dist.mk: Don't install CLI if the project dost not depend on `rabbit` ([`aa5dc6c`](https://github.com/rabbitmq/rabbitmq-common/commit/aa5dc6ccdac256daa9893ec0be83c8c40e1a4246))
* rabbit_env: Add `$RABBITMQ_CONFIG_FILES` ([`3b2d5ca`](https://github.com/rabbitmq/rabbitmq-common/commit/3b2d5ca9093b3a71fd5f7a25d36c0ce1786fad6a))
* Remove systemd_notify_socket ([`65f2892`](https://github.com/rabbitmq/rabbitmq-common/commit/65f289231c5e9cd12345a9605c6a1c8f42cb3b29))
* rabbit_env_SUITE: Check if $RABBITMQ_FEATURE_FLAGS is overridden ([`ab47036`](https://github.com/rabbitmq/rabbitmq-common/commit/ab47036c1da9128203e0904ee4f11229c731788b))
* rabbit_env: Set $RABBITMQ_ENABLED_PLUGINS to an empty string to disable all plugins ([`18956c0`](https://github.com/rabbitmq/rabbitmq-common/commit/18956c0771ed7c293219efcf7c437bc415002740))
* rabbit_nodes_common: New name_type/1 function ([`9ca4588`](https://github.com/rabbitmq/rabbitmq-common/commit/9ca458875044c18336bceceff5166d9d6d91d274))
* rabbit_env: Improve how we locate the plugins directory ([`d4cdba9`](https://github.com/rabbitmq/rabbitmq-common/commit/d4cdba9adea97659ac3a5c6ec61c9802e2759c79))
* rabbit_env: Record variables' origin ([`f5edd13`](https://github.com/rabbitmq/rabbitmq-common/commit/f5edd1350005d84bf9bb6cabfd74e0e6ce51caea))
* rabbit_env: Fix an error reported by Dialyzer ([`02cc429`](https://github.com/rabbitmq/rabbitmq-common/commit/02cc42928d01c3e195355c798e2696c385dbc631))
* rabbitmq-dist.mk: Don't install CLI when testing rabbitmq-common ([`b4e5898`](https://github.com/rabbitmq/rabbitmq-common/commit/b4e5898047a7779aef9941bf26e1ed0a7dfd5b63))
* include/rabbit.hrl: Plugins' dependencies are a list of atom() ([`4e34862`](https://github.com/rabbitmq/rabbitmq-common/commit/4e34862ccd3c6b752c29c867b5163460110b5457))
* Sort feature_flags/federation log categories alphabetically ([`b65cb45`](https://github.com/rabbitmq/rabbitmq-common/commit/b65cb45c8f19dc1c582b1c0518d73611fa509f86))
* Add `rabbit_log_feature_flags` log category ([`d696395`](https://github.com/rabbitmq/rabbitmq-common/commit/d6963951f949fc33b4d2318f8fdcbdf09bde9f93))
* Remove RABBITMQ_GENERATED_CONFIG_DIR ([`2920365`](https://github.com/rabbitmq/rabbitmq-common/commit/2920365e3995f8cf61975e3d16860a510f649df2))
* rabbit_env: Fix typo in comment about Dialyzer ([`9057f1c`](https://github.com/rabbitmq/rabbitmq-common/commit/9057f1cea73987929ba876873176d1472308365e))
* rabbit_env: Fix Dialyzer warnings ([`be18d98`](https://github.com/rabbitmq/rabbitmq-common/commit/be18d98702dd79df02b4fc140cf162dcf64aad95))
* include/rabbit.hrl: Move Erlang/OTP required versions to `rabbitmq_prelaunch` ([`6cfb539`](https://github.com/rabbitmq/rabbitmq-common/commit/6cfb53945a37c98a34790a3800ff78fdfe308807))
* rabbitmq-dist.mk: Empty `$(DIST_AS_EZS)` to distribute plugins as dirs ([`77eb516`](https://github.com/rabbitmq/rabbitmq-common/commit/77eb5161d078047ad1ba7ed28cc8001b3e9ace4a))
* rabbitmq-dist.mk: Fix concurrent runs of `make {,test-}dist` and `make install-cli` ([`894d47c`](https://github.com/rabbitmq/rabbitmq-common/commit/894d47c36379efb8e682201648394b46c645d80f))
* rabbitmq-dist.mk: Create an .ez archive for `rabbit` too ([`98daf78`](https://github.com/rabbitmq/rabbitmq-common/commit/98daf781b1358cc07534a712844b45700cfafa74))
* rabbitmq-run.mk: Don't run rabbitmq-plugins(8) to enable plugins ([`74091d6`](https://github.com/rabbitmq/rabbitmq-common/commit/74091d67b7d24a344d196f42ec38c2d39f9acbf9))
* rabbitmq-dist.mk, rabbitmq-run.mk: Copy scripts & escripts ([`216f649`](https://github.com/rabbitmq/rabbitmq-common/commit/216f6499c393abf03b8f08acd893df21c713dd1f))
* Add `rabbit_log_prelaunch` log category ([`93204a4`](https://github.com/rabbitmq/rabbitmq-common/commit/93204a450f4ad4493d175c2c83da3049285d7ff3))
* rabbit_env: New module to prepare context based on environment ([`2aa384d`](https://github.com/rabbitmq/rabbitmq-common/commit/2aa384d16f5996aa97e685d86d4036bcb0dddca0))
* Default TAR to tar, use gtar on FreeBSD & Darwin ([`0583bfd`](https://github.com/rabbitmq/rabbitmq-common/commit/0583bfd12b64f136dcdee9f898d9aa71195355b3))
* rabbitmq-tools.mk: Exclude nodes' `mnesia` directory form archive ([`7e3d1e4`](https://github.com/rabbitmq/rabbitmq-common/commit/7e3d1e41aed096bdf04293cffbf9a179ebb86418))
* rabbitmq-tools.mk: Add compress-ct-logs target ([`82f8d66`](https://github.com/rabbitmq/rabbitmq-common/commit/82f8d6623674e009cb166bb0a40e07f434ddb946))
* rabbitmq-run.mk: Build RabbitMQ once when using start-{brokers,cluster} ([`d24640d`](https://github.com/rabbitmq/rabbitmq-common/commit/d24640d349c49c8ece7eb9a4364de9452c045d1d))
* rabbitmq-run.mk: Use := instead of ?= in target-specific var. assignment ([`d874c90`](https://github.com/rabbitmq/rabbitmq-common/commit/d874c9063bc6c95235cd766cd7c4dcd9dd9a3f3b))
* rabbitmq-run.mk: Re-use $(comma) from Erlang.mk ([`d545198`](https://github.com/rabbitmq/rabbitmq-common/commit/d54519841364f5fa9fc480c2c069191841760593))
* rabbitmq-build.mk: Don't add Elixir lib dir to `$ERL_LIBS` ([`99e5008`](https://github.com/rabbitmq/rabbitmq-common/commit/99e5008d199729d58d2d394f29807179af0052f2))
* Add MQTT and STOMP port calc to start-cluster ([`11bbda1`](https://github.com/rabbitmq/rabbitmq-common/commit/11bbda145e63989bf78323f72105850572b1ca83))
* (c) updates for 2020 ([`a7b2465`](https://github.com/rabbitmq/rabbitmq-common/commit/a7b246598c29e122157051e95dfe803ddc89a814))
* rabbit_nodes_common:make/1: support node parts that are not strings ([`a00588d`](https://github.com/rabbitmq/rabbitmq-common/commit/a00588d29e75600ddc71edbe0f5c6bae9aad1cde))
* Merge pull request #363 from rabbitmq/lrb-fix-color-formatting ([`ae8237d`](https://github.com/rabbitmq/rabbitmq-common/commit/ae8237d3a5e7f920db9577fc501877d7844bc311))
* Use a better colour for all debug logs ([`fcbadfb`](https://github.com/rabbitmq/rabbitmq-common/commit/fcbadfb54e5b9793d880550e41918887b69f7922))
* Keep test_rabbitmq_config_with_tls in sync with the default one ([`1160f9f`](https://github.com/rabbitmq/rabbitmq-common/commit/1160f9fa79f8fe24ddacab14f3c5258f4c1379f6))
* Enable colourful debug logging by default ([`7486f07`](https://github.com/rabbitmq/rabbitmq-common/commit/7486f07b06b82d7e367baf19f7b1724e4683aa8d))
* Merge pull request #359 from rabbitmq/erlang-mk-query-deps ([`a392950`](https://github.com/rabbitmq/rabbitmq-common/commit/a3929507d4e9e0ce52e6fbc5b15c44ff8a0e400a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f8faae74f`](https://github.com/rabbitmq/rabbitmq-server/commit/f8faae74f401351f1acc22c9219e18b92ab08251))
* rabbit_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`312b4c3e4`](https://github.com/rabbitmq/rabbitmq-server/commit/312b4c3e4118a7c70f5cbdff90eaeaebe646da09))
* Merge pull request #2342 from rabbitmq/rabbitmq-server-2341 ([`360c892dd`](https://github.com/rabbitmq/rabbitmq-server/commit/360c892dd2028502209c95307c6c0df32f830ced))
* rabbit_vhost: Vhost limits are never `undefined` ([`03686ed5a`](https://github.com/rabbitmq/rabbitmq-server/commit/03686ed5a1bc6354fb0c6388f69a0434a08565b7))
* rabbit_ssl: Fix return value of `get_highest_protocol_version/0` ([`87285fecb`](https://github.com/rabbitmq/rabbitmq-server/commit/87285fecb665d795a759b41692e17ab08f1f4cd3))
* rabbit_quorum_queue: Fix type spec ([`4d3846a5d`](https://github.com/rabbitmq/rabbitmq-server/commit/4d3846a5da62e1b06aa15b63a248aa4f8eafdf6a))
* rabbit_peer_discovery: Fix type spec of lock/0 ([`6546b6feb`](https://github.com/rabbitmq/rabbitmq-server/commit/6546b6feba7180a68e9119c01707a8c8231db42c))
* rabbit_feature_flags: Fix type specs ([`65a2d83ae`](https://github.com/rabbitmq/rabbitmq-server/commit/65a2d83ae674f13df351ffb22cee153f9103b14b))
* rabbit_definitions: Use maps:update_with/4 directly ([`a3659334f`](https://github.com/rabbitmq/rabbitmq-server/commit/a3659334f8f6ff34ac1ec0b0de288783e76c13c8))
* rabbit_connection_tracking: Disable `race_conditions` check for register_connection/1 ([`ce6c65594`](https://github.com/rabbitmq/rabbitmq-server/commit/ce6c65594271c1c42d57ab155e61e8d223a4ffd5))
* rabbit_auth_backend_internal: Removed never used case clause ([`e84b59a34`](https://github.com/rabbitmq/rabbitmq-server/commit/e84b59a34a4e9ad03da4e3de9e220e217b376239))
* rabbit_amqqueue: Fix spec of list_local_mirrored_classic_without_synchronised_mirrors_for_cli/0 ([`da7e4a869`](https://github.com/rabbitmq/rabbitmq-server/commit/da7e4a8697cee9897489589d47a0dcc7da0d02d6))
* Remove unused old `check_xref` and `quickcheck` scripts ([`ae8ddd94b`](https://github.com/rabbitmq/rabbitmq-server/commit/ae8ddd94baaee70a24b2ec09da58dd20cdc74446))
* rabbitmq-env: Fix indentation ([`3f77d1693`](https://github.com/rabbitmq/rabbitmq-server/commit/3f77d16931ec6835ecd0ec5a2769ed4f6a076466))
* Ensure powershell.exe runs without profile ([`03fa6c7cd`](https://github.com/rabbitmq/rabbitmq-server/commit/03fa6c7cd0477fc34736621ba19aa14c5b64d86b))
* scripts/rabbitmq-env.bat: Replace `where.exe` by a PowerShell command ([`b9111ae80`](https://github.com/rabbitmq/rabbitmq-server/commit/b9111ae802b871d2addde1520f1acc7a04733038))
* Log if definitions are imported sequentially vs concurrently ([`533f812ca`](https://github.com/rabbitmq/rabbitmq-server/commit/533f812ca7c7840a1be48839f82c5bea8a0ea3a5))
* Express connection count assertion more generally ([`afd1b6a56`](https://github.com/rabbitmq/rabbitmq-server/commit/afd1b6a5667ad664eb8b9a7438cae897261736f9))
* dynamic_ha_SUITE: decrement the number of attempts left ([`5bfeac4cc`](https://github.com/rabbitmq/rabbitmq-server/commit/5bfeac4cc1bdad9d3c4920f90376bc96a9150239))
* Only run dynamic_ha CT suite ([`51a04549b`](https://github.com/rabbitmq/rabbitmq-server/commit/51a04549b88f4a1fa61eec6e0f5f5dff260a0122))
* Refactor to include retries ([`74c96f33f`](https://github.com/rabbitmq/rabbitmq-server/commit/74c96f33f24568bcb2ec2b12f9306e07d5a33390))
* Revert "Remove publisher_confirms & confirm_nack from mirrored_queue tests" ([`65aff3837`](https://github.com/rabbitmq/rabbitmq-server/commit/65aff38373b7de282799feccf64e79ed7896a7da))
* Revert "Remove rejects_survive test flake" ([`1d17300f7`](https://github.com/rabbitmq/rabbitmq-server/commit/1d17300f7bd548db115fc40416b021e7adb513d1))
* Revert "Remove tests from ct-simple_ha that fail frequently" ([`1687dc346`](https://github.com/rabbitmq/rabbitmq-server/commit/1687dc346441d4c81e879efb3fbbd32446c70323))
* Revert "Remove variable_queue_fold test flake" ([`ded0b82c4`](https://github.com/rabbitmq/rabbitmq-server/commit/ded0b82c4b5f2632517b8ed2d2361a8710a24ae3))
* Revert "Remove calculate_client_local test flake" ([`590223569`](https://github.com/rabbitmq/rabbitmq-server/commit/590223569af18a87a477f3ae6e1e096837fb9c9f))
* Revert "Remove mixed_dead_alive_queues_reject test flake" ([`c2b960631`](https://github.com/rabbitmq/rabbitmq-server/commit/c2b960631bad744b80c5622a36f03e9e60e23d48))
* Revert "Remove member_death test flake" ([`b13d87d81`](https://github.com/rabbitmq/rabbitmq-server/commit/b13d87d813dfe314faeeb1ed63ac93353e39fcb4))
* Compile from scratch ([`2daf44877`](https://github.com/rabbitmq/rabbitmq-server/commit/2daf4487779bfab9e8e26f92b7c590b3b88e0e6b))
* Move worker_pool_SUITE to rabbitmq-common ([`be4da06e8`](https://github.com/rabbitmq/rabbitmq-server/commit/be4da06e83cb4b8f9988f2ab3c00ccbc2433fe60))
* Fail vhost startup if index workers are queued unsuccessfully ([`92c2851a4`](https://github.com/rabbitmq/rabbitmq-server/commit/92c2851a41acbe15ddeea25b32c456e921b170af))
* Improve worker_pool worker utilization ([`71271952a`](https://github.com/rabbitmq/rabbitmq-server/commit/71271952a4fdb1a737ac9816cc131ecd99f895a3))
* Reduce memory usage during startup ([`78a09cada`](https://github.com/rabbitmq/rabbitmq-server/commit/78a09cada113e4661db4e39d31a64b915a568500))
* More logging around peer discovery backend initialisation ([`efdb385ae`](https://github.com/rabbitmq/rabbitmq-server/commit/efdb385ae72b4df5fd503c0ebfdbcbc85b0a5738))
* rabbit_fifo: set timer when publish rejected ([`c63a4c9fc`](https://github.com/rabbitmq/rabbitmq-server/commit/c63a4c9fcafb65c3ae8ff4c56e10c6d8f1981fe1))
* Log full GC sweep as debug, not info ([`479053ed6`](https://github.com/rabbitmq/rabbitmq-server/commit/479053ed6bf4ff8ef43c54b820bdbce49f25c126))
* rabbit_fifo: force gc when queue is empty ([`72c76ba6e`](https://github.com/rabbitmq/rabbitmq-server/commit/72c76ba6e17340c8d7e59a73493faf40edef9c56))
* Attempt to make unit_log_managment_SUITE less flaky ([`d34ed069d`](https://github.com/rabbitmq/rabbitmq-server/commit/d34ed069d6b1648827835b930e86ece3bb524220))
* upgrade_preparation_SUITE: Skip test if quorum queues are unsupported ([`2b3271b81`](https://github.com/rabbitmq/rabbitmq-server/commit/2b3271b81a339465ef28af66b7815fc6314dfce3))
* Merge pull request #2340 from rabbitmq/mk-missing-license-headers ([`39ff9645b`](https://github.com/rabbitmq/rabbitmq-server/commit/39ff9645b0874ebcb3e045e7c84055ae8a25d660))
* rabbit_config: Deprecate schema_dir/0 ([`e64321c63`](https://github.com/rabbitmq/rabbitmq-server/commit/e64321c63face9832f29024ca50eeb0120a33597))
* rabbit_prelaunch_conf: Always handle config. files with Cuttlefish ([`8a72a8d0a`](https://github.com/rabbitmq/rabbitmq-server/commit/8a72a8d0a9d64258e760ed017868fc7a226eda9d))
* Update rabbitmq-components.mk ([`2cc4e5a4e`](https://github.com/rabbitmq/rabbitmq-server/commit/2cc4e5a4e879b9a45c07460930cd03afcda5c1e1))
* rabbit: Use `rabbit_env` to get motd filename ([`df2546135`](https://github.com/rabbitmq/rabbitmq-server/commit/df2546135665b74b52b9fda5f719ea1aada74ff7))
* rabbit: Include base product name & version in "Starting" logged message ([`5fefd5daa`](https://github.com/rabbitmq/rabbitmq-server/commit/5fefd5daa7afa54dac4920560fbd88f25b6b21dd))
* rabbit: Report base and overridden product info separately ([`081bfd207`](https://github.com/rabbitmq/rabbitmq-server/commit/081bfd207d8952318d349a69cb70c2d859a5fdb9))
* rabbit: Export product info in `status()` ([`cd891fd80`](https://github.com/rabbitmq/rabbitmq-server/commit/cd891fd8042a4adf0b9ee3b825c86780deb8cba4))
* Merge pull request #2334 from rabbitmq/change-quorum-defaults ([`fb4534062`](https://github.com/rabbitmq/rabbitmq-server/commit/fb45340625d6deda72457fce297a60a3944e5353))
* Revert "Merge pull request #2325 from rabbitmq/revert-rabbitmq-server-2308-dead_queue_rejects" ([`fdc0f47af`](https://github.com/rabbitmq/rabbitmq-server/commit/fdc0f47afcca1fab9f5e3180bbcfcf8aaa787888))
* Merge pull request #2332 from rabbitmq/lrb-handle-closed-from-port_please ([`afcca4ef1`](https://github.com/rabbitmq/rabbitmq-server/commit/afcca4ef14ab657fbd4e00021f65f127d5f8a781))
* Merge pull request #2330 from rabbitmq/qq-delivery-limit-bug ([`8d9359ee5`](https://github.com/rabbitmq/rabbitmq-server/commit/8d9359ee503ea877fa5084252a97eb837474037f))
* Merge pull request #2325 from rabbitmq/revert-rabbitmq-server-2308-dead_queue_rejects ([`9b80b9c1c`](https://github.com/rabbitmq/rabbitmq-server/commit/9b80b9c1ccc22eeaa8842c1ac89f931a45676b1e))
* rabbit_runtime_parameters:set_globa/3: add debug logging ([`7de0c37f9`](https://github.com/rabbitmq/rabbitmq-server/commit/7de0c37f923f811cd59dd4f5eb60d673b96dec6a))
* Merge pull request #2323 from rabbitmq/rabbitmq-server-2322 ([`d1adcf570`](https://github.com/rabbitmq/rabbitmq-server/commit/d1adcf5704ff57c570391d9cd982f7fc19ce241a))
* Merge pull request #2320 from rabbitmq/rabbitmq-cli-408 ([`1213dc8e5`](https://github.com/rabbitmq/rabbitmq-server/commit/1213dc8e5859e9d35c0d0dcd3d5d94a293aee8a2))
* unit_log_management_SUITE: Simplify code of `log_file_fails_to_initialise_during_startup` ([`94516281c`](https://github.com/rabbitmq/rabbitmq-server/commit/94516281c977de74d1d78675a7fc312d03797094))
* Rename one more test suite ([`4d142f593`](https://github.com/rabbitmq/rabbitmq-server/commit/4d142f593dcf15de9257d1e7388cf5a6481b7e04))
* Bump test timeouts ([`aac95a2e1`](https://github.com/rabbitmq/rabbitmq-server/commit/aac95a2e191686805cd497656d021d1ff2562b76))
* rabbit_fifo: change release cursor calculation ([`f03bd91dd`](https://github.com/rabbitmq/rabbitmq-server/commit/f03bd91ddc3745fd263f051b59c9046e8cced11d))
* rabbit_fifo_prop: revert config change ([`e32cad7d8`](https://github.com/rabbitmq/rabbitmq-server/commit/e32cad7d8ec893afec4287d8c20e1a51079f903e))
* rabbit_fifo_props: add tests that tests config changes ([`0f0bd35fa`](https://github.com/rabbitmq/rabbitmq-server/commit/0f0bd35fa73356cd480bd3694b5422ee48240c4d))
* rabbit_fifo_SUITE mock log better ([`54dab4090`](https://github.com/rabbitmq/rabbitmq-server/commit/54dab4090eec17afe531b3363352db2cf5077b31))
* dynamic_ha_SUITE: Ensure conditions for `rebalance_exactly` are met ([`261c2742d`](https://github.com/rabbitmq/rabbitmq-server/commit/261c2742d17ff8bc377c7479a2855641944a0dd5))
* *_SUITE: Use the new API for inet_tcp_proxy_dist ([`bea5681c5`](https://github.com/rabbitmq/rabbitmq-server/commit/bea5681c530948849224fbbd06510c549ded31ac))
* *_SUITE: Don't setup dist module when not needed ([`058afd8b5`](https://github.com/rabbitmq/rabbitmq-server/commit/058afd8b541b2c65cd8727f96ec99ca57bf4c566))
* feature_flags_SUITE: Work around CLI/rabbitmq-server circular dependency ([`13c2fa827`](https://github.com/rabbitmq/rabbitmq-server/commit/13c2fa827a9beddcaa49eb2a8444931dbe453a27))
* rabbit_feature_flags: Improve timeout computation in `mark_as_enabled_remotely()` ([`b91cf8318`](https://github.com/rabbitmq/rabbitmq-server/commit/b91cf83185f10cf0c0ee0ddf53199c71f872e0f7))
* rabbit_feature_flags: Add a FIXME to try_to_write_enabled_feature_flags_list() ([`4eba8024c`](https://github.com/rabbitmq/rabbitmq-server/commit/4eba8024c286aba0c81de5d3f8a29c73a5ae6a08))
* rabbit_feature_flags: Restart registry regen if it changed meanwhile ([`f891f01e2`](https://github.com/rabbitmq/rabbitmq-server/commit/f891f01e2fcd8748839d889df2cae1f845e3d5ac))
* rabbit_feature_flags: Fix concurrent registry module reload ([`be2924959`](https://github.com/rabbitmq/rabbitmq-server/commit/be2924959403be8f400f2f70ddd0f45b4f9ac6f0))
* rabbit_feature_flags: Log more details during registry reloading ([`283fe6089`](https://github.com/rabbitmq/rabbitmq-server/commit/283fe6089b029bfb714c0172e97856ab99625740))
* feature_flags_SUITE: Fix Lager configuration ([`3d4dec3ce`](https://github.com/rabbitmq/rabbitmq-server/commit/3d4dec3cee0ab113f7043f78ba08c4f32dec5a17))
* feature_flags_SUITE: New testcase to test concurrent registry loading ([`e10fd1c73`](https://github.com/rabbitmq/rabbitmq-server/commit/e10fd1c73d73beebfc16182821bb3fee56c1f69f))
* rabbit_feature_flags: Translate a comment to English ([`6d5db0d4b`](https://github.com/rabbitmq/rabbitmq-server/commit/6d5db0d4be3d00cc3f5a99b4d403d81cb14bdd7d))
* rabbit_feature_flags: Don't re-initiliaze registry if no feature flags ([`6b64c6ef6`](https://github.com/rabbitmq/rabbitmq-server/commit/6b64c6ef6c68e288bd94311bfdb068deb155ce49))
* Merge pull request #2316 from rabbitmq/lrb-fixup-schema-sync ([`f902f5159`](https://github.com/rabbitmq/rabbitmq-server/commit/f902f5159fc6add77912d70ccc8dc78d2a549be7))
* Remove a couple of highly timing-sensitive tests ([`f60f834c9`](https://github.com/rabbitmq/rabbitmq-server/commit/f60f834c9445e048cef2d888b113ed6c75082a6e))
* dynamic_ha_SUITE: make some tests less timing-dependent ([`221b6727d`](https://github.com/rabbitmq/rabbitmq-server/commit/221b6727d109303393ac9ad87932f4698d971c54))
* Simplify a flaky test that overlaps with other tests and suites ([`96b159089`](https://github.com/rabbitmq/rabbitmq-server/commit/96b159089fe123c4eb1806b070a25de9870332a1))
* Update rabbitmq-components.mk ([`5c353ba34`](https://github.com/rabbitmq/rabbitmq-server/commit/5c353ba34fb2a5d1bddb0f99b3a0bedf5cc44da3))
* Merge pull request #2308 from rabbitmq/remove-flaky-tests ([`a674dc74a`](https://github.com/rabbitmq/rabbitmq-server/commit/a674dc74a5d9b01552c4f8b9344dcc9c4fba3775))
* Merge pull request #2311 from rabbitmq/rabbitmq-cli-389-docs ([`26f069f20`](https://github.com/rabbitmq/rabbitmq-server/commit/26f069f209fb92e2a1cf6ecaaab6ac1c2ac846d0))
* Attempt to correct a test ([`9f00f6460`](https://github.com/rabbitmq/rabbitmq-server/commit/9f00f6460063f19073c98d457bcf9157c6e7aefb))
* Merge pull request #2310 from rabbitmq/t-list-queues-online-and-offline ([`6a59c8ece`](https://github.com/rabbitmq/rabbitmq-server/commit/6a59c8ece11253a20cdba7292f14b8446c48d24d))
* Remove all ct-partition test flakes ([`e1e13c5e1`](https://github.com/rabbitmq/rabbitmq-server/commit/e1e13c5e11acd7506c1c31245e48f4a5b773c0cf))
* Merge pull request #2305 from rabbitmq/test-rabbit-fifo-int ([`f4ffcc04a`](https://github.com/rabbitmq/rabbitmq-server/commit/f4ffcc04ae9270618b11a3535906d751fd70cd8c))
* Merge pull request #2306 from rabbitmq/test-unit-connection-tracking ([`e0b555bde`](https://github.com/rabbitmq/rabbitmq-server/commit/e0b555bde17dc03e822cc6b48045dd65ebb4826a))
* Remove a few integration tests that rely on sigkill ([`8acde5988`](https://github.com/rabbitmq/rabbitmq-server/commit/8acde59887c2a29497e502afc8564480462ce878))
* Merge pull request #2303 from rabbitmq/handle-deadlocks-in-peer_discovery_classic_config_SUITE ([`8869377ab`](https://github.com/rabbitmq/rabbitmq-server/commit/8869377ab18545cb2013962865a36caafacbbeb2))
* Merge pull request #2301 from rabbitmq/lrb-fix-flaky-peer_discovery_classic_config-test ([`36cbcb49a`](https://github.com/rabbitmq/rabbitmq-server/commit/36cbcb49addc155ae0103a9e99937693f69ddf2d))
* clustering_management_SUITE: No need to stop node after start_app failure ([`fd9c681ed`](https://github.com/rabbitmq/rabbitmq-server/commit/fd9c681ed263b35b97f4736fb9fa890295d1781e))
* Reduce randomized startup delay range for this test ([`56d052c76`](https://github.com/rabbitmq/rabbitmq-server/commit/56d052c760d8fbcc390291f5d455def48c43891d))
* Wait for up to 90s in this test ([`be242fe70`](https://github.com/rabbitmq/rabbitmq-server/commit/be242fe7011cce41a37564f19ce9698dbaee3bc9))
* Await cluster formation for 40s ([`1d25855a2`](https://github.com/rabbitmq/rabbitmq-server/commit/1d25855a24dc4585684b3cfcd668cdcaeb0e4023))
* More debug logging around peer discovery locking ([`74b9b88c2`](https://github.com/rabbitmq/rabbitmq-server/commit/74b9b88c204ebeca5adad86fe0071f735650954b))
* Rename one more test suite ([`352e76985`](https://github.com/rabbitmq/rabbitmq-server/commit/352e769852257f54f06578aa836059418700443c))
* Rename one more test suite ([`2ea8c6825`](https://github.com/rabbitmq/rabbitmq-server/commit/2ea8c68251372fb66104c1f9fcf89adcc1babaf9))
* peer_discovery_classic_config_SUITE: re-evaluate cluster formation condition for up to N seconds ([`b7c7b5f48`](https://github.com/rabbitmq/rabbitmq-server/commit/b7c7b5f48d9f51fb5b10e1ecdd58e1df773dfb1b))
* Rename a test suite ([`75e34d4ea`](https://github.com/rabbitmq/rabbitmq-server/commit/75e34d4eae92685c832e8c892fba3cb509d0b47f))
* Merge pull request #2293 from rabbitmq/fix-rabbit-channel-record ([`97a355863`](https://github.com/rabbitmq/rabbitmq-server/commit/97a35586376ba424cf51b0c74027a9f2b3eda128))
* unit_log_management_SUITE: handle erofs returned on macOS ([`d6e141945`](https://github.com/rabbitmq/rabbitmq-server/commit/d6e141945ca094e5e5eeb99bcb7941eb0990ce8f))
* Merge pull request #2292 from rabbitmq/rabbit_fifo_int_tweaks ([`e34772bbd`](https://github.com/rabbitmq/rabbitmq-server/commit/e34772bbd2c199791ea36a860c17baf4bca206c7))
* Remove a test suite split artifact ([`f9c2755d1`](https://github.com/rabbitmq/rabbitmq-server/commit/f9c2755d1b268b0bcbfa205338b347413206ffa8))
* Finish splitting unit_*_SUITE suites ([`0f804a5ea`](https://github.com/rabbitmq/rabbitmq-server/commit/0f804a5eadb36e7dc0201d6c2ae083cc3c804176))
* Rename a suite to group better together with unit_access_control ([`f4c395077`](https://github.com/rabbitmq/rabbitmq-server/commit/f4c3950776016c6925ef93c5dc485ba862d9a164))
* Continue splitting unit_*_SUITE suites ([`5de5768ab`](https://github.com/rabbitmq/rabbitmq-server/commit/5de5768abe35a567a9d113729035cc798cd1beb3))
* Extract several more focused test suites ([`566269632`](https://github.com/rabbitmq/rabbitmq-server/commit/566269632dc9c6d0eda34196559f55d51ac6d308))
* unit_SUITE: extract tests for memory monitor and pg_local ([`c82e9895a`](https://github.com/rabbitmq/rabbitmq-server/commit/c82e9895ad315e379ea5d35d3a8ba87b46e80eae))
* Move VM memory monitor unit tests into their own suite ([`3b34ac3fc`](https://github.com/rabbitmq/rabbitmq-server/commit/3b34ac3fce9e8aa865aa3b5f287c4cd05b59bec3))
* Split the rest of unit_inbroker_non_parallel_SUITE ([`71a2bb3d2`](https://github.com/rabbitmq/rabbitmq-server/commit/71a2bb3d22cc742d19d678afd5ba3a82053e0cec))
* Move app management unit tests into their own suite ([`92a46667f`](https://github.com/rabbitmq/rabbitmq-server/commit/92a46667f5cea1089e364abbce6a6ee5b1f04939))
* Move disk space monitor tests into their own suite ([`364e2372d`](https://github.com/rabbitmq/rabbitmq-server/commit/364e2372d4921b5c2709c88786254518c2edcf3f))
* Move file handle cache tests into their own suite ([`290d7a027`](https://github.com/rabbitmq/rabbitmq-server/commit/290d7a027634dca85bf7f94de05f72e38a989a66))
* Move log management tests into their own suite ([`b921da7ac`](https://github.com/rabbitmq/rabbitmq-server/commit/b921da7ac20fcc6372e3d83689aba5b532de33c4))
* feature_flags_SUITE: Make sure `rabbit` is not recompiled ([`4a47df47d`](https://github.com/rabbitmq/rabbitmq-server/commit/4a47df47d640bebad0f843b842c8453ffd2a3b6e))
* rabbit_feature_flags: Lookup feature flags in RabbitMQ-related applications only ([`8768fe700`](https://github.com/rabbitmq/rabbitmq-server/commit/8768fe700fb080eee48254eb4142f8397cea5f96))
* product_info_SUITE: Try to grep several times ([`c5262b2ff`](https://github.com/rabbitmq/rabbitmq-server/commit/c5262b2ffbc6961f8a0eab978a7d1c7b52e6dcd3))
* feature_flags_SUITE: Adapt `registry` test ([`f6156f8cd`](https://github.com/rabbitmq/rabbitmq-server/commit/f6156f8cdbb9383ae1bd3254b24ee26dc383b449))
* rabbit_feature_flags: Wait for old registry to be purged ([`c051f4cae`](https://github.com/rabbitmq/rabbitmq-server/commit/c051f4caef9959fbe6ced79dbc45de1bbb86ccd8))
* rabbit_feature_flags: Add an API for testsuites to add their own feature flags ([`c0c1816f3`](https://github.com/rabbitmq/rabbitmq-server/commit/c0c1816f381a301ae556ad78928d6e0e8e18c2dd))
* rabbit_mnesia: Do not include `rabbit.hrl` ([`6c6a01c95`](https://github.com/rabbitmq/rabbitmq-server/commit/6c6a01c95d7d7f01f2da110094ff1ce6d854dd09))
* rabbit_mnesia: Be more flexible in is_virgin_node() ([`858c94726`](https://github.com/rabbitmq/rabbitmq-server/commit/858c94726e91acdf306aa44074b796d1205624ae))
* rabbit_feature_flags: Use new `feature_flags` log category ([`c2d1b63b1`](https://github.com/rabbitmq/rabbitmq-server/commit/c2d1b63b1069859e6157947b5d95e3a4e93fa1df))
* unit_log_config_SUITE: Adapt after fixes to rabbit_lager ([`daad4561b`](https://github.com/rabbitmq/rabbitmq-server/commit/daad4561b0a3d4b2f6e3d2644204c1cad3f6f69e))
* unit_log_config_SUITE: Take new `feature_flags` category into account ([`1aa650af6`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa650af626cdab3c73f1630ddafd6b7a5b0b866))
* unit_inbroker_non_parallel_SUITE: Skip log file test if dir writable ([`b2d75d84e`](https://github.com/rabbitmq/rabbitmq-server/commit/b2d75d84ef97930e79ad4d985ad6eff223e35767))
* Revert "unit_SUITE: Fix test plugin's dependencies" ([`a1587257f`](https://github.com/rabbitmq/rabbitmq-server/commit/a1587257fef50dd4feecd5ec3df680667c562914))
* rabbitmq_prelaunch: Skip signal handler on Windows ([`e4ec8ff9f`](https://github.com/rabbitmq/rabbitmq-server/commit/e4ec8ff9fd2fbf93375f448589278fcebf0344bb))
* signal_handling_SUITE: New testsuite to check the signal handlers behavior ([`9c97da168`](https://github.com/rabbitmq/rabbitmq-server/commit/9c97da1680d8b3e8ba992af023842bc45c1a8837))
* rabbit_prelaunch_sighandler: Comment out code which is unused ([`6c12ac369`](https://github.com/rabbitmq/rabbitmq-server/commit/6c12ac36982ee21f1924f76ecccc7b6385387953))
* rabbit: Do not load configuration twice ([`8e2f93713`](https://github.com/rabbitmq/rabbitmq-server/commit/8e2f937136da0355c0aa2b80851d307b98a70a03))
* rabbit_prelaunch_conf: Load additional Cuttlefish configuration files ([`d75ae242c`](https://github.com/rabbitmq/rabbitmq-server/commit/d75ae242cc181ff070be6bf6bcc2a349e9a6f602))
* rabbit_prelaunch_conf: Remove out-of-date comment ([`893e2b0ce`](https://github.com/rabbitmq/rabbitmq-server/commit/893e2b0ce697bb08872a74560a0046ac15fc942a))
* Only handle SIGHUP and SIGTSTP ([`78e417f45`](https://github.com/rabbitmq/rabbitmq-server/commit/78e417f45ba55d8a57d8ec65af40f6db1c8ff32e))
* rabbitmq_prelaunch: Fix all warnings reported by Dialyzer ([`c30d81656`](https://github.com/rabbitmq/rabbitmq-server/commit/c30d81656dc4b985a320baa267fd17761448761b))
* rabbit_prelaunch_early_logging: Setup all categories early ([`69685fb4f`](https://github.com/rabbitmq/rabbitmq-server/commit/69685fb4f5838da8fd3a7121f39e370144f12c60))
* Fix setting log level to debug ([`2e328af61`](https://github.com/rabbitmq/rabbitmq-server/commit/2e328af611e417f3878cd944bf7fa196c6fd07ad))
* Convert systemd notification to prelaunch steps ([`bc5824e9b`](https://github.com/rabbitmq/rabbitmq-server/commit/bc5824e9bdcc9d1110a8f6eec4eeb42b511d18a5))
* rabbit: Change boot state to `stopping` in prep_stop/1 ([`725182cba`](https://github.com/rabbitmq/rabbitmq-server/commit/725182cba986c2dbc2e3aa27475715ce0782c6eb))
* rabbit: Merge start_apps/2 and start_loaded_apps/2 ([`194586dea`](https://github.com/rabbitmq/rabbitmq-server/commit/194586deae70ce8201274f14946e74f9293d5ccf))
* rabbit_lager: Fix log level being set from the configuration file ([`5062c0211`](https://github.com/rabbitmq/rabbitmq-server/commit/5062c0211d768c230f41dd9a517208644106417d))
* rabbit_lager: Only use "\r\n" with the console backend ([`e3746f560`](https://github.com/rabbitmq/rabbitmq-server/commit/e3746f5606418bf3c174c2e124a968ce2eb9f142))
* rabbit: Fix plugins' run_boot_steps() vs. start order ([`f36a6c9d0`](https://github.com/rabbitmq/rabbitmq-server/commit/f36a6c9d0e213fc54d9b129b712a974174352551))
* rabbit: Change start_apps/2 to call application:ensure_all_started/2 ([`6439c4c75`](https://github.com/rabbitmq/rabbitmq-server/commit/6439c4c7552084a1a9d7994c160b7bd0068625c7))
* rabbit_mnesia_rename: Use the new rabbit_nodes_common:name_type() function ([`5b42f9cd5`](https://github.com/rabbitmq/rabbitmq-server/commit/5b42f9cd5049e372927175e6f9ee998051150699))
* Move all RabbitMQ-specific environment variables to `rabbit_env` ([`96a4edaa7`](https://github.com/rabbitmq/rabbitmq-server/commit/96a4edaa73cc21f5f1fcd21815f54bdc2258f72b))
* rabbitmq_prelaunch: Run rabbit_prelaunch_conf:setup/1 earlier ([`484f49283`](https://github.com/rabbitmq/rabbitmq-server/commit/484f492834358429cb8b972e4cd6ba3083306e47))
* rabbitmq_prelaunch: Fix xref errors ([`29c435e33`](https://github.com/rabbitmq/rabbitmq-server/commit/29c435e3372fa59a03c1425f82df4b0b9b7401a4))
* unit_inbroker_parallel_SUITE: Fix use of `?config()` ([`45017f1d5`](https://github.com/rabbitmq/rabbitmq-server/commit/45017f1d5398d5175c29833cfa8d720fa482f10a))
* rabbit: Notify systemd after marking RabbitMQ as ready ([`842cca3d7`](https://github.com/rabbitmq/rabbitmq-server/commit/842cca3d77a2c9c232df8ccf2bd675a1d4004fdd))
* clustering_management_SUITE: Adapt behavior to pre-prelaunch nodes ([`e98e3f20c`](https://github.com/rabbitmq/rabbitmq-server/commit/e98e3f20c7793984215a085cfe29dee720baf78f))
* rabbit_lager: Use log levels from prelaunch context ([`0432727f1`](https://github.com/rabbitmq/rabbitmq-server/commit/0432727f1d316072389e37883686bab35ba4a0d0))
* Move most of shell scripts to Erlang code ([`d3bd7d769`](https://github.com/rabbitmq/rabbitmq-server/commit/d3bd7d769be5bc50d029af4832c8b0121bd6b5bf))
* Make the list of discovered nodes unique before using it ([`a83d700c0`](https://github.com/rabbitmq/rabbitmq-server/commit/a83d700c0a65a3896cab07184d14ac1089ea388d))
* Make sure peer discovery module is loaded before initialisation ([`7ef5eef85`](https://github.com/rabbitmq/rabbitmq-server/commit/7ef5eef850a78274632b73a79365a059effcd4e4))
* Make default peer discovery retry settings consistent ([`66204ef50`](https://github.com/rabbitmq/rabbitmq-server/commit/66204ef508396c9216d2bbc87fe99df1ed37633c))
* Retry on [some] peer discovery failures ([`30e0b84bd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e0b84bd5d9c9059fefdbb38b1dd07cf1f646bf))
* Classic config peer discovery: conditionally support registration ([`0d93ebcec`](https://github.com/rabbitmq/rabbitmq-server/commit/0d93ebceccd040e79e5b1a5be5bc2c2fbb001a58))
* rabbit_nodes: introduce make/2 for convenience ([`c1f107b00`](https://github.com/rabbitmq/rabbitmq-server/commit/c1f107b00e8c396ba6b2c21559c4373f96ed66b0))
* Integration tess for classic config peer discovery backend ([`d430525a9`](https://github.com/rabbitmq/rabbitmq-server/commit/d430525a9320df3c76b15cf0d4f1c646bcd38d19))
* Log it when schema tables were successfully synced ([`a5378aa8d`](https://github.com/rabbitmq/rabbitmq-server/commit/a5378aa8dcea5b1879af206b07dcc493fa9e17aa))
* Compiles from scratch ([`c6d2e98a1`](https://github.com/rabbitmq/rabbitmq-server/commit/c6d2e98a195013df72d288580d7ca800f16529c3))
* Add a test case that imports definitions on boot ([`e94292c68`](https://github.com/rabbitmq/rabbitmq-server/commit/e94292c68f298a6e9fbc7ca88ad2864374c6f21a))
* Make sure definition import work pool is started before actual import boot step ([`bdf4e1602`](https://github.com/rabbitmq/rabbitmq-server/commit/bdf4e16029e22c2ccbe586a26d70a5a5037b4095))
* Merge pull request #2248 from rabbitmq/mk-concurrent-definition-import ([`72154747b`](https://github.com/rabbitmq/rabbitmq-server/commit/72154747bc078eb89854dffbbf208f97ac857c51))
* Do not export definitions of built-in exchanges ([`367a4c731`](https://github.com/rabbitmq/rabbitmq-server/commit/367a4c73148a6812078fcfd7a545be6ea34817ed))
* fix crashing queues starting up while other node is not fully running ([`364ced0e8`](https://github.com/rabbitmq/rabbitmq-server/commit/364ced0e8160ef7f2401cf8658bcd4478374eb66))
* dynamic_ha_SUITE: Increase the chance of concurrent rebalances ([`3b1bf444e`](https://github.com/rabbitmq/rabbitmq-server/commit/3b1bf444eb306202b2fbbfca2cd625e496bb0892))
* Update erlang.mk ([`b1711b732`](https://github.com/rabbitmq/rabbitmq-server/commit/b1711b732e109433e8446211f3f0bf880a55922f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6652734`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/66527345e2bc7c76465153634575ffb7aebabf35))
* Update rabbitmq-components.mk ([`db4aaee`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/db4aaee072079f9010a0e619903eaff695fed026))
* Update rabbitmq-components.mk ([`9d23768`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/9d23768bc465d393429b36b3842f3e3ea6dc02b6))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`35d5ffc`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/35d5ffc57f666bf557fa10869af48537b24757aa))
* Revert "Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader" ([`0daca1f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/0daca1fd077b748c92c4a4b9cc035cd0de70859b))
* Merge pull request #49 from AntoineGagne/feature/migrate-to-gen-statem-frame-reader ([`2fecb54`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2fecb54f040c9fa065841bc7e593ad9be5cf73cd))
* Merge pull request #48 from bougueil/sasl_outcome_failure_codes ([`91fa24b`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/91fa24bc3718054482baa4efa7e9b5aecd305ec1))
* Update rabbitmq-components.mk ([`4d108d0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4d108d0dfc6b102552c0cd62eaa32c3fc7e60cfc))
* Merge pull request #47 from rabbitmq/rabbitmq-amqp1.0-client-45-2 ([`4340e0d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/4340e0d939f7e4096bb1134e930c86d325821295))
* Merge pull request #46 from rabbitmq/rabbitmq-amqp1.0-client-45 ([`8db0ed6`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8db0ed6aa007ac5c968b73ddbb1c49f1f08cbc17))
* Update rabbitmq-components.mk ([`6e5189e`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/6e5189e4bdf0030cefaec7dd10dbe3c6e01e044c))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6e72c9b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/6e72c9bb1a09d6ee53389d64bda18e1b7da454bf))
* rabbit_amqp1_0_reader: Use `selected_cipher_suite` instead of `cipher_suite` ([`92460dc`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/92460dcee39d4d53fe5762c52bfe405808c52ea5))
* Update rabbitmq-components.mk ([`2cdc8db`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2cdc8dbaf90059df6960de77c88928cb10f725c5))
* Improve handling of errors related to unsiffient permissions ([`92d6534`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/92d653433d4e4e39850140e55d5afde1701669f5))
* Log selected virtual host ([`ef8badd`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/ef8baddb1d1f62e2b5e3d8718214d0f9c037aae4))
* Update rabbitmq-components.mk ([`576f052`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/576f0522a1e2be993bc069780ebb092d5a577709))
* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`a1cb022`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a1cb022f8c2d59fea27e1277237bdf24e6b4962a))
* Merge pull request #30 from skbenraven/patch-1 ([`9fb2c82`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9fb2c82014acba3c67c19655fd5985181a5d3601))
* Update rabbitmq-components.mk ([`6517ec9`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/6517ec9c827c600cd7fcaed568dfb89cd707b1f5))
* Typo fix ([`a2c9bba`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a2c9bba09c0146383d4d710850d5a18774f789ac))
* Update rabbitmq-components.mk ([`bccc2d4`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/bccc2d4bd0e6d0be6c98ccb2b96e750b31430f76))
* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`e1aa25f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e1aa25fdc4ac651f0161cc872c973f74f3ff9493))
* Update rabbitmq-components.mk ([`4941714`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/49417148421b12685c05275baf477956c2eec797))
* Update rabbitmq-components.mk ([`2f7fe1b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/2f7fe1b15b90b34752105cba1428dca3fd639d60))
* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`9ae97b8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9ae97b8542fc7b42d0eb139215ea07f162501700))
* Update rabbitmq-components.mk ([`9285af8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9285af8e824058bd3ab81d96eae775083a696c4c))
* Update rabbitmq-components.mk ([`02998b6`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/02998b6717ed594e1816195ae1179706216f6889))
* Travis CI: Update config from rabbitmq-common ([`9e3fb11`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9e3fb1129a2ea9afe4a26f4d222e2c4d617cb320))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`966c8f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/966c8f238cd6d16961d3d76f29b99978d1a63cac))
* example/README.md: Record the source of those LDIF files ([`839df09`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/839df09ccf44516099efffb0090259edae44c91c))
* rabbit_ldap_seed: Remove trailing whitespace ([`1153005`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/115300550f8dddc3d2c78d8872a4e5e4d5ec5701))
* Explain ([`db4968e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/db4968edbd2be9cf05a7e895b414d95a624dac74))
* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`aa864da`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/aa864da284b611b253607e0ed0d17de838ceeef2))
* Update rabbitmq-components.mk ([`a12e26b`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/a12e26b33eea2f2225b9c4ec82fe13a34045633d))
* Update README.md ([`b4dbce4`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b4dbce4e541cd060d76d51a70795834c28b404d4))
* Update README.md ([`ac32ddd`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/ac32ddd53545a6d01871398762ff3bbb017c234b))
* Update rabbitmq-components.mk ([`b86b3a7`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b86b3a75eaa513f170eb27d00e21b23c31ce0a5d))
* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c3ab7fc`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c3ab7fc801e922a8f445a63c930f92660cfdc33d))
* Update rabbitmq-components.mk ([`cd33c5c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/cd33c5ce0f680fdaedd1378d6bddce8838e56934))
* Update rabbitmq-components.mk ([`2223b2d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/2223b2dfca8d416d8ce6dbdd37add1c734fcc782))
* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`55a1a3e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/55a1a3e13c6455b0004b3c5c54972d7d75d4d9fb))
* Update rabbitmq-components.mk ([`a44ed4e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a44ed4ebd33bff2f6fc1c4c3f106339ce5bc38b5))
* Update rabbitmq-components.mk ([`eae7477`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/eae7477d5bf0c37dd9fc3d7f6d536c54675ed0a0))
* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`6bae2e2`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/6bae2e21622fb0f9c726e42d1b167171f969aecf))
* Update rabbitmq-components.mk ([`d58ccd2`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d58ccd254a3f2d02361e58ab844e6bc055dd6c3a))
* Update rabbitmq-components.mk ([`878d9f6`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/878d9f6e486d87bd30dfea1d452ae1ee96a195aa))
* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c8992de`](https://github.com/rabbitmq/rabbitmq-federation/commit/c8992de866e5826fa384f81a201a01a8b5d18b6c))
* Update copyright (year 2020) ([`cac4459`](https://github.com/rabbitmq/rabbitmq-federation/commit/cac4459c3f5743ac90e7b75350819ae398520a36))
* Update rabbitmq-components.mk ([`a55c955`](https://github.com/rabbitmq/rabbitmq-federation/commit/a55c955a88a6f44c18b55b048458046109cc2ea5))
* Update rabbitmq-components.mk ([`0a4fef3`](https://github.com/rabbitmq/rabbitmq-federation/commit/0a4fef3e1a32474965d450cdb59458a8cbbff25a))
* Merge pull request #106 from rabbitmq/rabbitmq-federation-105 ([`b41833a`](https://github.com/rabbitmq/rabbitmq-federation/commit/b41833a65c9defb84114a1e2687a07309fc7d20b))
* README.md: Add Travis CI badge ([`ce0094a`](https://github.com/rabbitmq/rabbitmq-federation/commit/ce0094a8a6e4acbb3da7b143258f99d9ebac7d90))
* exchange_SUITE: Remove the `binding_recovery` testcase ([`72a9fef`](https://github.com/rabbitmq/rabbitmq-federation/commit/72a9feffb3e0041ee4173f65fb9cdf9b9ec5367e))
* queue_SUITE: Wait for federation in `dynamic_plugin_stop_start` ([`fa30877`](https://github.com/rabbitmq/rabbitmq-federation/commit/fa308778cafa2bb2c751da4c3c1b9e5e03d22e75))
* exchange_SUITE: Bump wait in several testcases ([`b73e5bb`](https://github.com/rabbitmq/rabbitmq-federation/commit/b73e5bbaa367262449ca1f908e6a6bda7630c663))
* exchange_SUITE: Add a wait condition in `dynamic_plugin_stop_start` ([`9b2fa43`](https://github.com/rabbitmq/rabbitmq-federation/commit/9b2fa4345411ec833249ae7b6e3f403b48cf5b1f))
* exchange_SUITE: Review all wait conditions ([`18d93f9`](https://github.com/rabbitmq/rabbitmq-federation/commit/18d93f95e2f83e9564182ab4af85f7f3ea92dd07))
* exchange_SUITE: Improve wait condition in `binding_recovery` ([`59af87a`](https://github.com/rabbitmq/rabbitmq-federation/commit/59af87ac738c1bde6a234cd0b99be229b9041956))
* exchange_SUITE: Wait for federation on the correct node ([`1ecca34`](https://github.com/rabbitmq/rabbitmq-federation/commit/1ecca34b196c417fe63fd5008964d00066a34768))
* exchange_SUITE: Bump a few more timeouts ([`80b15b5`](https://github.com/rabbitmq/rabbitmq-federation/commit/80b15b5cf6e680e28b019359d22061f5d1100a86))
* exchange_SUITE: Throw an exception if wait_for_federation() times out ([`94c4b2e`](https://github.com/rabbitmq/rabbitmq-federation/commit/94c4b2e74d255408f04b7604e87fd38cc6f83782))
* Update erlang.mk ([`7dcdb1d`](https://github.com/rabbitmq/rabbitmq-federation/commit/7dcdb1d17f9c7e1ee1f8157d930d85cd046b133f))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`109a47c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/109a47c266a9561392f761e2e60a0acea2520a4a))
* Update rabbitmq-components.mk ([`1e18506`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/1e1850682d5e020db6a7f7cff616e09c07984c5b))
* Update rabbitmq-components.mk ([`9cd7309`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9cd7309626655c53db907b94043d803be0045434))
* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`86dcca5`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/86dcca55c7e09abdd8ce50b1cd902c92c9f28559))
* Update rabbitmq-components.mk ([`d963b03`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d963b03e0e05287bbf795c8d035e68a4b9a85cf0))
* Update rabbitmq-components.mk ([`99c2a27`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/99c2a279c2d325fa602346eda76e9ccc95472a58))
* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bba72f1`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bba72f15f5cfa57ff399b53997c4d36755404506))
* Update rabbitmq-components.mk ([`bf06ea0`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/bf06ea0bb5d5eccec26deeaf955185240615125b))
* Update rabbitmq-components.mk ([`7983e78`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/7983e7814ad90340995822b7cfed7a82caf2281f))
* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`36472f6`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/36472f6ac3327fa6edd20331bf08d22878cdf5e7))
* Update rabbitmq-components.mk ([`c00379d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/c00379d33801b6a9f6e906d5e3fb665d46c34954))
* Update rabbitmq-components.mk ([`f050894`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f050894f9228c1703776285f7eb2627f765f8ce8))
* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`d7f21c4`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d7f21c4c74e254048828acfcd9c1f015b6d17b78))
* Update rabbitmq-components.mk ([`cdac410`](https://github.com/rabbitmq/rabbitmq-sharding/commit/cdac41029855e8fd0ee0d2982a4910eb094b10ba))
* Update rabbitmq-components.mk ([`1397275`](https://github.com/rabbitmq/rabbitmq-sharding/commit/1397275aaeaefbfc106d0c23604db2c70ccf9cd0))
* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`8c276cc`](https://github.com/rabbitmq/rabbitmq-shovel/commit/8c276cc1776181637788938197db7ae513870d75))
* Update rabbitmq-components.mk ([`61a864c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/61a864cd44ff7f6437212db949a5dccb7fd01b0a))
* Merge pull request #73 from rabbitmq/rabbitmq-shovel-72 ([`763919e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/763919e831d8d39dff7b2705365aede3340fbd84))
* Merge pull request #71 from rabbitmq/shovel-issue-70 ([`fd34b1b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fd34b1b0e515afe3c613ce3ea0e0e6e9bd0977d4))
* Update rabbitmq-components.mk ([`67fe6ab`](https://github.com/rabbitmq/rabbitmq-shovel/commit/67fe6abf4a38a8df059325610681f7e19ce9b2ba))
* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f1e552d`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f1e552d5e4b0ff43c551835b26a99d5f7bcf89f4))
* Update rabbitmq-components.mk ([`0cede53`](https://github.com/rabbitmq/rabbitmq-stomp/commit/0cede53024b74740daf4902b2b4d8db71efc5d60))
* Update rabbitmq-components.mk ([`737b7de`](https://github.com/rabbitmq/rabbitmq-stomp/commit/737b7de8a894aa5445274f0fa0ede6db67ff08aa))
* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`675ad24`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/675ad241dc6f68b0344f8e60a2f53b40db5bd7b1))
* Merge pull request #76 from mgrafl/patch-2 ([`02bf3fe`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/02bf3fea07c33c30486f5751f191d6012a4c1715))
* Update rabbitmq-components.mk ([`a9c4a0a`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a9c4a0a9377c25350f6d14d486a260f4c8305021))
* Update rabbitmq-components.mk ([`04815ef`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/04815efaf0ba870906a456c1e0aef3dc96a67a39))
* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`cdbf606`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/cdbf60605f972f49ad8f49761bb85fe93902e517))
* Update rabbitmq-components.mk ([`5dca9b1`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5dca9b15bac71c9929cc01e39cc66bc2b0d3ecab))
* Update rabbitmq-components.mk ([`0eb5da7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/0eb5da717710e1554b59a9b25a815b8bc1490307))
* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`b3fa808`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b3fa808c6ddc8ca0f86fdb3c50a8a19acaa8006e))
* Update rabbitmq-components.mk ([`7c01231`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/7c01231f1884c1f341ebd8e81a5cdb7e871d7c2c))
* Update rabbitmq-components.mk ([`38adae7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/38adae7303c382ae632c62c0bbfce183d774c709))
* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`f434c791`](https://github.com/rabbitmq/rabbitmq-management/commit/f434c791cad6fd74cc88ffd2452781ce84c86c64))
* rabbit_mgmt_rabbitmqadmin_SUITE: Reset $HOME in end_per_testcase ([`20471273`](https://github.com/rabbitmq/rabbitmq-management/commit/20471273260dd43ee1743672de77d1f9e25bf120))
* rabbit_mgmt_wm_definitions: Adapt call to `rabbit:product_*` ([`71edec03`](https://github.com/rabbitmq/rabbitmq-management/commit/71edec03fe166e2e95d9370ab79e807996d4497e))
* Update rabbitmq-components.mk ([`15aef706`](https://github.com/rabbitmq/rabbitmq-management/commit/15aef706b59eb5aa68344d6c2338891d42d3bf2d))
* Show product info (if available) in the web UI ([`e934c93b`](https://github.com/rabbitmq/rabbitmq-management/commit/e934c93be9851d280408d1aaf43dfab2500e6ef4))
* Merge pull request #805 from rabbitmq/rabbitmq-management-804 ([`c78e3de9`](https://github.com/rabbitmq/rabbitmq-management/commit/c78e3de9aeb670ab24f2997aa80cc0eb34a1e028))
* Merge pull request #803 from rabbitmq/lrb-add-federation-links ([`98112df2`](https://github.com/rabbitmq/rabbitmq-management/commit/98112df27e2264e1d3bdd513f332af235830af52))
* Merge pull request #801 from rabbitmq/rabbitmq-management-800 ([`a5d1fdbd`](https://github.com/rabbitmq/rabbitmq-management/commit/a5d1fdbd967bc7379afe67ab756a16873eb58b35))
* Merge pull request #802 from rabbitmq/lrb-fix-export-python3 ([`3b97821c`](https://github.com/rabbitmq/rabbitmq-management/commit/3b97821c8a319b43cc0ca9faa21ecfaa881a87b5))
* Update rabbitmq-components.mk ([`b01a1111`](https://github.com/rabbitmq/rabbitmq-management/commit/b01a11110ac54bd15ceaea7fd63c48b4a75eee84))
* Use rabbit_ct_helpers:await_condition/2 to detect rate changes ([`4a508e4e`](https://github.com/rabbitmq/rabbitmq-management/commit/4a508e4e8ce0e9ca50c8497d5562e52a0f26a2bc))
* Merge pull request #797 from rabbitmq/rabbitmq-management-794 ([`be748686`](https://github.com/rabbitmq/rabbitmq-management/commit/be7486863d80754aa14829ac61be52b7ab714cba))
* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`17853e3`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/17853e35ad114ee3791cdcd1646845a5da370d86))
* Update rabbitmq-components.mk ([`1c4b5f4`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1c4b5f479fa242e383f1ea4d4023e78805ddd3bd))
* Bump versions across a number of deps ([`0f6e99d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/0f6e99d28690d7638d167fe7dc94b6463744459d))
* Merge pull request #34 from Aakcht/grafana_change_color_labelling ([`0539d90`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/0539d9005920e3e1265b3a14fe760231d736b05b))
* Simplify ([`8680834`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/86808342ef7570e3db7c0100fffbd76f7eddc6a6))
* Explain that the endpoint is at /metrics ([`a578ace`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a578aceed2e9e4885587e4e909b9010273d43e9c))
* Merge pull request #35 from rabbitmq/rabbitmq-management-800 ([`b6d08fb`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b6d08fb49f3fffb5fa13ac293d65eaa90d7028e7))
* Update rabbitmq-components.mk ([`02f84a1`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/02f84a1c4ba6afaa30f23f304f5f0b1531aa3f2d))
* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`5d30390`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/5d30390becdd74a64cf906c588805adba8b26c5f))
* Update rabbitmq-components.mk ([`b9454f3`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b9454f3411787d158bb30b8322e5655fd14097fc))
* Update rabbitmq-components.mk ([`28fb3e0`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/28fb3e06a105e54be1d42b3d9d5e5ec6d6402e14))
* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bca11e0`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/bca11e0a0a2587c366455eafa8d1fd3751f43ae3))
* Update rabbitmq-components.mk ([`7872883`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7872883dff423eb3d9ec2aba982de711de483d7f))
* Update rabbitmq-components.mk ([`8307897`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/830789728e1705240cb9240139fcaca7c7ff0094))
* Update copyright (year 2020) ([`7adeac1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7adeac121d34d7d0759377209e7a1c6fa0f4f0df))
* Fix timing sensitive test ([`f49bb50`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f49bb5055f9e0b3b22c955903ffff0dd124532e8))
* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`bd0f4ef`](https://github.com/rabbitmq/rabbitmq-top/commit/bd0f4ef83e4af8f9f7891ba9b192d94932f9da00))
* Update rabbitmq-components.mk ([`1e79c7a`](https://github.com/rabbitmq/rabbitmq-top/commit/1e79c7a32d0d31a7183aa50ab4946b6e5faddde8))
* Update rabbitmq-components.mk ([`ef333aa`](https://github.com/rabbitmq/rabbitmq-top/commit/ef333aaa23d1282e7f30f2e9476c47231a2af3a1))
* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`0cd6dfc`](https://github.com/rabbitmq/rabbitmq-tracing/commit/0cd6dfc084e4168d45a561cea616d8293b35e4e7))
* Update rabbitmq-components.mk ([`3374004`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3374004c7c54db1e8b2acf819c88489df9f575ba))
* Update rabbitmq-components.mk ([`88b502a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/88b502af47b43c94839b9829ecd5b3299cb1744a))
* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`a27c334`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a27c33449eb3d6a8ea3651138db810135fda671d))
* Update rabbitmq-components.mk ([`1081685`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/1081685491ce62b753cffb5721d8db4368f1d070))
* Update rabbitmq-components.mk ([`bf1868a`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/bf1868ad5933e476ec418a68f5125817e894c60f))
* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`06d1733`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/06d1733036a9bf794e812a1e27dc1ce00ec3075f))
* Update rabbitmq-components.mk ([`05ce782`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/05ce782bd0a1d552f94b0535ac36b534d3b32ce9))
* Update rabbitmq-components.mk ([`68f3ada`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/68f3ada6c471ae2b4bd601c02149af838bb3b5f6))
* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`1349133`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/134913353b43585dafa786381a026a5704ad3225))
* Update rabbitmq-components.mk ([`28f6b33`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/28f6b33c3d49bb0c177125d48008321f874590c5))
* Update rabbitmq-components.mk ([`69499ad`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/69499ad1d03316842f22628d4a5973e8effd684c))
* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`45cd06e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/45cd06eebf416fde1070a3dc1463c2229a2b5a33))
* Update rabbitmq-components.mk ([`3c03ecd`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3c03ecd4066339031961443d7520afcebf29f946))
* Update rabbitmq-components.mk ([`9e3b253`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/9e3b253fd38a214a7b25fde7fb763a2755daaf92))
* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`5eae0ff`](https://github.com/rabbitmq/rabbitmq-aws/commit/5eae0ff4454e2f1a70b80f1fe9a101707af3d3e7))
* Update rabbitmq-components.mk ([`a9149a8`](https://github.com/rabbitmq/rabbitmq-aws/commit/a9149a88009f059be92b816384d291a768c7f794))
* Update rabbitmq-components.mk ([`648f8bb`](https://github.com/rabbitmq/rabbitmq-aws/commit/648f8bb15283267fe32f694bc1d41a438fb2c235))
* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`04d06a3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/04d06a3a71fd4760c49e1ee48a50ccd6f621ff7d))
* Update rabbitmq-components.mk ([`72cb0f8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/72cb0f821586b8885c9d68fabcc7cc68e3fbb7d5))
* Update rabbitmq-components.mk ([`8f8dffa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/8f8dffad99569bb0984efe370192bd390f246a5c))
* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`8e0064f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/8e0064fddc7602aabe06aa9d9055c7caffbed63b))
* Update rabbitmq-components.mk ([`2b562ff`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/2b562ff5b2cce77cf4331817fe721b8d66fb6c18))
* Update rabbitmq-components.mk ([`042c1a5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/042c1a552321d062eb483e8810cad1ca7e6af05e))
* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`1bfac8e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/1bfac8e8eb22fc63a80e6a0fc710f6e7e8e41ea0))
* Update rabbitmq-components.mk ([`81532c8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/81532c8e4b9c226977bd1a21c8e742dd0ec04de7))
* Update rabbitmq-components.mk ([`0876e7e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0876e7e831e3a90700b75851c5d270b2c1f33633))
* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`7b44f1d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b44f1d0d1c23f9b93005518493a5b8aa63e8fa7))
* Update rabbitmq-components.mk ([`279f738`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/279f738f548a1c92c2ce9a34bb58d5cf1647d414))
* Update rabbitmq-components.mk ([`7b91267`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b91267064e7127f7f809c3777487fe59f0e2a24))
* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update rabbitmq-components.mk ([`c332d65`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c332d653d424b7dd8cb3a82e1a2d0b89433a52a6))
* Update rabbitmq-components.mk ([`0c1f4aa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/0c1f4aaecc60cbb1fe5b48cdf78dbf6dd5dc50bf))
* Update rabbitmq-components.mk ([`8049090`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/80490907b4fa3ebf2fe0eaa4e94e636cc565147a))
* init-etcd.sh: add /usr/sbin to PATH ([`2fb5ce8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/2fb5ce8fb52af69e757a0850a33cfff0638a5439))
* Remove an outdated example ([`7bdf67a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/7bdf67a9f2a8908d7e33a165b5f95e3632cf889b))
* Merge pull request #25 from rabbitmq/rabbitmq-peer-discovery-etcd-22 ([`b19ce5d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b19ce5dd568efa3aa947271af653ee58058e54f1))
* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

* Add package changelog entries for 3.8.4-beta.1 ([`3a9e2b8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3a9e2b8636357c2a89cd12d7ce7d02c2cc82f857))
* Update rabbitmq-components.mk ([`901c3b3`](https://github.com/rabbitmq/rabbitmq-server-release/commit/901c3b37524a8a95d90286ce959f4dddcb82dc05))
* Merge pull request #130 from nicolasbock/watch ([`615d95a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/615d95a77bb24d745993e3a5daabd4baf7437698))
* Update rabbitmq-components.mk ([`50a32d9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/50a32d99e3fdfc8ebf0f0980208c160eb1885974))
* Update rabbitmq-components.mk ([`ec86583`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ec865833e299ab9a10b22b1c699eec1a8d1da564))
* Travis CI: Restore correct configuration (3.8.x) ([`a9e987b`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9e987b2ffb5acb2397a4fadee602a650bf69449))
* Debian: Bump minimum required Elixir to 1.8.0 ([`1ea0461`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1ea04617b4482966178d123d296f3e6cb2743766))
* packaging: Don't load rabbitmq-env from init scripts ([`7b2eb0f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7b2eb0f60434244cbed4e5d855d10129bcb582aa))
* Makefile: Don't copy rabbit's `ebin` and `priv` dirs to install dir ([`18e8260`](https://github.com/rabbitmq/rabbitmq-server-release/commit/18e8260a33d506f306a3d8e82948893c4de1e72f))
* Makefile: cuttlefish(1) is gone ([`332dd77`](https://github.com/rabbitmq/rabbitmq-server-release/commit/332dd77ace4bd425a5b72703a52f2df491c06a6d))
* Allow operator to disable iptables client blocking ([`e3ebb49`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e3ebb49dd1871a7459f8272eb10395bbca84f7e6))
* Do not use tar flags for reproducible builds on macOS ([`7632806`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7632806ea0df8bc14c995dfa308386013493f30d))
* packaging: Remove standalone package ([`4f7f105`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4f7f1059fc5859c555c8c972e0edde8a3705e684))
* Makefile: Improve Hex cache export ([`7186a11`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7186a1109535a3cf8fa913f839996d890d447dad))
* Update erlang.mk ([`f60f6c0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f60f6c0dab0201ff03e7698a7ce53267ca2c3bfd))
