# Changes since RabbitMQ 3.8.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.3`:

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

Commits since `v3.8.3-rc.2`:

* Travis CI: Update config from rabbitmq-common ([`41c4597`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/41c459759b9f019f95c4103e05e81b55a7da987b))
* Update erlang.mk ([`91a861f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91a861f87cfdf2add734b32c842558831c27db15))
* Update rabbitmq-components.mk ([`1e5ca41`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/1e5ca4139efd0e634e267a4f6d64732ab5392db9))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`6480fa4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6480fa4a0c6a56337c91af74c3bddd2128d411ae))
* Makefile: Include Erlang.mk plugins ([`60a533f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/60a533fc23cbacc55dd3bededfd9a25b4036e3ee))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Travis CI: Update config from rabbitmq-common ([`9e3fb11`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9e3fb1129a2ea9afe4a26f4d222e2c4d617cb320))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`966c8f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/966c8f238cd6d16961d3d76f29b99978d1a63cac))
* example/README.md: Record the source of those LDIF files ([`839df09`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/839df09ccf44516099efffb0090259edae44c91c))
* rabbit_ldap_seed: Remove trailing whitespace ([`1153005`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/115300550f8dddc3d2c78d8872a4e5e4d5ec5701))
* Explain ([`db4968e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/db4968edbd2be9cf05a7e895b414d95a624dac74))
* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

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

* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Update copyright (year 2020) ([`7adeac1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7adeac121d34d7d0759377209e7a1c6fa0f4f0df))
* Fix timing sensitive test ([`f49bb50`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f49bb5055f9e0b3b22c955903ffff0dd124532e8))
* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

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

Commits since `v3.8.2`:

* Travis CI: Update config from rabbitmq-common ([`41c4597`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/41c459759b9f019f95c4103e05e81b55a7da987b))
* Update erlang.mk ([`91a861f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/91a861f87cfdf2add734b32c842558831c27db15))
* Update rabbitmq-components.mk ([`1e5ca41`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/1e5ca4139efd0e634e267a4f6d64732ab5392db9))
* Makefile: Add rabbit_common to $BUILD_DEPS ([`6480fa4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/6480fa4a0c6a56337c91af74c3bddd2128d411ae))
* Makefile: Include Erlang.mk plugins ([`60a533f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/60a533fc23cbacc55dd3bededfd9a25b4036e3ee))
* Git: Sync .gitignore from master ([`daae3c2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/daae3c21c135edf97dd650ef253e27fc9834b213))
* Update rabbitmq-components.mk ([`5966dcf`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/5966dcfd68baf27a7074a270f9d5e7de616e4ba1))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.3`:

* Update erlang.mk ([`b953224`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b95322402bf47bb815a76c14b70eea68a823232d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.3`:

* Update erlang.mk ([`d63832a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d63832a85586ae27e74633516442cf14076cceeb))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.3`:

* Update erlang.mk ([`d8fe91f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d8fe91fcadfec3f42db0f78fe52ec1ac15a77b00))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.3`:

* Travis CI: Update config from rabbitmq-common ([`9e3fb11`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9e3fb1129a2ea9afe4a26f4d222e2c4d617cb320))
* system_SUITE: Setup slapd(8) at the beginning of the testsuite ([`966c8f2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/966c8f238cd6d16961d3d76f29b99978d1a63cac))
* example/README.md: Record the source of those LDIF files ([`839df09`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/839df09ccf44516099efffb0090259edae44c91c))
* rabbit_ldap_seed: Remove trailing whitespace ([`1153005`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/115300550f8dddc3d2c78d8872a4e5e4d5ec5701))
* Explain ([`db4968e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/db4968edbd2be9cf05a7e895b414d95a624dac74))
* Merge pull request #120 from rabbitmq/ldap-gsuite-171933299 ([`57a88cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/57a88cd516865aa4583895ba1f9921f442672acc))
* Update erlang.mk ([`9377b5f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9377b5f53532c080caea3dceeb2cffa6af8fff52))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.3`:

* Merge pull request #45 from rabbitmq/rsa_keys ([`8634fd0`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/8634fd02e42ac8ee884f7020dfc2e4e910ea87f0))
* Update erlang.mk ([`b81d102`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b81d1027ac7176703c24f7a6cffc46c89b6c7d67))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.3`:

* Update erlang.mk ([`8f77bf2`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8f77bf267a1370f6a6da12433019032f7c9ec571))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`3edc2d9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3edc2d9073b0710714c40faaa929e8b5e5d11a21))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`2e5ad03`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/2e5ad0323a208c0b25049a6e73c5fb9e90d798dd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.3`:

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

* Update erlang.mk ([`426aafe`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/426aafe7e3cf8818df0ad0e8d16e3331c3742833))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`b5f56cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b5f56cf4f4fd104c4a962c4d41a86f7789455bec))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`61b3725`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/61b37255ce08b34e97d9d5acb8838a315081dc84))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.3`:

* Update erlang.mk ([`79ff15b`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/79ff15b0c74b8a2d649c9a91ef5fc0e9b3475c81))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.3`:

