# Changes since RabbitMQ 3.6.15

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `rabbitmq_v3_6_15`:

* Introduce MAX_SUPPORTED_PRIORITY ([`92ea535`](https://github.com/rabbitmq/rabbitmq-common/commit/92ea5358033f6aa7eb6532c176f186d0c8fa630e))
* Add an xref ignore in hope to fix CI on R16B03 ([`5986003`](https://github.com/rabbitmq/rabbitmq-common/commit/5986003167b025ab388049e72c74a981206c8d9f))
* Fix Erlang 19.3 support ([`406f74f`](https://github.com/rabbitmq/rabbitmq-common/commit/406f74f89d0c71cffcafa02e3324351033cd4d72))
* Use ETS operations that are available in Erlang 19.3 ([`b779cb2`](https://github.com/rabbitmq/rabbitmq-common/commit/b779cb2b03b80992b0028d10a002336a6a1c2e35))
* Always run a full GC on rabbit_event ([`21c5820`](https://github.com/rabbitmq/rabbitmq-common/commit/21c58201b0fe3b24507dba69e7842b8ebed4d8f6))
* Build smaller match spec conditions rather than a single big one ([`3269a88`](https://github.com/rabbitmq/rabbitmq-common/commit/3269a88c44d40d082bd7c6f94177ca602b8021dc))
* Delete metrics for all deleted queues in 4 ETS operations ([`01f9ba6`](https://github.com/rabbitmq/rabbitmq-common/commit/01f9ba67c9d124700394cf3e2ad51aad922d2d75))
* rabbitmq-tools.mk: New targets to print Git repoository URLs ([`4f4d4cb`](https://github.com/rabbitmq/rabbitmq-common/commit/4f4d4cbca026b740c4b50064a9bcc7e40a79014d))
* Travis CI: Test against Erlang 20.3 instead of 20.1 ([`878b08c`](https://github.com/rabbitmq/rabbitmq-common/commit/878b08c8fc72375aa72208851a40bc93c794a475))
* Travis CI: Don't send notifications for successful builds ([`6f7937d`](https://github.com/rabbitmq/rabbitmq-common/commit/6f7937d8a5ddc4e20ff89ddde2ebf5986353b40e))
* rabbitmq-early-test.mk: Start common_test node with `-hidden` ([`326851b`](https://github.com/rabbitmq/rabbitmq-common/commit/326851b4f67259c025987479a8e65fe2d9294dba))
* rabbit_misc:is_process_alive(): Consider hidden nodes ([`dd32037`](https://github.com/rabbitmq/rabbitmq-common/commit/dd3203711b41a39a4a5f997db54091422e317eb3))
* Update erlang.mk ([`9ff69ce`](https://github.com/rabbitmq/rabbitmq-common/commit/9ff69ce68b20682f8c78a919199f75b09d2095a5))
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
* Revert "ssl_compat: Silence Dialyzer warning about ssl:connection_info/1" ([`bb75c3a`](https://github.com/rabbitmq/rabbitmq-common/commit/bb75c3aecbd0f9e4428a88d76969a58b6d63c411))
* rabbitmq-components.mk: Sort components alphabetically ([`f4abaa3`](https://github.com/rabbitmq/rabbitmq-common/commit/f4abaa39d934d007ebeba20139d5b6480b668ee4))
* mk/rabbitmq-components.mk: Add ra as a dependency ([`a2f0b95`](https://github.com/rabbitmq/rabbitmq-common/commit/a2f0b95daccf43c765363febcf8a83a923cde5b2))
* ssl_compat: Silence Dialyzer warning about ssl:connection_info/1 ([`c9f924c`](https://github.com/rabbitmq/rabbitmq-common/commit/c9f924c136facb755f0605cfdbb2f67407cf4933))
* rabbitmq-run.mk: Use plugins from `$(DEPS_DIR)` if `PLUGINS_FROM_DEPS_DIR` is defined ([`c703c78`](https://github.com/rabbitmq/rabbitmq-common/commit/c703c78dd233bf472f6d68fd816a96d7b1a9251a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `rabbitmq_v3_6_15`:

* Remove two files that were not meant to be committed in ee9a02429 ([`e27295aa3`](https://github.com/rabbitmq/rabbitmq-server/commit/e27295aa3b0ce3f121088472e9830517482daa8f))
* Use MAX_SUPPORTED_PRIORITY constant for argument validation ([`ea4d1a6ab`](https://github.com/rabbitmq/rabbitmq-server/commit/ea4d1a6ab49721353687610598feb7f9a1878382))
* Follow-up to 08168de6b0c3c4d7f6429f2c3d098e5080ff7b1a ([`e66c890a0`](https://github.com/rabbitmq/rabbitmq-server/commit/e66c890a0f51abe934e7a3b7b3f882bd63560544))
* Revert "Take policy-configured max-priority into account" ([`4772c62be`](https://github.com/rabbitmq/rabbitmq-server/commit/4772c62be6225e1e639c4b7f2acbcbdcd3f9bd3b))
* Use the constant across the board ([`b87e08ec6`](https://github.com/rabbitmq/rabbitmq-server/commit/b87e08ec6d7f4b8e313a907abfcdcc6d6f3b3bf0))
* Take policy-configured max-priority into account ([`a9edb20ea`](https://github.com/rabbitmq/rabbitmq-server/commit/a9edb20ea6d7dce1fa2ae81e7c99896defb32d44))
* Reject max-priority arguments >= 256 ([`c86688cee`](https://github.com/rabbitmq/rabbitmq-server/commit/c86688cee5ee81884f4ad21b4f30d7ace960d08e))
* Make policy validation aware of the max-priority argument ([`573fc8dc9`](https://github.com/rabbitmq/rabbitmq-server/commit/573fc8dc9118514714d9818bc62c1ed141eb44ab))
* Use 2047 ([`65d715e51`](https://github.com/rabbitmq/rabbitmq-server/commit/65d715e51bab9efeec0c76d43ca9f991a289226a))
* Change channel_max default to 2048 ([`8fad8dd18`](https://github.com/rabbitmq/rabbitmq-server/commit/8fad8dd181f7926a8273e31d8c03d8d1f8b7f2b6))
* Adapt to 3.6.x API: it has no concept of an acting user ([`ea75f316d`](https://github.com/rabbitmq/rabbitmq-server/commit/ea75f316dfbba1890ed08fbdeddeda88e484d9ab))
* Run binding deletions in a Mnesia transaction ([`fc2ee63f2`](https://github.com/rabbitmq/rabbitmq-server/commit/fc2ee63f20ea5f5f378a9de5977d53e6cededd2f))
* Delete metrics for all deleted queues in a single operation ([`cb9f1f8c8`](https://github.com/rabbitmq/rabbitmq-server/commit/cb9f1f8c8f3691695a0f55a4437f9bac82b140d0))
* Group queue deletions on_node_down into 10 operations per transaction ([`622c6051f`](https://github.com/rabbitmq/rabbitmq-server/commit/622c6051f34429dfb50935b04d8a3d5b30ae0c17))
* Add back INTERNAL_USER info to on_node_down function ([`84a034cd1`](https://github.com/rabbitmq/rabbitmq-server/commit/84a034cd147deaeb030f17e89fada6cbd07f9b7d))
* Split single Mnesia transaction that runs on_node_down ([`7917e5809`](https://github.com/rabbitmq/rabbitmq-server/commit/7917e58097f8690b872c5c42479c5f38889f7b74))
* Wait at most 5 secs for a node to reply to rabbit_node_monitor:partitions/0 ([`b0b892f58`](https://github.com/rabbitmq/rabbitmq-server/commit/b0b892f5886f4151aa79ea7929bf9db9b2986d97))
* Do not read exchange & queue before deleting, simply delete ([`18d50fc8f`](https://github.com/rabbitmq/rabbitmq-server/commit/18d50fc8f9a3e8209035df418cd41e314c5b08f4))
* Delete bindings from mnesia without full table scan ([`0d740faf0`](https://github.com/rabbitmq/rabbitmq-server/commit/0d740faf0c3d961683e955f91e236ee5db3aa278))
* Unused variable. ([`9ced45472`](https://github.com/rabbitmq/rabbitmq-server/commit/9ced454725339fa7adcee70ae93b09675c3e1612))
* Do not try to stop all slaves from slave process. Stop it and let another be promoted ([`5ba742925`](https://github.com/rabbitmq/rabbitmq-server/commit/5ba7429252f4dca93095402c208326374f4cf536))
* Revert "Revert "Introduce a new policy: ha-promote-on-failure (always by default)"" ([`0124136c0`](https://github.com/rabbitmq/rabbitmq-server/commit/0124136c0ad6559631ba8cb7739a89753817eddf))
* Revert "Introduce a new policy: ha-promote-on-failure (always by default)" ([`19ac14598`](https://github.com/rabbitmq/rabbitmq-server/commit/19ac1459869d025324915d71fc94d8eae92f1d8a))
* Variable name ([`79b9f6d09`](https://github.com/rabbitmq/rabbitmq-server/commit/79b9f6d0949c0c568945e409fec65788328850b4))
* Do not mention gm_deaths in error message. ([`a0424beef`](https://github.com/rabbitmq/rabbitmq-server/commit/a0424beef702106d58a122ba4a0b56175be80004))
* Test that ha-promote-on-failure takes precedence over ha-promote-on-shutdown ([`79497fc3b`](https://github.com/rabbitmq/rabbitmq-server/commit/79497fc3b3ca741e5ffd5a592bc3b4ff8a8d94c9))
* Test for ha-promote-on-failure policy key ([`46cecf31d`](https://github.com/rabbitmq/rabbitmq-server/commit/46cecf31d01e2a7d7effadb598aab3944a14a31d))
* Introduce a new policy: ha-promote-on-failure (always by default) ([`1183a3ae1`](https://github.com/rabbitmq/rabbitmq-server/commit/1183a3ae151ad0a631ebf860e6c632b1de562c3f))
* Add special case in handle_other for normal TCP port exit ([`4cae02d29`](https://github.com/rabbitmq/rabbitmq-server/commit/4cae02d29147898cd93f063e3dd3a4e4251f0474))
* Fixes after cherry-picking delete-dead-queue ([`09e25a971`](https://github.com/rabbitmq/rabbitmq-server/commit/09e25a97120a242f0cf85ab3ea040d38bfd1b125))
* Wording, compile from scratch ([`4a49b177f`](https://github.com/rabbitmq/rabbitmq-server/commit/4a49b177f5bffd1002d8069fcf7367be9b5e6c29))
* Make error message when refusing to delete non-empty message less radical. ([`478259aff`](https://github.com/rabbitmq/rabbitmq-server/commit/478259aff4bd8973b86bf4d85044396cef7e486d))
* Force-delete queues, which have no live master or slave processes. ([`6dbfcf506`](https://github.com/rabbitmq/rabbitmq-server/commit/6dbfcf5069d78591215d3e20883e4397e8a299e0))
* In 3.6.x functions don't take the acting user argument ([`1e89e3d8c`](https://github.com/rabbitmq/rabbitmq-server/commit/1e89e3d8c7cd3b284f8cec44091e4569786f8fb9))
* Wording ([`7fde17c10`](https://github.com/rabbitmq/rabbitmq-server/commit/7fde17c10d9456b248e11d567e30644d3ea9bca2))
* Test that min-masters counts bound queues but not bindings ([`38f4f12b2`](https://github.com/rabbitmq/rabbitmq-server/commit/38f4f12b220d51e7719c84a60e730be2c9fab6cc))
* Make min-masters locator count uniqueue queue names instead of bindings. ([`99f3fac80`](https://github.com/rabbitmq/rabbitmq-server/commit/99f3fac8005b83efa52d850fd32ef8afe125df15))
* Update erlang.mk ([`a6e91e8eb`](https://github.com/rabbitmq/rabbitmq-server/commit/a6e91e8eb3a0b6203cfaad33a03444d889bf541b))
* RABBITMQ_BASE is Windows only ([`e85f8188c`](https://github.com/rabbitmq/rabbitmq-server/commit/e85f8188c3022c3b294b8da5b9a38b0c89db9735))
* Update rabbitmq-components.mk ([`3f2809a23`](https://github.com/rabbitmq/rabbitmq-server/commit/3f2809a2366c745713c2e82f0bc4107f803ac8df))
* README updates ([`62ff453b0`](https://github.com/rabbitmq/rabbitmq-server/commit/62ff453b05317c0f8834976d44f8b95593c39bdf))
* Update rabbitmq-components.mk ([`cd09a1046`](https://github.com/rabbitmq/rabbitmq-server/commit/cd09a10464ee0dfcafdf45932fb3ed1cbc6c03c0))
* Update rabbitmq-components.mk ([`b897e758d`](https://github.com/rabbitmq/rabbitmq-server/commit/b897e758d2e7e05bbd180f687194b400130e4cd7))
* Add a README for ./docs ([`d748e6eed`](https://github.com/rabbitmq/rabbitmq-server/commit/d748e6eed4cf885050a0e828524197b66bdbac68))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`541c666`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/541c666f77d3114a62a4b69b5fc2385422940d68))
* Update rabbitmq-components.mk ([`4103340`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/410334038d014f915f58fb59c1bdffeba9fd2793))
* Update rabbitmq-components.mk ([`51548aa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/51548aabd8718ae01ba14692c31c225a9d0ccb47))
* Update rabbitmq-components.mk ([`df36ce2`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/df36ce27b49fe925eb64b79b06b10197a3d00b1d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `rabbitmq_v3_6_15`:

* Log this as a warning ([`5bb4894`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5bb489456d945ec47f73f09c1446006641e3ec51))
* Extract a constant ([`2664993`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2664993dcb51c574bc8a9c1eae0fbbfd2824d643))
* Handle gen_tcp errors here, too ([`6e06923`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6e069233888edebb6ed26cd9ecf67ea58dcfd9d0))
* Retry LDAP operations on eldap reported connection errors ([`b87412f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b87412f766d1bc201bf8a59e8abd495299c722e8))
* Timeouts are in milliseconds ([`e035247`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e035247e3f42e9298b921492dff9847e46050add))
* Recreate LDAP connection and retry on all TCP socket errors ([`3cd96b4`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3cd96b4a482f59acc2e75a811f463e9619aa5d31))
* Explain how to override LDAP server port for running tests locally ([`fb25aa5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fb25aa5fcd24ed52964d5b11742c1c475b653dde))
* Hide LDAP error from clients ([`df43a55`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/df43a55fb7769106f9bfb1eb9391656da1efefa5))
* Correct target directory path in Vagrantfile ([`c476e2f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c476e2f7d61958cb0d22cb5beb16dd747a0ec6ea))
* A more sensible TESTING.md ([`684703f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/684703f080777d261d1129248e00838e56e6465f))
* README-tests.md => TESTING.md ([`83116bb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/83116bb782bfeb76b3c6360857c721ea360d6b0c))
* Update erlang.mk ([`a3aa096`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a3aa096ffc46ea2daa224cfb359e21445d09552c))
* Update rabbitmq-components.mk ([`50ae435`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/50ae435a79dd672e5fdd9ce5929517fb36eb82ca))
* Update rabbitmq-components.mk ([`5bc22cb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5bc22cb8aa8d7499096de9cc1e7e55ed309c0ba9))
* Update rabbitmq-components.mk ([`3cf9621`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3cf9621ff5e2759b9fb19060ed0b2bfa43c1da71))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a6f182a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a6f182a3f928343f30cb6bca828888fab5e7e2df))
* Update rabbitmq-components.mk ([`2827d7d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/2827d7dc30620e97ea5dd2ef1e591401d7e34d58))
* Update rabbitmq-components.mk ([`27d113c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/27d113ca22b71f2e30c3f6fc415ce56a971df44c))
* Update rabbitmq-components.mk ([`9855fef`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/9855fef96642448206fcb7be3edec69fcfdd7270))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`91e1a15`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/91e1a1552e554ec9574622252002e86e82f3e1c5))
* Update rabbitmq-components.mk ([`fafc432`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fafc43246de0981fd83bd912740be458f729e293))
* Update rabbitmq-components.mk ([`f22dc8a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f22dc8a6d4ca7055f264401f1e771f20a568049f))
* Update rabbitmq-components.mk ([`9279ddc`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9279ddc3de431d6b4fa80b16dc17f9e7afbf1feb))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`882f7d5`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/882f7d51ff7e3d0539490dd5ec5824daf7fd140f))
* Update rabbitmq-components.mk ([`77a1626`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/77a1626b4f553685f0b6b8547db8eb957f7b3c0a))
* Update rabbitmq-components.mk ([`db21036`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/db21036d360bcca04f9e4b11515379daaa4826b2))
* Update rabbitmq-components.mk ([`40ba4bf`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/40ba4bff0b4dad4e53a63687d696f6f8f722264d))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`3523aa1`](https://github.com/rabbitmq/rabbitmq-federation/commit/3523aa1943330b667d0a5a461776618e28737fcf))
* Update rabbitmq-components.mk ([`69c0223`](https://github.com/rabbitmq/rabbitmq-federation/commit/69c0223f67e929f24cff1ce346a653dffcd0b032))
* Update rabbitmq-components.mk ([`1cdd841`](https://github.com/rabbitmq/rabbitmq-federation/commit/1cdd841957164c55924a5aad06c8e0b1fdfb8f9a))
* Update rabbitmq-components.mk ([`05b2bb6`](https://github.com/rabbitmq/rabbitmq-federation/commit/05b2bb6d6223fe3f30c4f55347d77c71bad485cf))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a93bf15`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a93bf156a755671ec5f32d0a7afe88bd382aa6ac))
* Update rabbitmq-components.mk ([`a013444`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a013444b5b7adca763662dd71bd5e6676b773138))
* Update rabbitmq-components.mk ([`c790d73`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c790d73cf079a79fbe778cc3987eb559e4ed4a79))
* Update rabbitmq-components.mk ([`6b1774d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/6b1774d7d6d02c2a44c1785028c86dd0141144f2))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `rabbitmq_v3_6_15`:

* Makefile: Do not hard-code the supposed name of GNU Make's executable ([`22cf606`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/22cf6066ed7b114f5f1b39d2fca96d48db3b858b))
* Update erlang.mk ([`72ba82d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/72ba82d26e5a361af8fda5e3c87c134c26221f89))
* Update rabbitmq-components.mk ([`d00ee7d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d00ee7dff3ab0bb254d7e67da05033fb50281b2b))
* Update rabbitmq-components.mk ([`c7722dc`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c7722dcc94b8591d1b4a8d154d00894ff2de809e))
* Update rabbitmq-components.mk ([`84100f9`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/84100f952f8a6a4fc582704df688899c95baa1ac))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`2fff88d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/2fff88da3456e4caf85c7b41fd3c79c3203ef299))
* Update rabbitmq-components.mk ([`ff62fa5`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ff62fa56343dfe73a2c9e9a01a35438b04aa7d2f))
* Update rabbitmq-components.mk ([`df42fb3`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df42fb34acd01c8056e3660c79ea4c7302f33a3d))
* Update rabbitmq-components.mk ([`080c0d2`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/080c0d2b172c6021d837feb5026711c3e457a953))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`1a85fac`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/1a85fac2822fcc6c34ffa9527e03cb07d9e77a53))
* Update rabbitmq-components.mk ([`f1f9976`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f1f99762298605dcec10c0f758c2c6e585b258f3))
* Update rabbitmq-components.mk ([`4e47a20`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/4e47a2010b975b7a3938e348272bbc9a656aef0a))
* Update rabbitmq-components.mk ([`dada835`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/dada83519fd878e94052de0df1b6b8e48cb6597c))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`fc522bf`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fc522bf8d5ff01a8aab776f86a67f1ca76a81c37))
* Update rabbitmq-components.mk ([`adfdbc8`](https://github.com/rabbitmq/rabbitmq-sharding/commit/adfdbc8eaa09bfed868662e5cff8c0e8eb7f3343))
* Update rabbitmq-components.mk ([`59f85b9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/59f85b98dbb366878496a165406687ee587113c1))
* Update rabbitmq-components.mk ([`26ac799`](https://github.com/rabbitmq/rabbitmq-sharding/commit/26ac799e491f9b414dc73f5caf7c94349c7abcc2))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `rabbitmq_v3_6_15`:

* Human readable messages for ehostunreach, nsdomain, econnreset ([`6b11b66`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6b11b66803a7a016df64ea3c86939d20b2f65310))
* Update erlang.mk ([`4cb0df7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/4cb0df759f12e07a16f0ca80728a975501574d36))
* Update rabbitmq-components.mk ([`c348b1b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c348b1b435db63810825d20cdc1c1aedcb7374bc))
* Update rabbitmq-components.mk ([`7ef3485`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7ef3485c571614a55cadb78c15a0d3c550685ed7))
* Update rabbitmq-components.mk ([`655ccf5`](https://github.com/rabbitmq/rabbitmq-shovel/commit/655ccf5d565e58e2f7f9403e0de8a11f89b71cc4))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`5fd69a4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5fd69a4bfe743a3cdf6322fd216cd1a085cd79b5))
* Update rabbitmq-components.mk ([`450c4af`](https://github.com/rabbitmq/rabbitmq-stomp/commit/450c4afba320a736692c99bdcc12780e13a7664f))
* Update rabbitmq-components.mk ([`77eb736`](https://github.com/rabbitmq/rabbitmq-stomp/commit/77eb736060f74d7ed5eeb1071c879970c42d1205))
* Update rabbitmq-components.mk ([`7ecf00b`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7ecf00bcaac4722e0fae9c315e9c8ca7ed3d25da))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a64dea5`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a64dea566a9b2d1b9889351e08782150e0d3ff19))
* Update rabbitmq-components.mk ([`e50f59c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e50f59c8d28c10cd30071ccd0e4eb85336b44a3a))
* Update rabbitmq-components.mk ([`53bbfcc`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/53bbfcc1c6dca425a51b8a74383428236b1799e6))
* Update rabbitmq-components.mk ([`863aa60`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/863aa60e3c905758d95476ba53fcf32e94b5b559))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`82163be`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/82163be922c17f6062ba916b15a89cb3f7ddcaca))
* Update rabbitmq-components.mk ([`d7fe50e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d7fe50e98fd9334bb5496ac4941e53a1c5eb6982))
* Update rabbitmq-components.mk ([`54d990e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/54d990e87f2bd89098da5ff5f8b25ae0bab59307))
* Update rabbitmq-components.mk ([`9c512fd`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9c512fd826352d52c0bc13282f58ecc5a017691f))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`6952338`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/69523385e25fababae2ab025a9985127168bcf12))
* Update rabbitmq-components.mk ([`a9373c2`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a9373c2ca5ba238841739095b67192aa5c81f5d5))
* Update rabbitmq-components.mk ([`286ef3c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/286ef3cf229ca1ee4b273700dc1e17240551cc51))
* Update rabbitmq-components.mk ([`24d1ce3`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/24d1ce3015087f2396a79fb2e36129c46f59e1f0))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `rabbitmq_v3_6_15`:

* Ensure stats documentation uses correct field names ([`ab83019b`](https://github.com/rabbitmq/rabbitmq-management/commit/ab83019b702b27185615730492de736a0882fbb5))
* Use assertEqual in rabbitmqadmin tests ([`f06ba945`](https://github.com/rabbitmq/rabbitmq-management/commit/f06ba94544acb577085581bad4ffbc431673816c))
* A more explicit version of #569 by @pjmyburg ([`09ab7522`](https://github.com/rabbitmq/rabbitmq-management/commit/09ab7522846464f15237d5e801258d93f40b9d46))
* only call maybe_utf8 if val is not None ([`77e364b6`](https://github.com/rabbitmq/rabbitmq-management/commit/77e364b601c2cdc2d7cb9ff0ee39c03fee830341))
* Use hex instead of colour name in abbr warnings ([`645caa50`](https://github.com/rabbitmq/rabbitmq-management/commit/645caa504345349b1734e51bc2ce6ca4aedb8b78))
* Using quote() instead of quote_plus() ([`4bfbba9c`](https://github.com/rabbitmq/rabbitmq-management/commit/4bfbba9c518e596cd271d7ed477df0150e38f0df))
* Replaced '+' encoded space with "%20" ([`8ba94ea7`](https://github.com/rabbitmq/rabbitmq-management/commit/8ba94ea78894811444207a86b44698aee94cb716))
* Fixed quote() breaking 'list' subcommand ([`323e9d05`](https://github.com/rabbitmq/rabbitmq-management/commit/323e9d050f577e9e6a2f99c8641108925e054e83))
* Replaced quote_plus() with quote() ([`9cf57a3d`](https://github.com/rabbitmq/rabbitmq-management/commit/9cf57a3dbb4f51270364412aa3d57d0e5a15573e))
* Fix to replace encoded space as '%20' instead of '+' ([`b18488f5`](https://github.com/rabbitmq/rabbitmq-management/commit/b18488f59bdcf9298cb9f7661cb8a8ee0fc7274e))
* Add helpers for ha-promote-on-failure policy ([`fa245466`](https://github.com/rabbitmq/rabbitmq-management/commit/fa2454667fe034d51a79747a9c52600b789da4b9))
* Increase stats waiting time in tests. ([`8e1ee505`](https://github.com/rabbitmq/rabbitmq-management/commit/8e1ee505c6c05793997c3ab512afad3104cd50cc))
* Support both python2 and python2.7 in this test ([`0aea13f5`](https://github.com/rabbitmq/rabbitmq-management/commit/0aea13f5aab831bb9ffaf449775fab145dcf8015))
* Add ha-promote-on-shutdown to policy definition fields ([`03745838`](https://github.com/rabbitmq/rabbitmq-management/commit/037458384cacf73599a8d7ca2f26c0ab973ee1bf))
* Update erlang.mk ([`a5c3306b`](https://github.com/rabbitmq/rabbitmq-management/commit/a5c3306bf943ef51a4d2c6a72576dd5fb050bce2))
* Manually backport #541 ([`2f463d3d`](https://github.com/rabbitmq/rabbitmq-management/commit/2f463d3d8410deaddf3e65651fa166a184f832a4))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`d186ed76`](https://github.com/rabbitmq/rabbitmq-management/commit/d186ed76504581203c63fe10e13c1238e0d5b7e7))
* Update rabbitmq-components.mk ([`afca84b0`](https://github.com/rabbitmq/rabbitmq-management/commit/afca84b09cfed5a3cbd85bbff20ea1617de2e051))
* Update rabbitmq-components.mk ([`a671899f`](https://github.com/rabbitmq/rabbitmq-management/commit/a671899fb1ab9dc1a68ea33fe57078c468d7197d))
* Update rabbitmq-components.mk ([`a4a2ff48`](https://github.com/rabbitmq/rabbitmq-management/commit/a4a2ff48df0441f074a005bb84eca69f6ed44f0b))

## [`rabbitmq-management-visualiser`](https://github.com/rabbitmq/rabbitmq-management-visualiser)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`5b956c6`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/5b956c6f61c2b5d2913dfb9f49aecaa4df445ec6))
* Update rabbitmq-components.mk ([`df5a86c`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/df5a86cba845bca7e679f71136958c843bd75557))
* Update rabbitmq-components.mk ([`807b696`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/807b696edcf2506570a302d17f7b14ca2cfceeb4))
* Update rabbitmq-components.mk ([`91dd1e8`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/91dd1e80ac2b2c4ce1bee79385735c90f6d77007))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`0d605a6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0d605a6fe07e9d9c2a20b1be8e0f12cd2c31570e))
* Update rabbitmq-components.mk ([`d225694`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d225694ec46e009ca5b968a81adfa0a5f2da47ba))
* Update rabbitmq-components.mk ([`f0836d6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/f0836d6d90d5d8b7e09001cd408611a98ca2092a))
* Update rabbitmq-components.mk ([`42fe86a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/42fe86a0788ea2d881338efec4e48ff83525f4f5))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`d4c91b9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d4c91b94a73f213700429d9f7ed244ce97231dda))
* Update rabbitmq-components.mk ([`49f64eb`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/49f64eb9b1d21f1c51911b2eea67995c2a826acc))
* Update rabbitmq-components.mk ([`e1c05e8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/e1c05e8563bbf34834630145c88ef08fb15c1567))
* Update rabbitmq-components.mk ([`18bbdd1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/18bbdd10e86ecdea8d426d3715e1b5628a9edd26))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`d765291`](https://github.com/rabbitmq/rabbitmq-top/commit/d7652918240d7e98f4a401eaabedaa9a4016e80e))
* Update rabbitmq-components.mk ([`c3d1d67`](https://github.com/rabbitmq/rabbitmq-top/commit/c3d1d67f1dcbafc7fffc09eae968f3a80afc5a4a))
* Update rabbitmq-components.mk ([`9ef0d5c`](https://github.com/rabbitmq/rabbitmq-top/commit/9ef0d5c3c52f7308c0fc12cde45c143ac1f58b9d))
* Update rabbitmq-components.mk ([`4ab6b24`](https://github.com/rabbitmq/rabbitmq-top/commit/4ab6b2404daaf0d833955979d1d1459686cb81dc))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`ed3a640`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ed3a640e32a60cec98d4827ac581fc8e7968bd1b))
* Update rabbitmq-components.mk ([`632107b`](https://github.com/rabbitmq/rabbitmq-tracing/commit/632107b875dded0b6ef026a0da222b8454aabfdc))
* Update rabbitmq-components.mk ([`7b9a2a0`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7b9a2a00888056b49f532d2eaac43de206b83247))
* Update rabbitmq-components.mk ([`0f04973`](https://github.com/rabbitmq/rabbitmq-tracing/commit/0f0497369d03365ac56c7d349f386a00cb47f369))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`214ccfb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/214ccfbc2a5e9822950aed84fd172351063ae6f3))
* Update rabbitmq-components.mk ([`e832366`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e832366d07826f31748e7338f55894117fd01f30))
* Update rabbitmq-components.mk ([`4cb0850`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4cb0850f4ea3b8572f6cdd5ddb14e866582d5211))
* Update rabbitmq-components.mk ([`593b784`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/593b7845ac7050d82441f6fa69f54c7d038b15c7))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`71c2552`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/71c2552100dda5e3f65e7b43be2c689e72fac0af))
* Update rabbitmq-components.mk ([`f87be64`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/f87be64d1333c27cebebfa98ed0398c59fe8313b))
* Update rabbitmq-components.mk ([`9f962ba`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/9f962bad68b0ed071900e691a7bcc566ccb609bb))
* Update rabbitmq-components.mk ([`8e93ecf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8e93ecf9372dbc2b6427dfeadce1a1f8d74322d4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`be874c7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/be874c7d6867fae7b6ddb2ef737e62c0afe755c1))
* Update rabbitmq-components.mk ([`d6aa9c9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d6aa9c90182f89dda1d55c2a0400410dd102ddf1))
* Update rabbitmq-components.mk ([`244d3ff`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/244d3fffbda8f580c4c66a075e4df3e2c6eb116a))
* Update rabbitmq-components.mk ([`c77dde9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c77dde99fa747c05a1bfb422626f00b8195c08b5))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`773e64a`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/773e64a2cf73c463f8e2f9523228e40c125f3fe8))
* Update rabbitmq-components.mk ([`855f55f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/855f55f50658386835b5f1e6a081c282433cff27))
* Update rabbitmq-components.mk ([`4213aaf`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/4213aaf15ecfef7e9daccb905cd4abce688c290d))
* Update rabbitmq-components.mk ([`b7bef3b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b7bef3b573340cbf417cd8652df57a845f90850b))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `rabbitmq_v3_6_15`:

* Makefile: Move `--no-recursion` before `-T` ([`18b6e05`](https://github.com/rabbitmq/rabbitmq-server-release/commit/18b6e05b04a4345ac56d19e67d9d404fbfbdde1e))
* Update erlang.mk ([`3ac0772`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3ac0772e5213196111d79a8cd80b0d14e2168614))
* Update rabbitmq-components.mk ([`2975032`](https://github.com/rabbitmq/rabbitmq-server-release/commit/29750324935e41da5125093a7b961ca3cf58ff1c))
* Update rabbitmq-components.mk ([`603b66c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/603b66c17888385bc1a6690fa80b5bdd5f2a42c9))
* Update rabbitmq-components.mk ([`ce85e95`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ce85e95b51474d7cfa8ea1d294ea319adbc65354))

# Changes since RabbitMQ 3.6.15

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `rabbitmq_v3_6_15`:

* Introduce MAX_SUPPORTED_PRIORITY ([`92ea535`](https://github.com/rabbitmq/rabbitmq-common/commit/92ea5358033f6aa7eb6532c176f186d0c8fa630e))
* Add an xref ignore in hope to fix CI on R16B03 ([`5986003`](https://github.com/rabbitmq/rabbitmq-common/commit/5986003167b025ab388049e72c74a981206c8d9f))
* Fix Erlang 19.3 support ([`406f74f`](https://github.com/rabbitmq/rabbitmq-common/commit/406f74f89d0c71cffcafa02e3324351033cd4d72))
* Use ETS operations that are available in Erlang 19.3 ([`b779cb2`](https://github.com/rabbitmq/rabbitmq-common/commit/b779cb2b03b80992b0028d10a002336a6a1c2e35))
* Always run a full GC on rabbit_event ([`21c5820`](https://github.com/rabbitmq/rabbitmq-common/commit/21c58201b0fe3b24507dba69e7842b8ebed4d8f6))
* Build smaller match spec conditions rather than a single big one ([`3269a88`](https://github.com/rabbitmq/rabbitmq-common/commit/3269a88c44d40d082bd7c6f94177ca602b8021dc))
* Delete metrics for all deleted queues in 4 ETS operations ([`01f9ba6`](https://github.com/rabbitmq/rabbitmq-common/commit/01f9ba67c9d124700394cf3e2ad51aad922d2d75))
* rabbitmq-tools.mk: New targets to print Git repoository URLs ([`4f4d4cb`](https://github.com/rabbitmq/rabbitmq-common/commit/4f4d4cbca026b740c4b50064a9bcc7e40a79014d))
* Travis CI: Test against Erlang 20.3 instead of 20.1 ([`878b08c`](https://github.com/rabbitmq/rabbitmq-common/commit/878b08c8fc72375aa72208851a40bc93c794a475))
* Travis CI: Don't send notifications for successful builds ([`6f7937d`](https://github.com/rabbitmq/rabbitmq-common/commit/6f7937d8a5ddc4e20ff89ddde2ebf5986353b40e))
* rabbitmq-early-test.mk: Start common_test node with `-hidden` ([`326851b`](https://github.com/rabbitmq/rabbitmq-common/commit/326851b4f67259c025987479a8e65fe2d9294dba))
* rabbit_misc:is_process_alive(): Consider hidden nodes ([`dd32037`](https://github.com/rabbitmq/rabbitmq-common/commit/dd3203711b41a39a4a5f997db54091422e317eb3))
* Update erlang.mk ([`9ff69ce`](https://github.com/rabbitmq/rabbitmq-common/commit/9ff69ce68b20682f8c78a919199f75b09d2095a5))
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
* Revert "ssl_compat: Silence Dialyzer warning about ssl:connection_info/1" ([`bb75c3a`](https://github.com/rabbitmq/rabbitmq-common/commit/bb75c3aecbd0f9e4428a88d76969a58b6d63c411))
* rabbitmq-components.mk: Sort components alphabetically ([`f4abaa3`](https://github.com/rabbitmq/rabbitmq-common/commit/f4abaa39d934d007ebeba20139d5b6480b668ee4))
* mk/rabbitmq-components.mk: Add ra as a dependency ([`a2f0b95`](https://github.com/rabbitmq/rabbitmq-common/commit/a2f0b95daccf43c765363febcf8a83a923cde5b2))
* ssl_compat: Silence Dialyzer warning about ssl:connection_info/1 ([`c9f924c`](https://github.com/rabbitmq/rabbitmq-common/commit/c9f924c136facb755f0605cfdbb2f67407cf4933))
* rabbitmq-run.mk: Use plugins from `$(DEPS_DIR)` if `PLUGINS_FROM_DEPS_DIR` is defined ([`c703c78`](https://github.com/rabbitmq/rabbitmq-common/commit/c703c78dd233bf472f6d68fd816a96d7b1a9251a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `rabbitmq_v3_6_15`:

* Remove two files that were not meant to be committed in ee9a02429 ([`e27295aa3`](https://github.com/rabbitmq/rabbitmq-server/commit/e27295aa3b0ce3f121088472e9830517482daa8f))
* Use MAX_SUPPORTED_PRIORITY constant for argument validation ([`ea4d1a6ab`](https://github.com/rabbitmq/rabbitmq-server/commit/ea4d1a6ab49721353687610598feb7f9a1878382))
* Follow-up to 08168de6b0c3c4d7f6429f2c3d098e5080ff7b1a ([`e66c890a0`](https://github.com/rabbitmq/rabbitmq-server/commit/e66c890a0f51abe934e7a3b7b3f882bd63560544))
* Revert "Take policy-configured max-priority into account" ([`4772c62be`](https://github.com/rabbitmq/rabbitmq-server/commit/4772c62be6225e1e639c4b7f2acbcbdcd3f9bd3b))
* Use the constant across the board ([`b87e08ec6`](https://github.com/rabbitmq/rabbitmq-server/commit/b87e08ec6d7f4b8e313a907abfcdcc6d6f3b3bf0))
* Take policy-configured max-priority into account ([`a9edb20ea`](https://github.com/rabbitmq/rabbitmq-server/commit/a9edb20ea6d7dce1fa2ae81e7c99896defb32d44))
* Reject max-priority arguments >= 256 ([`c86688cee`](https://github.com/rabbitmq/rabbitmq-server/commit/c86688cee5ee81884f4ad21b4f30d7ace960d08e))
* Make policy validation aware of the max-priority argument ([`573fc8dc9`](https://github.com/rabbitmq/rabbitmq-server/commit/573fc8dc9118514714d9818bc62c1ed141eb44ab))
* Use 2047 ([`65d715e51`](https://github.com/rabbitmq/rabbitmq-server/commit/65d715e51bab9efeec0c76d43ca9f991a289226a))
* Change channel_max default to 2048 ([`8fad8dd18`](https://github.com/rabbitmq/rabbitmq-server/commit/8fad8dd181f7926a8273e31d8c03d8d1f8b7f2b6))
* Adapt to 3.6.x API: it has no concept of an acting user ([`ea75f316d`](https://github.com/rabbitmq/rabbitmq-server/commit/ea75f316dfbba1890ed08fbdeddeda88e484d9ab))
* Run binding deletions in a Mnesia transaction ([`fc2ee63f2`](https://github.com/rabbitmq/rabbitmq-server/commit/fc2ee63f20ea5f5f378a9de5977d53e6cededd2f))
* Delete metrics for all deleted queues in a single operation ([`cb9f1f8c8`](https://github.com/rabbitmq/rabbitmq-server/commit/cb9f1f8c8f3691695a0f55a4437f9bac82b140d0))
* Group queue deletions on_node_down into 10 operations per transaction ([`622c6051f`](https://github.com/rabbitmq/rabbitmq-server/commit/622c6051f34429dfb50935b04d8a3d5b30ae0c17))
* Add back INTERNAL_USER info to on_node_down function ([`84a034cd1`](https://github.com/rabbitmq/rabbitmq-server/commit/84a034cd147deaeb030f17e89fada6cbd07f9b7d))
* Split single Mnesia transaction that runs on_node_down ([`7917e5809`](https://github.com/rabbitmq/rabbitmq-server/commit/7917e58097f8690b872c5c42479c5f38889f7b74))
* Wait at most 5 secs for a node to reply to rabbit_node_monitor:partitions/0 ([`b0b892f58`](https://github.com/rabbitmq/rabbitmq-server/commit/b0b892f5886f4151aa79ea7929bf9db9b2986d97))
* Do not read exchange & queue before deleting, simply delete ([`18d50fc8f`](https://github.com/rabbitmq/rabbitmq-server/commit/18d50fc8f9a3e8209035df418cd41e314c5b08f4))
* Delete bindings from mnesia without full table scan ([`0d740faf0`](https://github.com/rabbitmq/rabbitmq-server/commit/0d740faf0c3d961683e955f91e236ee5db3aa278))
* Unused variable. ([`9ced45472`](https://github.com/rabbitmq/rabbitmq-server/commit/9ced454725339fa7adcee70ae93b09675c3e1612))
* Do not try to stop all slaves from slave process. Stop it and let another be promoted ([`5ba742925`](https://github.com/rabbitmq/rabbitmq-server/commit/5ba7429252f4dca93095402c208326374f4cf536))
* Revert "Revert "Introduce a new policy: ha-promote-on-failure (always by default)"" ([`0124136c0`](https://github.com/rabbitmq/rabbitmq-server/commit/0124136c0ad6559631ba8cb7739a89753817eddf))
* Revert "Introduce a new policy: ha-promote-on-failure (always by default)" ([`19ac14598`](https://github.com/rabbitmq/rabbitmq-server/commit/19ac1459869d025324915d71fc94d8eae92f1d8a))
* Variable name ([`79b9f6d09`](https://github.com/rabbitmq/rabbitmq-server/commit/79b9f6d0949c0c568945e409fec65788328850b4))
* Do not mention gm_deaths in error message. ([`a0424beef`](https://github.com/rabbitmq/rabbitmq-server/commit/a0424beef702106d58a122ba4a0b56175be80004))
* Test that ha-promote-on-failure takes precedence over ha-promote-on-shutdown ([`79497fc3b`](https://github.com/rabbitmq/rabbitmq-server/commit/79497fc3b3ca741e5ffd5a592bc3b4ff8a8d94c9))
* Test for ha-promote-on-failure policy key ([`46cecf31d`](https://github.com/rabbitmq/rabbitmq-server/commit/46cecf31d01e2a7d7effadb598aab3944a14a31d))
* Introduce a new policy: ha-promote-on-failure (always by default) ([`1183a3ae1`](https://github.com/rabbitmq/rabbitmq-server/commit/1183a3ae151ad0a631ebf860e6c632b1de562c3f))
* Add special case in handle_other for normal TCP port exit ([`4cae02d29`](https://github.com/rabbitmq/rabbitmq-server/commit/4cae02d29147898cd93f063e3dd3a4e4251f0474))
* Fixes after cherry-picking delete-dead-queue ([`09e25a971`](https://github.com/rabbitmq/rabbitmq-server/commit/09e25a97120a242f0cf85ab3ea040d38bfd1b125))
* Wording, compile from scratch ([`4a49b177f`](https://github.com/rabbitmq/rabbitmq-server/commit/4a49b177f5bffd1002d8069fcf7367be9b5e6c29))
* Make error message when refusing to delete non-empty message less radical. ([`478259aff`](https://github.com/rabbitmq/rabbitmq-server/commit/478259aff4bd8973b86bf4d85044396cef7e486d))
* Force-delete queues, which have no live master or slave processes. ([`6dbfcf506`](https://github.com/rabbitmq/rabbitmq-server/commit/6dbfcf5069d78591215d3e20883e4397e8a299e0))
* In 3.6.x functions don't take the acting user argument ([`1e89e3d8c`](https://github.com/rabbitmq/rabbitmq-server/commit/1e89e3d8c7cd3b284f8cec44091e4569786f8fb9))
* Wording ([`7fde17c10`](https://github.com/rabbitmq/rabbitmq-server/commit/7fde17c10d9456b248e11d567e30644d3ea9bca2))
* Test that min-masters counts bound queues but not bindings ([`38f4f12b2`](https://github.com/rabbitmq/rabbitmq-server/commit/38f4f12b220d51e7719c84a60e730be2c9fab6cc))
* Make min-masters locator count uniqueue queue names instead of bindings. ([`99f3fac80`](https://github.com/rabbitmq/rabbitmq-server/commit/99f3fac8005b83efa52d850fd32ef8afe125df15))
* Update erlang.mk ([`a6e91e8eb`](https://github.com/rabbitmq/rabbitmq-server/commit/a6e91e8eb3a0b6203cfaad33a03444d889bf541b))
* RABBITMQ_BASE is Windows only ([`e85f8188c`](https://github.com/rabbitmq/rabbitmq-server/commit/e85f8188c3022c3b294b8da5b9a38b0c89db9735))
* Update rabbitmq-components.mk ([`3f2809a23`](https://github.com/rabbitmq/rabbitmq-server/commit/3f2809a2366c745713c2e82f0bc4107f803ac8df))
* README updates ([`62ff453b0`](https://github.com/rabbitmq/rabbitmq-server/commit/62ff453b05317c0f8834976d44f8b95593c39bdf))
* Update rabbitmq-components.mk ([`cd09a1046`](https://github.com/rabbitmq/rabbitmq-server/commit/cd09a10464ee0dfcafdf45932fb3ed1cbc6c03c0))
* Update rabbitmq-components.mk ([`b897e758d`](https://github.com/rabbitmq/rabbitmq-server/commit/b897e758d2e7e05bbd180f687194b400130e4cd7))
* Add a README for ./docs ([`d748e6eed`](https://github.com/rabbitmq/rabbitmq-server/commit/d748e6eed4cf885050a0e828524197b66bdbac68))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`541c666`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/541c666f77d3114a62a4b69b5fc2385422940d68))
* Update rabbitmq-components.mk ([`4103340`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/410334038d014f915f58fb59c1bdffeba9fd2793))
* Update rabbitmq-components.mk ([`51548aa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/51548aabd8718ae01ba14692c31c225a9d0ccb47))
* Update rabbitmq-components.mk ([`df36ce2`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/df36ce27b49fe925eb64b79b06b10197a3d00b1d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `rabbitmq_v3_6_15`:

* Log this as a warning ([`5bb4894`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5bb489456d945ec47f73f09c1446006641e3ec51))
* Extract a constant ([`2664993`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2664993dcb51c574bc8a9c1eae0fbbfd2824d643))
* Handle gen_tcp errors here, too ([`6e06923`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6e069233888edebb6ed26cd9ecf67ea58dcfd9d0))
* Retry LDAP operations on eldap reported connection errors ([`b87412f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b87412f766d1bc201bf8a59e8abd495299c722e8))
* Timeouts are in milliseconds ([`e035247`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/e035247e3f42e9298b921492dff9847e46050add))
* Recreate LDAP connection and retry on all TCP socket errors ([`3cd96b4`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3cd96b4a482f59acc2e75a811f463e9619aa5d31))
* Explain how to override LDAP server port for running tests locally ([`fb25aa5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fb25aa5fcd24ed52964d5b11742c1c475b653dde))
* Hide LDAP error from clients ([`df43a55`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/df43a55fb7769106f9bfb1eb9391656da1efefa5))
* Correct target directory path in Vagrantfile ([`c476e2f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c476e2f7d61958cb0d22cb5beb16dd747a0ec6ea))
* A more sensible TESTING.md ([`684703f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/684703f080777d261d1129248e00838e56e6465f))
* README-tests.md => TESTING.md ([`83116bb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/83116bb782bfeb76b3c6360857c721ea360d6b0c))
* Update erlang.mk ([`a3aa096`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a3aa096ffc46ea2daa224cfb359e21445d09552c))
* Update rabbitmq-components.mk ([`50ae435`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/50ae435a79dd672e5fdd9ce5929517fb36eb82ca))
* Update rabbitmq-components.mk ([`5bc22cb`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5bc22cb8aa8d7499096de9cc1e7e55ed309c0ba9))
* Update rabbitmq-components.mk ([`3cf9621`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3cf9621ff5e2759b9fb19060ed0b2bfa43c1da71))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a6f182a`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a6f182a3f928343f30cb6bca828888fab5e7e2df))
* Update rabbitmq-components.mk ([`2827d7d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/2827d7dc30620e97ea5dd2ef1e591401d7e34d58))
* Update rabbitmq-components.mk ([`27d113c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/27d113ca22b71f2e30c3f6fc415ce56a971df44c))
* Update rabbitmq-components.mk ([`9855fef`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/9855fef96642448206fcb7be3edec69fcfdd7270))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`91e1a15`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/91e1a1552e554ec9574622252002e86e82f3e1c5))
* Update rabbitmq-components.mk ([`fafc432`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fafc43246de0981fd83bd912740be458f729e293))
* Update rabbitmq-components.mk ([`f22dc8a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f22dc8a6d4ca7055f264401f1e771f20a568049f))
* Update rabbitmq-components.mk ([`9279ddc`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9279ddc3de431d6b4fa80b16dc17f9e7afbf1feb))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`882f7d5`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/882f7d51ff7e3d0539490dd5ec5824daf7fd140f))
* Update rabbitmq-components.mk ([`77a1626`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/77a1626b4f553685f0b6b8547db8eb957f7b3c0a))
* Update rabbitmq-components.mk ([`db21036`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/db21036d360bcca04f9e4b11515379daaa4826b2))
* Update rabbitmq-components.mk ([`40ba4bf`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/40ba4bff0b4dad4e53a63687d696f6f8f722264d))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`3523aa1`](https://github.com/rabbitmq/rabbitmq-federation/commit/3523aa1943330b667d0a5a461776618e28737fcf))
* Update rabbitmq-components.mk ([`69c0223`](https://github.com/rabbitmq/rabbitmq-federation/commit/69c0223f67e929f24cff1ce346a653dffcd0b032))
* Update rabbitmq-components.mk ([`1cdd841`](https://github.com/rabbitmq/rabbitmq-federation/commit/1cdd841957164c55924a5aad06c8e0b1fdfb8f9a))
* Update rabbitmq-components.mk ([`05b2bb6`](https://github.com/rabbitmq/rabbitmq-federation/commit/05b2bb6d6223fe3f30c4f55347d77c71bad485cf))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a93bf15`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a93bf156a755671ec5f32d0a7afe88bd382aa6ac))
* Update rabbitmq-components.mk ([`a013444`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a013444b5b7adca763662dd71bd5e6676b773138))
* Update rabbitmq-components.mk ([`c790d73`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c790d73cf079a79fbe778cc3987eb559e4ed4a79))
* Update rabbitmq-components.mk ([`6b1774d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/6b1774d7d6d02c2a44c1785028c86dd0141144f2))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `rabbitmq_v3_6_15`:

* Makefile: Do not hard-code the supposed name of GNU Make's executable ([`22cf606`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/22cf6066ed7b114f5f1b39d2fca96d48db3b858b))
* Update erlang.mk ([`72ba82d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/72ba82d26e5a361af8fda5e3c87c134c26221f89))
* Update rabbitmq-components.mk ([`d00ee7d`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d00ee7dff3ab0bb254d7e67da05033fb50281b2b))
* Update rabbitmq-components.mk ([`c7722dc`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c7722dcc94b8591d1b4a8d154d00894ff2de809e))
* Update rabbitmq-components.mk ([`84100f9`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/84100f952f8a6a4fc582704df688899c95baa1ac))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`2fff88d`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/2fff88da3456e4caf85c7b41fd3c79c3203ef299))
* Update rabbitmq-components.mk ([`ff62fa5`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/ff62fa56343dfe73a2c9e9a01a35438b04aa7d2f))
* Update rabbitmq-components.mk ([`df42fb3`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/df42fb34acd01c8056e3660c79ea4c7302f33a3d))
* Update rabbitmq-components.mk ([`080c0d2`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/080c0d2b172c6021d837feb5026711c3e457a953))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`1a85fac`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/1a85fac2822fcc6c34ffa9527e03cb07d9e77a53))
* Update rabbitmq-components.mk ([`f1f9976`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/f1f99762298605dcec10c0f758c2c6e585b258f3))
* Update rabbitmq-components.mk ([`4e47a20`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/4e47a2010b975b7a3938e348272bbc9a656aef0a))
* Update rabbitmq-components.mk ([`dada835`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/dada83519fd878e94052de0df1b6b8e48cb6597c))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`fc522bf`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fc522bf8d5ff01a8aab776f86a67f1ca76a81c37))
* Update rabbitmq-components.mk ([`adfdbc8`](https://github.com/rabbitmq/rabbitmq-sharding/commit/adfdbc8eaa09bfed868662e5cff8c0e8eb7f3343))
* Update rabbitmq-components.mk ([`59f85b9`](https://github.com/rabbitmq/rabbitmq-sharding/commit/59f85b98dbb366878496a165406687ee587113c1))
* Update rabbitmq-components.mk ([`26ac799`](https://github.com/rabbitmq/rabbitmq-sharding/commit/26ac799e491f9b414dc73f5caf7c94349c7abcc2))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `rabbitmq_v3_6_15`:

* Human readable messages for ehostunreach, nsdomain, econnreset ([`6b11b66`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6b11b66803a7a016df64ea3c86939d20b2f65310))
* Update erlang.mk ([`4cb0df7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/4cb0df759f12e07a16f0ca80728a975501574d36))
* Update rabbitmq-components.mk ([`c348b1b`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c348b1b435db63810825d20cdc1c1aedcb7374bc))
* Update rabbitmq-components.mk ([`7ef3485`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7ef3485c571614a55cadb78c15a0d3c550685ed7))
* Update rabbitmq-components.mk ([`655ccf5`](https://github.com/rabbitmq/rabbitmq-shovel/commit/655ccf5d565e58e2f7f9403e0de8a11f89b71cc4))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`5fd69a4`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5fd69a4bfe743a3cdf6322fd216cd1a085cd79b5))
* Update rabbitmq-components.mk ([`450c4af`](https://github.com/rabbitmq/rabbitmq-stomp/commit/450c4afba320a736692c99bdcc12780e13a7664f))
* Update rabbitmq-components.mk ([`77eb736`](https://github.com/rabbitmq/rabbitmq-stomp/commit/77eb736060f74d7ed5eeb1071c879970c42d1205))
* Update rabbitmq-components.mk ([`7ecf00b`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7ecf00bcaac4722e0fae9c315e9c8ca7ed3d25da))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`a64dea5`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a64dea566a9b2d1b9889351e08782150e0d3ff19))
* Update rabbitmq-components.mk ([`e50f59c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/e50f59c8d28c10cd30071ccd0e4eb85336b44a3a))
* Update rabbitmq-components.mk ([`53bbfcc`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/53bbfcc1c6dca425a51b8a74383428236b1799e6))
* Update rabbitmq-components.mk ([`863aa60`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/863aa60e3c905758d95476ba53fcf32e94b5b559))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`82163be`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/82163be922c17f6062ba916b15a89cb3f7ddcaca))
* Update rabbitmq-components.mk ([`d7fe50e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d7fe50e98fd9334bb5496ac4941e53a1c5eb6982))
* Update rabbitmq-components.mk ([`54d990e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/54d990e87f2bd89098da5ff5f8b25ae0bab59307))
* Update rabbitmq-components.mk ([`9c512fd`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/9c512fd826352d52c0bc13282f58ecc5a017691f))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`6952338`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/69523385e25fababae2ab025a9985127168bcf12))
* Update rabbitmq-components.mk ([`a9373c2`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a9373c2ca5ba238841739095b67192aa5c81f5d5))
* Update rabbitmq-components.mk ([`286ef3c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/286ef3cf229ca1ee4b273700dc1e17240551cc51))
* Update rabbitmq-components.mk ([`24d1ce3`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/24d1ce3015087f2396a79fb2e36129c46f59e1f0))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `rabbitmq_v3_6_15`:

* Ensure stats documentation uses correct field names ([`ab83019b`](https://github.com/rabbitmq/rabbitmq-management/commit/ab83019b702b27185615730492de736a0882fbb5))
* Use assertEqual in rabbitmqadmin tests ([`f06ba945`](https://github.com/rabbitmq/rabbitmq-management/commit/f06ba94544acb577085581bad4ffbc431673816c))
* A more explicit version of #569 by @pjmyburg ([`09ab7522`](https://github.com/rabbitmq/rabbitmq-management/commit/09ab7522846464f15237d5e801258d93f40b9d46))
* only call maybe_utf8 if val is not None ([`77e364b6`](https://github.com/rabbitmq/rabbitmq-management/commit/77e364b601c2cdc2d7cb9ff0ee39c03fee830341))
* Use hex instead of colour name in abbr warnings ([`645caa50`](https://github.com/rabbitmq/rabbitmq-management/commit/645caa504345349b1734e51bc2ce6ca4aedb8b78))
* Using quote() instead of quote_plus() ([`4bfbba9c`](https://github.com/rabbitmq/rabbitmq-management/commit/4bfbba9c518e596cd271d7ed477df0150e38f0df))
* Replaced '+' encoded space with "%20" ([`8ba94ea7`](https://github.com/rabbitmq/rabbitmq-management/commit/8ba94ea78894811444207a86b44698aee94cb716))
* Fixed quote() breaking 'list' subcommand ([`323e9d05`](https://github.com/rabbitmq/rabbitmq-management/commit/323e9d050f577e9e6a2f99c8641108925e054e83))
* Replaced quote_plus() with quote() ([`9cf57a3d`](https://github.com/rabbitmq/rabbitmq-management/commit/9cf57a3dbb4f51270364412aa3d57d0e5a15573e))
* Fix to replace encoded space as '%20' instead of '+' ([`b18488f5`](https://github.com/rabbitmq/rabbitmq-management/commit/b18488f59bdcf9298cb9f7661cb8a8ee0fc7274e))
* Add helpers for ha-promote-on-failure policy ([`fa245466`](https://github.com/rabbitmq/rabbitmq-management/commit/fa2454667fe034d51a79747a9c52600b789da4b9))
* Increase stats waiting time in tests. ([`8e1ee505`](https://github.com/rabbitmq/rabbitmq-management/commit/8e1ee505c6c05793997c3ab512afad3104cd50cc))
* Support both python2 and python2.7 in this test ([`0aea13f5`](https://github.com/rabbitmq/rabbitmq-management/commit/0aea13f5aab831bb9ffaf449775fab145dcf8015))
* Add ha-promote-on-shutdown to policy definition fields ([`03745838`](https://github.com/rabbitmq/rabbitmq-management/commit/037458384cacf73599a8d7ca2f26c0ab973ee1bf))
* Update erlang.mk ([`a5c3306b`](https://github.com/rabbitmq/rabbitmq-management/commit/a5c3306bf943ef51a4d2c6a72576dd5fb050bce2))
* Manually backport #541 ([`2f463d3d`](https://github.com/rabbitmq/rabbitmq-management/commit/2f463d3d8410deaddf3e65651fa166a184f832a4))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`d186ed76`](https://github.com/rabbitmq/rabbitmq-management/commit/d186ed76504581203c63fe10e13c1238e0d5b7e7))
* Update rabbitmq-components.mk ([`afca84b0`](https://github.com/rabbitmq/rabbitmq-management/commit/afca84b09cfed5a3cbd85bbff20ea1617de2e051))
* Update rabbitmq-components.mk ([`a671899f`](https://github.com/rabbitmq/rabbitmq-management/commit/a671899fb1ab9dc1a68ea33fe57078c468d7197d))
* Update rabbitmq-components.mk ([`a4a2ff48`](https://github.com/rabbitmq/rabbitmq-management/commit/a4a2ff48df0441f074a005bb84eca69f6ed44f0b))

## [`rabbitmq-management-visualiser`](https://github.com/rabbitmq/rabbitmq-management-visualiser)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`5b956c6`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/5b956c6f61c2b5d2913dfb9f49aecaa4df445ec6))
* Update rabbitmq-components.mk ([`df5a86c`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/df5a86cba845bca7e679f71136958c843bd75557))
* Update rabbitmq-components.mk ([`807b696`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/807b696edcf2506570a302d17f7b14ca2cfceeb4))
* Update rabbitmq-components.mk ([`91dd1e8`](https://github.com/rabbitmq/rabbitmq-management-visualiser/commit/91dd1e80ac2b2c4ce1bee79385735c90f6d77007))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`0d605a6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/0d605a6fe07e9d9c2a20b1be8e0f12cd2c31570e))
* Update rabbitmq-components.mk ([`d225694`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d225694ec46e009ca5b968a81adfa0a5f2da47ba))
* Update rabbitmq-components.mk ([`f0836d6`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/f0836d6d90d5d8b7e09001cd408611a98ca2092a))
* Update rabbitmq-components.mk ([`42fe86a`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/42fe86a0788ea2d881338efec4e48ff83525f4f5))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`d4c91b9`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d4c91b94a73f213700429d9f7ed244ce97231dda))
* Update rabbitmq-components.mk ([`49f64eb`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/49f64eb9b1d21f1c51911b2eea67995c2a826acc))
* Update rabbitmq-components.mk ([`e1c05e8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/e1c05e8563bbf34834630145c88ef08fb15c1567))
* Update rabbitmq-components.mk ([`18bbdd1`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/18bbdd10e86ecdea8d426d3715e1b5628a9edd26))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`d765291`](https://github.com/rabbitmq/rabbitmq-top/commit/d7652918240d7e98f4a401eaabedaa9a4016e80e))
* Update rabbitmq-components.mk ([`c3d1d67`](https://github.com/rabbitmq/rabbitmq-top/commit/c3d1d67f1dcbafc7fffc09eae968f3a80afc5a4a))
* Update rabbitmq-components.mk ([`9ef0d5c`](https://github.com/rabbitmq/rabbitmq-top/commit/9ef0d5c3c52f7308c0fc12cde45c143ac1f58b9d))
* Update rabbitmq-components.mk ([`4ab6b24`](https://github.com/rabbitmq/rabbitmq-top/commit/4ab6b2404daaf0d833955979d1d1459686cb81dc))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`ed3a640`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ed3a640e32a60cec98d4827ac581fc8e7968bd1b))
* Update rabbitmq-components.mk ([`632107b`](https://github.com/rabbitmq/rabbitmq-tracing/commit/632107b875dded0b6ef026a0da222b8454aabfdc))
* Update rabbitmq-components.mk ([`7b9a2a0`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7b9a2a00888056b49f532d2eaac43de206b83247))
* Update rabbitmq-components.mk ([`0f04973`](https://github.com/rabbitmq/rabbitmq-tracing/commit/0f0497369d03365ac56c7d349f386a00cb47f369))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`214ccfb`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/214ccfbc2a5e9822950aed84fd172351063ae6f3))
* Update rabbitmq-components.mk ([`e832366`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/e832366d07826f31748e7338f55894117fd01f30))
* Update rabbitmq-components.mk ([`4cb0850`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4cb0850f4ea3b8572f6cdd5ddb14e866582d5211))
* Update rabbitmq-components.mk ([`593b784`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/593b7845ac7050d82441f6fa69f54c7d038b15c7))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`71c2552`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/71c2552100dda5e3f65e7b43be2c689e72fac0af))
* Update rabbitmq-components.mk ([`f87be64`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/f87be64d1333c27cebebfa98ed0398c59fe8313b))
* Update rabbitmq-components.mk ([`9f962ba`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/9f962bad68b0ed071900e691a7bcc566ccb609bb))
* Update rabbitmq-components.mk ([`8e93ecf`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/8e93ecf9372dbc2b6427dfeadce1a1f8d74322d4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`be874c7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/be874c7d6867fae7b6ddb2ef737e62c0afe755c1))
* Update rabbitmq-components.mk ([`d6aa9c9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d6aa9c90182f89dda1d55c2a0400410dd102ddf1))
* Update rabbitmq-components.mk ([`244d3ff`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/244d3fffbda8f580c4c66a075e4df3e2c6eb116a))
* Update rabbitmq-components.mk ([`c77dde9`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c77dde99fa747c05a1bfb422626f00b8195c08b5))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `rabbitmq_v3_6_15`:

* Update erlang.mk ([`773e64a`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/773e64a2cf73c463f8e2f9523228e40c125f3fe8))
* Update rabbitmq-components.mk ([`855f55f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/855f55f50658386835b5f1e6a081c282433cff27))
* Update rabbitmq-components.mk ([`4213aaf`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/4213aaf15ecfef7e9daccb905cd4abce688c290d))
* Update rabbitmq-components.mk ([`b7bef3b`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b7bef3b573340cbf417cd8652df57a845f90850b))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `rabbitmq_v3_6_15`:

* Makefile: Move `--no-recursion` before `-T` ([`18b6e05`](https://github.com/rabbitmq/rabbitmq-server-release/commit/18b6e05b04a4345ac56d19e67d9d404fbfbdde1e))
* Update erlang.mk ([`3ac0772`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3ac0772e5213196111d79a8cd80b0d14e2168614))
* Update rabbitmq-components.mk ([`2975032`](https://github.com/rabbitmq/rabbitmq-server-release/commit/29750324935e41da5125093a7b961ca3cf58ff1c))
* Update rabbitmq-components.mk ([`603b66c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/603b66c17888385bc1a6690fa80b5bdd5f2a42c9))
* Update rabbitmq-components.mk ([`ce85e95`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ce85e95b51474d7cfa8ea1d294ea319adbc65354))
