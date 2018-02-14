# Changes since RabbitMQ 3.7.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.3`:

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

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.3`:

* rabbit_router:match_bindings/2 optimize (uses ets:select directly); improves rabbit_exchange_type_headers, should improves rabbitmq_jms_topic_exchange too ([`2254c8fa3`](https://github.com/rabbitmq/rabbitmq-server/commit/2254c8fa377fb891d7c3c6e2e2e44152eab9fdcf))
* Fix batch file issues with env variables ([`a7bf9cb0a`](https://github.com/rabbitmq/rabbitmq-server/commit/a7bf9cb0abfc55f2190c5f04d3a73625b025dc8b))
* RABBITMQ_BASE is Windows only ([`633881838`](https://github.com/rabbitmq/rabbitmq-server/commit/633881838302e9b2d6f50287a613b8d9abd3d780))
* Example file does not match the correct syntax ([`1a743bd0a`](https://github.com/rabbitmq/rabbitmq-server/commit/1a743bd0a7ccc4b9ded1624d7a1b10eb1928dce0))
* Add delegate_count to Cuttlefish schema ([`b10c633d6`](https://github.com/rabbitmq/rabbitmq-server/commit/b10c633d63872f5fb51508252a5bfab0383df847))
* rabbitmq.conf.example: add more tcp_listen_options examples ([`46cf04ba7`](https://github.com/rabbitmq/rabbitmq-server/commit/46cf04ba7ee1c4b3f9cdcbebb889de557c248882))
* Find systemd unit via ps ([`0715e8f45`](https://github.com/rabbitmq/rabbitmq-server/commit/0715e8f45e7e58b5f02b9d9cddd852d29861de14))
* Set defaults ([`3f093e20e`](https://github.com/rabbitmq/rabbitmq-server/commit/3f093e20e133aadf342a431ffb17fc7f299b22f1))
* Add DIST_PORT settings to Windows batch files ([`8b203b3a8`](https://github.com/rabbitmq/rabbitmq-server/commit/8b203b3a8f252bf92edb428b67e63563b5d7410b))
* Update rabbitmq-components.mk ([`7de6eabb0`](https://github.com/rabbitmq/rabbitmq-server/commit/7de6eabb0664adaa571de782fe0abe8479bf3052))
* Set distribution port range for run_escript ([`1e88e56e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1e88e56e07e8d42608e7006c8487a8624ba19999))
* README updates ([`3d9c66079`](https://github.com/rabbitmq/rabbitmq-server/commit/3d9c660798499d80dc46603502bf160f69521f72))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`d3dc1b0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/d3dc1b01672cd3bd31af7dcb4d50c71d8b622b27))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`a0c9122`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a0c91229ff3bf2e8c8b77ed14ca3bbf8f80c5dfb))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`043a9f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/043a9f3e8d28f5795ee5e2fb86892c38dc9b3c51))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`dc08058`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/dc0805814616ebb220b68c6d5c75fbf57be3d0a7))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b2f09c3`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b2f09c3f2b0dfbea5d0d55cc0951e4ae506f2e1c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`293b79c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/293b79c37283f8ea2484b6bb6664621de305e236))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`19fa588`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/19fa58819b3491e34250e18731f3f1ec8a58fe1c))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f91bb25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f91bb255df73025c9576647c590bafc636e4a15b))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`9bd40a3`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9bd40a37d4a1e8f6f2dc6e0cd643d40193b3085a))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.3`:

* Coerce upstream definition to a proplist ([`8b0c5db`](https://github.com/rabbitmq/rabbitmq-federation/commit/8b0c5dbbd99df79045e766033f47dd74a98707a2))
* Coerce upstream set definition to proplists ([`718710b`](https://github.com/rabbitmq/rabbitmq-federation/commit/718710b79ccf3d89c86a280958bd6de5a4c66f9c))
* Update rabbitmq-components.mk ([`3d02328`](https://github.com/rabbitmq/rabbitmq-federation/commit/3d02328881e153dafbe0b3a045f57b83d6f22edd))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`bea6f4d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/bea6f4dec3b6b367eebc96e085454eac8e07e891))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`5fd8e08`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5fd8e0873bb279777df64f83c45e380c9a8ecff5))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`c4d8179`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c4d8179f6cf906d89976b2b0294fe5988bd5cc31))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`9849675`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/98496759abeb25702e1fb91ee419c2e982585621))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`2c006d1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/2c006d13e8cf9131ae6990a28d7d904d65e7a9ed))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f3a09fd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f3a09fd15255d75ed6080ad93e590d5c68f0dc44))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`c528cf2`](https://github.com/rabbitmq/rabbitmq-stomp/commit/c528cf2f2374028f6dec4a9ea7fb4cedb3e7666a))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`344a349`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/344a34960415629dfcdb98a84e86fbe6f6a9b9e9))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`160cd9d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/160cd9d4e855a5f7de2b987ef54f02e9a5af910d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`93c460c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/93c460cbed41aa74e585a62f3bd49d709d5172df))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.3`:

* Ensure definition value is passed as proplist, not map ([`1e53e72b`](https://github.com/rabbitmq/rabbitmq-management/commit/1e53e72bdee3435f0fa4e50bca2206ea6660c9c2))
* Manually backport #541 ([`ab9b7e30`](https://github.com/rabbitmq/rabbitmq-management/commit/ab9b7e30908b39bff13d673c3eb2e16571c583f1))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`18b6ead5`](https://github.com/rabbitmq/rabbitmq-management/commit/18b6ead540a75b881c4baa27b9f38676922e512c))
* Add management.path_prefix to Cuttlefish schema ([`ab461235`](https://github.com/rabbitmq/rabbitmq-management/commit/ab4612354e62ba32ef853052a0769e9f193cbbd7))
* Update rabbitmq-components.mk ([`76e46732`](https://github.com/rabbitmq/rabbitmq-management/commit/76e467322558c72fab8206d00ab056bf31177c1f))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b84336b`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b84336ba06014c2db9b993d290bf66889f5147db))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`ae9232c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/ae9232c1787c8625e8e77b750841d8f02ed4775f))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`d617e3f`](https://github.com/rabbitmq/rabbitmq-top/commit/d617e3f1b58ee8c6b97c0c873ea3db642c891af2))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b4fb4f9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b4fb4f96b1a7dfc765c33a037c2807b1452b36ca))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`2c3913b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/2c3913ba7954af1732c38d352e21e1df5d10961c))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`41089e9`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/41089e9a2bac6a5aa3ab0371a9bdcde111abdd34))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`879fe4b`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/879fe4b0513d4e732877807cbf46d4177a061f23))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`24aad35`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/24aad356fc7d363328a4e5776ebe5214a9e8336b))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`ddfee2b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ddfee2b44fd7217274194e3d0e2a564ca6e48f6c))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`7ac7fb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7ac7fb33affe3250b4aaa9be6b80103e1b1f6dda))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`896b0d2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/896b0d25bd5fcf2d442ed7c6c3b08fd59656493a))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.3`:

* Add more Cuttlefish schema tests ([`49d1352`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/49d135204bbf6c539efb1085184ceb836f04f1d7))
* fix broken schema mappings ([`f9c8cae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f9c8cae5083ef424e3bf90fe6a7b8239443cd183))
* Update rabbitmq-components.mk ([`8944789`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/89447896863a5b659dcdda7ab7d3cd319475296c))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f3a058a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/f3a058a5cfd4be104ff8ce09004dc628d4f42a5c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`4980681`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/498068127559f46d408f2a6b85b6e2e22f260861))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`a9804e9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9804e99871281d665a9c2de4fbc34af59708485))

# Changes since RabbitMQ 3.7.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.3`:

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

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.3`:

* rabbit_router:match_bindings/2 optimize (uses ets:select directly); improves rabbit_exchange_type_headers, should improves rabbitmq_jms_topic_exchange too ([`2254c8fa3`](https://github.com/rabbitmq/rabbitmq-server/commit/2254c8fa377fb891d7c3c6e2e2e44152eab9fdcf))
* Fix batch file issues with env variables ([`a7bf9cb0a`](https://github.com/rabbitmq/rabbitmq-server/commit/a7bf9cb0abfc55f2190c5f04d3a73625b025dc8b))
* RABBITMQ_BASE is Windows only ([`633881838`](https://github.com/rabbitmq/rabbitmq-server/commit/633881838302e9b2d6f50287a613b8d9abd3d780))
* Example file does not match the correct syntax ([`1a743bd0a`](https://github.com/rabbitmq/rabbitmq-server/commit/1a743bd0a7ccc4b9ded1624d7a1b10eb1928dce0))
* Add delegate_count to Cuttlefish schema ([`b10c633d6`](https://github.com/rabbitmq/rabbitmq-server/commit/b10c633d63872f5fb51508252a5bfab0383df847))
* rabbitmq.conf.example: add more tcp_listen_options examples ([`46cf04ba7`](https://github.com/rabbitmq/rabbitmq-server/commit/46cf04ba7ee1c4b3f9cdcbebb889de557c248882))
* Find systemd unit via ps ([`0715e8f45`](https://github.com/rabbitmq/rabbitmq-server/commit/0715e8f45e7e58b5f02b9d9cddd852d29861de14))
* Set defaults ([`3f093e20e`](https://github.com/rabbitmq/rabbitmq-server/commit/3f093e20e133aadf342a431ffb17fc7f299b22f1))
* Add DIST_PORT settings to Windows batch files ([`8b203b3a8`](https://github.com/rabbitmq/rabbitmq-server/commit/8b203b3a8f252bf92edb428b67e63563b5d7410b))
* Update rabbitmq-components.mk ([`7de6eabb0`](https://github.com/rabbitmq/rabbitmq-server/commit/7de6eabb0664adaa571de782fe0abe8479bf3052))
* Set distribution port range for run_escript ([`1e88e56e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1e88e56e07e8d42608e7006c8487a8624ba19999))
* README updates ([`3d9c66079`](https://github.com/rabbitmq/rabbitmq-server/commit/3d9c660798499d80dc46603502bf160f69521f72))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`d3dc1b0`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/d3dc1b01672cd3bd31af7dcb4d50c71d8b622b27))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`a0c9122`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a0c91229ff3bf2e8c8b77ed14ca3bbf8f80c5dfb))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`043a9f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/043a9f3e8d28f5795ee5e2fb86892c38dc9b3c51))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`dc08058`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/dc0805814616ebb220b68c6d5c75fbf57be3d0a7))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b2f09c3`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b2f09c3f2b0dfbea5d0d55cc0951e4ae506f2e1c))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`293b79c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/293b79c37283f8ea2484b6bb6664621de305e236))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`19fa588`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/19fa58819b3491e34250e18731f3f1ec8a58fe1c))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f91bb25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f91bb255df73025c9576647c590bafc636e4a15b))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`9bd40a3`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/9bd40a37d4a1e8f6f2dc6e0cd643d40193b3085a))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.3`:

* Coerce upstream definition to a proplist ([`8b0c5db`](https://github.com/rabbitmq/rabbitmq-federation/commit/8b0c5dbbd99df79045e766033f47dd74a98707a2))
* Coerce upstream set definition to proplists ([`718710b`](https://github.com/rabbitmq/rabbitmq-federation/commit/718710b79ccf3d89c86a280958bd6de5a4c66f9c))
* Update rabbitmq-components.mk ([`3d02328`](https://github.com/rabbitmq/rabbitmq-federation/commit/3d02328881e153dafbe0b3a045f57b83d6f22edd))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`bea6f4d`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/bea6f4dec3b6b367eebc96e085454eac8e07e891))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`5fd8e08`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5fd8e0873bb279777df64f83c45e380c9a8ecff5))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`c4d8179`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c4d8179f6cf906d89976b2b0294fe5988bd5cc31))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`9849675`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/98496759abeb25702e1fb91ee419c2e982585621))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`2c006d1`](https://github.com/rabbitmq/rabbitmq-sharding/commit/2c006d13e8cf9131ae6990a28d7d904d65e7a9ed))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f3a09fd`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f3a09fd15255d75ed6080ad93e590d5c68f0dc44))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`c528cf2`](https://github.com/rabbitmq/rabbitmq-stomp/commit/c528cf2f2374028f6dec4a9ea7fb4cedb3e7666a))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`344a349`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/344a34960415629dfcdb98a84e86fbe6f6a9b9e9))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`160cd9d`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/160cd9d4e855a5f7de2b987ef54f02e9a5af910d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`93c460c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/93c460cbed41aa74e585a62f3bd49d709d5172df))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.3`:

* Ensure definition value is passed as proplist, not map ([`1e53e72b`](https://github.com/rabbitmq/rabbitmq-management/commit/1e53e72bdee3435f0fa4e50bca2206ea6660c9c2))
* Manually backport #541 ([`ab9b7e30`](https://github.com/rabbitmq/rabbitmq-management/commit/ab9b7e30908b39bff13d673c3eb2e16571c583f1))
* Remove unnecessary call to xmerl_ucs:from_utf8 ([`18b6ead5`](https://github.com/rabbitmq/rabbitmq-management/commit/18b6ead540a75b881c4baa27b9f38676922e512c))
* Add management.path_prefix to Cuttlefish schema ([`ab461235`](https://github.com/rabbitmq/rabbitmq-management/commit/ab4612354e62ba32ef853052a0769e9f193cbbd7))
* Update rabbitmq-components.mk ([`76e46732`](https://github.com/rabbitmq/rabbitmq-management/commit/76e467322558c72fab8206d00ab056bf31177c1f))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b84336b`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b84336ba06014c2db9b993d290bf66889f5147db))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`ae9232c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/ae9232c1787c8625e8e77b750841d8f02ed4775f))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`d617e3f`](https://github.com/rabbitmq/rabbitmq-top/commit/d617e3f1b58ee8c6b97c0c873ea3db642c891af2))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`b4fb4f9`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b4fb4f96b1a7dfc765c33a037c2807b1452b36ca))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`2c3913b`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/2c3913ba7954af1732c38d352e21e1df5d10961c))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`41089e9`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/41089e9a2bac6a5aa3ab0371a9bdcde111abdd34))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`879fe4b`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/879fe4b0513d4e732877807cbf46d4177a061f23))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`24aad35`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/24aad356fc7d363328a4e5776ebe5214a9e8336b))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`ddfee2b`](https://github.com/rabbitmq/rabbitmq-aws/commit/ddfee2b44fd7217274194e3d0e2a564ca6e48f6c))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`7ac7fb3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7ac7fb33affe3250b4aaa9be6b80103e1b1f6dda))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`896b0d2`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/896b0d25bd5fcf2d442ed7c6c3b08fd59656493a))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.3`:

* Add more Cuttlefish schema tests ([`49d1352`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/49d135204bbf6c539efb1085184ceb836f04f1d7))
* fix broken schema mappings ([`f9c8cae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/f9c8cae5083ef424e3bf90fe6a7b8239443cd183))
* Update rabbitmq-components.mk ([`8944789`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/89447896863a5b659dcdda7ab7d3cd319475296c))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`f3a058a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/f3a058a5cfd4be104ff8ce09004dc628d4f42a5c))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`4980681`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/498068127559f46d408f2a6b85b6e2e22f260861))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.3`:

* Update rabbitmq-components.mk ([`a9804e9`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9804e99871281d665a9c2de4fbc34af59708485))
