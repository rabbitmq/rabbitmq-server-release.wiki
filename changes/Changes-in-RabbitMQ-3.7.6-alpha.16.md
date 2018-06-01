# Changes since RabbitMQ 3.7.5

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.5`:

* Introduce MAX_SUPPORTED_PRIORITY ([`f9cc1c3`](https://github.com/rabbitmq/rabbitmq-common/commit/f9cc1c372b6dd64ac942fcdbb5b672775430b643))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.5`:

* Use better default memory allocators ([`4d2c5fdda`](https://github.com/rabbitmq/rabbitmq-server/commit/4d2c5fdda24b53bad0c4a73abd0d2aedbb179a91))
* Erlang/OTP 19.3 compatibility ([`313c52b63`](https://github.com/rabbitmq/rabbitmq-server/commit/313c52b63408cb3f610c9aff3a926f4fdf8f9181))
* An integration test for rabbit_nodes:await_running_count/2 ([`50bb96ce6`](https://github.com/rabbitmq/rabbitmq-server/commit/50bb96ce6c2f888aa73fe8ca91a5f8d9af6221a0))
* rabbit_nodes:await_running_count_with_retries/2: correct type spec and base clause return value ([`f3bd6731c`](https://github.com/rabbitmq/rabbitmq-server/commit/f3bd6731c7a44f0342fc8b47ac99f82342d101a7))
* Introduce rabbit_nodes:await_running_count/2 ([`9b9a1513b`](https://github.com/rabbitmq/rabbitmq-server/commit/9b9a1513bdaa047e2880ed088268956c8716c1f3))
* Add connection name to connection created/closed events if necessary ([`506fb8140`](https://github.com/rabbitmq/rabbitmq-server/commit/506fb8140125195d6587f013db830d2ac32841e9))
* Add connection_user_provided_name to connection created/closed events ([`33d0e128b`](https://github.com/rabbitmq/rabbitmq-server/commit/33d0e128bf7dec7a2b9ceb242603588c65f35a74))
* Add client properties to connection.closed events ([`73c759058`](https://github.com/rabbitmq/rabbitmq-server/commit/73c759058509df3b60afe539fd6823dda0a82ff5))
* Restore Erlang/OTP 19.3 compatibility ([`f6b942beb`](https://github.com/rabbitmq/rabbitmq-server/commit/f6b942beb9d792a2e298fc7172348dbaa4b7aa38))
* Clarify what MPL version is used, references #1609 ([`bda2834e7`](https://github.com/rabbitmq/rabbitmq-server/commit/bda2834e7a18a5089a11b23734985616c3a9abe8))
* Introduce rabbit_vhost:await_running_on_all_nodes/2 ([`128f0063d`](https://github.com/rabbitmq/rabbitmq-server/commit/128f0063d8b19a6465bf76c641a060f6efb19ddc))
* Syslog formatter is different from e.g. the file one now, update the tests ([`d7e400fb8`](https://github.com/rabbitmq/rabbitmq-server/commit/d7e400fb8304e980fd916ba4d40db059c47eb52b))
* Make syslog a proper dependency of rabbit application, just like lager. ([`c2b653092`](https://github.com/rabbitmq/rabbitmq-server/commit/c2b653092ff7572a046bce1fcf95d5e750a01dd2))
* Remove date and time from lager formatter when logging to syslog. ([`2eb67e131`](https://github.com/rabbitmq/rabbitmq-server/commit/2eb67e1317db72ad5e7cab8e5fc23957f60d4f14))
* Pin syslog library version to 3.4.2 ([`e74103b6d`](https://github.com/rabbitmq/rabbitmq-server/commit/e74103b6de36a18dbc2283740dbaf40a3523304c))
* Fix syslog config translation tests. ([`9875f4185`](https://github.com/rabbitmq/rabbitmq-server/commit/9875f4185d21abaf7b90bd45aba33200ff5c9f34))
* Do not parse syslog IP in schema transformer. String IPs are supported anyway. ([`d801b0d31`](https://github.com/rabbitmq/rabbitmq-server/commit/d801b0d31a84f8d5cc394394c7b5fffb0bcca570))
* Cuttlefish schema to configure syslog application. ([`a9310d303`](https://github.com/rabbitmq/rabbitmq-server/commit/a9310d303e4bbbacd9501a83fdf39f8921516a43))
* Integrate syslog library into rabbitmq logging ([`3e2025d78`](https://github.com/rabbitmq/rabbitmq-server/commit/3e2025d78c493282701a62c686c02303c8b91363))
* Bring back transactional match_object for bindings cleanup. ([`7daf09214`](https://github.com/rabbitmq/rabbitmq-server/commit/7daf09214b0817cbe36b86e685cbc68de1b4ae8b))
* Ignore lock kind argument when dirty-deleting a route ([`00701a634`](https://github.com/rabbitmq/rabbitmq-server/commit/00701a634b333b23285a66e5d362ba81db7ab0af))
* Do dirty deletes when cleaning up bindings. ([`1285461d6`](https://github.com/rabbitmq/rabbitmq-server/commit/1285461d661a4c50bcd9beff551f35ed72353a29))
* Do not lock entire routing table when cleaning up bindings. ([`1ac833f92`](https://github.com/rabbitmq/rabbitmq-server/commit/1ac833f92ae604044df7e0eb08864e13a209e658))
* Typo/weird wording ([`ad5abba68`](https://github.com/rabbitmq/rabbitmq-server/commit/ad5abba68c3c335a856ade2a2a38ba2c1de871fa))
* Remove two files that were not meant to be committed in ee9a02429 ([`20de46c1d`](https://github.com/rabbitmq/rabbitmq-server/commit/20de46c1df013874147835ac8bdc1e707ac95030))
* Use MAX_SUPPORTED_PRIORITY constant for argument validation ([`ee9a02429`](https://github.com/rabbitmq/rabbitmq-server/commit/ee9a0242967a23a6a47bc3f068a1505f4437cb24))
* Follow-up to 08168de6b0c3c4d7f6429f2c3d098e5080ff7b1a ([`f56540872`](https://github.com/rabbitmq/rabbitmq-server/commit/f56540872404ee57b2cd0fd9a15b3696ac141a62))
* Revert "Take policy-configured max-priority into account" ([`e1507ea5f`](https://github.com/rabbitmq/rabbitmq-server/commit/e1507ea5f2b109fe6660455b8a3ac95781eebf1e))
* Use the constant across the board ([`5a9a69faa`](https://github.com/rabbitmq/rabbitmq-server/commit/5a9a69faa7174cd59cdddaaf32943b61d7a4f25d))
* Take policy-configured max-priority into account ([`ec545c36e`](https://github.com/rabbitmq/rabbitmq-server/commit/ec545c36eb640fc12c1fbe831673f8b46c885a01))
* Reject max-priority arguments >= 256 ([`6f834099c`](https://github.com/rabbitmq/rabbitmq-server/commit/6f834099c6b69432b355a3bbe419e34dfa76ee18))
* Make policy validation aware of the max-priority argument ([`5e2d1407e`](https://github.com/rabbitmq/rabbitmq-server/commit/5e2d1407eb72de027c83e5fdb4cfe86875eb4ecc))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.5`:

* Log message wording ([`a8c5e8c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a8c5e8c80ee60b5a59f25659c97c8b53b245e652))
* Purge defunct connections in more cases ([`0591fa8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/0591fa8a97eb9833deb5ad6f00350ee73ea642ad))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.5`:

* Force events refresh when the management plugin is enabled ([`bc30a04`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/bc30a04233e964662bb22779815f892cdb270172))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.5`:

* Make sure internal_server_error/4 is exported ([`ebcd498c`](https://github.com/rabbitmq/rabbitmq-management/commit/ebcd498c3385a34664005a35f7f4834add7610fc))
* Using quote() instead of quote_plus() ([`e2d97d0c`](https://github.com/rabbitmq/rabbitmq-management/commit/e2d97d0c66241720f0125f522333fe99c9be3e7f))
* Replaced '+' encoded space with "%20" ([`587f3b41`](https://github.com/rabbitmq/rabbitmq-management/commit/587f3b418fd79a65a8291c2ed68aa14037afa726))
* Fixed quote() breaking 'list' subcommand ([`dae30603`](https://github.com/rabbitmq/rabbitmq-management/commit/dae30603a647af0311a729fe20ddc7155aedcc29))
* Replaced quote_plus() with quote() ([`4408cfed`](https://github.com/rabbitmq/rabbitmq-management/commit/4408cfedaf913ede93c1da732cefe146838672db))
* Fix to replace encoded space as '%20' instead of '+' ([`0969decc`](https://github.com/rabbitmq/rabbitmq-management/commit/0969decc20aa04d2354c3d221379fc14bcce1e58))
* Use red colour ([`e951b8ef`](https://github.com/rabbitmq/rabbitmq-management/commit/e951b8ef50fcb9caaa0aa8c2ab042a00048e6080))
* Use hex instead of colour name in abbr warnings ([`d049aa1c`](https://github.com/rabbitmq/rabbitmq-management/commit/d049aa1cda02da8ac5eab2a4c84f405e7f760d96))
* Only try to set permissions for existing internal users ([`e60b4d5b`](https://github.com/rabbitmq/rabbitmq-management/commit/e60b4d5bd3c3a5b104372d626346736991bae1d3))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.5`:

* Explicitly state that this is just an example ([`909b9a6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/909b9a60a0a4bd739d36a386b784c4543dd2f06d))
* Update example liveness probe frequency ([`77de775`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/77de7756f2703275b2e2a2a9fa713d89d3097d56))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.5`:

* Add test for etcd_prefix and cluster_name ([`c93a581`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c93a581e32d90a1e46bbb52feb563920ab379c88))

# Changes since RabbitMQ 3.7.5

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.5`:

* Introduce MAX_SUPPORTED_PRIORITY ([`f9cc1c3`](https://github.com/rabbitmq/rabbitmq-common/commit/f9cc1c372b6dd64ac942fcdbb5b672775430b643))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.5`:

* Use better default memory allocators ([`4d2c5fdda`](https://github.com/rabbitmq/rabbitmq-server/commit/4d2c5fdda24b53bad0c4a73abd0d2aedbb179a91))
* Erlang/OTP 19.3 compatibility ([`313c52b63`](https://github.com/rabbitmq/rabbitmq-server/commit/313c52b63408cb3f610c9aff3a926f4fdf8f9181))
* An integration test for rabbit_nodes:await_running_count/2 ([`50bb96ce6`](https://github.com/rabbitmq/rabbitmq-server/commit/50bb96ce6c2f888aa73fe8ca91a5f8d9af6221a0))
* rabbit_nodes:await_running_count_with_retries/2: correct type spec and base clause return value ([`f3bd6731c`](https://github.com/rabbitmq/rabbitmq-server/commit/f3bd6731c7a44f0342fc8b47ac99f82342d101a7))
* Introduce rabbit_nodes:await_running_count/2 ([`9b9a1513b`](https://github.com/rabbitmq/rabbitmq-server/commit/9b9a1513bdaa047e2880ed088268956c8716c1f3))
* Add connection name to connection created/closed events if necessary ([`506fb8140`](https://github.com/rabbitmq/rabbitmq-server/commit/506fb8140125195d6587f013db830d2ac32841e9))
* Add connection_user_provided_name to connection created/closed events ([`33d0e128b`](https://github.com/rabbitmq/rabbitmq-server/commit/33d0e128bf7dec7a2b9ceb242603588c65f35a74))
* Add client properties to connection.closed events ([`73c759058`](https://github.com/rabbitmq/rabbitmq-server/commit/73c759058509df3b60afe539fd6823dda0a82ff5))
* Restore Erlang/OTP 19.3 compatibility ([`f6b942beb`](https://github.com/rabbitmq/rabbitmq-server/commit/f6b942beb9d792a2e298fc7172348dbaa4b7aa38))
* Clarify what MPL version is used, references #1609 ([`bda2834e7`](https://github.com/rabbitmq/rabbitmq-server/commit/bda2834e7a18a5089a11b23734985616c3a9abe8))
* Introduce rabbit_vhost:await_running_on_all_nodes/2 ([`128f0063d`](https://github.com/rabbitmq/rabbitmq-server/commit/128f0063d8b19a6465bf76c641a060f6efb19ddc))
* Syslog formatter is different from e.g. the file one now, update the tests ([`d7e400fb8`](https://github.com/rabbitmq/rabbitmq-server/commit/d7e400fb8304e980fd916ba4d40db059c47eb52b))
* Make syslog a proper dependency of rabbit application, just like lager. ([`c2b653092`](https://github.com/rabbitmq/rabbitmq-server/commit/c2b653092ff7572a046bce1fcf95d5e750a01dd2))
* Remove date and time from lager formatter when logging to syslog. ([`2eb67e131`](https://github.com/rabbitmq/rabbitmq-server/commit/2eb67e1317db72ad5e7cab8e5fc23957f60d4f14))
* Pin syslog library version to 3.4.2 ([`e74103b6d`](https://github.com/rabbitmq/rabbitmq-server/commit/e74103b6de36a18dbc2283740dbaf40a3523304c))
* Fix syslog config translation tests. ([`9875f4185`](https://github.com/rabbitmq/rabbitmq-server/commit/9875f4185d21abaf7b90bd45aba33200ff5c9f34))
* Do not parse syslog IP in schema transformer. String IPs are supported anyway. ([`d801b0d31`](https://github.com/rabbitmq/rabbitmq-server/commit/d801b0d31a84f8d5cc394394c7b5fffb0bcca570))
* Cuttlefish schema to configure syslog application. ([`a9310d303`](https://github.com/rabbitmq/rabbitmq-server/commit/a9310d303e4bbbacd9501a83fdf39f8921516a43))
* Integrate syslog library into rabbitmq logging ([`3e2025d78`](https://github.com/rabbitmq/rabbitmq-server/commit/3e2025d78c493282701a62c686c02303c8b91363))
* Bring back transactional match_object for bindings cleanup. ([`7daf09214`](https://github.com/rabbitmq/rabbitmq-server/commit/7daf09214b0817cbe36b86e685cbc68de1b4ae8b))
* Ignore lock kind argument when dirty-deleting a route ([`00701a634`](https://github.com/rabbitmq/rabbitmq-server/commit/00701a634b333b23285a66e5d362ba81db7ab0af))
* Do dirty deletes when cleaning up bindings. ([`1285461d6`](https://github.com/rabbitmq/rabbitmq-server/commit/1285461d661a4c50bcd9beff551f35ed72353a29))
* Do not lock entire routing table when cleaning up bindings. ([`1ac833f92`](https://github.com/rabbitmq/rabbitmq-server/commit/1ac833f92ae604044df7e0eb08864e13a209e658))
* Typo/weird wording ([`ad5abba68`](https://github.com/rabbitmq/rabbitmq-server/commit/ad5abba68c3c335a856ade2a2a38ba2c1de871fa))
* Remove two files that were not meant to be committed in ee9a02429 ([`20de46c1d`](https://github.com/rabbitmq/rabbitmq-server/commit/20de46c1df013874147835ac8bdc1e707ac95030))
* Use MAX_SUPPORTED_PRIORITY constant for argument validation ([`ee9a02429`](https://github.com/rabbitmq/rabbitmq-server/commit/ee9a0242967a23a6a47bc3f068a1505f4437cb24))
* Follow-up to 08168de6b0c3c4d7f6429f2c3d098e5080ff7b1a ([`f56540872`](https://github.com/rabbitmq/rabbitmq-server/commit/f56540872404ee57b2cd0fd9a15b3696ac141a62))
* Revert "Take policy-configured max-priority into account" ([`e1507ea5f`](https://github.com/rabbitmq/rabbitmq-server/commit/e1507ea5f2b109fe6660455b8a3ac95781eebf1e))
* Use the constant across the board ([`5a9a69faa`](https://github.com/rabbitmq/rabbitmq-server/commit/5a9a69faa7174cd59cdddaaf32943b61d7a4f25d))
* Take policy-configured max-priority into account ([`ec545c36e`](https://github.com/rabbitmq/rabbitmq-server/commit/ec545c36eb640fc12c1fbe831673f8b46c885a01))
* Reject max-priority arguments >= 256 ([`6f834099c`](https://github.com/rabbitmq/rabbitmq-server/commit/6f834099c6b69432b355a3bbe419e34dfa76ee18))
* Make policy validation aware of the max-priority argument ([`5e2d1407e`](https://github.com/rabbitmq/rabbitmq-server/commit/5e2d1407eb72de027c83e5fdb4cfe86875eb4ecc))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.5`:

* Log message wording ([`a8c5e8c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a8c5e8c80ee60b5a59f25659c97c8b53b245e652))
* Purge defunct connections in more cases ([`0591fa8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/0591fa8a97eb9833deb5ad6f00350ee73ea642ad))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.5`:

* Force events refresh when the management plugin is enabled ([`bc30a04`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/bc30a04233e964662bb22779815f892cdb270172))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.5`:

* Make sure internal_server_error/4 is exported ([`ebcd498c`](https://github.com/rabbitmq/rabbitmq-management/commit/ebcd498c3385a34664005a35f7f4834add7610fc))
* Using quote() instead of quote_plus() ([`e2d97d0c`](https://github.com/rabbitmq/rabbitmq-management/commit/e2d97d0c66241720f0125f522333fe99c9be3e7f))
* Replaced '+' encoded space with "%20" ([`587f3b41`](https://github.com/rabbitmq/rabbitmq-management/commit/587f3b418fd79a65a8291c2ed68aa14037afa726))
* Fixed quote() breaking 'list' subcommand ([`dae30603`](https://github.com/rabbitmq/rabbitmq-management/commit/dae30603a647af0311a729fe20ddc7155aedcc29))
* Replaced quote_plus() with quote() ([`4408cfed`](https://github.com/rabbitmq/rabbitmq-management/commit/4408cfedaf913ede93c1da732cefe146838672db))
* Fix to replace encoded space as '%20' instead of '+' ([`0969decc`](https://github.com/rabbitmq/rabbitmq-management/commit/0969decc20aa04d2354c3d221379fc14bcce1e58))
* Use red colour ([`e951b8ef`](https://github.com/rabbitmq/rabbitmq-management/commit/e951b8ef50fcb9caaa0aa8c2ab042a00048e6080))
* Use hex instead of colour name in abbr warnings ([`d049aa1c`](https://github.com/rabbitmq/rabbitmq-management/commit/d049aa1cda02da8ac5eab2a4c84f405e7f760d96))
* Only try to set permissions for existing internal users ([`e60b4d5b`](https://github.com/rabbitmq/rabbitmq-management/commit/e60b4d5bd3c3a5b104372d626346736991bae1d3))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.5`:

* Explicitly state that this is just an example ([`909b9a6`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/909b9a60a0a4bd739d36a386b784c4543dd2f06d))
* Update example liveness probe frequency ([`77de775`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/77de7756f2703275b2e2a2a9fa713d89d3097d56))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.5`:

* Add test for etcd_prefix and cluster_name ([`c93a581`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c93a581e32d90a1e46bbb52feb563920ab379c88))