* Update erlang.mk ([`df1fe8e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/df1fe8e2670db3f138117d06c38df699eb40e648))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.3`:

* Merge pull request #69 from rabbitmq/rabbitmq-shovel-68 ([`a14e27c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a14e27ce624d55f2e7b6259af8eec80afbcca5fa))
* Update erlang.mk ([`d8e0cea`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d8e0cea33cb89ba51130588ed87bbff5424554e0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.3`:

* Cuttlefish schema: comment edits ([`9b6c743`](https://github.com/rabbitmq/rabbitmq-stomp/commit/9b6c743529142948d0824bb97e228b808e71c4ed))
* Merge pull request #146 from gor181/stomp-default-nack-requeue ([`2ad91fb`](https://github.com/rabbitmq/rabbitmq-stomp/commit/2ad91fb596dba998a609ced36d507a2d3c974c7a))
* Update erlang.mk ([`b4b622f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b4b622f63a98098c415d3313bfe42ae3d4ca2f83))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.3`:

* Update erlang.mk ([`3449b34`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3449b340b86867087f1eb4a2ce902a3ad2c64254))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.3`:

* Update erlang.mk ([`a457156`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a45715610ac69ff2be1269fb6e66ecb8af9dd2f0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd30c8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8fd30c802cb25caf6d761b6fbe9df45136745804))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.3`:

* Merge pull request #793 from rabbitmq/rabbitmq-management-785 ([`d687837f`](https://github.com/rabbitmq/rabbitmq-management/commit/d687837fb639211a86e3f72e8cefa84277b0d633))
* Merge pull request #791 from rabbitmq/rabbitmq-management-787 ([`c980edbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c980edbc6989c1928663b44a1b6508d44049e138))
* Merge pull request #788 from rabbitmq/db-cache-gc ([`3fcac505`](https://github.com/rabbitmq/rabbitmq-management/commit/3fcac5051a2db6186eee46a326b5fc4930ba222f))
* Revert "Merge pull request #789 from rabbitmq/rabbitmq-management-787" ([`e8527f0f`](https://github.com/rabbitmq/rabbitmq-management/commit/e8527f0ffc9f8b45955da3151fc43d0a19e72cb5))
* Merge pull request #789 from rabbitmq/rabbitmq-management-787 ([`29dd5f1a`](https://github.com/rabbitmq/rabbitmq-management/commit/29dd5f1a17b8d31e150a8bba4902732d9ecaace5))
* rabbitmqadmin: update shebang to run on Python 3 by default ([`60205ece`](https://github.com/rabbitmq/rabbitmq-management/commit/60205ece09f2b921bf45cad1d4e99f430ca84233))
* Update erlang.mk ([`ea1fc749`](https://github.com/rabbitmq/rabbitmq-management/commit/ea1fc749c097c7f3971375d9d04629a249343286))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.3`:

* Update erlang.mk ([`4124e9d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/4124e9dce516036a63033b9b6fedd1585bab22b1))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.3`:

* Update erlang.mk ([`6d28282`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/6d2828279cc0d9c43c913e07ab92b405da99810f))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.3`:

* Update copyright (year 2020) ([`7adeac1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7adeac121d34d7d0759377209e7a1c6fa0f4f0df))
* Fix timing sensitive test ([`f49bb50`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/f49bb5055f9e0b3b22c955903ffff0dd124532e8))
* Merge pull request #40 from rabbitmq/rabbitmq-shovel-68 ([`9df66a1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/9df66a1225246b78a324858958b964bcb4ef06ee))
* Update erlang.mk ([`b6d3623`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b6d36234750c89b7997fa56e9a4af882bed859a9))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.3`:

* Update erlang.mk ([`3ae7a0b`](https://github.com/rabbitmq/rabbitmq-top/commit/3ae7a0bcf7f3e54d158d5be7266812ed8dcc98c1))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.3`:

* Update erlang.mk ([`d504076`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d504076cde7311f651077141f557c792e67731d5))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff898d3`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ff898d32a5e1a3e25edfde7824c5b8562cd6b304))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`dcceccf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dcceccf4c385dbe2227b267ffe3eb6f1911b7e7a))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.3`:

* Update erlang.mk ([`d61061e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d61061e22a9d6b9b876cfe0d89068a10f56d3cd0))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.3`:

* Update erlang.mk ([`8fd8280`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/8fd82802783c49009773b047b5226d42cf68a6df))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`ff1fa7b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ff1fa7bce1964cfb1540fd87fcfd7efb218c5cd1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.3`:

* Update erlang.mk ([`2096d13`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/2096d130c88aa5a55f4fd1506e42f11838b0a87f))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.3`:

* Update erlang.mk ([`e0b0322`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e0b0322b578f732fd15a9f8a4dfa9f4a219bacda))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.3`:

* Update erlang.mk ([`bff791c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/bff791ca9645b9007c7a4ec524837e4dac187468))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.3`:

* Update erlang.mk ([`5ed1d6f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5ed1d6fa74a8780270a35110b6e6907c00b8268c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.3`:

* Update erlang.mk ([`a65467c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a65467c96f11ef5cecb62cddf19d7aa29a9907b4))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.3`:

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
