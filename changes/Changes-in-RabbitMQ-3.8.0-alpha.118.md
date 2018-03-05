# Changes since RabbitMQ 3.7.1-beta.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.3`:

* Revert "rabbitmq-early-test.mk: Start common_test node with `-hidden`" ([`7a05806`](https://github.com/rabbitmq/rabbitmq-common/commit/7a058063476aa04e18c895641e642406e7564db7))
* rabbitmq-early-test.mk: Start common_test node with `-hidden` ([`4f9828b`](https://github.com/rabbitmq/rabbitmq-common/commit/4f9828b36f608e8fd97f49ed82d0c01f9aed6ce4))
* Update erlang.mk ([`09e1324`](https://github.com/rabbitmq/rabbitmq-common/commit/09e1324400d20e72b86ee81d75e99dec97e0565b))
* Update erlang.mk ([`9ff69ce`](https://github.com/rabbitmq/rabbitmq-common/commit/9ff69ce68b20682f8c78a919199f75b09d2095a5))
* Handle {ongoing_change_to, NewValue} responses from net_kernel:set_net_ticktime/2 ([`cf78ab8`](https://github.com/rabbitmq/rabbitmq-common/commit/cf78ab80653e1e5cfe06be79288f83d4cee5798e))
* rabbit_net: Ignore Dialyzer warnings in socket_ends() and unwrap_socket() ([`0fd64d7`](https://github.com/rabbitmq/rabbitmq-common/commit/0fd64d76e28696977c716ee712631d176b594038))
* Explicitly ignore return values we don't care about ([`27a7bd3`](https://github.com/rabbitmq/rabbitmq-common/commit/27a7bd3434b131eef268ff090dc2e70cc774a0c0))
* lager_forwarder_backend: Fix spec of #state{} ([`9956655`](https://github.com/rabbitmq/rabbitmq-common/commit/995665520267e9122f82175826c842fcd36abe11))
* rabbitmq-build.mk: Only add rabbitmq-cli to compiler path for plugins ([`774c80d`](https://github.com/rabbitmq/rabbitmq-common/commit/774c80d20383e53e2d81e9c69aa8c44ccf901d3c))
* vm_memory_monitor: Fix spec of get_cached_process_memory_and_limit() ([`3995541`](https://github.com/rabbitmq/rabbitmq-common/commit/399554191d3ab5f992477b429e86aca9535a2920))
* gen_server2: Document that terminate() doesn't return ([`fe02fc1`](https://github.com/rabbitmq/rabbitmq-common/commit/fe02fc15d4665d574edd9afd053dc421f9048279))
* rabbit_core_metrics: Fix return values of several functions ([`5949072`](https://github.com/rabbitmq/rabbitmq-common/commit/5949072a7b06e37f260e8a640aa439b9db3feef2))
* rabbit_log: Document that handle_damaged_io_system() doesn't return ([`874ebf0`](https://github.com/rabbitmq/rabbitmq-common/commit/874ebf07318aac14242b609fca90ea1a641ba2da))
* rabbit_misc: Fix specs of rpc_call() and get_gc_info() ([`36c710e`](https://github.com/rabbitmq/rabbitmq-common/commit/36c710e23a07e4c6fdea66d108a75c033dabbfb0))
* rabbit_heartbeat, rabbit_writer: system_terminate() doesn't return ([`6236426`](https://github.com/rabbitmq/rabbitmq-common/commit/623642617bb84e165e4a889c8e50bb9f58b3922e))
* supervisor2: #state.dynamics can be 'undefined' ([`04203d5`](https://github.com/rabbitmq/rabbitmq-common/commit/04203d5b5d2768d80107c611619c437d50cc7f48))
* Explicitly ignore return values we don't care about ([`07e1a97`](https://github.com/rabbitmq/rabbitmq-common/commit/07e1a977954cbea807137a477ac211cb4fc1c620))
* worker_pool_worker: Fix set_timeout() specifications ([`1fa2945`](https://github.com/rabbitmq/rabbitmq-common/commit/1fa29459b11fba8b7f3bdc212657d6337f791c66))
* app_utils: Document explicitly anonymous functions which throw exceptions ([`2eb13af`](https://github.com/rabbitmq/rabbitmq-common/commit/2eb13afbcc5f0c776bf4894ef4b963f128713458))
* .gitignore: Ignore PLT files from Dialyzer ([`1026200`](https://github.com/rabbitmq/rabbitmq-common/commit/102620070dae3c79957e24b540f895f44670cf37))
* ssl_compat: Restore Dialyzer attribute now that `code_version` works with it ([`babe732`](https://github.com/rabbitmq/rabbitmq-common/commit/babe7325fa51267aaece10dfa9b144b3817c15fb))
* code_version: Handle `-dialyzer` attributes ([`1193862`](https://github.com/rabbitmq/rabbitmq-common/commit/1193862c8f4902041fc905f45e1cbd38a039dd14))
* rabbitmq-tools.mk: Move `rabbitmq-components.mk`-related targets there ([`db1c752`](https://github.com/rabbitmq/rabbitmq-common/commit/db1c7529771de0df8cfb14f915d7c67a411e7581))
* rabbitmq-components.mk: Compare branch names before updating `rabbitmq-components.mk` ([`2a9ff77`](https://github.com/rabbitmq/rabbitmq-common/commit/2a9ff773daa164f5f0f7ae79888104bb2928f9de))
* Update cowboy to 2.2.2 ([`d16fbf0`](https://github.com/rabbitmq/rabbitmq-common/commit/d16fbf0e227e7aeb4bb94562ef378289cc66549e))
* Revert "ssl_compat: Silence Dialyzer warning about ssl:connection_info/1" ([`bb75c3a`](https://github.com/rabbitmq/rabbitmq-common/commit/bb75c3aecbd0f9e4428a88d76969a58b6d63c411))
* .gitignore: Ignore PLT files ([`3aa619e`](https://github.com/rabbitmq/rabbitmq-common/commit/3aa619e9ef81cfe6db0c776e6cd829ce234a7881))
* rabbitmq-components.mk: Fix $(possible_base_rmq_ref) value ([`8bd8ce9`](https://github.com/rabbitmq/rabbitmq-common/commit/8bd8ce9151dfc85d7b82e54e4abf0fb9b963b05c))
* Revert "Extend amqqueue record to include queue type" ([`e564cb3`](https://github.com/rabbitmq/rabbitmq-common/commit/e564cb3922215a562314c4f1edaee8535ad3f8a0))
* Extend amqqueue record to include queue type ([`fab3d04`](https://github.com/rabbitmq/rabbitmq-common/commit/fab3d04c8d96ff623abfce43fa0922cfd7a2e8c7))
* Bump (c) year ([`ffda1dd`](https://github.com/rabbitmq/rabbitmq-common/commit/ffda1ddebe3475f8dfa5f1e6c4f389a56d3771a3))
* Travis CI: The base branch may become v3.8.x one day ([`1c64601`](https://github.com/rabbitmq/rabbitmq-common/commit/1c64601532b78cdc4e103e821851eaf4f8b24fec))
* Peer discovery backend: add an optional init callback ([`9b4b327`](https://github.com/rabbitmq/rabbitmq-common/commit/9b4b327a7d5be15ac7da8fb8a6298929d419cb0c))
* Add a macro to identify processes in Looking Glass ([`e5fd2d4`](https://github.com/rabbitmq/rabbitmq-common/commit/e5fd2d4ea4cd3567723e02262eb544df62e41f24))
* rabbitmq-components.mk: check-rabbitmq-components.mk is always successful for rabbitmq-common ([`d229a1e`](https://github.com/rabbitmq/rabbitmq-common/commit/d229a1ec17856eee18c82c02c1fcdb270eaf2b85))
* ranch_proxy_protocol 1.4.4 ([`fa6cf9d`](https://github.com/rabbitmq/rabbitmq-common/commit/fa6cf9d171e54872ced815c6ca73bb69106abec2))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.4-rc.4`:

* Handle bump_reduce_memory_use info message ([`b47a77256`](https://github.com/rabbitmq/rabbitmq-server/commit/b47a77256d49b1eff4e72219b7d5e59b82815496))
* Update erlang.mk ([`3c5b279fc`](https://github.com/rabbitmq/rabbitmq-server/commit/3c5b279fcf5943e60efac551c9f0ee297d614d07))
* Update erlang.mk ([`7eab12c93`](https://github.com/rabbitmq/rabbitmq-server/commit/7eab12c93e0c04000a4cfcac327fb492d26a9a71))
* Log a message when we fall back to randomized startup delay ([`92b1de663`](https://github.com/rabbitmq/rabbitmq-server/commit/92b1de6630d299415feb4fe863d5db0b06142e8d))
* Correct generated randomized startup delay range key ([`a92f15030`](https://github.com/rabbitmq/rabbitmq-server/commit/a92f15030b7a5c8fd70fa4eb1da64ef23cc8f575))
* Test RABBITMQ_var vs var behaviour when using rabbitmq-env.conf ([`c364f9e55`](https://github.com/rabbitmq/rabbitmq-server/commit/c364f9e5539c5c1a9a89f2968e6100934171e076))
* Remove merge artifact ([`f38e9c4f4`](https://github.com/rabbitmq/rabbitmq-server/commit/f38e9c4f44892ee6fb4c78d51e7124e20a6de61a))
* Make maximum number of Erlang atoms configurable via env ([`c182d5129`](https://github.com/rabbitmq/rabbitmq-server/commit/c182d51294dd560877ad98a250015869b8f8015b))
* Make maximum number of Erlang processes configurable via env ([`3e7f271a2`](https://github.com/rabbitmq/rabbitmq-server/commit/3e7f271a2f6c49e37170a1169d2c495f4983029b))
* Address minor issues discovered in rabbit_config ([`0f023e97e`](https://github.com/rabbitmq/rabbitmq-server/commit/0f023e97eb712e4989b47cb201a6a4838c985c63))
* Support kernel.net_ticktime in Cuttlefish configuration ([`be6aedf52`](https://github.com/rabbitmq/rabbitmq-server/commit/be6aedf52a96644345626bfc84e09ff9532a0383))
* Revert "Final merge of rabbitmq-server-1508 to master" ([`3464acd33`](https://github.com/rabbitmq/rabbitmq-server/commit/3464acd336bad5b1ed869bddd0c1e610ee96712a))
* Revert "Merge rabbitmq-server-1508 to master" ([`1ccb20e33`](https://github.com/rabbitmq/rabbitmq-server/commit/1ccb20e33c1e30a25e70392a45ec2da6ab0e6078))
* Fix line continuation ([`847b118e5`](https://github.com/rabbitmq/rabbitmq-server/commit/847b118e5355277d25b219fe033d471162d43247))
* Add line continuation ([`ae7799ab0`](https://github.com/rabbitmq/rabbitmq-server/commit/ae7799ab03060bcb666955835f6346e1be79ad45))
* Remove unused -nodename argument to erl, ensure that RABBITMQ_NAME_TYPE is used correctly in Windows batch files ([`6bfe5393a`](https://github.com/rabbitmq/rabbitmq-server/commit/6bfe5393ae252d06511599b3e6753d8767af00ab))
* Cosmetics ([`457caeee2`](https://github.com/rabbitmq/rabbitmq-server/commit/457caeee2a7ed231eb8322454d14577c813f1d17))
* rabbit_router:match_bindings/2 optimize (uses ets:select directly); improves rabbit_exchange_type_headers, should improves rabbitmq_jms_topic_exchange too ([`6ff1fb788`](https://github.com/rabbitmq/rabbitmq-server/commit/6ff1fb788a795a08dd98b5c925e44422886691ad))
* Example file does not match the correct syntax ([`5b7615cb7`](https://github.com/rabbitmq/rabbitmq-server/commit/5b7615cb7ecfa93856391cdc747a9005b863d0d5))
* Add delegate_count to Cuttlefish schema ([`fd35b2838`](https://github.com/rabbitmq/rabbitmq-server/commit/fd35b2838cd32af8a0a914666b6418db4283d2bd))
* Add DIST_PORT settings to Windows batch files ([`0cd2fbdda`](https://github.com/rabbitmq/rabbitmq-server/commit/0cd2fbdda7e9dea7cd651020478d5981e714ad44))
* Update rabbitmq-components.mk ([`2fbece4d3`](https://github.com/rabbitmq/rabbitmq-server/commit/2fbece4d3c0ebc539ff5adf193dcdf06dbc35df0))
* Update rabbitmq-components.mk ([`556d5093b`](https://github.com/rabbitmq/rabbitmq-server/commit/556d5093b5f654c276f3b40cacdaabe10864dd42))
* Revert "Merge rabbitmq/rabbitmq-server#1486 to master" ([`30e221dcd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e221dcdde35ade51ec5ad6b3542cc65f6937c5))
* Use port 35672 instead of 55672 ([`eb1a45f1b`](https://github.com/rabbitmq/rabbitmq-server/commit/eb1a45f1bc5b84aa6940a3105a8cc4906d9b4e3b))
* Add a missing line continuation ([`1e6bb9d65`](https://github.com/rabbitmq/rabbitmq-server/commit/1e6bb9d65b632ebc924b56314cdd6a4ec544dc84))
* Specify dist port range ([`1930b7215`](https://github.com/rabbitmq/rabbitmq-server/commit/1930b72158235e0c7354ab60202a7cf97a2cbb76))
* README updates ([`2a83799a1`](https://github.com/rabbitmq/rabbitmq-server/commit/2a83799a1d92676e9afe7085dbeba9aa88216736))
* Quick typo fix ([`cbc41fc54`](https://github.com/rabbitmq/rabbitmq-server/commit/cbc41fc54c2e0809e4783fd7fba70b8b11f1002f))
* Update rabbitmq-components.mk ([`d92c1959a`](https://github.com/rabbitmq/rabbitmq-server/commit/d92c1959a6fe7797861c8783465660c4e46bcae8))
* Revert "Declare a quorum queue using the queue.declare method" ([`b61c1913a`](https://github.com/rabbitmq/rabbitmq-server/commit/b61c1913a65eb73b04a1c535a5deacac73bed33f))
* Update rabbitmq-components.mk ([`08c53a4cd`](https://github.com/rabbitmq/rabbitmq-server/commit/08c53a4cd1d1c4074004631b046bbbaba9acec3d))
* typo ([`8fb6e542b`](https://github.com/rabbitmq/rabbitmq-server/commit/8fb6e542b2f53035220a1bef4e7c85db2caaea39))
* Update rabbitmq-components.mk ([`e74df9f8d`](https://github.com/rabbitmq/rabbitmq-server/commit/e74df9f8d6009543088da5096f6ba97e49cc417e))
* Declare a quorum queue using the queue.declare method ([`838656c35`](https://github.com/rabbitmq/rabbitmq-server/commit/838656c351f7259feac79f73545d96f04cc5c2c2))
* Make sure rabbit_misc:pmap callbacks do not throw. ([`04f0b1359`](https://github.com/rabbitmq/rabbitmq-server/commit/04f0b135931ae699d9fbd7a26ee928347df945c6))
* Add a README for ./docs ([`0b1417dfe`](https://github.com/rabbitmq/rabbitmq-server/commit/0b1417dfe70ef92121077507d6508a5c7d757bc2))
* Make sure this user is actually passwordless ([`ee4e68759`](https://github.com/rabbitmq/rabbitmq-server/commit/ee4e6875904bd0f643880c0de34e6c80a082445f))
* rabbitmq.conf.example: 3.7.x uses 10 TLS acceptors by default ([`e65d425c4`](https://github.com/rabbitmq/rabbitmq-server/commit/e65d425c45fabc0642405fdd578e99d2c9708405))
* rabbitmq.conf.example: update MQTT keys related to anonymous connections ([`382e588e9`](https://github.com/rabbitmq/rabbitmq-server/commit/382e588e9fcee030e75dd147be7798a94ceb8360))
* rabbitmq.conf.example: re-arrange and edit logging configuration ([`a16362a75`](https://github.com/rabbitmq/rabbitmq-server/commit/a16362a75af07dcb75eecf783448d8f85cb0b7f8))
* Improve test coverage for rabbit_auth_backend_internal:set_tags/3 ([`f5107fb3f`](https://github.com/rabbitmq/rabbitmq-server/commit/f5107fb3f973a7384c0c716f47b55607fc18a602))
* Log message typos ([`ce827cf68`](https://github.com/rabbitmq/rabbitmq-server/commit/ce827cf68fcbfa845677d1ba0f2c4e0150e1f3bb))
* Cosmetics ([`9df8a101b`](https://github.com/rabbitmq/rabbitmq-server/commit/9df8a101b3d677fc99c9580a185191f13cc94a5e))
* Prevent internal authN backend from accepting blank passwords ([`1aa3065cf`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa3065cf8ad1c7ddbd870e3d362b649a652028b))
* Explain the heads in rabbit_auth_backend_internal:user_login_authentication/2. ([`d1e52956b`](https://github.com/rabbitmq/rabbitmq-server/commit/d1e52956bb415fd79ee19347504a10640213d829))
* Do not quote RABBITMQ_CTL_ERL_ARGS and ignore shellcheck warning ([`9c79348ed`](https://github.com/rabbitmq/rabbitmq-server/commit/9c79348ed61d2c803ec4e6aa8153177fed282a18))
* log.rabbit => log.exchange ([`ccfc92d1d`](https://github.com/rabbitmq/rabbitmq-server/commit/ccfc92d1da51672c354cebc91e5fea31db16c57e))
* Add lager backend that logs to amq.rabbitmq.log ([`8c829b2ad`](https://github.com/rabbitmq/rabbitmq-server/commit/8c829b2ad8441d15ff2b11ab6008be49ec221318))
* Add lager backend that logs to amq.rabbitmq.log ([`2dc428f86`](https://github.com/rabbitmq/rabbitmq-server/commit/2dc428f86f6fe1b73ac75a7f60b601eda68aa012))
* Travis CI: Update config from rabbitmq-common ([`01687e5ce`](https://github.com/rabbitmq/rabbitmq-server/commit/01687e5ce85369338987824e95e733f0cd525cb7))
* Fix a typo spotted by xref/Concourse ([`3d8c973e2`](https://github.com/rabbitmq/rabbitmq-server/commit/3d8c973e2821d04641fb54c08105ff8e13857f62))
* Add an optional init step for peer discovery mechanisms ([`e08895d07`](https://github.com/rabbitmq/rabbitmq-server/commit/e08895d07c87bd0ba0879d1a23c856c233f29191))
* Enable the process_dump option in Looking Glass by default ([`4657a73ac`](https://github.com/rabbitmq/rabbitmq-server/commit/4657a73ac48d83505c29ce185ef5db83e5fefd1e))
* Trace all modules by default in Looking Glass ([`3a7e5430e`](https://github.com/rabbitmq/rabbitmq-server/commit/3a7e5430eac26c72c44df506558eb03f22ba6a14))
* Add a macro to identify processes in Looking Glass ([`f0c2ffa76`](https://github.com/rabbitmq/rabbitmq-server/commit/f0c2ffa768df8be093bf2aa4654b03a17f8751b0))
* Add config schema entry for total_memory_available_override_value ([`314f68b56`](https://github.com/rabbitmq/rabbitmq-server/commit/314f68b56fb93333e392c5e49b0745f5a83f03ad))
* Update rabbitmq-components.mk ([`680d75316`](https://github.com/rabbitmq/rabbitmq-server/commit/680d753164ab7cc8caa6df7b2a0fe9bc551df961))
* Add test for the application of message-ttl policy retroactively ([`88257b60c`](https://github.com/rabbitmq/rabbitmq-server/commit/88257b60c84080dd7818a39ea77e5ee930eecf8f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.0`:

* Update erlang.mk ([`ce4d6b5`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ce4d6b58b2e35f420d15430bfb4bea4bbcfbc2c7))
* Update rabbitmq-components.mk ([`cbf81b7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/cbf81b72d9eb2d641f5e0756c7c34d94e2ef90f7))
* Update rabbitmq-components.mk ([`e82cf39`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e82cf3955021f5e97710f2e08b4fe958618b2da9))
* Update rabbitmq-components.mk ([`839c210`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/839c210ad5b02a267bc3de4f3dc31d489b3fb416))
* Update rabbitmq-components.mk ([`78cc4e0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/78cc4e061dea9f4497e3be47f6b8a93afb5146cb))
* Update rabbitmq-components.mk ([`f837394`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f8373945365b28381b2be3d9574a1cd6e3e54047))
* Update rabbitmq-components.mk ([`a462507`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/a462507a8daccf0d71ce6c0bec1b5230fd11446b))
* Update rabbitmq-components.mk ([`ad5f8ea`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ad5f8ea0d79f04513675557a8baa97cceb140dfb))
* Travis CI: Update config from rabbitmq-common ([`726a801`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/726a801ceb3bb3bf7c33383849bf30f8980e9117))
* Update rabbitmq-components.mk ([`816b147`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/816b14742a6b171470c3b25b00776c4becc396f6))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.0`:

* Update erlang.mk ([`a89c241`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a89c2416f564769cdee1bc732f4285954c4c22ab))
* Update rabbitmq-components.mk ([`cbcb47c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/cbcb47cf1d7dfbda9212c7720035f0fbb65a137a))
* Update rabbitmq-components.mk ([`5f2b730`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5f2b7305722a58931cb6a26c1c74fba12a0a077e))
* Update rabbitmq-components.mk ([`d444f21`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d444f21ac89fef78b5e6f8957f313add8c84b97c))
* Update rabbitmq-components.mk ([`5ff387d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5ff387daa9fc74ae34585a146914c802e4911694))
* Update rabbitmq-components.mk ([`40f602d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/40f602d660a0d7c9334f1600f63ef8418b1cbb96))
* Update rabbitmq-components.mk ([`5071bd2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5071bd2b9958cc0b53f397c6f54063bcdaa8e85c))
* Update rabbitmq-components.mk ([`bcc87e5`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/bcc87e5ef1a6b5c2b93206f6ad95daf8c0c3b821))
* Add test for large message sizes. ([`1a2d339`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1a2d339ccb5009b71f49830326df4b45b5d7909b))
* Handle transfer frames without deliver_id ([`8f0f7df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8f0f7df34904abdee67e9764406837a5a7ecc091))
* Add integration test that parses an amqp uri ([`c87ecde`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c87ecde25b04993419ea5aad8a5c205888ccb435))
* typespec fixes ([`350d267`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/350d2675f4f6a502fee7c010b8abebcecc8a0a09))
* Ensure user and pass are binaries ([`1d47182`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1d47182abd62f1ca52726f69987451a4df660c33))
* Add support for server_name_indication in AMQP URI ([`d2a61d9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d2a61d9c3f8d0192d63dfb6fd646fce2289ae8e7))
* Update rabbitmq-components.mk ([`9e7ee36`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/9e7ee36a0d2663a57f4ce3614cfa7ed927bd3250))
* Update rabbitmq-components.mk ([`2284cf3`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2284cf3a1a15dfdd01002b6d9dea0b0eb1048e41))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.0`:

* Update erlang.mk ([`c3205ad`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c3205adf9be30f8dedd5cd32992a0067898ea63c))
* Update rabbitmq-components.mk ([`d3d14ea`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d3d14ea3f37ff480004fb8b119d4a7e599bc9d19))
* Update rabbitmq-components.mk ([`2fc877b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2fc877b0ddee89fa546f9a3ccf81e5abc50a96b8))
* Update rabbitmq-components.mk ([`0e3bc8e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0e3bc8ea97827f804169b57bc5c4071c1ed05b5d))
* Update rabbitmq-components.mk ([`0cb94c3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0cb94c3f535d7e9ba3516be3f691bd95efb2a978))
* Update rabbitmq-components.mk ([`40d70d9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/40d70d9381f92a93469690e99cd6a343640e86e7))
* Travis CI: Update config from rabbitmq-common ([`e1dd39b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/e1dd39b4e6a3d58837a3b2e501946b671743a593))
* Update rabbitmq-components.mk ([`2aeb1fa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2aeb1fa798ead8ad43504b4c2901e1756f922611))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.0`:

* Update erlang.mk ([`40adc83`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/40adc83c0a0a989993d901e03f66a64147e6346e))
* Use gen_server instead of gen_server2 for caches ([`1935427`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/19354274f641b669abeed0c2f619c1eadd049a89))
* Update rabbitmq-components.mk ([`618dd8f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/618dd8f2c8cb3496555b9285b86237a15314c11b))
* Update rabbitmq-components.mk ([`ffc5f10`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ffc5f10581334ea733ba3c7cb762cd19597d5909))
* Improve test error ouput. ([`d30648a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d30648a4e030a31a623cd52ad11b06ae32cdd781))
* Update rabbitmq-components.mk ([`71a2562`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/71a256203fc55f5f70700edb8910ac3e44428609))
* Update rabbitmq-components.mk ([`31af9a2`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/31af9a279cfd2cdc093f174f8cdc0c6c3bc5b299))
* Update rabbitmq-components.mk ([`5969e90`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5969e90202f21f89c53e1730e8f78a4bf44d25f2))
* Mention that this plugin is included into 3.7.0 ([`183d8a3`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/183d8a3dd51f53add85860ca47d040537bc8f37d))
* Travis CI: Update config from rabbitmq-common ([`f5959f6`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/f5959f609004957d85736d79a494b57a3007b79f))
* Update rabbitmq-components.mk ([`65843ac`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/65843ac6adc47ce09e828dc2c5cdf996c56f543e))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.0`:

* Update erlang.mk ([`f9a0ba4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f9a0ba4c0b9be04b18f849920358838e0d6d6ee6))
* Update rabbitmq-components.mk ([`f4a4c7e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f4a4c7e6a44a289e465203ba7a5a0a8893e31b45))
* Update rabbitmq-components.mk ([`2ae3c81`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/2ae3c81cfdd9a765f1019ac1a06793c734b0e224))
* Update rabbitmq-components.mk ([`70e16be`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/70e16be6bca9c5e730575df9e40e5f0ed078c743))
* Update rabbitmq-components.mk ([`dbc43cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/dbc43cdcae8965ea4c804f20c30ebf9595703513))
* Update rabbitmq-components.mk ([`ef34223`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/ef34223806b6cbd5fccd05c8ef90fd307e0c4a56))
* Wording ([`63291c4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/63291c4c2ffca86e3f90faf6a31d554e5500dc8e))
* Use get_env/2 here to avoid a badmatch ([`3ff681c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3ff681c8c2e9e063628600b45d0743888ccfd599))
* Add HTTP method field to Cuttlefish schema ([`13077e3`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/13077e372e8cdc76e366ee13fb203a7784c71c11))
* More 3.7.0 README updates ([`be69f35`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/be69f35f56d1af3a26db0c9bd748ca0404e7e696))
* Mention that this plugin is distributed with RabbitMQ as of 3.7.0 ([`e94c126`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e94c126d2cdb068561b17b3e4c9c57840347d73b))
* Travis CI: Update config from rabbitmq-common ([`b86556b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b86556b84b4ccf38e73674143a9750d2fa278fed))
* Update rabbitmq-components.mk ([`aa817cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/aa817cd42609b2c99afbedd36bb39821d35fc627))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.1`:

* Update erlang.mk ([`177ff3b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/177ff3b6686f86883d308ed075380529cdbe18d1))
* Update rabbitmq-components.mk ([`4a7a279`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/4a7a279bddf919b3e2dcc24d06c4a0231e53e6f9))
* Update rabbitmq-components.mk ([`b61a952`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b61a952380deb1fa7e1a0d0d02f9ad8a6d9c043a))
* Update rabbitmq-components.mk ([`e9d115b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e9d115bf2870648831f8e13a9fb8ac5c0065ae57))
* Update rabbitmq-components.mk ([`1f990db`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/1f990dbfe765d9b33857499368000460b3cc0203))
* Update rabbitmq-components.mk ([`efcd1ea`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/efcd1ea128c614f32fb7804781d181f234410535))
* Add missing [single value] LDAP config properties to Cuttlefish schema ([`938130a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/938130ad95c98a308b77cd00c5eef4fec9549120))
* Travis CI: Update config from rabbitmq-common ([`283f833`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/283f8332ccef9f51e6d413e7d25eace89e086fd7))
* Update rabbitmq-components.mk ([`2a1fac2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a1fac2f05aa617d79d0152f30282737f45cb7bf))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.0`:

* Update erlang.mk ([`464424a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/464424a9525cff68a0e532ea6d2456a43c6b2817))
* Update rabbitmq-components.mk ([`550dd1e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/550dd1efa2807f14dd029a6ccb74812e6d05dd02))
* Update rabbitmq-components.mk ([`49db56d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/49db56de8ba73b8d36734dc91100e4f3db7a6db2))
* Update rabbitmq-components.mk ([`8d7039b`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8d7039b4e352675d9128c94cbdbdb35fff6522bd))
* Update rabbitmq-components.mk ([`180a008`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/180a00815a48ac8f56f417fd52e2314efbe7ebc6))
* Update rabbitmq-components.mk ([`a156831`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a1568310b7b9610553d59cf9f81c2d56afa1517b))
* Travis CI: Update config from rabbitmq-common ([`b803f3a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b803f3ad7202d9dc698902d36f921a8b54bb3847))
* Update rabbitmq-components.mk ([`976684a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/976684a80a208d5b27f2f0e56323a6569eb951c0))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`7fc6c73`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/7fc6c7370b14147c13fdbee11c6b21a825079415))
* Update rabbitmq-components.mk ([`f877e81`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f877e8145b9909c1aa6544c925749faaf024c421))
* Update rabbitmq-components.mk ([`af8b7e4`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/af8b7e4e57e81a515a255d71f005448e8c9773f8))
* Update rabbitmq-components.mk ([`d933f05`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d933f05fa6be68c2e5a658b996de4f05a3814c6d))
* Update rabbitmq-components.mk ([`11ebb1f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/11ebb1f3f23f4b358d3504c5949f355c2edb7475))
* Update rabbitmq-components.mk ([`871166a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/871166a4b7b71d6af5a0e63262a8c5963d161ab4))
* Travis CI: Update config from rabbitmq-common ([`e567d5f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/e567d5f37c02d472d1f4cfa2485d2a0efe224202))
* Update rabbitmq-components.mk ([`21431e3`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/21431e337e014124d21ce23be2c19e72d3a65e96))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`affce9e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/affce9e13d9766f2bfb0bd270a88e756ee5b55b4))
* Update rabbitmq-components.mk ([`9e8f44b`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9e8f44b9f7ccc172daeb51b6a1607ff02de5e4d9))
* Update rabbitmq-components.mk ([`379df9f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/379df9f6d44d6411ac0c6e0e4d8078d5e9b91de6))
* Update rabbitmq-components.mk ([`eb63bae`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eb63bae5bc023c66a23a39a3c658aba4e6a8647a))
* Update rabbitmq-components.mk ([`a75697c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/a75697c5fafff1f84f8e2ffca467640efb7019ef))
* Update rabbitmq-components.mk ([`e7a20de`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e7a20deb8ed72f33857cdc94b4b752669fc10ac2))
* Travis CI: Update config from rabbitmq-common ([`93818a4`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/93818a4b98326d9ef43e94a61c1ae76eb8b08712))
* Update rabbitmq-components.mk ([`bfd143f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bfd143f54ff127928484a9dd12253052a49b8984))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.0-rc.2`:

* Update erlang.mk ([`c2ca04b`](https://github.com/rabbitmq/rabbitmq-federation/commit/c2ca04b18c2cc86d8d2c604bf8be401b51b8940f))
* Coerce upstream definition to a proplist ([`73cb30e`](https://github.com/rabbitmq/rabbitmq-federation/commit/73cb30e1f9ac1e8699470c6d0c6b0d010a9bc97e))
* Coerce upstream set definition to proplists ([`a64ef0f`](https://github.com/rabbitmq/rabbitmq-federation/commit/a64ef0f2a45312f2df0411b3910c43371a331eb3))
* Update rabbitmq-components.mk ([`846a4c2`](https://github.com/rabbitmq/rabbitmq-federation/commit/846a4c2b621e69b30dd1fc5608099877c603c250))
* Update rabbitmq-components.mk ([`6575fe3`](https://github.com/rabbitmq/rabbitmq-federation/commit/6575fe373f9be361e13eab2831e0d93587f1e82d))
* Update rabbitmq-components.mk ([`ab2ec63`](https://github.com/rabbitmq/rabbitmq-federation/commit/ab2ec630534178956527ca81adc55be2cee92896))
* Update rabbitmq-components.mk ([`cbd5214`](https://github.com/rabbitmq/rabbitmq-federation/commit/cbd521410cb73c48cf67c61f8d450cb83f782e5b))
* Update rabbitmq-components.mk ([`22a4e92`](https://github.com/rabbitmq/rabbitmq-federation/commit/22a4e9207b357e7ef51600a0de6302f27936b7f4))
* Travis CI: Update config from rabbitmq-common ([`d2bb7a7`](https://github.com/rabbitmq/rabbitmq-federation/commit/d2bb7a7f629f1fefcc58947499cc9783ed01b8dd))
* Update rabbitmq-components.mk ([`d139fa1`](https://github.com/rabbitmq/rabbitmq-federation/commit/d139fa11b3634660cd44c599b2490404f9c8a6dc))
* Use assert macros. Wait for link to be recreated ([`3aa767b`](https://github.com/rabbitmq/rabbitmq-federation/commit/3aa767b02fdc7f21a3ebf8609270c76d6b1a9ef0))
* Update rabbitmq-components.mk ([`8c02eb2`](https://github.com/rabbitmq/rabbitmq-federation/commit/8c02eb21bc680875618f8401cd55ad211920a85f))
* Update rabbitmq-components.mk ([`8bb87ea`](https://github.com/rabbitmq/rabbitmq-federation/commit/8bb87ea587ff08592f4c1680be70187e041053c6))
* Cleanup internal exchanges and queues after plugin is disabled or policy removed ([`c25dab1`](https://github.com/rabbitmq/rabbitmq-federation/commit/c25dab1c5bb02fef02726202f95f94f22744c12c))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`a261f1f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a261f1f6c6fc8a7b79dd0c503b512c4d805e9114))
* Update rabbitmq-components.mk ([`f1126b3`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/f1126b3cf3c1284b1c83766531e3248db104e502))
* Update rabbitmq-components.mk ([`d2acca3`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d2acca3d163819e80d49b0b09e24296283345b75))
* Update rabbitmq-components.mk ([`40c7733`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/40c7733f752347f2553a84b7cc53e8371aa052cc))
* Update rabbitmq-components.mk ([`f3fdcff`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/f3fdcff748c831728fdd69245dc27e40f59d897c))
* Update rabbitmq-components.mk ([`617e6ab`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/617e6abb991f63e59ec3d2710deb67f8344b8d2c))
* Travis CI: Update config from rabbitmq-common ([`3a5345f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3a5345f7ac9db6f9f6d4d646366d871cf8e67345))
* Update rabbitmq-components.mk ([`9904a2b`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9904a2b948285ba0f32c87104a1efc715d0609b5))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.1`:

* Update erlang.mk ([`db6db85`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db6db8563c75a6836ccd89b9812ed7dd7606e0ad))
* Update rabbitmq-components.mk ([`9e01d3e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9e01d3ecbc4489a2a7b1d730b05c838a773d2de6))
* Update rabbitmq-components.mk ([`a83f4cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a83f4cf916576b007e46eba7743780a65f39b748))
* Update rabbitmq-components.mk ([`9d44a34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9d44a344ad5a75ced30d3b61c60d1d10ee348924))
* Update rabbitmq-components.mk ([`cef8475`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cef84752edd9414033b5463b87f8d8eca1823af8))
* Update rabbitmq-components.mk ([`35aab65`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/35aab656a7fe85ae7c3a4e5700d45c2da4860529))
* Ignore debug/* ([`318a967`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/318a967b5d7bec5183c42e53599c28b60bb69a13))
* Support maps as well as proplists when fetching global runtime params ([`7577a31`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7577a312fd42b9a80964fef235b7b9150e6379b6))
* Travis CI: Update config from rabbitmq-common ([`bb6cf01`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/bb6cf017fe051f55b1c29351b50e70873f5e8409))
* Fix tests broken by rabbitmq/rabbitmq_ct_helpers#17 ([`40bb49c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/40bb49c6537faa6a45535916ee0fa69f9f0d4f14))
* Update rabbitmq-components.mk ([`db8a138`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db8a138f5dd1709f3220d58ed0fd9a28b8ba8442))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`4e638d4`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/4e638d4f6074e1c307637ea259d182bb52f4d0f4))
* Update rabbitmq-components.mk ([`cd934b9`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/cd934b933004d47ed6670abb4f6148c3424d4626))
* Update rabbitmq-components.mk ([`8f4a2bb`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/8f4a2bb75ccac539c847398f7e713359a9d22772))
* Update rabbitmq-components.mk ([`978c43d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/978c43dfc6b0705b36db17159f6e0d37a7798d16))
* Update rabbitmq-components.mk ([`4731d94`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/4731d94bfd3083e94d79f7c1edb47fa7d5e6610a))
* Update rabbitmq-components.mk ([`c8e13af`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c8e13afe4d7700db3ecdb1063022867c04d5343d))
* Travis CI: Update config from rabbitmq-common ([`dd51d6d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/dd51d6d0cd8ae010fdba7b9470ee508760f7da1e))
* Update rabbitmq-components.mk ([`ebb1218`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ebb1218a0878aae6d385425d25c9e05d73cef92d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`30919a5`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/30919a5fb44b58d7ebf741aca5a1597a3da3e58b))
* Update rabbitmq-components.mk ([`6fbfc46`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6fbfc467b0969f7e0035c33b00559c215763dc6e))
* Update rabbitmq-components.mk ([`b01d523`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b01d5237c5445e75bee8e4c9b9e39a2c3cab731e))
* Update rabbitmq-components.mk ([`3abcb06`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3abcb06e4d4fc809bba1ba00732bfe87a794e2dc))
* Update rabbitmq-components.mk ([`d21ef3f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d21ef3f0a39fa63244f731e29a944fa2e4ec85a0))
* Update rabbitmq-components.mk ([`0039236`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/00392363e243644f54de05b89aaa865a3b06e51a))
* Travis CI: Update config from rabbitmq-common ([`2bfb3cc`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2bfb3ccc9b53a733f4b1e61a32c10325ba981fe8))
* Update rabbitmq-components.mk ([`75ded57`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/75ded574e38a5cd90d8776d35e9fee48e7381d9f))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.0`:

* Update erlang.mk ([`3a06fd6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3a06fd6e875fed9b558473824ab4318d09a4f445))
* Update rabbitmq-components.mk ([`f6c99b1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/f6c99b16451b59f66af8ddaf0e94963ce980c922))
* Update rabbitmq-components.mk ([`7e52e3c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/7e52e3ceaad35b4a28c7b5af6d9fb3f8c7a16501))
* Update rabbitmq-components.mk ([`09d4118`](https://github.com/rabbitmq/rabbitmq-sharding/commit/09d411895351f4abb4cbb59030846be45993a79e))
* Update rabbitmq-components.mk ([`7202826`](https://github.com/rabbitmq/rabbitmq-sharding/commit/72028262703bd6f7f7eca9053f572248946c7f74))
* Update rabbitmq-components.mk ([`9cc4815`](https://github.com/rabbitmq/rabbitmq-sharding/commit/9cc48150e135677aa3b14ec9195a677df419182f))
* Doc remarks recommended in #24 ([`540291e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/540291e5f4fd1d20a6c260f01138705b29ba549c))
* Travis CI: Update config from rabbitmq-common ([`0d26521`](https://github.com/rabbitmq/rabbitmq-sharding/commit/0d2652131559a12e872993bafd421a22fc7ded93))
* Update rabbitmq-components.mk ([`fc215e9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fc215e9cce9cf830c2f04b23fa73f2c6dffe4d50))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.0`:

* Human readable messages for ehostunreach, nsdomain, econnreset ([`bf6b815`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bf6b815ec1534bc0ff525c2c1c2527210054f5c7))
* Update erlang.mk ([`c8ce3a4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c8ce3a4cac3c26d0645741fe3e66d3633caecbc0))
* Ninja fix a typo ([`fe225c4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fe225c4f8fde5981395d5c4ac34750969b01e97f))
* Update rabbitmq-components.mk ([`b6d0571`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b6d057114df6902f2366df1098841da634e77891))
* Update rabbitmq-components.mk ([`57d4125`](https://github.com/rabbitmq/rabbitmq-shovel/commit/57d4125fa4fdad0e343fa8e67cad6d3d868b3858))
* Update rabbitmq-components.mk ([`4a706ae`](https://github.com/rabbitmq/rabbitmq-shovel/commit/4a706aeadc0fead2d1b0b31c3bdb9ad273ec6a3e))
* Update rabbitmq-components.mk ([`438c06a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/438c06a30107437faa2a7e423771415c2f15db51))
* Update rabbitmq-components.mk ([`597498a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/597498abe4a485ad6742c7db0db947776ae714bd))
* Travis CI: Update config from rabbitmq-common ([`24c4bf8`](https://github.com/rabbitmq/rabbitmq-shovel/commit/24c4bf8bf7b1539fbdec63f3d2b9342e6d69e49d))
* Update rabbitmq-components.mk ([`7083b96`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7083b96b5187b466351f0e284e6b6f3c99a429c2))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.0`:

* Update erlang.mk ([`4bbd735`](https://github.com/rabbitmq/rabbitmq-stomp/commit/4bbd73507c04969b3382513c7fa3e4e85ef56efd))
* Update rabbitmq-components.mk ([`64db1f4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/64db1f495703cad2dc87e4075816c7cc1f9e6a61))
* Update rabbitmq-components.mk ([`305afac`](https://github.com/rabbitmq/rabbitmq-stomp/commit/305afac9d049066c62351a210571d8ff59d88c4a))
* Update rabbitmq-components.mk ([`85bf770`](https://github.com/rabbitmq/rabbitmq-stomp/commit/85bf7704fa022089d91a3b53a0872dfff5f3585a))
* Update rabbitmq-components.mk ([`e7699f0`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e7699f033322e9d03ba045087e49477ee36aa126))
* Update rabbitmq-components.mk ([`d0cd8c7`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d0cd8c789180671f3d4ff9501ed0baba5e4c7f70))
* Travis CI: Update config from rabbitmq-common ([`b3651da`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b3651da96510b9494f0b350d35165ecf448d2293))
* Update rabbitmq-components.mk ([`ded7b33`](https://github.com/rabbitmq/rabbitmq-stomp/commit/ded7b33f8c9106b03b539913bda0f94485f0d4af))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.1-beta.1`:

* Update erlang.mk ([`cbc3c3d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cbc3c3df6b6f40de311a8660c6a1be18e5477735))
* Update rabbitmq-components.mk ([`fc2003c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/fc2003c431f41af648bf1d294530d0298d5cd2f6))
* Update rabbitmq-components.mk ([`e54a8ec`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e54a8ec4012f245de87bce4f84f5c1e7e91fd311))
* Update rabbitmq-components.mk ([`82df422`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/82df422861ab1023e6c082daabf9c1e095f07fca))
* Update rabbitmq-components.mk ([`2f40fce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/2f40fce2428a47e8b68352e24b221ca80d843ea4))
* Update rabbitmq-components.mk ([`cfded09`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cfded09c4bd3c7952cc10e094c6d60d79db87822))
* Travis CI: Update config from rabbitmq-common ([`268d931`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/268d93144130c73d90d963d920fee28060f433a1))
* Fix remaining tests ([`473101c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/473101cabdf6fd6eeb581a2d279e0f4c90b34b8f))
* Begin fixing tests ([`1c94768`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1c947688094dc0c5c8d10f412708e3e75901d23a))
* Update rabbitmq-components.mk ([`ecbee3e`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ecbee3ef265b955226c91ffdc0324525ecd0e6a7))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.0`:

* Update erlang.mk ([`0dfe7d5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/0dfe7d5c6d557bc2dcc9324ecea3ea6ebd8e3937))
* Update rabbitmq-components.mk ([`c79536d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c79536d35a71033e00483370c23928f3bad5ef19))
* Update rabbitmq-components.mk ([`7ab9cce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/7ab9cce6ac1c3f8c6d0acbf35d3c3f35152bf6f1))
* Update rabbitmq-components.mk ([`849d28d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/849d28d8a0fb07f3a6195bcbeb23436575f9767e))
* Update rabbitmq-components.mk ([`8e3d3b7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/8e3d3b74a3b889558bff9b9e05484f2eaf42104d))
* Update rabbitmq-components.mk ([`122a042`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/122a042dd4298e8dabe879d8d87f375bb2307127))
* Travis CI: Update config from rabbitmq-common ([`b1849e7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b1849e724ae11efe095ed0b3e94156d100744632))
* Fix rabbit_cowboy_redirect and remove unused optional callbacks ([`35ab67f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/35ab67f1fc1944efbdb2c58f71db7d68dc2d0354))
* Update rabbitmq-components.mk ([`11df315`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/11df31565ef5fe09abd11b223e0941cc150920cb))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.0`:

* Update erlang.mk ([`e811773`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e811773c13f137c4239e7e4e5be4f56e956212cb))
* Update rabbitmq-components.mk ([`43193b1`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/43193b163a06136cdca91fcf40a9eb92c6afe5a2))
* Update rabbitmq-components.mk ([`991b04c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/991b04cbd52cc275ed4be055dd2b2086dc368893))
* Update rabbitmq-components.mk ([`f19ace4`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f19ace4b2af1324bd399da34f2fa9278a5bcbd89))
* Update rabbitmq-components.mk ([`3137306`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/31373067e466b3c65e993b99259d9695f2671ac6))
* Update rabbitmq-components.mk ([`9929148`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9929148546c76695a67f83d5cac0ff896141ac68))
* Only return metrics_gc_queue_length metrics for the requested node. ([`97cb7a7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/97cb7a76c71045dabaa169605aa75005cd9e2f8e))
* Travis CI: Update config from rabbitmq-common ([`a044f60`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a044f60f2797e718d67c56cc2e4cf4f561c12bef))
* Update rabbitmq-components.mk ([`f3cf7dd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f3cf7dd1f1cd3966c3e9968ebc5481c544b06dc7))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.4-rc.4`:

* Update erlang.mk ([`54d40149`](https://github.com/rabbitmq/rabbitmq-management/commit/54d40149d549a36c1b9c62531725dfe1dbd62cd7))
* Add ha-promote-on-shutdown to policy definition fields ([`6281e82a`](https://github.com/rabbitmq/rabbitmq-management/commit/6281e82a300864bb7fb55c27695adca15b42f138))
* Fixed typo ([`bb3b4152`](https://github.com/rabbitmq/rabbitmq-management/commit/bb3b41528f7ade06eeca5d00d5d8bc11e2100aaf))
* Make connection names subdued, same as all other extra properties ([`2d3d3d7c`](https://github.com/rabbitmq/rabbitmq-management/commit/2d3d3d7c95d9d0320a8b74848f10dbb7e5378140))
* Use consistent & healthy padding for table headers, even when sorting ([`82c6229c`](https://github.com/rabbitmq/rabbitmq-management/commit/82c6229cb798f197610598bd322aeedbbf56da57))
* 2px 4px as requested ([`47c45100`](https://github.com/rabbitmq/rabbitmq-management/commit/47c45100b925de8b251493330997ba513c9698ce))
* removing middle alignment and reducing bottom padding to 0 ([`02d8223e`](https://github.com/rabbitmq/rabbitmq-management/commit/02d8223e511b006a9eee35d6c34fba73cb12819f))
* reverting removing vertical align from all pages and just applying vertical alignment to queue table rows ([`ffd4d990`](https://github.com/rabbitmq/rabbitmq-management/commit/ffd4d990b005275ee334bc9a204f6a31cc063227))
* adding back slight padding to fix graph layouts and different resolutions ([`f6a45d33`](https://github.com/rabbitmq/rabbitmq-management/commit/f6a45d3339c044212c526ee7d3025b8b796edd37))
* reduces the wasted space in the console and tightens up the columns while giving better readibility ([`b560673b`](https://github.com/rabbitmq/rabbitmq-management/commit/b560673b2c42ef3ee8648c23c052e5eb7c71b19a))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`46b96f6b`](https://github.com/rabbitmq/rabbitmq-management/commit/46b96f6bfe33e0e06daec8e16c3921db6fae7c1d))
* Add management.path_prefix to Cuttlefish schema ([`5d911e99`](https://github.com/rabbitmq/rabbitmq-management/commit/5d911e99a9422ab1fc99f01a016f9bcdb54fe08d))
* Consistently close tags ([`284dc314`](https://github.com/rabbitmq/rabbitmq-management/commit/284dc31478010917f15223bbe0c425387321628c))
* Make documents consistent, meta tag must be within head tag ([`b80324be`](https://github.com/rabbitmq/rabbitmq-management/commit/b80324be57ca349244f022ff77f66d34ea58b8d7))
* Update rabbitmq-components.mk ([`4e933267`](https://github.com/rabbitmq/rabbitmq-management/commit/4e933267f90a71db0aea9dd99b969a29039ba8e5))
* Update rabbitmq-components.mk ([`52066810`](https://github.com/rabbitmq/rabbitmq-management/commit/520668108cea3d761f3d96a1626428f035632e5f))
* HTML content charset ([`a4192af8`](https://github.com/rabbitmq/rabbitmq-management/commit/a4192af8308d8b7c2bbc855449b530c02c521a43))
* include HTML charset ([`06ffcc9d`](https://github.com/rabbitmq/rabbitmq-management/commit/06ffcc9d14c15f3bb0707b6e1b9fdfb7a0e88b54))
* Update rabbitmq-components.mk ([`594f39e3`](https://github.com/rabbitmq/rabbitmq-management/commit/594f39e3f1a4f0008ff3c49890f315f60e83a8f2))
* Update rabbitmq-components.mk ([`59ba894d`](https://github.com/rabbitmq/rabbitmq-management/commit/59ba894daffbe29b0e4fb333e0fdbbc18a5aea33))
* Update rabbitmq-components.mk ([`24564552`](https://github.com/rabbitmq/rabbitmq-management/commit/2456455252e2e144f9a566009ba5a6a0a2c69ca8))
* Set selected on the option we want to be the default ([`8616c53b`](https://github.com/rabbitmq/rabbitmq-management/commit/8616c53bb1b95c1104d53dbd6cf795cd74f91d35))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`c14152a4`](https://github.com/rabbitmq/rabbitmq-management/commit/c14152a47fcc21f202ec3148541498535386dc8e))
* removing middle alignment and reducing bottom padding to 0 ([`8d67f6ec`](https://github.com/rabbitmq/rabbitmq-management/commit/8d67f6ece94819476f9e680c76e3ae2a9498a3cd))
* Add management.path_prefix to Cuttlefish schema ([`0f7b8d3b`](https://github.com/rabbitmq/rabbitmq-management/commit/0f7b8d3b75b04fbb0f6dea2a45e4123780a3b4f0))
* Consistently close tags ([`4dd1827c`](https://github.com/rabbitmq/rabbitmq-management/commit/4dd1827ce153b14df5382f17c3b754df068e8287))
* Make documents consistent, meta tag must be within head tag ([`eec51c25`](https://github.com/rabbitmq/rabbitmq-management/commit/eec51c254abc9b7563c9993ecc22a73f53b96111))
* Update rabbitmq-components.mk ([`df80ac37`](https://github.com/rabbitmq/rabbitmq-management/commit/df80ac37db55d3ec12507b9051b0d638a573a755))
* Update rabbitmq-components.mk ([`882edf88`](https://github.com/rabbitmq/rabbitmq-management/commit/882edf8857f96102c574fbed5028a27e558c3654))
* HTML content charset ([`9fdddd6a`](https://github.com/rabbitmq/rabbitmq-management/commit/9fdddd6a1afb119030f420b76ce90e53208dae4e))
* include HTML charset ([`455e396e`](https://github.com/rabbitmq/rabbitmq-management/commit/455e396e59fd73221929a08cf106b31aa58e9329))
* Update rabbitmq-components.mk ([`44efdcf3`](https://github.com/rabbitmq/rabbitmq-management/commit/44efdcf3823586f4d73e897d471c14bd26bfdce1))
* Update rabbitmq-components.mk ([`9d1ad547`](https://github.com/rabbitmq/rabbitmq-management/commit/9d1ad547273fa7ae49e698d124d0e3ca4b909fc8))
* Update rabbitmq-components.mk ([`9109aa34`](https://github.com/rabbitmq/rabbitmq-management/commit/9109aa3426c4860d9dabb7fea3c9cbec53a95616))
* Set selected on the option we want to be the default ([`334ed373`](https://github.com/rabbitmq/rabbitmq-management/commit/334ed373a11c041a3775a9fc76ab6f1cb4693fe4))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`cebe3e21`](https://github.com/rabbitmq/rabbitmq-management/commit/cebe3e211062eddc459e0f11f453644515423b9c))
* reverting removing vertical align from all pages and just applying vertical alignment to queue table rows ([`6981aed0`](https://github.com/rabbitmq/rabbitmq-management/commit/6981aed029db1692dee0f7d623a27893645b82f9))
* adding back slight padding to fix graph layouts and different resolutions ([`5bc8639e`](https://github.com/rabbitmq/rabbitmq-management/commit/5bc8639eb8bb3cb648dae10014615279aeab18f9))
* reduces the wasted space in the console and tightens up the columns while giving better readibility ([`018dfc75`](https://github.com/rabbitmq/rabbitmq-management/commit/018dfc75d0ae8c0534fde22f2caae5e0bb5e08dd))
* Restore option order here ([`bbe79ad2`](https://github.com/rabbitmq/rabbitmq-management/commit/bbe79ad2da48431b2d06588e7136dcb2f8663ee5))
* Update user tags when password is cleared ([`13199a58`](https://github.com/rabbitmq/rabbitmq-management/commit/13199a582cbaa8ead7256d9c50460c9702aa2e08))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`fa28b921`](https://github.com/rabbitmq/rabbitmq-management/commit/fa28b9214e9bee47755c374592cf848587bbf8db))
* rabbit_mgmt_http_SUITE: compute number of pages here ([`c41d025c`](https://github.com/rabbitmq/rabbitmq-management/commit/c41d025ccb2b70709e6184acf5629ba0f234738c))
* More rabbit_mgmt_http_SUITE stability improvements ([`c1ba9dbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c1ba9dbc13628b575bea4b53d46d6595295d5d67))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`4ff36308`](https://github.com/rabbitmq/rabbitmq-management/commit/4ff36308456558df6a3914b9a9eead16eebe8ea1))
* Give stats a chance to refresh in this test, too ([`4683cdd9`](https://github.com/rabbitmq/rabbitmq-management/commit/4683cdd98ce1aadd7dfa1b30116bbdc33191be47))
* Turn node_node_metrics into maps ([`a5e520f9`](https://github.com/rabbitmq/rabbitmq-management/commit/a5e520f982783ce2b9523b980d1b027494587bb6))
* Add missing data fields for creating dynamic shovels. ([`12c1b777`](https://github.com/rabbitmq/rabbitmq-management/commit/12c1b777d4a136e561f6e3362a33f40e5f36a36e))
* adjust the dropdown width ([`a5bdc6c3`](https://github.com/rabbitmq/rabbitmq-management/commit/a5bdc6c3a02ee73db74f512420f3743d62b26e01))
* Travis CI: Update config from rabbitmq-common ([`66f74a00`](https://github.com/rabbitmq/rabbitmq-management/commit/66f74a00d5fcf743933df0e2da5a2155fff3e56e))
* Fix the rabbit_mgmt_wm_redirect handler ([`c0fa86a4`](https://github.com/rabbitmq/rabbitmq-management/commit/c0fa86a4620459c6c2b6b479698274b906c843ee))
* Update rabbitmq-components.mk ([`a71a13c2`](https://github.com/rabbitmq/rabbitmq-management/commit/a71a13c2027bb1bfecf23ac32d6afd47068f4da8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.0`:

* Update erlang.mk ([`b9853d8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b9853d84a89b0a44f4871b1efbe0ba30fb6b6a25))
* Update rabbitmq-components.mk ([`0fff34e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0fff34ec7ef04be036d9d5a6930e4504c9960e74))
* Update rabbitmq-components.mk ([`bb3e474`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/bb3e474edcfb69a37e9096ab53396fea117646bf))
* Update rabbitmq-components.mk ([`531d53d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/531d53d34a8a12a7ecf9417873a367187ab642bc))
* Update rabbitmq-components.mk ([`22db3d8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/22db3d86950f535396d655208f8fecd9cd680af4))
* Update rabbitmq-components.mk ([`edf811f`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/edf811f3a548d39eeeb095b9109406eca76a0de1))
* Travis CI: Update config from rabbitmq-common ([`ca2cb5c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/ca2cb5c052b6c5f491087722ab9b79cb3734c7ec))
* Update rabbitmq-components.mk ([`47db14d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/47db14dc7d4fced0fd4a9865907800ca3b13c2a8))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.0`:

* Update erlang.mk ([`30aa613`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/30aa6139973abe3dd1c97b5c9a5db6c299d81187))
* Update rabbitmq-components.mk ([`e58e40b`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/e58e40ba69c68d80d6206724c7753eb067dc59f7))
* Update rabbitmq-components.mk ([`d5ba492`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d5ba492ae280b7b5c0eb704aa7cf5830f1ec3f0a))
* Add API endpoint examples ([`c09c3cc`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c09c3cc1d83c03ad9714358e885b6ffa29a0fea5))
* Update rabbitmq-components.mk ([`db8f13f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/db8f13f1be907db0bb9cd983b35599d891f32576))
* Update rabbitmq-components.mk ([`b87f166`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b87f1666b1d796f3b63aa8f3ca9fc6cc543ccad1))
* Update rabbitmq-components.mk ([`d9795cd`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d9795cdc9fe79f1d964ef1a803b7c03ca9a786e3))
* Speciaised dispatch route for move messages. ([`67b348f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/67b348fb36e561ffc4531cb1bd6fb436e4b64333))
* Travis CI: Update config from rabbitmq-common ([`3fb28a9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3fb28a92a0cc09a4d2ba9282cb950f23423d2262))
* Update rabbitmq-components.mk ([`22e5610`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/22e561031399e28f49d124d134a63c3acc3830ae))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.0`:

* Update erlang.mk ([`71e5321`](https://github.com/rabbitmq/rabbitmq-top/commit/71e532136fa1a63df2e4ac4ba99a9db34b168ab7))
* Update rabbitmq-components.mk ([`5bc9121`](https://github.com/rabbitmq/rabbitmq-top/commit/5bc9121ce7fa726fd085d906c04de7e0215f3eb7))
* Update rabbitmq-components.mk ([`2682ce6`](https://github.com/rabbitmq/rabbitmq-top/commit/2682ce6546f1cd3edc7eb95c9ecd5ee57f95f4a4))
* Update rabbitmq-components.mk ([`76306d1`](https://github.com/rabbitmq/rabbitmq-top/commit/76306d13d7b4cdec3e851f087758c5bff2526159))
* Update rabbitmq-components.mk ([`76a2d57`](https://github.com/rabbitmq/rabbitmq-top/commit/76a2d57bad525dda6123a949d62ff90fba838fd0))
* Update rabbitmq-components.mk ([`eb48f84`](https://github.com/rabbitmq/rabbitmq-top/commit/eb48f84002ed0094591b974ade07e7e6f0315303))
* Fix node & rows selector post jQuery 1.12 upgrade ([`8dffdad`](https://github.com/rabbitmq/rabbitmq-top/commit/8dffdadc75418c7a7cb21e1ffc5ac7dd8c5f82d6))
* Travis CI: Update config from rabbitmq-common ([`090069e`](https://github.com/rabbitmq/rabbitmq-top/commit/090069ebb546d3281a39ff6cd1f9a6243e0054e2))
* Travis CI: Update config from rabbitmq-common ([`18e27a1`](https://github.com/rabbitmq/rabbitmq-top/commit/18e27a1c3b9bbc53ba387e56bbe6c6b06be3f173))
* Update rabbitmq-components.mk ([`b901d9d`](https://github.com/rabbitmq/rabbitmq-top/commit/b901d9d3f667631fd5407a19df1c68827bfb3e57))
* Update rabbitmq-components.mk ([`33a58d4`](https://github.com/rabbitmq/rabbitmq-top/commit/33a58d44657c157851149afb170164d1f9bf707c))
* Update rabbitmq-components.mk ([`a923129`](https://github.com/rabbitmq/rabbitmq-top/commit/a92312994c1752bc92f513a6d7c648f602bbaebc))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.0`:

* Update erlang.mk ([`55a3f11`](https://github.com/rabbitmq/rabbitmq-tracing/commit/55a3f11ec0a989f36d53928896690a122b42c79f))
* Update rabbitmq-components.mk ([`658e0df`](https://github.com/rabbitmq/rabbitmq-tracing/commit/658e0df819d09bc7fee5719b76c34e9304b6fd0f))
* Update rabbitmq-components.mk ([`cddd1cb`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cddd1cb42ce49dd24da82fee3500ab0da55c96c8))
* Update rabbitmq-components.mk ([`e764333`](https://github.com/rabbitmq/rabbitmq-tracing/commit/e764333d068066fd5bc8a82bc0e449210be3a153))
* Update rabbitmq-components.mk ([`75646fa`](https://github.com/rabbitmq/rabbitmq-tracing/commit/75646fad81e9bd6227acd3b3e2cc5be6b82b3b6f))
* Update rabbitmq-components.mk ([`9e8eb3f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9e8eb3f2667b6e4283f6b2e758f8ae08f0b36bab))
* Travis CI: Update config from rabbitmq-common ([`2ff44b9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/2ff44b9b45606ca18794c50fe6c7fd60ecbbaeb0))
* Update rabbitmq-components.mk ([`f0ada47`](https://github.com/rabbitmq/rabbitmq-tracing/commit/f0ada477b71a343d21e73282bcd8d2343ac266ad))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.0`:

* Update erlang.mk ([`37d670b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/37d670b0426a3bc16c4e81badd12f002962e23b8))
* Update rabbitmq-components.mk ([`0286281`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/02862812d4ee83256fc20b5de3b0096ac49f20b7))
* Update rabbitmq-components.mk ([`46f4c79`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/46f4c79fd89d50bd40317cc397f20c7a3c606f8b))
* Update rabbitmq-components.mk ([`90e47fd`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/90e47fd69474c8bee12368770d4e74748c109bfc))
* Update rabbitmq-components.mk ([`d2dbfe0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d2dbfe0b8130e8c0f961fddc3014d26ec1084240))
* Update rabbitmq-components.mk ([`4c54b1f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4c54b1fe3665d0bd8bd2842c7730378bf768ea56))
* Travis CI: Update config from rabbitmq-common ([`3c94d8b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3c94d8b9a983dc86d681d0defb5a88d7b2618f36))
* Update rabbitmq-components.mk ([`a6e2a6f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a6e2a6f30b7ac30ba52570fb0e406b1fc2687aa9))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.0`:

* Update erlang.mk ([`5792455`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5792455728a272f9f048ba78180ed271f15987f1))
* Update rabbitmq-components.mk ([`0a3d21f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/0a3d21f3f60ce7aa70cde87387fcd89ca9a0a398))
* Update rabbitmq-components.mk ([`fa78586`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/fa7858634e181716344432129485db822d437993))
* Update rabbitmq-components.mk ([`e688f4c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/e688f4c1bf41458f059458429662b1e0c0ea0056))
* Update rabbitmq-components.mk ([`ad5d07a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/ad5d07a0e92a6572dbd5a185f33f069b6d0e733f))
* Update rabbitmq-components.mk ([`bc4d63f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/bc4d63f1308f1e234496582fe8315f7a19ab806e))
* Update rabbitmq-components.mk ([`dd5434e`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dd5434e5b6702c8f1778b4dda2b493888765de20))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.0`:

* Update erlang.mk ([`e8bf06e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/e8bf06e94dac1b60a9c40d2017b6701a40531f94))
* Update rabbitmq-components.mk ([`2459bf9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/2459bf91fbf5066524d4c6404a177839e2e46f7d))
* Update rabbitmq-components.mk ([`b25c565`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b25c56503362b828d59f00d973bd6b4840912776))
* Update rabbitmq-components.mk ([`0e5d7f7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0e5d7f7ce90200539a118e64c62b072412d5c7cd))
* Update rabbitmq-components.mk ([`b82dd30`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b82dd308ca1e4a420f019323a975b6a172a1a25e))
* Update rabbitmq-components.mk ([`0d4c95f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0d4c95f05ccd5c210ba2590d174146038aa94829))
* Travis CI: Update config from rabbitmq-common ([`1a58448`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1a58448cb106505e022870358d10e404ebada710))
* Update rabbitmq-components.mk ([`43e9afa`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/43e9afaef30ea26af4d874dba7a5d165a0dbaf30))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.0`:

* Update erlang.mk ([`c5f07a7`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/c5f07a716503da186fb784d5db1032e8db67a99d))
* Update rabbitmq-components.mk ([`695d958`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/695d95807168fd26a8e6169e62b155a6c31f842f))
* Update rabbitmq-components.mk ([`b1d706d`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b1d706d1cc4f2fa1023a5de06bc8fc48423e4a50))
* Update rabbitmq-components.mk ([`4bbf539`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/4bbf539ecb1bff3a2162b8dffab6457024379869))
* Update rabbitmq-components.mk ([`6799ffd`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/6799ffd89609bdfb58d912a5d716dbbe5a73789f))
* Update rabbitmq-components.mk ([`232e855`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/232e855d983407ec069ef3b4c0145e0fc4fefb21))
* Update rabbitmq-components.mk ([`3d5bd73`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3d5bd73f10f3756a4c17362da8126575ab0d1bae))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.0`:

* Update erlang.mk ([`dcad62c`](https://github.com/rabbitmq/rabbitmq-aws/commit/dcad62c3e087296f47ac476af7f5434dc694c8e6))
* Update rabbitmq-components.mk ([`d8b8fb8`](https://github.com/rabbitmq/rabbitmq-aws/commit/d8b8fb8589bb1ba6a532e69305c285bb32c3a99d))
* Update rabbitmq-components.mk ([`c7cf7e0`](https://github.com/rabbitmq/rabbitmq-aws/commit/c7cf7e048fedfa1ea2a46cc1ea2d7173da122bb5))
* Update rabbitmq-components.mk ([`68e043e`](https://github.com/rabbitmq/rabbitmq-aws/commit/68e043edc4d8b6c13a7bb60b3a45e73626096778))
* Update rabbitmq-components.mk ([`544c7b2`](https://github.com/rabbitmq/rabbitmq-aws/commit/544c7b225e42d86993463371306aae15d91f9185))
* Update rabbitmq-components.mk ([`abcdea4`](https://github.com/rabbitmq/rabbitmq-aws/commit/abcdea45cb7bafc25ff99914ec3f1781f6dca0eb))
* Clarify a confusing log message ([`8752b27`](https://github.com/rabbitmq/rabbitmq-aws/commit/8752b272a0321c1032edbf220c52c23b7749bbe2))
* Update rabbitmq-components.mk ([`0a7f5f6`](https://github.com/rabbitmq/rabbitmq-aws/commit/0a7f5f6792107321b2c9816adfcdeff903384212))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.0`:

* Update erlang.mk ([`24a0aa0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/24a0aa0943764921f57ebf2feb6fb2e38c69dd59))
* (c) year ([`25d4893`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/25d4893f2ae1bd17ca3cf6865b566d1e93bf3519))
* Update rabbitmq-components.mk ([`0f4dd11`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/0f4dd115029fb0cdbb6b649da262ae7c010cf909))
* Update rabbitmq-components.mk ([`f52494c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f52494c203d0d80b0e4bde0dd2963dba5147c0f4))
* Update rabbitmq-components.mk ([`e03eed2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/e03eed21d47cf3a4d5d0e3c4e36fdf56a24ca5bc))
* Update rabbitmq-components.mk ([`d9a9404`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d9a940498aa3e801f188b2004ef354de16f03a09))
* Update rabbitmq-components.mk ([`5fc7f31`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5fc7f31b5607931ee16f45e89d1a56332416270a))
* Update rabbitmq-components.mk ([`0e527c1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/0e527c17a235154f61f328f99539cd7b528dec5a))
* Update rabbitmq-components.mk ([`f9a5afa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f9a5afa2dfee5445ab0302b0f8692b414a936551))
* README updates ([`e3d1cec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/e3d1cec644af988f7f62d3d54ae8b176e170578b))
* Travis CI: Update config from rabbitmq-common ([`db3f123`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/db3f12306097d99852f4cd4590a6b8a45e11e536))
* Update rabbitmq-components.mk ([`dec0231`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/dec02316eb6e24878122a7400638fe5531724458))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.0`:

* Update erlang.mk ([`6986aca`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/6986aca86a9210de144d12eb739f20f6397c8a45))
* This mechanism should support randomized startup delay ([`82d5517`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/82d5517fdc129b10a46c9b0fc7ad25674d8e1a31))
* Explain how to "install" and enable this plugin ([`e520f89`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e520f89c4f28435c164a8ab2bc44699f40d5cdc3))
* Update rabbitmq-components.mk ([`474ff9e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/474ff9e1a55c192ea3bf16beaa114a9669d2c0eb))
* Update rabbitmq-components.mk ([`78199f1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/78199f1b116e7304f879ed591638cd9f7beb66c2))
* Update rabbitmq-components.mk ([`7784ad1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7784ad17c3d152457df4d1a4ea8397353403f854))
* Update rabbitmq-components.mk ([`c865f27`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/c865f27a6fd74d50db4805573ae24b922feb9c19))
* Update rabbitmq-components.mk ([`31d8b32`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/31d8b32b6c93450b1177e815f40fba03f9557dd4))
* Update rabbitmq-components.mk ([`44ed5b6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/44ed5b6c8b96da94a77c2e781959596b16901543))
* Update rabbitmq-components.mk ([`6f6a046`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/6f6a046a99693912ae1fb59e3c73aaf4087d3b59))
* Clarify what this plugin is and isn't [ci skip] ([`1c212eb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/1c212eb55dfeeebbb3a9ea5abb335e61b31013c3))
* Link to doc guide ([`f708dee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/f708deeaee3e6a65ed33ecd04758b4d37ff5ec03))
* Travis CI: Update config from rabbitmq-common ([`0696065`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0696065fef3c1da200e6c8121b53422922b97fb6))
* Configure HTTP client proxy at init step ([`0864f8d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0864f8dee999dabc987e9bc066219f5cd24a32d4))
* Extra debug logging, references #6 ([`bbae8c9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/bbae8c980a1df8315c9e8e5d7457d4f5cbd283f5))
* Update rabbitmq-components.mk ([`cecdaf6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/cecdaf6c627a81cf0763537b6ab0e14f02bd89fb))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.0`:

* Update erlang.mk ([`018b1a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/018b1a0192f86ad4fed5bac39800a780b9f02318))
* Explain how to "install" this plugin ([`784c8c0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/784c8c03beaa7dd2bacfa2b8b611bd814b7b36da))
* Add more Cuttlefish schema tests ([`028b1d7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/028b1d7ebbcc83337146524f13fe381074bd001a))
* Update rabbitmq-components.mk ([`a39a1a6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a39a1a62be8c2bab7cb648f629bfb93b2e3d1abe))
* Update rabbitmq-components.mk ([`0899f4c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0899f4cc9ca0d421e603cce5d46f1482f79d9c00))
* Update rabbitmq-components.mk ([`a9f9ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a9f9ba5b2835ac0812c43b89e14ded4edb6d66e3))
* Update rabbitmq-components.mk ([`92b933b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/92b933b929ed82c2982d40369d345a0597c7a864))
* Update rabbitmq-components.mk ([`f58a9b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f58a9b27fec131dc5095c496a724782d8c7df242))
* fix broken schema mappings ([`1424153`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/14241534d5e34ace33a3742a21b3438a73e7f2e5))
* Update rabbitmq-components.mk ([`6ed647f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/6ed647f0890b2bfce82527600eae421979c807e1))
* Update rabbitmq-components.mk ([`4f1226b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4f1226b3a149966def0eb76ec7a4f15f18bf20f3))
* Clarify what this plugin is and isn't [ci skip] ([`4a88784`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4a887849d64caccd92e993d0dbf09d2adefa5553))
* add notes for why to need deploy rbac yaml file ([`b61ca03`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b61ca0395095cd4e827f44ec9e91554cce8385bb))
* Add RBAC configuration to example ([`e022251`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e0222510e5f69b98c21b92fa14db7ee57887daf6))
* cosmetics ([`e73ba76`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e73ba76e1ca2ca47957534295e6d95df86b54c71))
* cosmetics ([`4773981`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4773981cccaf6dd30fbfca8e0ad92cfc46c77d72))
* typo numbers ([`db89763`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/db89763db61e34fc53393e7d58fb536b9f726f6d))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`010e728`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/010e728d412b0f4fcf11b04be27084fb2376e842))
* Link to doc guide ([`30417c5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/30417c5bba0c8a54bc1ce39dbdede494f426ed8a))
* Travis CI: Update config from rabbitmq-common ([`d4cb1a5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d4cb1a5cde15b8958fb806d7943815661e07f265))
* Change the docker image link ([`9c8269f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/9c8269fc9b7c4c407ba33a5edfeb79ff193f98da))
* Configure HTTP client proxy at init step ([`07b7ac2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/07b7ac2f68ccaaa1109d5fd413fd056142ad4607))
* Change link image ([`380edc5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/380edc5a11adec94516b4accebfadf9af516cba4))
* Update rabbitmq-components.mk ([`22ed652`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/22ed652bae223c54a8aa4a5a4dd492866e0ee26a))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.0`:

* Update erlang.mk ([`2aa22b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2aa22b247563f881ddd3e0af684221c581132c41))
* Link to the peer discovery subsystem announcement post ([`d6773eb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d6773eb727000b1c7989372dd9df7074b1726103))
* Explain how to "install" this plugin ([`1a26841`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/1a268415ecab6c3c3bfc8fe89e3f721517830f19))
* Update rabbitmq-components.mk ([`2d6b0bd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2d6b0bd8489aa58c835e156cfc5429199eb35a4a))
* Update rabbitmq-components.mk ([`9e8210d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/9e8210dd3621246a1a217bd19dc1061a0d51dc38))
* Update rabbitmq-components.mk ([`3562996`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/35629965d968370470b86ee12205357ae138d8ee))
* Update rabbitmq-components.mk ([`8cc36db`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8cc36db1fef34fb18d34c44ded92558d2c591c37))
* Update rabbitmq-components.mk ([`be034ba`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/be034baf6a2130ecf7a964b20b569813a8de1f64))
* Set initial health check status to Passing ([`09faae7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/09faae75f0faf26cbfee00ce2350a6b6d21e9d04))
* Update rabbitmq-components.mk ([`ad74e92`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ad74e92ff6deec1a567d6cb696d1581f046c1dd8))
* Update rabbitmq-components.mk ([`159a16d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/159a16da00651857f8b321fd1ec084c789ad9d6b))
* Clarify what this plugin is and isn't [ci skip] ([`9da0389`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/9da03895e6bb05914f554cf16680729f41c54011))
* Link to doc guide ([`e22d27f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/e22d27f09f6c0a56313218736147701ede71c657))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`58d45ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/58d45cee6ebee06d592d2df52b91b1d67bbcd756))
* Travis CI: Update config from rabbitmq-common ([`8f9bdd1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8f9bdd1f89afb447d260eba4a64d72cd06848e63))
* Compile ([`0cd2fba`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/0cd2fba7536f64e2432e6685b9e3306f9bbcffa8))
* Export init/0 ([`0ca2ce9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/0ca2ce936512ceb83e3950be30046a8d38a2cff9))
* Configure HTTP client proxy at init step ([`7c34562`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7c34562d4afe25c4fdb540ab5eeb4d524d04f4d8))
* Change docker image link ([`bdfdb81`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bdfdb81c4bde7bc7ae4715681613fcceffefa0d8))
* Update rabbitmq-components.mk ([`830c182`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/830c1823cc2feda1903a98beb2d62279dc1b78ff))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.0`:

* Update erlang.mk ([`83ad2be`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/83ad2bef627549ba2193610d7690f0984a706525))
* Explain how to "install" this plugin ([`f5e8b73`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f5e8b734b70211489807d593c5cb061773bf0bfb))
* Update rabbitmq-components.mk ([`a94115c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a94115cce59eaae9250d4b95f7e723c8304d2779))
* Update rabbitmq-components.mk ([`991d1ee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/991d1ee6c6063346504054eda3ab86e82563aea4))
* Update rabbitmq-components.mk ([`36ea1ad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/36ea1adcc8f783e093e18ae6c39310c7cbba67ff))
* Update rabbitmq-components.mk ([`673ccdc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/673ccdce6ad857e346f722e9ca97f274d1220003))
* Update rabbitmq-components.mk ([`ee29b18`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/ee29b1860baf604d116a664302580bec40bd7ef7))
* Update rabbitmq-components.mk ([`bcf280c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/bcf280c01303d67f100feae4d2c6e75a09d16d8d))
* Update rabbitmq-components.mk ([`9bfdc55`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/9bfdc55a75e358cb78e2d8fc938817ae6ae41914))
* Clarify what this plugin is and isn't [ci skip] ([`e4a7f72`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/e4a7f72797bf6a8d6380a6062e9b13c4a0610b9d))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`ce9cece`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/ce9cecebd959263f9f070550e9b75c2f944027d5))
* Link to doc guide ([`183b74f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/183b74f9d1e74db8716a7fa9f133646f64b7d4cf))
* Travis CI: Update config from rabbitmq-common ([`73d8434`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/73d84340602b2b3c0aae2bbce0a14c59792acd10))
* Configure HTTP client proxy at init step ([`90c3c94`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/90c3c9471c4f44c8f2d2f619e0b79fe3b72cb48f))
* Use a constant for HTTP client module here as well ([`a065de0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a065de0c7505f10dede3e102b8820895982810cd))
* Change docker image link ([`c8edaea`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c8edaea73e062c19b60d2ccfb8dfc69b524ba453))
* Update rabbitmq-components.mk ([`1046eb8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1046eb8f73683c0b0ecc0425a00e7ec4df33efad))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.1-beta.1`:

* Update erlang.mk ([`a3f7665`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a3f7665f07fb64b4db310e47df12da0846a0fb1b))
* Update rabbitmq-components.mk ([`7f36946`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7f36946c855475d326355d69bb5201e469ca6f3f))
* Update rabbitmq-components.mk ([`e22d674`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e22d674583e55822d2927b105c2c45ec034b918f))
* Update rabbitmq-components.mk ([`5a6d711`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5a6d7112638e33a57008611ae81c62b873b74daf))
* Update rabbitmq-components.mk ([`9e44bc7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9e44bc73d603e43cfe976e47b853052e2c097eb7))
* Update rabbitmq-components.mk ([`aea7945`](https://github.com/rabbitmq/rabbitmq-server-release/commit/aea7945279e53842430af8f89fa0c63b1909bba8))
* OCF RA: Do not consider local failures as remote node problems ([`056f7ed`](https://github.com/rabbitmq/rabbitmq-server-release/commit/056f7ed2ec98eef4d57b959b42dd88a202ddc69e))
* Revert "Change to 2750" ([`3e3255d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3e3255d063641124c755d57d5766163a93af3324))
* Ensure files created by RabbitMQ are not world-readable. Add gid bit to /var/log/rabbitmq to ensure sub-directories and files are group-id "adm" ([`d630709`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d630709ae7c81c59d0160ca74955a677f9994668))
* Make adm group owner of /var/log/rabbitmq ([`ead5879`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ead58795ef4c8244fac5886c3b495f83128e67f2))
* OCF RA: Fix syntax error ([`ea745e6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ea745e62c4cac7e11ad508e0ca66f0bac8385136))
* OCF RA: Fix syntax error ([`8ab892e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8ab892e519eb3d5a4080fd76cf2c1c2251d84358))
* OCF RA: Avoid promoting nodes with same start time as master ([`b7c0c5a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b7c0c5a5b5e59df8717f95bd439d596620e81a09))
* Explicitly set our recommended open files limit ([`eedeca1`](https://github.com/rabbitmq/rabbitmq-server-release/commit/eedeca1b5df6b0890547bbb0b611e8ecd7d8fcfa))
* OCF RA: Fix logging in start notification handler ([`a6dc3f9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a6dc3f91b0c1038927567cbdce9f6a9538904075))
* OCF RA: Do not start rabbitmq if notification of start is not about us ([`2f284bf`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2f284bf595dbbe1938a1ce3028b0299b1a75a6cc))
* OCF RA: Fix test for no node in start notification handler ([`a8e7a62`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a8e7a62513567b7beab895115d88f57257d21856))
* OCF RA: Avoid promoting nodes with same start time as master ([`62a4f75`](https://github.com/rabbitmq/rabbitmq-server-release/commit/62a4f7561171328cd1d62cab394d0bba269ea7ad))
* Update rabbitmq-components.mk ([`f2c1e48`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f2c1e48f08540f7508ee9a97ad2af301847132c7))
* Require Erlang 19.3 to install RabbitMQ on windows. ([`58dd6e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/58dd6e03acd99d2d42ec979f30e9f2bff1f43c0a))
* upgrade: Testsuite was moved to rabbitmq-ci ([`ea4e78e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ea4e78e5d2be6248a6899bc62f56c154aaca735a))
* upgrade/upgrade-to-3.8-helpers.sh: Add v3.8.x helper ([`fc560a9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/fc560a973ba31bb984306c0a0603e583e7a88cb1))

# Changes since RabbitMQ 3.7.0

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.3`:

* Revert "rabbitmq-early-test.mk: Start common_test node with `-hidden`" ([`7a05806`](https://github.com/rabbitmq/rabbitmq-common/commit/7a058063476aa04e18c895641e642406e7564db7))
* rabbitmq-early-test.mk: Start common_test node with `-hidden` ([`4f9828b`](https://github.com/rabbitmq/rabbitmq-common/commit/4f9828b36f608e8fd97f49ed82d0c01f9aed6ce4))
* Update erlang.mk ([`09e1324`](https://github.com/rabbitmq/rabbitmq-common/commit/09e1324400d20e72b86ee81d75e99dec97e0565b))
* Update erlang.mk ([`9ff69ce`](https://github.com/rabbitmq/rabbitmq-common/commit/9ff69ce68b20682f8c78a919199f75b09d2095a5))
* Handle {ongoing_change_to, NewValue} responses from net_kernel:set_net_ticktime/2 ([`cf78ab8`](https://github.com/rabbitmq/rabbitmq-common/commit/cf78ab80653e1e5cfe06be79288f83d4cee5798e))
* rabbit_net: Ignore Dialyzer warnings in socket_ends() and unwrap_socket() ([`0fd64d7`](https://github.com/rabbitmq/rabbitmq-common/commit/0fd64d76e28696977c716ee712631d176b594038))
* Explicitly ignore return values we don't care about ([`27a7bd3`](https://github.com/rabbitmq/rabbitmq-common/commit/27a7bd3434b131eef268ff090dc2e70cc774a0c0))
* lager_forwarder_backend: Fix spec of #state{} ([`9956655`](https://github.com/rabbitmq/rabbitmq-common/commit/995665520267e9122f82175826c842fcd36abe11))
* rabbitmq-build.mk: Only add rabbitmq-cli to compiler path for plugins ([`774c80d`](https://github.com/rabbitmq/rabbitmq-common/commit/774c80d20383e53e2d81e9c69aa8c44ccf901d3c))
* vm_memory_monitor: Fix spec of get_cached_process_memory_and_limit() ([`3995541`](https://github.com/rabbitmq/rabbitmq-common/commit/399554191d3ab5f992477b429e86aca9535a2920))
* gen_server2: Document that terminate() doesn't return ([`fe02fc1`](https://github.com/rabbitmq/rabbitmq-common/commit/fe02fc15d4665d574edd9afd053dc421f9048279))
* rabbit_core_metrics: Fix return values of several functions ([`5949072`](https://github.com/rabbitmq/rabbitmq-common/commit/5949072a7b06e37f260e8a640aa439b9db3feef2))
* rabbit_log: Document that handle_damaged_io_system() doesn't return ([`874ebf0`](https://github.com/rabbitmq/rabbitmq-common/commit/874ebf07318aac14242b609fca90ea1a641ba2da))
* rabbit_misc: Fix specs of rpc_call() and get_gc_info() ([`36c710e`](https://github.com/rabbitmq/rabbitmq-common/commit/36c710e23a07e4c6fdea66d108a75c033dabbfb0))
* rabbit_heartbeat, rabbit_writer: system_terminate() doesn't return ([`6236426`](https://github.com/rabbitmq/rabbitmq-common/commit/623642617bb84e165e4a889c8e50bb9f58b3922e))
* supervisor2: #state.dynamics can be 'undefined' ([`04203d5`](https://github.com/rabbitmq/rabbitmq-common/commit/04203d5b5d2768d80107c611619c437d50cc7f48))
* Explicitly ignore return values we don't care about ([`07e1a97`](https://github.com/rabbitmq/rabbitmq-common/commit/07e1a977954cbea807137a477ac211cb4fc1c620))
* worker_pool_worker: Fix set_timeout() specifications ([`1fa2945`](https://github.com/rabbitmq/rabbitmq-common/commit/1fa29459b11fba8b7f3bdc212657d6337f791c66))
* app_utils: Document explicitly anonymous functions which throw exceptions ([`2eb13af`](https://github.com/rabbitmq/rabbitmq-common/commit/2eb13afbcc5f0c776bf4894ef4b963f128713458))
* .gitignore: Ignore PLT files from Dialyzer ([`1026200`](https://github.com/rabbitmq/rabbitmq-common/commit/102620070dae3c79957e24b540f895f44670cf37))
* ssl_compat: Restore Dialyzer attribute now that `code_version` works with it ([`babe732`](https://github.com/rabbitmq/rabbitmq-common/commit/babe7325fa51267aaece10dfa9b144b3817c15fb))
* code_version: Handle `-dialyzer` attributes ([`1193862`](https://github.com/rabbitmq/rabbitmq-common/commit/1193862c8f4902041fc905f45e1cbd38a039dd14))
* rabbitmq-tools.mk: Move `rabbitmq-components.mk`-related targets there ([`db1c752`](https://github.com/rabbitmq/rabbitmq-common/commit/db1c7529771de0df8cfb14f915d7c67a411e7581))
* rabbitmq-components.mk: Compare branch names before updating `rabbitmq-components.mk` ([`2a9ff77`](https://github.com/rabbitmq/rabbitmq-common/commit/2a9ff773daa164f5f0f7ae79888104bb2928f9de))
* Update cowboy to 2.2.2 ([`d16fbf0`](https://github.com/rabbitmq/rabbitmq-common/commit/d16fbf0e227e7aeb4bb94562ef378289cc66549e))
* Revert "ssl_compat: Silence Dialyzer warning about ssl:connection_info/1" ([`bb75c3a`](https://github.com/rabbitmq/rabbitmq-common/commit/bb75c3aecbd0f9e4428a88d76969a58b6d63c411))
* .gitignore: Ignore PLT files ([`3aa619e`](https://github.com/rabbitmq/rabbitmq-common/commit/3aa619e9ef81cfe6db0c776e6cd829ce234a7881))
* rabbitmq-components.mk: Fix $(possible_base_rmq_ref) value ([`8bd8ce9`](https://github.com/rabbitmq/rabbitmq-common/commit/8bd8ce9151dfc85d7b82e54e4abf0fb9b963b05c))
* Revert "Extend amqqueue record to include queue type" ([`e564cb3`](https://github.com/rabbitmq/rabbitmq-common/commit/e564cb3922215a562314c4f1edaee8535ad3f8a0))
* Extend amqqueue record to include queue type ([`fab3d04`](https://github.com/rabbitmq/rabbitmq-common/commit/fab3d04c8d96ff623abfce43fa0922cfd7a2e8c7))
* Bump (c) year ([`ffda1dd`](https://github.com/rabbitmq/rabbitmq-common/commit/ffda1ddebe3475f8dfa5f1e6c4f389a56d3771a3))
* Travis CI: The base branch may become v3.8.x one day ([`1c64601`](https://github.com/rabbitmq/rabbitmq-common/commit/1c64601532b78cdc4e103e821851eaf4f8b24fec))
* Peer discovery backend: add an optional init callback ([`9b4b327`](https://github.com/rabbitmq/rabbitmq-common/commit/9b4b327a7d5be15ac7da8fb8a6298929d419cb0c))
* Add a macro to identify processes in Looking Glass ([`e5fd2d4`](https://github.com/rabbitmq/rabbitmq-common/commit/e5fd2d4ea4cd3567723e02262eb544df62e41f24))
* rabbitmq-components.mk: check-rabbitmq-components.mk is always successful for rabbitmq-common ([`d229a1e`](https://github.com/rabbitmq/rabbitmq-common/commit/d229a1ec17856eee18c82c02c1fcdb270eaf2b85))
* ranch_proxy_protocol 1.4.4 ([`fa6cf9d`](https://github.com/rabbitmq/rabbitmq-common/commit/fa6cf9d171e54872ced815c6ca73bb69106abec2))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.3`:

* Handle bump_reduce_memory_use info message ([`b47a77256`](https://github.com/rabbitmq/rabbitmq-server/commit/b47a77256d49b1eff4e72219b7d5e59b82815496))
* Update erlang.mk ([`3c5b279fc`](https://github.com/rabbitmq/rabbitmq-server/commit/3c5b279fcf5943e60efac551c9f0ee297d614d07))
* Update erlang.mk ([`7eab12c93`](https://github.com/rabbitmq/rabbitmq-server/commit/7eab12c93e0c04000a4cfcac327fb492d26a9a71))
* Log a message when we fall back to randomized startup delay ([`92b1de663`](https://github.com/rabbitmq/rabbitmq-server/commit/92b1de6630d299415feb4fe863d5db0b06142e8d))
* Log a message when we fall back to randomized startup delay ([`668425ee1`](https://github.com/rabbitmq/rabbitmq-server/commit/668425ee1796db2310e0761ee09d85923606905c))
* Correct generated randomized startup delay range key ([`6e9b3d1ba`](https://github.com/rabbitmq/rabbitmq-server/commit/6e9b3d1ba4ada577a370b7cdebfcf699aef07f65))
* Correct generated randomized startup delay range key ([`a92f15030`](https://github.com/rabbitmq/rabbitmq-server/commit/a92f15030b7a5c8fd70fa4eb1da64ef23cc8f575))
* Test RABBITMQ_var vs var behaviour when using rabbitmq-env.conf ([`c364f9e55`](https://github.com/rabbitmq/rabbitmq-server/commit/c364f9e5539c5c1a9a89f2968e6100934171e076))
* Fix default maximum number of Erlang processes ([`512a57bc6`](https://github.com/rabbitmq/rabbitmq-server/commit/512a57bc6173ca9ceb49ed2c86a14d39dd54ccfd))
* Test RABBITMQ_var vs var behaviour when using rabbitmq-env.conf ([`118b44863`](https://github.com/rabbitmq/rabbitmq-server/commit/118b448631a699736f1380d7990989c7e61f94ff))
* Remove merge artifact ([`f38e9c4f4`](https://github.com/rabbitmq/rabbitmq-server/commit/f38e9c4f44892ee6fb4c78d51e7124e20a6de61a))
* Ensure SERVER_ERL_ARGS are set on Windows ([`ff5d55a21`](https://github.com/rabbitmq/rabbitmq-server/commit/ff5d55a21b5f2d94e56b0e50c36233211b0dc93d))
* Variables in rabbitmq-env.conf and rabbitmq-env-conf.bat do not begin with RABBITMQ_, adjust Unix and Windows files accordingly ([`c4b1f36ec`](https://github.com/rabbitmq/rabbitmq-server/commit/c4b1f36ecc57bb3bdb7d319d35abfb95e92c3b7d))
* Make maximum number of Erlang atoms configurable via env ([`c182d5129`](https://github.com/rabbitmq/rabbitmq-server/commit/c182d51294dd560877ad98a250015869b8f8015b))
* Make maximum number of Erlang processes configurable via env ([`3e7f271a2`](https://github.com/rabbitmq/rabbitmq-server/commit/3e7f271a2f6c49e37170a1169d2c495f4983029b))
* Make maximum number of Erlang atoms configurable via env ([`b1e163fd6`](https://github.com/rabbitmq/rabbitmq-server/commit/b1e163fd6f385af03c65dbe421def3597ce01df2))
* Make maximum number of Erlang processes configurable via env ([`2739b400a`](https://github.com/rabbitmq/rabbitmq-server/commit/2739b400a4500369b1762b0f82b68cf64047e451))
* Address minor issues discovered in rabbit_config ([`0f023e97e`](https://github.com/rabbitmq/rabbitmq-server/commit/0f023e97eb712e4989b47cb201a6a4838c985c63))
* Address minor issues discovered in rabbit_config ([`7bb8c758a`](https://github.com/rabbitmq/rabbitmq-server/commit/7bb8c758a3eb4631b14caa8d637d7a1af8770281))
* Add 1 or greater validator, since tick time can not be zero ([`4793d6fe0`](https://github.com/rabbitmq/rabbitmq-server/commit/4793d6fe02adcf850b5e80e83238d355fd670926))
* Add a validator for net_ticktime ([`2830a7ded`](https://github.com/rabbitmq/rabbitmq-server/commit/2830a7ded7ddb99aa2e53c7f23904f0f7d98e12e))
* Support kernel.net_ticktime in Cuttlefish configuration ([`be6aedf52`](https://github.com/rabbitmq/rabbitmq-server/commit/be6aedf52a96644345626bfc84e09ff9532a0383))
* Support kernel.net_ticktime in Cuttlefish configuration ([`fdb3e7528`](https://github.com/rabbitmq/rabbitmq-server/commit/fdb3e7528431491e5d8718ef65e28c82efeb898b))
* Ensure RABBITMQ_USE_LONGNAME is set as that is what rabbitmqctl escript reads from the env ([`717dfeea6`](https://github.com/rabbitmq/rabbitmq-server/commit/717dfeea6e40c597c3dd083e9bf8da205a810352))
* Set node name for rabbit_prelaunch step in Windows scripts ([`5874369cd`](https://github.com/rabbitmq/rabbitmq-server/commit/5874369cd5b8726447a033e1c1e3b262abad1e9a))
* Revert "Final merge of rabbitmq-server-1508 to master" ([`3464acd33`](https://github.com/rabbitmq/rabbitmq-server/commit/3464acd336bad5b1ed869bddd0c1e610ee96712a))
* Revert "Merge rabbitmq-server-1508 to master" ([`1ccb20e33`](https://github.com/rabbitmq/rabbitmq-server/commit/1ccb20e33c1e30a25e70392a45ec2da6ab0e6078))
* Remove unused -nodename argument to erl, ensure that RABBITMQ_NAME_TYPE is used correctly in Windows batch files ([`3c82673d9`](https://github.com/rabbitmq/rabbitmq-server/commit/3c82673d9bf4d143f475ed37632fc44a6c8680b4))
* Fix line continuation ([`847b118e5`](https://github.com/rabbitmq/rabbitmq-server/commit/847b118e5355277d25b219fe033d471162d43247))
* Add line continuation ([`ae7799ab0`](https://github.com/rabbitmq/rabbitmq-server/commit/ae7799ab03060bcb666955835f6346e1be79ad45))
* Remove unused -nodename argument to erl, ensure that RABBITMQ_NAME_TYPE is used correctly in Windows batch files ([`6bfe5393a`](https://github.com/rabbitmq/rabbitmq-server/commit/6bfe5393ae252d06511599b3e6753d8767af00ab))
* rabbit_router:match_bindings/2 optimize (uses ets:select directly); improves rabbit_exchange_type_headers, should improves rabbitmq_jms_topic_exchange too ([`2254c8fa3`](https://github.com/rabbitmq/rabbitmq-server/commit/2254c8fa377fb891d7c3c6e2e2e44152eab9fdcf))
* Fix batch file issues with env variables ([`a7bf9cb0a`](https://github.com/rabbitmq/rabbitmq-server/commit/a7bf9cb0abfc55f2190c5f04d3a73625b025dc8b))
* RABBITMQ_BASE is Windows only ([`633881838`](https://github.com/rabbitmq/rabbitmq-server/commit/633881838302e9b2d6f50287a613b8d9abd3d780))
* Cosmetics ([`457caeee2`](https://github.com/rabbitmq/rabbitmq-server/commit/457caeee2a7ed231eb8322454d14577c813f1d17))
* rabbit_router:match_bindings/2 optimize (uses ets:select directly); improves rabbit_exchange_type_headers, should improves rabbitmq_jms_topic_exchange too ([`6ff1fb788`](https://github.com/rabbitmq/rabbitmq-server/commit/6ff1fb788a795a08dd98b5c925e44422886691ad))
* Example file does not match the correct syntax ([`1a743bd0a`](https://github.com/rabbitmq/rabbitmq-server/commit/1a743bd0a7ccc4b9ded1624d7a1b10eb1928dce0))
* Example file does not match the correct syntax ([`5b7615cb7`](https://github.com/rabbitmq/rabbitmq-server/commit/5b7615cb7ecfa93856391cdc747a9005b863d0d5))
* Add delegate_count to Cuttlefish schema ([`fd35b2838`](https://github.com/rabbitmq/rabbitmq-server/commit/fd35b2838cd32af8a0a914666b6418db4283d2bd))
* Add delegate_count to Cuttlefish schema ([`b10c633d6`](https://github.com/rabbitmq/rabbitmq-server/commit/b10c633d63872f5fb51508252a5bfab0383df847))
* rabbitmq.conf.example: add more tcp_listen_options examples ([`46cf04ba7`](https://github.com/rabbitmq/rabbitmq-server/commit/46cf04ba7ee1c4b3f9cdcbebb889de557c248882))
* Find systemd unit via ps ([`0715e8f45`](https://github.com/rabbitmq/rabbitmq-server/commit/0715e8f45e7e58b5f02b9d9cddd852d29861de14))
* Set defaults ([`3f093e20e`](https://github.com/rabbitmq/rabbitmq-server/commit/3f093e20e133aadf342a431ffb17fc7f299b22f1))
* Add DIST_PORT settings to Windows batch files ([`8b203b3a8`](https://github.com/rabbitmq/rabbitmq-server/commit/8b203b3a8f252bf92edb428b67e63563b5d7410b))
* Add DIST_PORT settings to Windows batch files ([`0cd2fbdda`](https://github.com/rabbitmq/rabbitmq-server/commit/0cd2fbdda7e9dea7cd651020478d5981e714ad44))
* Update rabbitmq-components.mk ([`7de6eabb0`](https://github.com/rabbitmq/rabbitmq-server/commit/7de6eabb0664adaa571de782fe0abe8479bf3052))
* Update rabbitmq-components.mk ([`2fbece4d3`](https://github.com/rabbitmq/rabbitmq-server/commit/2fbece4d3c0ebc539ff5adf193dcdf06dbc35df0))
* Update rabbitmq-components.mk ([`556d5093b`](https://github.com/rabbitmq/rabbitmq-server/commit/556d5093b5f654c276f3b40cacdaabe10864dd42))
* Set distribution port range for run_escript ([`1e88e56e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1e88e56e07e8d42608e7006c8487a8624ba19999))
* Revert "Merge rabbitmq/rabbitmq-server#1486 to master" ([`30e221dcd`](https://github.com/rabbitmq/rabbitmq-server/commit/30e221dcdde35ade51ec5ad6b3542cc65f6937c5))
* Use port 35672 instead of 55672 ([`eb1a45f1b`](https://github.com/rabbitmq/rabbitmq-server/commit/eb1a45f1bc5b84aa6940a3105a8cc4906d9b4e3b))
* Add a missing line continuation ([`1e6bb9d65`](https://github.com/rabbitmq/rabbitmq-server/commit/1e6bb9d65b632ebc924b56314cdd6a4ec544dc84))
* Specify dist port range ([`1930b7215`](https://github.com/rabbitmq/rabbitmq-server/commit/1930b72158235e0c7354ab60202a7cf97a2cbb76))
* README updates ([`2a83799a1`](https://github.com/rabbitmq/rabbitmq-server/commit/2a83799a1d92676e9afe7085dbeba9aa88216736))
* README updates ([`3d9c66079`](https://github.com/rabbitmq/rabbitmq-server/commit/3d9c660798499d80dc46603502bf160f69521f72))
* Quick typo fix ([`cbc41fc54`](https://github.com/rabbitmq/rabbitmq-server/commit/cbc41fc54c2e0809e4783fd7fba70b8b11f1002f))
* Update rabbitmq-components.mk ([`d92c1959a`](https://github.com/rabbitmq/rabbitmq-server/commit/d92c1959a6fe7797861c8783465660c4e46bcae8))
* Revert "Declare a quorum queue using the queue.declare method" ([`b61c1913a`](https://github.com/rabbitmq/rabbitmq-server/commit/b61c1913a65eb73b04a1c535a5deacac73bed33f))
* Update rabbitmq-components.mk ([`08c53a4cd`](https://github.com/rabbitmq/rabbitmq-server/commit/08c53a4cd1d1c4074004631b046bbbaba9acec3d))
* typo ([`8fb6e542b`](https://github.com/rabbitmq/rabbitmq-server/commit/8fb6e542b2f53035220a1bef4e7c85db2caaea39))
* Update rabbitmq-components.mk ([`e74df9f8d`](https://github.com/rabbitmq/rabbitmq-server/commit/e74df9f8d6009543088da5096f6ba97e49cc417e))
* Declare a quorum queue using the queue.declare method ([`838656c35`](https://github.com/rabbitmq/rabbitmq-server/commit/838656c351f7259feac79f73545d96f04cc5c2c2))
* Make sure rabbit_misc:pmap callbacks do not throw. ([`04f0b1359`](https://github.com/rabbitmq/rabbitmq-server/commit/04f0b135931ae699d9fbd7a26ee928347df945c6))
* Add a README for ./docs ([`0b1417dfe`](https://github.com/rabbitmq/rabbitmq-server/commit/0b1417dfe70ef92121077507d6508a5c7d757bc2))
* Make sure this user is actually passwordless ([`ee4e68759`](https://github.com/rabbitmq/rabbitmq-server/commit/ee4e6875904bd0f643880c0de34e6c80a082445f))
* rabbitmq.conf.example: 3.7.x uses 10 TLS acceptors by default ([`e65d425c4`](https://github.com/rabbitmq/rabbitmq-server/commit/e65d425c45fabc0642405fdd578e99d2c9708405))
* rabbitmq.conf.example: update MQTT keys related to anonymous connections ([`382e588e9`](https://github.com/rabbitmq/rabbitmq-server/commit/382e588e9fcee030e75dd147be7798a94ceb8360))
* rabbitmq.conf.example: re-arrange and edit logging configuration ([`a16362a75`](https://github.com/rabbitmq/rabbitmq-server/commit/a16362a75af07dcb75eecf783448d8f85cb0b7f8))
* Improve test coverage for rabbit_auth_backend_internal:set_tags/3 ([`f5107fb3f`](https://github.com/rabbitmq/rabbitmq-server/commit/f5107fb3f973a7384c0c716f47b55607fc18a602))
* Log message typos ([`ce827cf68`](https://github.com/rabbitmq/rabbitmq-server/commit/ce827cf68fcbfa845677d1ba0f2c4e0150e1f3bb))
* Cosmetics ([`9df8a101b`](https://github.com/rabbitmq/rabbitmq-server/commit/9df8a101b3d677fc99c9580a185191f13cc94a5e))
* Prevent internal authN backend from accepting blank passwords ([`1aa3065cf`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa3065cf8ad1c7ddbd870e3d362b649a652028b))
* Explain the heads in rabbit_auth_backend_internal:user_login_authentication/2. ([`d1e52956b`](https://github.com/rabbitmq/rabbitmq-server/commit/d1e52956bb415fd79ee19347504a10640213d829))
* Do not quote RABBITMQ_CTL_ERL_ARGS and ignore shellcheck warning ([`9c79348ed`](https://github.com/rabbitmq/rabbitmq-server/commit/9c79348ed61d2c803ec4e6aa8153177fed282a18))
* log.rabbit => log.exchange ([`ccfc92d1d`](https://github.com/rabbitmq/rabbitmq-server/commit/ccfc92d1da51672c354cebc91e5fea31db16c57e))
* Add lager backend that logs to amq.rabbitmq.log ([`8c829b2ad`](https://github.com/rabbitmq/rabbitmq-server/commit/8c829b2ad8441d15ff2b11ab6008be49ec221318))
* Add lager backend that logs to amq.rabbitmq.log ([`2dc428f86`](https://github.com/rabbitmq/rabbitmq-server/commit/2dc428f86f6fe1b73ac75a7f60b601eda68aa012))
* Travis CI: Update config from rabbitmq-common ([`01687e5ce`](https://github.com/rabbitmq/rabbitmq-server/commit/01687e5ce85369338987824e95e733f0cd525cb7))
* Fix a typo spotted by xref/Concourse ([`3d8c973e2`](https://github.com/rabbitmq/rabbitmq-server/commit/3d8c973e2821d04641fb54c08105ff8e13857f62))
* Add an optional init step for peer discovery mechanisms ([`e08895d07`](https://github.com/rabbitmq/rabbitmq-server/commit/e08895d07c87bd0ba0879d1a23c856c233f29191))
* Enable the process_dump option in Looking Glass by default ([`4657a73ac`](https://github.com/rabbitmq/rabbitmq-server/commit/4657a73ac48d83505c29ce185ef5db83e5fefd1e))
* Trace all modules by default in Looking Glass ([`3a7e5430e`](https://github.com/rabbitmq/rabbitmq-server/commit/3a7e5430eac26c72c44df506558eb03f22ba6a14))
* Add a macro to identify processes in Looking Glass ([`f0c2ffa76`](https://github.com/rabbitmq/rabbitmq-server/commit/f0c2ffa768df8be093bf2aa4654b03a17f8751b0))
* Add config schema entry for total_memory_available_override_value ([`314f68b56`](https://github.com/rabbitmq/rabbitmq-server/commit/314f68b56fb93333e392c5e49b0745f5a83f03ad))
* Update rabbitmq-components.mk ([`680d75316`](https://github.com/rabbitmq/rabbitmq-server/commit/680d753164ab7cc8caa6df7b2a0fe9bc551df961))
* Add test for the application of message-ttl policy retroactively ([`88257b60c`](https://github.com/rabbitmq/rabbitmq-server/commit/88257b60c84080dd7818a39ea77e5ee930eecf8f))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.0`:

* Update erlang.mk ([`ce4d6b5`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ce4d6b58b2e35f420d15430bfb4bea4bbcfbc2c7))
* Update rabbitmq-components.mk ([`cbf81b7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/cbf81b72d9eb2d641f5e0756c7c34d94e2ef90f7))
* Update rabbitmq-components.mk ([`e82cf39`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/e82cf3955021f5e97710f2e08b4fe958618b2da9))
* Update rabbitmq-components.mk ([`839c210`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/839c210ad5b02a267bc3de4f3dc31d489b3fb416))
* Update rabbitmq-components.mk ([`78cc4e0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/78cc4e061dea9f4497e3be47f6b8a93afb5146cb))
* Update rabbitmq-components.mk ([`f837394`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/f8373945365b28381b2be3d9574a1cd6e3e54047))
* Update rabbitmq-components.mk ([`a462507`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/a462507a8daccf0d71ce6c0bec1b5230fd11446b))
* Update rabbitmq-components.mk ([`ad5f8ea`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/ad5f8ea0d79f04513675557a8baa97cceb140dfb))
* Travis CI: Update config from rabbitmq-common ([`726a801`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/726a801ceb3bb3bf7c33383849bf30f8980e9117))
* Update rabbitmq-components.mk ([`816b147`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/816b14742a6b171470c3b25b00776c4becc396f6))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.0`:

* Update erlang.mk ([`a89c241`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a89c2416f564769cdee1bc732f4285954c4c22ab))
* Update rabbitmq-components.mk ([`cbcb47c`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/cbcb47cf1d7dfbda9212c7720035f0fbb65a137a))
* Update rabbitmq-components.mk ([`5f2b730`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5f2b7305722a58931cb6a26c1c74fba12a0a077e))
* Update rabbitmq-components.mk ([`d444f21`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d444f21ac89fef78b5e6f8957f313add8c84b97c))
* Update rabbitmq-components.mk ([`5ff387d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5ff387daa9fc74ae34585a146914c802e4911694))
* Update rabbitmq-components.mk ([`40f602d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/40f602d660a0d7c9334f1600f63ef8418b1cbb96))
* Update rabbitmq-components.mk ([`5071bd2`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/5071bd2b9958cc0b53f397c6f54063bcdaa8e85c))
* Update rabbitmq-components.mk ([`bcc87e5`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/bcc87e5ef1a6b5c2b93206f6ad95daf8c0c3b821))
* Add test for large message sizes. ([`1a2d339`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1a2d339ccb5009b71f49830326df4b45b5d7909b))
* Handle transfer frames without deliver_id ([`8f0f7df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8f0f7df34904abdee67e9764406837a5a7ecc091))
* Add integration test that parses an amqp uri ([`c87ecde`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c87ecde25b04993419ea5aad8a5c205888ccb435))
* typespec fixes ([`350d267`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/350d2675f4f6a502fee7c010b8abebcecc8a0a09))
* Ensure user and pass are binaries ([`1d47182`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1d47182abd62f1ca52726f69987451a4df660c33))
* Add support for server_name_indication in AMQP URI ([`d2a61d9`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/d2a61d9c3f8d0192d63dfb6fd646fce2289ae8e7))
* Update rabbitmq-components.mk ([`9e7ee36`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/9e7ee36a0d2663a57f4ce3614cfa7ed927bd3250))
* Update rabbitmq-components.mk ([`2284cf3`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2284cf3a1a15dfdd01002b6d9dea0b0eb1048e41))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.0`:

* Update erlang.mk ([`c3205ad`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c3205adf9be30f8dedd5cd32992a0067898ea63c))
* Update rabbitmq-components.mk ([`d3d14ea`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d3d14ea3f37ff480004fb8b119d4a7e599bc9d19))
* Update rabbitmq-components.mk ([`2fc877b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2fc877b0ddee89fa546f9a3ccf81e5abc50a96b8))
* Update rabbitmq-components.mk ([`0e3bc8e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0e3bc8ea97827f804169b57bc5c4071c1ed05b5d))
* Update rabbitmq-components.mk ([`0cb94c3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/0cb94c3f535d7e9ba3516be3f691bd95efb2a978))
* Update rabbitmq-components.mk ([`40d70d9`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/40d70d9381f92a93469690e99cd6a343640e86e7))
* Travis CI: Update config from rabbitmq-common ([`e1dd39b`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/e1dd39b4e6a3d58837a3b2e501946b671743a593))
* Update rabbitmq-components.mk ([`2aeb1fa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2aeb1fa798ead8ad43504b4c2901e1756f922611))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.0`:

* Update erlang.mk ([`40adc83`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/40adc83c0a0a989993d901e03f66a64147e6346e))
* Use gen_server instead of gen_server2 for caches ([`1935427`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/19354274f641b669abeed0c2f619c1eadd049a89))
* Update rabbitmq-components.mk ([`618dd8f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/618dd8f2c8cb3496555b9285b86237a15314c11b))
* Update rabbitmq-components.mk ([`ffc5f10`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/ffc5f10581334ea733ba3c7cb762cd19597d5909))
* Improve test error ouput. ([`d30648a`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d30648a4e030a31a623cd52ad11b06ae32cdd781))
* Update rabbitmq-components.mk ([`71a2562`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/71a256203fc55f5f70700edb8910ac3e44428609))
* Update rabbitmq-components.mk ([`31af9a2`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/31af9a279cfd2cdc093f174f8cdc0c6c3bc5b299))
* Update rabbitmq-components.mk ([`5969e90`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5969e90202f21f89c53e1730e8f78a4bf44d25f2))
* Mention that this plugin is included into 3.7.0 ([`183d8a3`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/183d8a3dd51f53add85860ca47d040537bc8f37d))
* Travis CI: Update config from rabbitmq-common ([`f5959f6`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/f5959f609004957d85736d79a494b57a3007b79f))
* Update rabbitmq-components.mk ([`65843ac`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/65843ac6adc47ce09e828dc2c5cdf996c56f543e))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.0`:

* Update erlang.mk ([`f9a0ba4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f9a0ba4c0b9be04b18f849920358838e0d6d6ee6))
* Update rabbitmq-components.mk ([`f4a4c7e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/f4a4c7e6a44a289e465203ba7a5a0a8893e31b45))
* Update rabbitmq-components.mk ([`2ae3c81`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/2ae3c81cfdd9a765f1019ac1a06793c734b0e224))
* Update rabbitmq-components.mk ([`70e16be`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/70e16be6bca9c5e730575df9e40e5f0ed078c743))
* Update rabbitmq-components.mk ([`dbc43cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/dbc43cdcae8965ea4c804f20c30ebf9595703513))
* Update rabbitmq-components.mk ([`ef34223`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/ef34223806b6cbd5fccd05c8ef90fd307e0c4a56))
* Wording ([`63291c4`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/63291c4c2ffca86e3f90faf6a31d554e5500dc8e))
* Use get_env/2 here to avoid a badmatch ([`3ff681c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3ff681c8c2e9e063628600b45d0743888ccfd599))
* Add HTTP method field to Cuttlefish schema ([`13077e3`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/13077e372e8cdc76e366ee13fb203a7784c71c11))
* More 3.7.0 README updates ([`be69f35`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/be69f35f56d1af3a26db0c9bd748ca0404e7e696))
* Mention that this plugin is distributed with RabbitMQ as of 3.7.0 ([`e94c126`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e94c126d2cdb068561b17b3e4c9c57840347d73b))
* Travis CI: Update config from rabbitmq-common ([`b86556b`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b86556b84b4ccf38e73674143a9750d2fa278fed))
* Update rabbitmq-components.mk ([`aa817cd`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/aa817cd42609b2c99afbedd36bb39821d35fc627))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.1`:

* Update erlang.mk ([`177ff3b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/177ff3b6686f86883d308ed075380529cdbe18d1))
* Update rabbitmq-components.mk ([`4a7a279`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/4a7a279bddf919b3e2dcc24d06c4a0231e53e6f9))
* Update rabbitmq-components.mk ([`b61a952`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b61a952380deb1fa7e1a0d0d02f9ad8a6d9c043a))
* Update rabbitmq-components.mk ([`e9d115b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e9d115bf2870648831f8e13a9fb8ac5c0065ae57))
* Update rabbitmq-components.mk ([`1f990db`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/1f990dbfe765d9b33857499368000460b3cc0203))
* Update rabbitmq-components.mk ([`efcd1ea`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/efcd1ea128c614f32fb7804781d181f234410535))
* Add missing [single value] LDAP config properties to Cuttlefish schema ([`938130a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/938130ad95c98a308b77cd00c5eef4fec9549120))
* Travis CI: Update config from rabbitmq-common ([`283f833`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/283f8332ccef9f51e6d413e7d25eace89e086fd7))
* Update rabbitmq-components.mk ([`2a1fac2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a1fac2f05aa617d79d0152f30282737f45cb7bf))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.0`:

* Update erlang.mk ([`464424a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/464424a9525cff68a0e532ea6d2456a43c6b2817))
* Update rabbitmq-components.mk ([`550dd1e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/550dd1efa2807f14dd029a6ccb74812e6d05dd02))
* Update rabbitmq-components.mk ([`49db56d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/49db56de8ba73b8d36734dc91100e4f3db7a6db2))
* Update rabbitmq-components.mk ([`8d7039b`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/8d7039b4e352675d9128c94cbdbdb35fff6522bd))
* Update rabbitmq-components.mk ([`180a008`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/180a00815a48ac8f56f417fd52e2314efbe7ebc6))
* Update rabbitmq-components.mk ([`a156831`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a1568310b7b9610553d59cf9f81c2d56afa1517b))
* Travis CI: Update config from rabbitmq-common ([`b803f3a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b803f3ad7202d9dc698902d36f921a8b54bb3847))
* Update rabbitmq-components.mk ([`976684a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/976684a80a208d5b27f2f0e56323a6569eb951c0))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`7fc6c73`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/7fc6c7370b14147c13fdbee11c6b21a825079415))
* Update rabbitmq-components.mk ([`f877e81`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f877e8145b9909c1aa6544c925749faaf024c421))
* Update rabbitmq-components.mk ([`af8b7e4`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/af8b7e4e57e81a515a255d71f005448e8c9773f8))
* Update rabbitmq-components.mk ([`d933f05`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d933f05fa6be68c2e5a658b996de4f05a3814c6d))
* Update rabbitmq-components.mk ([`11ebb1f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/11ebb1f3f23f4b358d3504c5949f355c2edb7475))
* Update rabbitmq-components.mk ([`871166a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/871166a4b7b71d6af5a0e63262a8c5963d161ab4))
* Travis CI: Update config from rabbitmq-common ([`e567d5f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/e567d5f37c02d472d1f4cfa2485d2a0efe224202))
* Update rabbitmq-components.mk ([`21431e3`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/21431e337e014124d21ce23be2c19e72d3a65e96))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`affce9e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/affce9e13d9766f2bfb0bd270a88e756ee5b55b4))
* Update rabbitmq-components.mk ([`9e8f44b`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9e8f44b9f7ccc172daeb51b6a1607ff02de5e4d9))
* Update rabbitmq-components.mk ([`379df9f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/379df9f6d44d6411ac0c6e0e4d8078d5e9b91de6))
* Update rabbitmq-components.mk ([`eb63bae`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/eb63bae5bc023c66a23a39a3c658aba4e6a8647a))
* Update rabbitmq-components.mk ([`a75697c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/a75697c5fafff1f84f8e2ffca467640efb7019ef))
* Update rabbitmq-components.mk ([`e7a20de`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/e7a20deb8ed72f33857cdc94b4b752669fc10ac2))
* Travis CI: Update config from rabbitmq-common ([`93818a4`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/93818a4b98326d9ef43e94a61c1ae76eb8b08712))
* Update rabbitmq-components.mk ([`bfd143f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bfd143f54ff127928484a9dd12253052a49b8984))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `rabbitmq_v3_6_13`:

* Update erlang.mk ([`c2ca04b`](https://github.com/rabbitmq/rabbitmq-federation/commit/c2ca04b18c2cc86d8d2c604bf8be401b51b8940f))
* Coerce upstream definition to a proplist ([`73cb30e`](https://github.com/rabbitmq/rabbitmq-federation/commit/73cb30e1f9ac1e8699470c6d0c6b0d010a9bc97e))
* Coerce upstream set definition to proplists ([`a64ef0f`](https://github.com/rabbitmq/rabbitmq-federation/commit/a64ef0f2a45312f2df0411b3910c43371a331eb3))
* Update rabbitmq-components.mk ([`846a4c2`](https://github.com/rabbitmq/rabbitmq-federation/commit/846a4c2b621e69b30dd1fc5608099877c603c250))
* Update rabbitmq-components.mk ([`6575fe3`](https://github.com/rabbitmq/rabbitmq-federation/commit/6575fe373f9be361e13eab2831e0d93587f1e82d))
* Update rabbitmq-components.mk ([`ab2ec63`](https://github.com/rabbitmq/rabbitmq-federation/commit/ab2ec630534178956527ca81adc55be2cee92896))
* Update rabbitmq-components.mk ([`cbd5214`](https://github.com/rabbitmq/rabbitmq-federation/commit/cbd521410cb73c48cf67c61f8d450cb83f782e5b))
* Update rabbitmq-components.mk ([`22a4e92`](https://github.com/rabbitmq/rabbitmq-federation/commit/22a4e9207b357e7ef51600a0de6302f27936b7f4))
* Travis CI: Update config from rabbitmq-common ([`d2bb7a7`](https://github.com/rabbitmq/rabbitmq-federation/commit/d2bb7a7f629f1fefcc58947499cc9783ed01b8dd))
* Update rabbitmq-components.mk ([`d139fa1`](https://github.com/rabbitmq/rabbitmq-federation/commit/d139fa11b3634660cd44c599b2490404f9c8a6dc))
* Use assert macros. Wait for link to be recreated ([`3aa767b`](https://github.com/rabbitmq/rabbitmq-federation/commit/3aa767b02fdc7f21a3ebf8609270c76d6b1a9ef0))
* Update rabbitmq-components.mk ([`8c02eb2`](https://github.com/rabbitmq/rabbitmq-federation/commit/8c02eb21bc680875618f8401cd55ad211920a85f))
* Update rabbitmq-components.mk ([`8bb87ea`](https://github.com/rabbitmq/rabbitmq-federation/commit/8bb87ea587ff08592f4c1680be70187e041053c6))
* Cleanup internal exchanges and queues after plugin is disabled or policy removed ([`c25dab1`](https://github.com/rabbitmq/rabbitmq-federation/commit/c25dab1c5bb02fef02726202f95f94f22744c12c))
* Travis CI: Update config from rabbitmq-common ([`f0b1a5b`](https://github.com/rabbitmq/rabbitmq-federation/commit/f0b1a5b19a912af00e5b680bd55ee92dbd92373a))
* Travis CI: Update config from rabbitmq-common ([`f11012b`](https://github.com/rabbitmq/rabbitmq-federation/commit/f11012b78d437006202260780ceb78408f67d18f))
* Add GitHub templates and contributing doc ([`a6cd66b`](https://github.com/rabbitmq/rabbitmq-federation/commit/a6cd66bb9172fa25f0673079bfe84cb896b199b9))
* Update rabbitmq-components.mk ([`3272148`](https://github.com/rabbitmq/rabbitmq-federation/commit/32721480d3cec22e1ffdacf4271b2098e1f95c5e))
* Update rabbitmq-components.mk ([`3f4c592`](https://github.com/rabbitmq/rabbitmq-federation/commit/3f4c59218e488e4d80ccb24c9ab8c03b78c9d22d))
* Update rabbitmq-components.mk ([`4f1867d`](https://github.com/rabbitmq/rabbitmq-federation/commit/4f1867da3c33efe1a3ef2b108197bbb83d2f36e1))
* Use lager sink API for logs. ([`03c8eea`](https://github.com/rabbitmq/rabbitmq-federation/commit/03c8eea7ce1fdc73f9034f4b0b2784a91c8a57f6))
* Erlang/OTP 19.2 is now the minimum supported version. ([`5445615`](https://github.com/rabbitmq/rabbitmq-federation/commit/544561512cc2b331f90543e662aaff6078465ba1))
* Update rabbitmq-components.mk ([`1f302db`](https://github.com/rabbitmq/rabbitmq-federation/commit/1f302dbb82863218d5efe35ced5062664987853b))
* Change algorithm for federation link ID generation from term_to_binary to phash2. ([`51818e6`](https://github.com/rabbitmq/rabbitmq-federation/commit/51818e6a17fe1f8e7588f2bb2b869257fa56913c))
* Update rabbitmq-components.mk ([`77f9bf7`](https://github.com/rabbitmq/rabbitmq-federation/commit/77f9bf7ef1145358c20e1d54b7329addb34186cb))
* Less compile warnings ([`3d375a8`](https://github.com/rabbitmq/rabbitmq-federation/commit/3d375a8f9b77803e16d70b2e7730b91794e019e4))
* New CLI helpers API. Better federation_status banner message ([`6b7232c`](https://github.com/rabbitmq/rabbitmq-federation/commit/6b7232c17d793fe06fe6f63189c0c4509f8150ac))
* Update rabbitmq-components.mk ([`b652095`](https://github.com/rabbitmq/rabbitmq-federation/commit/b652095990b2dd417a21d882b4efad5b012e6978))
* Replace dicts to maps for internal structures ([`dc2d4fd`](https://github.com/rabbitmq/rabbitmq-federation/commit/dc2d4fd4e8299b021b5f2b3478d28badf88c55f6))
* Change cluster_size_2 test ordering to fix failing test ([`a44052a`](https://github.com/rabbitmq/rabbitmq-federation/commit/a44052aa29f82e1548fe94c1f65681056e3e8b7e))
* Update rabbitmq-components.mk ([`ba886c4`](https://github.com/rabbitmq/rabbitmq-federation/commit/ba886c4ec0a51eb259e0259e6ebbfbcb72474afa))
* Update rabbitmq-components.mk ([`e31c4f3`](https://github.com/rabbitmq/rabbitmq-federation/commit/e31c4f374d86843c67e6956836a9d157fc6b65f2))
* Update rabbitmq-components.mk ([`0afd491`](https://github.com/rabbitmq/rabbitmq-federation/commit/0afd4919f8f76f3c201579c5b9ee45af3066d375))
* Update rabbitmq-components.mk ([`cc8fcb8`](https://github.com/rabbitmq/rabbitmq-federation/commit/cc8fcb8e31f4e32d4c85a99d8112d9cd4d928873))
* Improve logging when the upstream exchange changes while adding bindings ([`c02f63b`](https://github.com/rabbitmq/rabbitmq-federation/commit/c02f63bd6f12d45051d182d978f095a3484b1905))
* Extend notify and notify_clear to support usernames ([`a3e53ab`](https://github.com/rabbitmq/rabbitmq-federation/commit/a3e53ab12b64375b8ee1505814f7886092f865df))
* federation_link_restart => restart_federation_link ([`a23c2c1`](https://github.com/rabbitmq/rabbitmq-federation/commit/a23c2c16ae7ee2e4d0ae8f2986709c412783590c))
* CLI command to restart a link ([`2d48e4e`](https://github.com/rabbitmq/rabbitmq-federation/commit/2d48e4ebe7fe26a2f7427ff4489d4e5893e1be53))
* Internal rename of only-down to only_down to satisfy parser ([`59e8065`](https://github.com/rabbitmq/rabbitmq-federation/commit/59e80654707d8b8f839376fe3fbd89b4630fc030))
* Rename option ([`5456d4b`](https://github.com/rabbitmq/rabbitmq-federation/commit/5456d4b97adeca03284d427b5dabf45dcde585e0))
* Cosmetic changes ([`ef5664f`](https://github.com/rabbitmq/rabbitmq-federation/commit/ef5664f0708575c5ab0c3e6f9cca91b1840339c9))
* CLI command option to list down links ([`d7212ab`](https://github.com/rabbitmq/rabbitmq-federation/commit/d7212ab342d390e6c63840b8fb4b4f677b32a60c))
* Travis CI: Import changes from rabbitmq-auth-backend-amqp ([`6fdec41`](https://github.com/rabbitmq/rabbitmq-federation/commit/6fdec41d934c161eed9287619b62c04c2c2a9158))
* Travis CI: Use Ubuntu Trusty image to have access to Elixir ([`6ee7157`](https://github.com/rabbitmq/rabbitmq-federation/commit/6ee7157dffa593f2fc551ed439cb50554682a074))
* Revert "Remove flags, switches and aliases from CLI command" ([`915b309`](https://github.com/rabbitmq/rabbitmq-federation/commit/915b309146916861bac470320242a83ec5e5b0bb))
* Remove flags, switches and aliases from CLI command ([`1da1536`](https://github.com/rabbitmq/rabbitmq-federation/commit/1da15363bfc4851dda9a82931b49a82c6b1247c3))
* Include empty fields for csv and table formatters ([`042dd82`](https://github.com/rabbitmq/rabbitmq-federation/commit/042dd82103ce43c227bf2b165a62e289979035e0))
* Tests for CLI extension for federation status ([`1fa37ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/1fa37ce5ae38379be29738c1537ab6acfdc372ce))
* Test refactor ([`6999ef8`](https://github.com/rabbitmq/rabbitmq-federation/commit/6999ef88dcbaf22ef8531ae018b9e950a190168b))
* CLI extension for federation status ([`03f475a`](https://github.com/rabbitmq/rabbitmq-federation/commit/03f475a4c44eb61bc7c3dc03d1dbade2f21c929d))
* Update erlang.mk ([`96f54f7`](https://github.com/rabbitmq/rabbitmq-federation/commit/96f54f722acc8f38115575f362e2c38c203605f8))
* Update rabbitmq-components.mk ([`0f1632a`](https://github.com/rabbitmq/rabbitmq-federation/commit/0f1632af299a06e92f2aba0d6bb9de81a14249fe))
* Update rabbitmq-components.mk ([`2838b4c`](https://github.com/rabbitmq/rabbitmq-federation/commit/2838b4c8e25fa65dc7b2f171910a30dbddcf0515))
* Update rabbitmq-components.mk ([`cf90674`](https://github.com/rabbitmq/rabbitmq-federation/commit/cf906748ac55a5620b21700647f08b1100fb2fba))
* Use `rand` directly in master because we require Erlang 18.3 ([`b4e1a30`](https://github.com/rabbitmq/rabbitmq-federation/commit/b4e1a30b384ec942b791c25bf17cb989917e59b3))
* Set bounded timeout for OTP workers ([`b03b70b`](https://github.com/rabbitmq/rabbitmq-federation/commit/b03b70b0efd5d3c389765964d29592ced8f83cca))
* Update CONTRIBUTING.md, add CODE_OF_CONDUCT.md ([`a4ae575`](https://github.com/rabbitmq/rabbitmq-federation/commit/a4ae5756348b95f72f85af28796fa122a65d3185))
* Stub for type specific exchange info ([`3cbf6f1`](https://github.com/rabbitmq/rabbitmq-federation/commit/3cbf6f1e98cb171775e23d0ac6113b82d2207ca8))
* Update rabbitmq-components.mk ([`49f4a5d`](https://github.com/rabbitmq/rabbitmq-federation/commit/49f4a5d6019ce25215eedcb177372c465fd244f3))
* Use erlang 18.3 only in travis ([`52b5af1`](https://github.com/rabbitmq/rabbitmq-federation/commit/52b5af1921fbe6127213d4918c3407d3b7b7da59))
* Do not use time_compat ([`4f5d36e`](https://github.com/rabbitmq/rabbitmq-federation/commit/4f5d36e2705026d56960aac0d2b5250e92182964))
* Stub for broker_version_requirements ([`6f9ed5b`](https://github.com/rabbitmq/rabbitmq-federation/commit/6f9ed5b0f2cbbf33d9751d1560f6a2c282c09a5b))
* use rabbit_registry to register exchange_decorator ([`bb16a03`](https://github.com/rabbitmq/rabbitmq-federation/commit/bb16a037c3ff011eaaad0d22937d31d306f287f8))
* .gitignore: make absolute paths relative ([`811ff4f`](https://github.com/rabbitmq/rabbitmq-federation/commit/811ff4f6eb0df96b0d576081fa9b7c589e2d1225))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`a261f1f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a261f1f6c6fc8a7b79dd0c503b512c4d805e9114))
* Update rabbitmq-components.mk ([`f1126b3`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/f1126b3cf3c1284b1c83766531e3248db104e502))
* Update rabbitmq-components.mk ([`d2acca3`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d2acca3d163819e80d49b0b09e24296283345b75))
* Update rabbitmq-components.mk ([`40c7733`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/40c7733f752347f2553a84b7cc53e8371aa052cc))
* Update rabbitmq-components.mk ([`f3fdcff`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/f3fdcff748c831728fdd69245dc27e40f59d897c))
* Update rabbitmq-components.mk ([`617e6ab`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/617e6abb991f63e59ec3d2710deb67f8344b8d2c))
* Travis CI: Update config from rabbitmq-common ([`3a5345f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3a5345f7ac9db6f9f6d4d646366d871cf8e67345))
* Update rabbitmq-components.mk ([`9904a2b`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/9904a2b948285ba0f32c87104a1efc715d0609b5))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.1`:

* Update erlang.mk ([`db6db85`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db6db8563c75a6836ccd89b9812ed7dd7606e0ad))
* Update rabbitmq-components.mk ([`9e01d3e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9e01d3ecbc4489a2a7b1d730b05c838a773d2de6))
* Update rabbitmq-components.mk ([`a83f4cf`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a83f4cf916576b007e46eba7743780a65f39b748))
* Update rabbitmq-components.mk ([`9d44a34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/9d44a344ad5a75ced30d3b61c60d1d10ee348924))
* Update rabbitmq-components.mk ([`cef8475`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cef84752edd9414033b5463b87f8d8eca1823af8))
* Update rabbitmq-components.mk ([`35aab65`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/35aab656a7fe85ae7c3a4e5700d45c2da4860529))
* Ignore debug/* ([`318a967`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/318a967b5d7bec5183c42e53599c28b60bb69a13))
* Support maps as well as proplists when fetching global runtime params ([`7577a31`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7577a312fd42b9a80964fef235b7b9150e6379b6))
* Travis CI: Update config from rabbitmq-common ([`bb6cf01`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/bb6cf017fe051f55b1c29351b50e70873f5e8409))
* Fix tests broken by rabbitmq/rabbitmq_ct_helpers#17 ([`40bb49c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/40bb49c6537faa6a45535916ee0fa69f9f0d4f14))
* Update rabbitmq-components.mk ([`db8a138`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/db8a138f5dd1709f3220d58ed0fd9a28b8ba8442))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`4e638d4`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/4e638d4f6074e1c307637ea259d182bb52f4d0f4))
* Update rabbitmq-components.mk ([`cd934b9`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/cd934b933004d47ed6670abb4f6148c3424d4626))
* Update rabbitmq-components.mk ([`8f4a2bb`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/8f4a2bb75ccac539c847398f7e713359a9d22772))
* Update rabbitmq-components.mk ([`978c43d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/978c43dfc6b0705b36db17159f6e0d37a7798d16))
* Update rabbitmq-components.mk ([`4731d94`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/4731d94bfd3083e94d79f7c1edb47fa7d5e6610a))
* Update rabbitmq-components.mk ([`c8e13af`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c8e13afe4d7700db3ecdb1063022867c04d5343d))
* Travis CI: Update config from rabbitmq-common ([`dd51d6d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/dd51d6d0cd8ae010fdba7b9470ee508760f7da1e))
* Update rabbitmq-components.mk ([`ebb1218`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ebb1218a0878aae6d385425d25c9e05d73cef92d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.0`:

* Update erlang.mk ([`30919a5`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/30919a5fb44b58d7ebf741aca5a1597a3da3e58b))
* Update rabbitmq-components.mk ([`6fbfc46`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/6fbfc467b0969f7e0035c33b00559c215763dc6e))
* Update rabbitmq-components.mk ([`b01d523`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b01d5237c5445e75bee8e4c9b9e39a2c3cab731e))
* Update rabbitmq-components.mk ([`3abcb06`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3abcb06e4d4fc809bba1ba00732bfe87a794e2dc))
* Update rabbitmq-components.mk ([`d21ef3f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d21ef3f0a39fa63244f731e29a944fa2e4ec85a0))
* Update rabbitmq-components.mk ([`0039236`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/00392363e243644f54de05b89aaa865a3b06e51a))
* Travis CI: Update config from rabbitmq-common ([`2bfb3cc`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/2bfb3ccc9b53a733f4b1e61a32c10325ba981fe8))
* Update rabbitmq-components.mk ([`75ded57`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/75ded574e38a5cd90d8776d35e9fee48e7381d9f))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.0`:

* Update erlang.mk ([`3a06fd6`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3a06fd6e875fed9b558473824ab4318d09a4f445))
* Update rabbitmq-components.mk ([`f6c99b1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/f6c99b16451b59f66af8ddaf0e94963ce980c922))
* Update rabbitmq-components.mk ([`7e52e3c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/7e52e3ceaad35b4a28c7b5af6d9fb3f8c7a16501))
* Update rabbitmq-components.mk ([`09d4118`](https://github.com/rabbitmq/rabbitmq-sharding/commit/09d411895351f4abb4cbb59030846be45993a79e))
* Update rabbitmq-components.mk ([`7202826`](https://github.com/rabbitmq/rabbitmq-sharding/commit/72028262703bd6f7f7eca9053f572248946c7f74))
* Update rabbitmq-components.mk ([`9cc4815`](https://github.com/rabbitmq/rabbitmq-sharding/commit/9cc48150e135677aa3b14ec9195a677df419182f))
* Doc remarks recommended in #24 ([`540291e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/540291e5f4fd1d20a6c260f01138705b29ba549c))
* Travis CI: Update config from rabbitmq-common ([`0d26521`](https://github.com/rabbitmq/rabbitmq-sharding/commit/0d2652131559a12e872993bafd421a22fc7ded93))
* Update rabbitmq-components.mk ([`fc215e9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fc215e9cce9cf830c2f04b23fa73f2c6dffe4d50))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.0`:

* Human readable messages for ehostunreach, nsdomain, econnreset ([`bf6b815`](https://github.com/rabbitmq/rabbitmq-shovel/commit/bf6b815ec1534bc0ff525c2c1c2527210054f5c7))
* Update erlang.mk ([`c8ce3a4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c8ce3a4cac3c26d0645741fe3e66d3633caecbc0))
* Ninja fix a typo ([`fe225c4`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fe225c4f8fde5981395d5c4ac34750969b01e97f))
* Update rabbitmq-components.mk ([`b6d0571`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b6d057114df6902f2366df1098841da634e77891))
* Update rabbitmq-components.mk ([`57d4125`](https://github.com/rabbitmq/rabbitmq-shovel/commit/57d4125fa4fdad0e343fa8e67cad6d3d868b3858))
* Update rabbitmq-components.mk ([`4a706ae`](https://github.com/rabbitmq/rabbitmq-shovel/commit/4a706aeadc0fead2d1b0b31c3bdb9ad273ec6a3e))
* Update rabbitmq-components.mk ([`438c06a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/438c06a30107437faa2a7e423771415c2f15db51))
* Update rabbitmq-components.mk ([`597498a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/597498abe4a485ad6742c7db0db947776ae714bd))
* Travis CI: Update config from rabbitmq-common ([`24c4bf8`](https://github.com/rabbitmq/rabbitmq-shovel/commit/24c4bf8bf7b1539fbdec63f3d2b9342e6d69e49d))
* Update rabbitmq-components.mk ([`7083b96`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7083b96b5187b466351f0e284e6b6f3c99a429c2))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.0`:

* Update erlang.mk ([`4bbd735`](https://github.com/rabbitmq/rabbitmq-stomp/commit/4bbd73507c04969b3382513c7fa3e4e85ef56efd))
* Update rabbitmq-components.mk ([`64db1f4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/64db1f495703cad2dc87e4075816c7cc1f9e6a61))
* Update rabbitmq-components.mk ([`305afac`](https://github.com/rabbitmq/rabbitmq-stomp/commit/305afac9d049066c62351a210571d8ff59d88c4a))
* Update rabbitmq-components.mk ([`85bf770`](https://github.com/rabbitmq/rabbitmq-stomp/commit/85bf7704fa022089d91a3b53a0872dfff5f3585a))
* Update rabbitmq-components.mk ([`e7699f0`](https://github.com/rabbitmq/rabbitmq-stomp/commit/e7699f033322e9d03ba045087e49477ee36aa126))
* Update rabbitmq-components.mk ([`d0cd8c7`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d0cd8c789180671f3d4ff9501ed0baba5e4c7f70))
* Travis CI: Update config from rabbitmq-common ([`b3651da`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b3651da96510b9494f0b350d35165ecf448d2293))
* Update rabbitmq-components.mk ([`ded7b33`](https://github.com/rabbitmq/rabbitmq-stomp/commit/ded7b33f8c9106b03b539913bda0f94485f0d4af))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.0`:

* Update erlang.mk ([`cbc3c3d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cbc3c3df6b6f40de311a8660c6a1be18e5477735))
* Update rabbitmq-components.mk ([`fc2003c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/fc2003c431f41af648bf1d294530d0298d5cd2f6))
* Update rabbitmq-components.mk ([`e54a8ec`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e54a8ec4012f245de87bce4f84f5c1e7e91fd311))
* Update rabbitmq-components.mk ([`82df422`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/82df422861ab1023e6c082daabf9c1e095f07fca))
* Update rabbitmq-components.mk ([`2f40fce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/2f40fce2428a47e8b68352e24b221ca80d843ea4))
* Update rabbitmq-components.mk ([`cfded09`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cfded09c4bd3c7952cc10e094c6d60d79db87822))
* Travis CI: Update config from rabbitmq-common ([`268d931`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/268d93144130c73d90d963d920fee28060f433a1))
* Fix remaining tests ([`473101c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/473101cabdf6fd6eeb581a2d279e0f4c90b34b8f))
* Begin fixing tests ([`1c94768`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/1c947688094dc0c5c8d10f412708e3e75901d23a))
* Update rabbitmq-components.mk ([`9f8dd03`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9f8dd03e1b5e53193acc4b27271a0ebd59f8abf6))
* Update rabbitmq-components.mk ([`ecbee3e`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/ecbee3ef265b955226c91ffdc0324525ecd0e6a7))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.0`:

* Update erlang.mk ([`0dfe7d5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/0dfe7d5c6d557bc2dcc9324ecea3ea6ebd8e3937))
* Update rabbitmq-components.mk ([`c79536d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c79536d35a71033e00483370c23928f3bad5ef19))
* Update rabbitmq-components.mk ([`7ab9cce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/7ab9cce6ac1c3f8c6d0acbf35d3c3f35152bf6f1))
* Update rabbitmq-components.mk ([`849d28d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/849d28d8a0fb07f3a6195bcbeb23436575f9767e))
* Update rabbitmq-components.mk ([`8e3d3b7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/8e3d3b74a3b889558bff9b9e05484f2eaf42104d))
* Update rabbitmq-components.mk ([`122a042`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/122a042dd4298e8dabe879d8d87f375bb2307127))
* Travis CI: Update config from rabbitmq-common ([`b1849e7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b1849e724ae11efe095ed0b3e94156d100744632))
* Fix rabbit_cowboy_redirect and remove unused optional callbacks ([`35ab67f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/35ab67f1fc1944efbdb2c58f71db7d68dc2d0354))
* Update rabbitmq-components.mk ([`11df315`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/11df31565ef5fe09abd11b223e0941cc150920cb))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.0`:

* Update erlang.mk ([`e811773`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/e811773c13f137c4239e7e4e5be4f56e956212cb))
* Update rabbitmq-components.mk ([`43193b1`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/43193b163a06136cdca91fcf40a9eb92c6afe5a2))
* Update rabbitmq-components.mk ([`991b04c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/991b04cbd52cc275ed4be055dd2b2086dc368893))
* Update rabbitmq-components.mk ([`f19ace4`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f19ace4b2af1324bd399da34f2fa9278a5bcbd89))
* Update rabbitmq-components.mk ([`3137306`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/31373067e466b3c65e993b99259d9695f2671ac6))
* Update rabbitmq-components.mk ([`9929148`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9929148546c76695a67f83d5cac0ff896141ac68))
* Only return metrics_gc_queue_length metrics for the requested node. ([`97cb7a7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/97cb7a76c71045dabaa169605aa75005cd9e2f8e))
* Travis CI: Update config from rabbitmq-common ([`a044f60`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a044f60f2797e718d67c56cc2e4cf4f561c12bef))
* Update rabbitmq-components.mk ([`f3cf7dd`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/f3cf7dd1f1cd3966c3e9968ebc5481c544b06dc7))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.3`:

* Update erlang.mk ([`54d40149`](https://github.com/rabbitmq/rabbitmq-management/commit/54d40149d549a36c1b9c62531725dfe1dbd62cd7))
* Add ha-promote-on-shutdown to policy definition fields ([`6281e82a`](https://github.com/rabbitmq/rabbitmq-management/commit/6281e82a300864bb7fb55c27695adca15b42f138))
* Fixed typo ([`eb43a761`](https://github.com/rabbitmq/rabbitmq-management/commit/eb43a761e5397c6e7006a2c94103c02520438a9c))
* Fixed typo ([`bb3b4152`](https://github.com/rabbitmq/rabbitmq-management/commit/bb3b41528f7ade06eeca5d00d5d8bc11e2100aaf))
* Ensure definition value is passed as proplist, not map ([`1e53e72b`](https://github.com/rabbitmq/rabbitmq-management/commit/1e53e72bdee3435f0fa4e50bca2206ea6660c9c2))
* Make connection names subdued, same as all other extra properties ([`2d3d3d7c`](https://github.com/rabbitmq/rabbitmq-management/commit/2d3d3d7c95d9d0320a8b74848f10dbb7e5378140))
* Use consistent & healthy padding for table headers, even when sorting ([`82c6229c`](https://github.com/rabbitmq/rabbitmq-management/commit/82c6229cb798f197610598bd322aeedbbf56da57))
* Manually backport #541 ([`ab9b7e30`](https://github.com/rabbitmq/rabbitmq-management/commit/ab9b7e30908b39bff13d673c3eb2e16571c583f1))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`18b6ead5`](https://github.com/rabbitmq/rabbitmq-management/commit/18b6ead540a75b881c4baa27b9f38676922e512c))
* 2px 4px as requested ([`47c45100`](https://github.com/rabbitmq/rabbitmq-management/commit/47c45100b925de8b251493330997ba513c9698ce))
* removing middle alignment and reducing bottom padding to 0 ([`02d8223e`](https://github.com/rabbitmq/rabbitmq-management/commit/02d8223e511b006a9eee35d6c34fba73cb12819f))
* reverting removing vertical align from all pages and just applying vertical alignment to queue table rows ([`ffd4d990`](https://github.com/rabbitmq/rabbitmq-management/commit/ffd4d990b005275ee334bc9a204f6a31cc063227))
* adding back slight padding to fix graph layouts and different resolutions ([`f6a45d33`](https://github.com/rabbitmq/rabbitmq-management/commit/f6a45d3339c044212c526ee7d3025b8b796edd37))
* reduces the wasted space in the console and tightens up the columns while giving better readibility ([`b560673b`](https://github.com/rabbitmq/rabbitmq-management/commit/b560673b2c42ef3ee8648c23c052e5eb7c71b19a))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`46b96f6b`](https://github.com/rabbitmq/rabbitmq-management/commit/46b96f6bfe33e0e06daec8e16c3921db6fae7c1d))
* Add management.path_prefix to Cuttlefish schema ([`5d911e99`](https://github.com/rabbitmq/rabbitmq-management/commit/5d911e99a9422ab1fc99f01a016f9bcdb54fe08d))
* Consistently close tags ([`284dc314`](https://github.com/rabbitmq/rabbitmq-management/commit/284dc31478010917f15223bbe0c425387321628c))
* Make documents consistent, meta tag must be within head tag ([`b80324be`](https://github.com/rabbitmq/rabbitmq-management/commit/b80324be57ca349244f022ff77f66d34ea58b8d7))
* Update rabbitmq-components.mk ([`4e933267`](https://github.com/rabbitmq/rabbitmq-management/commit/4e933267f90a71db0aea9dd99b969a29039ba8e5))
* Update rabbitmq-components.mk ([`52066810`](https://github.com/rabbitmq/rabbitmq-management/commit/520668108cea3d761f3d96a1626428f035632e5f))
* HTML content charset ([`a4192af8`](https://github.com/rabbitmq/rabbitmq-management/commit/a4192af8308d8b7c2bbc855449b530c02c521a43))
* include HTML charset ([`06ffcc9d`](https://github.com/rabbitmq/rabbitmq-management/commit/06ffcc9d14c15f3bb0707b6e1b9fdfb7a0e88b54))
* Update rabbitmq-components.mk ([`594f39e3`](https://github.com/rabbitmq/rabbitmq-management/commit/594f39e3f1a4f0008ff3c49890f315f60e83a8f2))
* Update rabbitmq-components.mk ([`59ba894d`](https://github.com/rabbitmq/rabbitmq-management/commit/59ba894daffbe29b0e4fb333e0fdbbc18a5aea33))
* Update rabbitmq-components.mk ([`24564552`](https://github.com/rabbitmq/rabbitmq-management/commit/2456455252e2e144f9a566009ba5a6a0a2c69ca8))
* Set selected on the option we want to be the default ([`8616c53b`](https://github.com/rabbitmq/rabbitmq-management/commit/8616c53bb1b95c1104d53dbd6cf795cd74f91d35))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`c14152a4`](https://github.com/rabbitmq/rabbitmq-management/commit/c14152a47fcc21f202ec3148541498535386dc8e))
* removing middle alignment and reducing bottom padding to 0 ([`8d67f6ec`](https://github.com/rabbitmq/rabbitmq-management/commit/8d67f6ece94819476f9e680c76e3ae2a9498a3cd))
* Add management.path_prefix to Cuttlefish schema ([`0f7b8d3b`](https://github.com/rabbitmq/rabbitmq-management/commit/0f7b8d3b75b04fbb0f6dea2a45e4123780a3b4f0))
* Add management.path_prefix to Cuttlefish schema ([`ab461235`](https://github.com/rabbitmq/rabbitmq-management/commit/ab4612354e62ba32ef853052a0769e9f193cbbd7))
* Consistently close tags ([`4dd1827c`](https://github.com/rabbitmq/rabbitmq-management/commit/4dd1827ce153b14df5382f17c3b754df068e8287))
* Make documents consistent, meta tag must be within head tag ([`eec51c25`](https://github.com/rabbitmq/rabbitmq-management/commit/eec51c254abc9b7563c9993ecc22a73f53b96111))
* Update rabbitmq-components.mk ([`76e46732`](https://github.com/rabbitmq/rabbitmq-management/commit/76e467322558c72fab8206d00ab056bf31177c1f))
* Update rabbitmq-components.mk ([`df80ac37`](https://github.com/rabbitmq/rabbitmq-management/commit/df80ac37db55d3ec12507b9051b0d638a573a755))
* Update rabbitmq-components.mk ([`882edf88`](https://github.com/rabbitmq/rabbitmq-management/commit/882edf8857f96102c574fbed5028a27e558c3654))
* HTML content charset ([`9fdddd6a`](https://github.com/rabbitmq/rabbitmq-management/commit/9fdddd6a1afb119030f420b76ce90e53208dae4e))
* include HTML charset ([`455e396e`](https://github.com/rabbitmq/rabbitmq-management/commit/455e396e59fd73221929a08cf106b31aa58e9329))
* Update rabbitmq-components.mk ([`44efdcf3`](https://github.com/rabbitmq/rabbitmq-management/commit/44efdcf3823586f4d73e897d471c14bd26bfdce1))
* Update rabbitmq-components.mk ([`9d1ad547`](https://github.com/rabbitmq/rabbitmq-management/commit/9d1ad547273fa7ae49e698d124d0e3ca4b909fc8))
* Update rabbitmq-components.mk ([`9109aa34`](https://github.com/rabbitmq/rabbitmq-management/commit/9109aa3426c4860d9dabb7fea3c9cbec53a95616))
* Set selected on the option we want to be the default ([`334ed373`](https://github.com/rabbitmq/rabbitmq-management/commit/334ed373a11c041a3775a9fc76ab6f1cb4693fe4))
* Make requeue the default option in the Get Messages section to avoid accidentally deleting messages ([`cebe3e21`](https://github.com/rabbitmq/rabbitmq-management/commit/cebe3e211062eddc459e0f11f453644515423b9c))
* reverting removing vertical align from all pages and just applying vertical alignment to queue table rows ([`6981aed0`](https://github.com/rabbitmq/rabbitmq-management/commit/6981aed029db1692dee0f7d623a27893645b82f9))
* adding back slight padding to fix graph layouts and different resolutions ([`5bc8639e`](https://github.com/rabbitmq/rabbitmq-management/commit/5bc8639eb8bb3cb648dae10014615279aeab18f9))
* reduces the wasted space in the console and tightens up the columns while giving better readibility ([`018dfc75`](https://github.com/rabbitmq/rabbitmq-management/commit/018dfc75d0ae8c0534fde22f2caae5e0bb5e08dd))
* Restore option order here ([`bbe79ad2`](https://github.com/rabbitmq/rabbitmq-management/commit/bbe79ad2da48431b2d06588e7136dcb2f8663ee5))
* Update user tags when password is cleared ([`13199a58`](https://github.com/rabbitmq/rabbitmq-management/commit/13199a582cbaa8ead7256d9c50460c9702aa2e08))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`fa28b921`](https://github.com/rabbitmq/rabbitmq-management/commit/fa28b9214e9bee47755c374592cf848587bbf8db))
* rabbit_mgmt_http_SUITE: compute number of pages here ([`c41d025c`](https://github.com/rabbitmq/rabbitmq-management/commit/c41d025ccb2b70709e6184acf5629ba0f234738c))
* More rabbit_mgmt_http_SUITE stability improvements ([`c1ba9dbc`](https://github.com/rabbitmq/rabbitmq-management/commit/c1ba9dbc13628b575bea4b53d46d6595295d5d67))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`4ff36308`](https://github.com/rabbitmq/rabbitmq-management/commit/4ff36308456558df6a3914b9a9eead16eebe8ea1))
* Give stats a chance to refresh in this test, too ([`4683cdd9`](https://github.com/rabbitmq/rabbitmq-management/commit/4683cdd98ce1aadd7dfa1b30116bbdc33191be47))
* Turn node_node_metrics into maps ([`a5e520f9`](https://github.com/rabbitmq/rabbitmq-management/commit/a5e520f982783ce2b9523b980d1b027494587bb6))
* Add missing data fields for creating dynamic shovels. ([`12c1b777`](https://github.com/rabbitmq/rabbitmq-management/commit/12c1b777d4a136e561f6e3362a33f40e5f36a36e))
* adjust the dropdown width ([`a5bdc6c3`](https://github.com/rabbitmq/rabbitmq-management/commit/a5bdc6c3a02ee73db74f512420f3743d62b26e01))
* Travis CI: Update config from rabbitmq-common ([`66f74a00`](https://github.com/rabbitmq/rabbitmq-management/commit/66f74a00d5fcf743933df0e2da5a2155fff3e56e))
* Fix the rabbit_mgmt_wm_redirect handler ([`c0fa86a4`](https://github.com/rabbitmq/rabbitmq-management/commit/c0fa86a4620459c6c2b6b479698274b906c843ee))
* Update rabbitmq-components.mk ([`a71a13c2`](https://github.com/rabbitmq/rabbitmq-management/commit/a71a13c2027bb1bfecf23ac32d6afd47068f4da8))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.0`:

* Update erlang.mk ([`b9853d8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b9853d84a89b0a44f4871b1efbe0ba30fb6b6a25))
* Update rabbitmq-components.mk ([`0fff34e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0fff34ec7ef04be036d9d5a6930e4504c9960e74))
* Update rabbitmq-components.mk ([`bb3e474`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/bb3e474edcfb69a37e9096ab53396fea117646bf))
* Update rabbitmq-components.mk ([`531d53d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/531d53d34a8a12a7ecf9417873a367187ab642bc))
* Update rabbitmq-components.mk ([`22db3d8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/22db3d86950f535396d655208f8fecd9cd680af4))
* Update rabbitmq-components.mk ([`edf811f`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/edf811f3a548d39eeeb095b9109406eca76a0de1))
* Travis CI: Update config from rabbitmq-common ([`ca2cb5c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/ca2cb5c052b6c5f491087722ab9b79cb3734c7ec))
* Update rabbitmq-components.mk ([`47db14d`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/47db14dc7d4fced0fd4a9865907800ca3b13c2a8))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.0`:

* Update erlang.mk ([`30aa613`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/30aa6139973abe3dd1c97b5c9a5db6c299d81187))
* Update rabbitmq-components.mk ([`e58e40b`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/e58e40ba69c68d80d6206724c7753eb067dc59f7))
* Update rabbitmq-components.mk ([`d5ba492`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d5ba492ae280b7b5c0eb704aa7cf5830f1ec3f0a))
* Add API endpoint examples ([`c09c3cc`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c09c3cc1d83c03ad9714358e885b6ffa29a0fea5))
* Update rabbitmq-components.mk ([`db8f13f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/db8f13f1be907db0bb9cd983b35599d891f32576))
* Update rabbitmq-components.mk ([`b87f166`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b87f1666b1d796f3b63aa8f3ca9fc6cc543ccad1))
* Update rabbitmq-components.mk ([`d9795cd`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d9795cdc9fe79f1d964ef1a803b7c03ca9a786e3))
* Speciaised dispatch route for move messages. ([`67b348f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/67b348fb36e561ffc4531cb1bd6fb436e4b64333))
* Travis CI: Update config from rabbitmq-common ([`3fb28a9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3fb28a92a0cc09a4d2ba9282cb950f23423d2262))
* Update rabbitmq-components.mk ([`22e5610`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/22e561031399e28f49d124d134a63c3acc3830ae))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.0`:

* Update erlang.mk ([`71e5321`](https://github.com/rabbitmq/rabbitmq-top/commit/71e532136fa1a63df2e4ac4ba99a9db34b168ab7))
* Update rabbitmq-components.mk ([`5bc9121`](https://github.com/rabbitmq/rabbitmq-top/commit/5bc9121ce7fa726fd085d906c04de7e0215f3eb7))
* Update rabbitmq-components.mk ([`2682ce6`](https://github.com/rabbitmq/rabbitmq-top/commit/2682ce6546f1cd3edc7eb95c9ecd5ee57f95f4a4))
* Update rabbitmq-components.mk ([`76306d1`](https://github.com/rabbitmq/rabbitmq-top/commit/76306d13d7b4cdec3e851f087758c5bff2526159))
* Update rabbitmq-components.mk ([`76a2d57`](https://github.com/rabbitmq/rabbitmq-top/commit/76a2d57bad525dda6123a949d62ff90fba838fd0))
* Update rabbitmq-components.mk ([`eb48f84`](https://github.com/rabbitmq/rabbitmq-top/commit/eb48f84002ed0094591b974ade07e7e6f0315303))
* Fix node & rows selector post jQuery 1.12 upgrade ([`8dffdad`](https://github.com/rabbitmq/rabbitmq-top/commit/8dffdadc75418c7a7cb21e1ffc5ac7dd8c5f82d6))
* Travis CI: Update config from rabbitmq-common ([`090069e`](https://github.com/rabbitmq/rabbitmq-top/commit/090069ebb546d3281a39ff6cd1f9a6243e0054e2))
* Travis CI: Update config from rabbitmq-common ([`18e27a1`](https://github.com/rabbitmq/rabbitmq-top/commit/18e27a1c3b9bbc53ba387e56bbe6c6b06be3f173))
* Update rabbitmq-components.mk ([`b901d9d`](https://github.com/rabbitmq/rabbitmq-top/commit/b901d9d3f667631fd5407a19df1c68827bfb3e57))
* Update rabbitmq-components.mk ([`33a58d4`](https://github.com/rabbitmq/rabbitmq-top/commit/33a58d44657c157851149afb170164d1f9bf707c))
* Update rabbitmq-components.mk ([`a923129`](https://github.com/rabbitmq/rabbitmq-top/commit/a92312994c1752bc92f513a6d7c648f602bbaebc))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.0`:

* Update erlang.mk ([`55a3f11`](https://github.com/rabbitmq/rabbitmq-tracing/commit/55a3f11ec0a989f36d53928896690a122b42c79f))
* Update rabbitmq-components.mk ([`658e0df`](https://github.com/rabbitmq/rabbitmq-tracing/commit/658e0df819d09bc7fee5719b76c34e9304b6fd0f))
* Update rabbitmq-components.mk ([`cddd1cb`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cddd1cb42ce49dd24da82fee3500ab0da55c96c8))
* Update rabbitmq-components.mk ([`e764333`](https://github.com/rabbitmq/rabbitmq-tracing/commit/e764333d068066fd5bc8a82bc0e449210be3a153))
* Update rabbitmq-components.mk ([`75646fa`](https://github.com/rabbitmq/rabbitmq-tracing/commit/75646fad81e9bd6227acd3b3e2cc5be6b82b3b6f))
* Update rabbitmq-components.mk ([`9e8eb3f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/9e8eb3f2667b6e4283f6b2e758f8ae08f0b36bab))
* Travis CI: Update config from rabbitmq-common ([`2ff44b9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/2ff44b9b45606ca18794c50fe6c7fd60ecbbaeb0))
* Update rabbitmq-components.mk ([`f0ada47`](https://github.com/rabbitmq/rabbitmq-tracing/commit/f0ada477b71a343d21e73282bcd8d2343ac266ad))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.0`:

* Update erlang.mk ([`37d670b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/37d670b0426a3bc16c4e81badd12f002962e23b8))
* Update rabbitmq-components.mk ([`0286281`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/02862812d4ee83256fc20b5de3b0096ac49f20b7))
* Update rabbitmq-components.mk ([`46f4c79`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/46f4c79fd89d50bd40317cc397f20c7a3c606f8b))
* Update rabbitmq-components.mk ([`90e47fd`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/90e47fd69474c8bee12368770d4e74748c109bfc))
* Update rabbitmq-components.mk ([`d2dbfe0`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d2dbfe0b8130e8c0f961fddc3014d26ec1084240))
* Update rabbitmq-components.mk ([`4c54b1f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4c54b1fe3665d0bd8bd2842c7730378bf768ea56))
* Travis CI: Update config from rabbitmq-common ([`3c94d8b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3c94d8b9a983dc86d681d0defb5a88d7b2618f36))
* Update rabbitmq-components.mk ([`a6e2a6f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a6e2a6f30b7ac30ba52570fb0e406b1fc2687aa9))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.0`:

* Update erlang.mk ([`5792455`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5792455728a272f9f048ba78180ed271f15987f1))
* Update rabbitmq-components.mk ([`0a3d21f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/0a3d21f3f60ce7aa70cde87387fcd89ca9a0a398))
* Update rabbitmq-components.mk ([`fa78586`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/fa7858634e181716344432129485db822d437993))
* Update rabbitmq-components.mk ([`e688f4c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/e688f4c1bf41458f059458429662b1e0c0ea0056))
* Update rabbitmq-components.mk ([`ad5d07a`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/ad5d07a0e92a6572dbd5a185f33f069b6d0e733f))
* Update rabbitmq-components.mk ([`bc4d63f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/bc4d63f1308f1e234496582fe8315f7a19ab806e))
* Update rabbitmq-components.mk ([`dd5434e`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/dd5434e5b6702c8f1778b4dda2b493888765de20))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.0`:

* Update erlang.mk ([`e8bf06e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/e8bf06e94dac1b60a9c40d2017b6701a40531f94))
* Update rabbitmq-components.mk ([`2459bf9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/2459bf91fbf5066524d4c6404a177839e2e46f7d))
* Update rabbitmq-components.mk ([`b25c565`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b25c56503362b828d59f00d973bd6b4840912776))
* Update rabbitmq-components.mk ([`0e5d7f7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0e5d7f7ce90200539a118e64c62b072412d5c7cd))
* Update rabbitmq-components.mk ([`b82dd30`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b82dd308ca1e4a420f019323a975b6a172a1a25e))
* Update rabbitmq-components.mk ([`0d4c95f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/0d4c95f05ccd5c210ba2590d174146038aa94829))
* Travis CI: Update config from rabbitmq-common ([`1a58448`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/1a58448cb106505e022870358d10e404ebada710))
* Update rabbitmq-components.mk ([`43e9afa`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/43e9afaef30ea26af4d874dba7a5d165a0dbaf30))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.0`:

* Update erlang.mk ([`c5f07a7`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/c5f07a716503da186fb784d5db1032e8db67a99d))
* Update rabbitmq-components.mk ([`695d958`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/695d95807168fd26a8e6169e62b155a6c31f842f))
* Update rabbitmq-components.mk ([`b1d706d`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b1d706d1cc4f2fa1023a5de06bc8fc48423e4a50))
* Update rabbitmq-components.mk ([`4bbf539`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/4bbf539ecb1bff3a2162b8dffab6457024379869))
* Update rabbitmq-components.mk ([`6799ffd`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/6799ffd89609bdfb58d912a5d716dbbe5a73789f))
* Update rabbitmq-components.mk ([`232e855`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/232e855d983407ec069ef3b4c0145e0fc4fefb21))
* Update rabbitmq-components.mk ([`3d5bd73`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3d5bd73f10f3756a4c17362da8126575ab0d1bae))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.0`:

* Update erlang.mk ([`dcad62c`](https://github.com/rabbitmq/rabbitmq-aws/commit/dcad62c3e087296f47ac476af7f5434dc694c8e6))
* Update rabbitmq-components.mk ([`d8b8fb8`](https://github.com/rabbitmq/rabbitmq-aws/commit/d8b8fb8589bb1ba6a532e69305c285bb32c3a99d))
* Update rabbitmq-components.mk ([`c7cf7e0`](https://github.com/rabbitmq/rabbitmq-aws/commit/c7cf7e048fedfa1ea2a46cc1ea2d7173da122bb5))
* Update rabbitmq-components.mk ([`68e043e`](https://github.com/rabbitmq/rabbitmq-aws/commit/68e043edc4d8b6c13a7bb60b3a45e73626096778))
* Update rabbitmq-components.mk ([`544c7b2`](https://github.com/rabbitmq/rabbitmq-aws/commit/544c7b225e42d86993463371306aae15d91f9185))
* Update rabbitmq-components.mk ([`abcdea4`](https://github.com/rabbitmq/rabbitmq-aws/commit/abcdea45cb7bafc25ff99914ec3f1781f6dca0eb))
* Clarify a confusing log message ([`8752b27`](https://github.com/rabbitmq/rabbitmq-aws/commit/8752b272a0321c1032edbf220c52c23b7749bbe2))
* Update rabbitmq-components.mk ([`0a7f5f6`](https://github.com/rabbitmq/rabbitmq-aws/commit/0a7f5f6792107321b2c9816adfcdeff903384212))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.0`:

* Update erlang.mk ([`24a0aa0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/24a0aa0943764921f57ebf2feb6fb2e38c69dd59))
* (c) year ([`25d4893`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/25d4893f2ae1bd17ca3cf6865b566d1e93bf3519))
* Update rabbitmq-components.mk ([`0f4dd11`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/0f4dd115029fb0cdbb6b649da262ae7c010cf909))
* Update rabbitmq-components.mk ([`f52494c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f52494c203d0d80b0e4bde0dd2963dba5147c0f4))
* Update rabbitmq-components.mk ([`e03eed2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/e03eed21d47cf3a4d5d0e3c4e36fdf56a24ca5bc))
* Update rabbitmq-components.mk ([`d9a9404`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d9a940498aa3e801f188b2004ef354de16f03a09))
* Update rabbitmq-components.mk ([`5fc7f31`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5fc7f31b5607931ee16f45e89d1a56332416270a))
* Update rabbitmq-components.mk ([`0e527c1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/0e527c17a235154f61f328f99539cd7b528dec5a))
* Update rabbitmq-components.mk ([`f9a5afa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/f9a5afa2dfee5445ab0302b0f8692b414a936551))
* README updates ([`e3d1cec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/e3d1cec644af988f7f62d3d54ae8b176e170578b))
* Travis CI: Update config from rabbitmq-common ([`db3f123`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/db3f12306097d99852f4cd4590a6b8a45e11e536))
* Update rabbitmq-components.mk ([`dec0231`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/dec02316eb6e24878122a7400638fe5531724458))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.0`:

* Update erlang.mk ([`6986aca`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/6986aca86a9210de144d12eb739f20f6397c8a45))
* This mechanism should support randomized startup delay ([`82d5517`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/82d5517fdc129b10a46c9b0fc7ad25674d8e1a31))
* Explain how to "install" and enable this plugin ([`e520f89`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e520f89c4f28435c164a8ab2bc44699f40d5cdc3))
* Update rabbitmq-components.mk ([`474ff9e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/474ff9e1a55c192ea3bf16beaa114a9669d2c0eb))
* Update rabbitmq-components.mk ([`78199f1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/78199f1b116e7304f879ed591638cd9f7beb66c2))
* Update rabbitmq-components.mk ([`7784ad1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7784ad17c3d152457df4d1a4ea8397353403f854))
* Update rabbitmq-components.mk ([`c865f27`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/c865f27a6fd74d50db4805573ae24b922feb9c19))
* Update rabbitmq-components.mk ([`31d8b32`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/31d8b32b6c93450b1177e815f40fba03f9557dd4))
* Update rabbitmq-components.mk ([`44ed5b6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/44ed5b6c8b96da94a77c2e781959596b16901543))
* Update rabbitmq-components.mk ([`6f6a046`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/6f6a046a99693912ae1fb59e3c73aaf4087d3b59))
* Clarify what this plugin is and isn't [ci skip] ([`1c212eb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/1c212eb55dfeeebbb3a9ea5abb335e61b31013c3))
* Link to doc guide ([`f708dee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/f708deeaee3e6a65ed33ecd04758b4d37ff5ec03))
* Travis CI: Update config from rabbitmq-common ([`0696065`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0696065fef3c1da200e6c8121b53422922b97fb6))
* Configure HTTP client proxy at init step ([`0864f8d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/0864f8dee999dabc987e9bc066219f5cd24a32d4))
* Extra debug logging, references #6 ([`bbae8c9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/bbae8c980a1df8315c9e8e5d7457d4f5cbd283f5))
* Update rabbitmq-components.mk ([`cecdaf6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/cecdaf6c627a81cf0763537b6ab0e14f02bd89fb))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.0`:

* Update erlang.mk ([`018b1a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/018b1a0192f86ad4fed5bac39800a780b9f02318))
* Explain how to "install" this plugin ([`784c8c0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/784c8c03beaa7dd2bacfa2b8b611bd814b7b36da))
* Add more Cuttlefish schema tests ([`028b1d7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/028b1d7ebbcc83337146524f13fe381074bd001a))
* Update rabbitmq-components.mk ([`a39a1a6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a39a1a62be8c2bab7cb648f629bfb93b2e3d1abe))
* Update rabbitmq-components.mk ([`0899f4c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/0899f4cc9ca0d421e603cce5d46f1482f79d9c00))
* Update rabbitmq-components.mk ([`a9f9ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a9f9ba5b2835ac0812c43b89e14ded4edb6d66e3))
* Update rabbitmq-components.mk ([`92b933b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/92b933b929ed82c2982d40369d345a0597c7a864))
* Update rabbitmq-components.mk ([`f58a9b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f58a9b27fec131dc5095c496a724782d8c7df242))
* fix broken schema mappings ([`1424153`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/14241534d5e34ace33a3742a21b3438a73e7f2e5))
* Update rabbitmq-components.mk ([`6ed647f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/6ed647f0890b2bfce82527600eae421979c807e1))
* Update rabbitmq-components.mk ([`4f1226b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4f1226b3a149966def0eb76ec7a4f15f18bf20f3))
* Clarify what this plugin is and isn't [ci skip] ([`4a88784`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4a887849d64caccd92e993d0dbf09d2adefa5553))
* add notes for why to need deploy rbac yaml file ([`b61ca03`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b61ca0395095cd4e827f44ec9e91554cce8385bb))
* Add RBAC configuration to example ([`e022251`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e0222510e5f69b98c21b92fa14db7ee57887daf6))
* cosmetics ([`e73ba76`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/e73ba76e1ca2ca47957534295e6d95df86b54c71))
* cosmetics ([`4773981`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/4773981cccaf6dd30fbfca8e0ad92cfc46c77d72))
* typo numbers ([`db89763`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/db89763db61e34fc53393e7d58fb536b9f726f6d))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`010e728`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/010e728d412b0f4fcf11b04be27084fb2376e842))
* Link to doc guide ([`30417c5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/30417c5bba0c8a54bc1ce39dbdede494f426ed8a))
* Travis CI: Update config from rabbitmq-common ([`d4cb1a5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d4cb1a5cde15b8958fb806d7943815661e07f265))
* Change the docker image link ([`9c8269f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/9c8269fc9b7c4c407ba33a5edfeb79ff193f98da))
* Configure HTTP client proxy at init step ([`07b7ac2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/07b7ac2f68ccaaa1109d5fd413fd056142ad4607))
* Change link image ([`380edc5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/380edc5a11adec94516b4accebfadf9af516cba4))
* Update rabbitmq-components.mk ([`22ed652`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/22ed652bae223c54a8aa4a5a4dd492866e0ee26a))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.0`:

* Update erlang.mk ([`2aa22b2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2aa22b247563f881ddd3e0af684221c581132c41))
* Link to the peer discovery subsystem announcement post ([`d6773eb`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d6773eb727000b1c7989372dd9df7074b1726103))
* Explain how to "install" this plugin ([`1a26841`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/1a268415ecab6c3c3bfc8fe89e3f721517830f19))
* Update rabbitmq-components.mk ([`2d6b0bd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/2d6b0bd8489aa58c835e156cfc5429199eb35a4a))
* Update rabbitmq-components.mk ([`9e8210d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/9e8210dd3621246a1a217bd19dc1061a0d51dc38))
* Update rabbitmq-components.mk ([`3562996`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/35629965d968370470b86ee12205357ae138d8ee))
* Update rabbitmq-components.mk ([`8cc36db`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8cc36db1fef34fb18d34c44ded92558d2c591c37))
* Update rabbitmq-components.mk ([`be034ba`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/be034baf6a2130ecf7a964b20b569813a8de1f64))
* Set initial health check status to Passing ([`09faae7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/09faae75f0faf26cbfee00ce2350a6b6d21e9d04))
* Update rabbitmq-components.mk ([`ad74e92`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/ad74e92ff6deec1a567d6cb696d1581f046c1dd8))
* Update rabbitmq-components.mk ([`159a16d`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/159a16da00651857f8b321fd1ec084c789ad9d6b))
* Clarify what this plugin is and isn't [ci skip] ([`9da0389`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/9da03895e6bb05914f554cf16680729f41c54011))
* Link to doc guide ([`e22d27f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/e22d27f09f6c0a56313218736147701ede71c657))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`58d45ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/58d45cee6ebee06d592d2df52b91b1d67bbcd756))
* Travis CI: Update config from rabbitmq-common ([`8f9bdd1`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/8f9bdd1f89afb447d260eba4a64d72cd06848e63))
* Compile ([`0cd2fba`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/0cd2fba7536f64e2432e6685b9e3306f9bbcffa8))
* Export init/0 ([`0ca2ce9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/0ca2ce936512ceb83e3950be30046a8d38a2cff9))
* Configure HTTP client proxy at init step ([`7c34562`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7c34562d4afe25c4fdb540ab5eeb4d524d04f4d8))
* Change docker image link ([`bdfdb81`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bdfdb81c4bde7bc7ae4715681613fcceffefa0d8))
* Update rabbitmq-components.mk ([`830c182`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/830c1823cc2feda1903a98beb2d62279dc1b78ff))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.0`:

* Update erlang.mk ([`83ad2be`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/83ad2bef627549ba2193610d7690f0984a706525))
* Explain how to "install" this plugin ([`f5e8b73`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f5e8b734b70211489807d593c5cb061773bf0bfb))
* Update rabbitmq-components.mk ([`a94115c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a94115cce59eaae9250d4b95f7e723c8304d2779))
* Update rabbitmq-components.mk ([`991d1ee`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/991d1ee6c6063346504054eda3ab86e82563aea4))
* Update rabbitmq-components.mk ([`36ea1ad`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/36ea1adcc8f783e093e18ae6c39310c7cbba67ff))
* Update rabbitmq-components.mk ([`673ccdc`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/673ccdce6ad857e346f722e9ca97f274d1220003))
* Update rabbitmq-components.mk ([`ee29b18`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/ee29b1860baf604d116a664302580bec40bd7ef7))
* Update rabbitmq-components.mk ([`bcf280c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/bcf280c01303d67f100feae4d2c6e75a09d16d8d))
* Update rabbitmq-components.mk ([`9bfdc55`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/9bfdc55a75e358cb78e2d8fc938817ae6ae41914))
* Clarify what this plugin is and isn't [ci skip] ([`e4a7f72`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/e4a7f72797bf6a8d6380a6062e9b13c4a0610b9d))
* Change the Pivotal Docker image with the Official RabbitMQ image ([`ce9cece`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/ce9cecebd959263f9f070550e9b75c2f944027d5))
* Link to doc guide ([`183b74f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/183b74f9d1e74db8716a7fa9f133646f64b7d4cf))
* Travis CI: Update config from rabbitmq-common ([`73d8434`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/73d84340602b2b3c0aae2bbce0a14c59792acd10))
* Configure HTTP client proxy at init step ([`90c3c94`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/90c3c9471c4f44c8f2d2f619e0b79fe3b72cb48f))
* Use a constant for HTTP client module here as well ([`a065de0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a065de0c7505f10dede3e102b8820895982810cd))
* Change docker image link ([`c8edaea`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c8edaea73e062c19b60d2ccfb8dfc69b524ba453))
* Update rabbitmq-components.mk ([`1046eb8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/1046eb8f73683c0b0ecc0425a00e7ec4df33efad))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.0`:

* Update erlang.mk ([`a3f7665`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a3f7665f07fb64b4db310e47df12da0846a0fb1b))
* Update rabbitmq-components.mk ([`7f36946`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7f36946c855475d326355d69bb5201e469ca6f3f))
* Update rabbitmq-components.mk ([`e22d674`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e22d674583e55822d2927b105c2c45ec034b918f))
* Update rabbitmq-components.mk ([`5a6d711`](https://github.com/rabbitmq/rabbitmq-server-release/commit/5a6d7112638e33a57008611ae81c62b873b74daf))
* Update rabbitmq-components.mk ([`9e44bc7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9e44bc73d603e43cfe976e47b853052e2c097eb7))
* Update rabbitmq-components.mk ([`aea7945`](https://github.com/rabbitmq/rabbitmq-server-release/commit/aea7945279e53842430af8f89fa0c63b1909bba8))
* OCF RA: Do not consider local failures as remote node problems ([`056f7ed`](https://github.com/rabbitmq/rabbitmq-server-release/commit/056f7ed2ec98eef4d57b959b42dd88a202ddc69e))
* Revert "Change to 2750" ([`3e3255d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3e3255d063641124c755d57d5766163a93af3324))
* Ensure files created by RabbitMQ are not world-readable. Add gid bit to /var/log/rabbitmq to ensure sub-directories and files are group-id "adm" ([`d630709`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d630709ae7c81c59d0160ca74955a677f9994668))
* Make adm group owner of /var/log/rabbitmq ([`ead5879`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ead58795ef4c8244fac5886c3b495f83128e67f2))
* OCF RA: Fix syntax error ([`ea745e6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ea745e62c4cac7e11ad508e0ca66f0bac8385136))
* OCF RA: Fix syntax error ([`8ab892e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8ab892e519eb3d5a4080fd76cf2c1c2251d84358))
* OCF RA: Avoid promoting nodes with same start time as master ([`b7c0c5a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/b7c0c5a5b5e59df8717f95bd439d596620e81a09))
* Add package changelog entries for 3.7.1-beta.1 ([`a8f5d9d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a8f5d9df4464e77fa6c4127a8dfda9437410105c))
* Explicitly set our recommended open files limit ([`eedeca1`](https://github.com/rabbitmq/rabbitmq-server-release/commit/eedeca1b5df6b0890547bbb0b611e8ecd7d8fcfa))
* Explicitly set our recommended open files limit ([`99d3f66`](https://github.com/rabbitmq/rabbitmq-server-release/commit/99d3f6607fa2277a51cff3ebcf9b9bb38f3d5ff1))
* Makefile: Force-install Hex before calling `mix deps.get` ([`57c89e6`](https://github.com/rabbitmq/rabbitmq-server-release/commit/57c89e61c6c2fa9263603be727a6bf6c8845a2eb))
* OCF RA: Fix logging in start notification handler ([`a6dc3f9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a6dc3f91b0c1038927567cbdce9f6a9538904075))
* OCF RA: Do not start rabbitmq if notification of start is not about us ([`2f284bf`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2f284bf595dbbe1938a1ce3028b0299b1a75a6cc))
* OCF RA: Fix test for no node in start notification handler ([`a8e7a62`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a8e7a62513567b7beab895115d88f57257d21856))
* OCF RA: Avoid promoting nodes with same start time as master ([`62a4f75`](https://github.com/rabbitmq/rabbitmq-server-release/commit/62a4f7561171328cd1d62cab394d0bba269ea7ad))
* Makefile: Bundle Elixir dependencies in the RabbitMQ source archive ([`2ea5d55`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2ea5d55e2c6f50663b19ef2474dad62d932556e1))
* Update rabbitmq-components.mk ([`ec6a6c7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ec6a6c78fa528a18cb5786f5277f531e31125f09))
* Update rabbitmq-components.mk ([`f2c1e48`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f2c1e48f08540f7508ee9a97ad2af301847132c7))
* Require Erlang 19.3 to install RabbitMQ on windows. ([`58dd6e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/58dd6e03acd99d2d42ec979f30e9f2bff1f43c0a))
* upgrade: Testsuite was moved to rabbitmq-ci ([`ea4e78e`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ea4e78e5d2be6248a6899bc62f56c154aaca735a))
* upgrade/upgrade-to-3.8-helpers.sh: Add v3.8.x helper ([`fc560a9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/fc560a973ba31bb984306c0a0603e583e7a88cb1))
