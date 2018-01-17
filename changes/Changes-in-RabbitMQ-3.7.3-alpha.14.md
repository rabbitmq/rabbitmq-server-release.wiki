# Changes since RabbitMQ 3.7.3-rc.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.1`:

* Bump (c) year ([`41be090`](https://github.com/rabbitmq/rabbitmq-common/commit/41be090061b4ca3b7a8665784268d740584b689b))
* rabbitmq-tools.mk: Add `commits-since-release` target ([`4ec7081`](https://github.com/rabbitmq/rabbitmq-common/commit/4ec70815c5a796493329b7804e6bb7ac38d104cb))
* Introduce rabbit_data_coercion:{to_map/1, to_proplist/1} ([`7317e4d`](https://github.com/rabbitmq/rabbitmq-common/commit/7317e4dad7fbb8e523833b0adf8e258c3b53711a))
* Travis CI: `stable` was renamed to `v3.6.x` ([`6a9c4c9`](https://github.com/rabbitmq/rabbitmq-common/commit/6a9c4c91e51162297be775c17149b2775c6ad624))
* rabbitmq-components.mk: Switch base branch to `v3.6.x` ([`1e68e43`](https://github.com/rabbitmq/rabbitmq-common/commit/1e68e437258d34169f462dd03258ca3f1685aa4c))
* rabbitmq-components.mk: Import changes from `master` ([`837e09b`](https://github.com/rabbitmq/rabbitmq-common/commit/837e09bbc732fbd27952d089025634e0a827ecdb))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.1`:

* Temporarily raise log high water mack when node boots ([`b33701345`](https://github.com/rabbitmq/rabbitmq-server/commit/b33701345218207454191afe2242107372a9cace))
* Make sure this user is actually passwordless ([`43c59a2f0`](https://github.com/rabbitmq/rabbitmq-server/commit/43c59a2f05b692e21d4ab6821b04ff6bfce79d23))
* Improve test coverage for rabbit_auth_backend_internal:set_tags/3 ([`8068b5cbc`](https://github.com/rabbitmq/rabbitmq-server/commit/8068b5cbcfe1d790abd2a0dc58f324736aa0df2f))
* rabbitmq.conf.example: 3.7.x uses 10 TLS acceptors by default ([`bef969eab`](https://github.com/rabbitmq/rabbitmq-server/commit/bef969eabcd44b5acf358bb67d78cea882fa5f3f))
* rabbitmq.conf.example: update MQTT keys related to anonymous connections ([`e47387cc1`](https://github.com/rabbitmq/rabbitmq-server/commit/e47387cc1d34ca9948dcffce8eff76aac15aa309))
* rabbitmq.conf.example: re-arrange and edit logging configuration ([`d3da65445`](https://github.com/rabbitmq/rabbitmq-server/commit/d3da6544595f953652f9765c2879fb1c2339ec5c))
* Log message typos ([`e091696e1`](https://github.com/rabbitmq/rabbitmq-server/commit/e091696e1e73b5d04efe4d71e0a29b5bd45a9f49))
* Cosmetics ([`0845abb5a`](https://github.com/rabbitmq/rabbitmq-server/commit/0845abb5ae95fc080bf29b10d91cd3027970749e))
* Prevent internal authN backend from accepting blank passwords ([`bd4047505`](https://github.com/rabbitmq/rabbitmq-server/commit/bd40475057446c841c9531515d452df532841ec0))
* Explain the heads in rabbit_auth_backend_internal:user_login_authentication/2. ([`82ed78914`](https://github.com/rabbitmq/rabbitmq-server/commit/82ed78914bf0c121f1ba367c15966b51219e142e))
* Do not quote RABBITMQ_CTL_ERL_ARGS and ignore shellcheck warning ([`eed0d3955`](https://github.com/rabbitmq/rabbitmq-server/commit/eed0d39554e78af942512f3027d259645ba6305e))
* Run escript and use RABBITMQ_CTL_ERL_ARGS env variable ([`f2960e445`](https://github.com/rabbitmq/rabbitmq-server/commit/f2960e4452b75cda5763d7b33ffb4013c04f815d))
* log.rabbit => log.exchange ([`6bd51a015`](https://github.com/rabbitmq/rabbitmq-server/commit/6bd51a0153660d21c1ed9d573ce40d58f7d90af4))
* Add lager backend that logs to amq.rabbitmq.log ([`946893151`](https://github.com/rabbitmq/rabbitmq-server/commit/9468931517d9e51fc9167d35432f37744c195908))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.1`:

* Correct a merge done via GitHub UI ([`96c2670`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96c267001b400f496c884ffbbcfd935f191bbb0e))
* Add missing [single value] LDAP config properties to Cuttlefish schema ([`938130a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/938130ad95c98a308b77cd00c5eef4fec9549120))
* Travis CI: Update config from rabbitmq-common ([`283f833`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/283f8332ccef9f51e6d413e7d25eace89e086fd7))
* Update rabbitmq-components.mk ([`2a1fac2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a1fac2f05aa617d79d0152f30282737f45cb7bf))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.1`:

* Ignore debug/* ([`318a967`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/318a967b5d7bec5183c42e53599c28b60bb69a13))
* Support maps as well as proplists when fetching global runtime params ([`7577a31`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7577a312fd42b9a80964fef235b7b9150e6379b6))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.1`:

* Restore option order here ([`feaca0f8`](https://github.com/rabbitmq/rabbitmq-management/commit/feaca0f8f40c0ebbe5c91de12565c5786b2249aa))
* Set up password dropdown based on user password presence ([`41aa96c0`](https://github.com/rabbitmq/rabbitmq-management/commit/41aa96c007cff9e1c0176a3096e34f3e6925caff))
* Update user tags when password is cleared ([`e41d580a`](https://github.com/rabbitmq/rabbitmq-management/commit/e41d580a80586087d215244818d96bee62ef49a6))
* Definition import: coerce maps to proplists ([`ae3a3e61`](https://github.com/rabbitmq/rabbitmq-management/commit/ae3a3e6116eeeb104a6611f6ae451ae56b847cd2))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`844f8840`](https://github.com/rabbitmq/rabbitmq-management/commit/844f88408046e786a86b3c78cb558a742192b583))
* rabbit_mgmt_http_SUITE: compute number of pages here ([`103f8c1c`](https://github.com/rabbitmq/rabbitmq-management/commit/103f8c1c00441847d7871ea1c9c7e2fd36d48b69))
* More rabbit_mgmt_http_SUITE stability improvements ([`ae989792`](https://github.com/rabbitmq/rabbitmq-management/commit/ae989792e24c701d2cda13f93fa2639fd231f89e))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`03941207`](https://github.com/rabbitmq/rabbitmq-management/commit/03941207cde7067fe016d2283386b21c17808433))
* Give stats a chance to refresh in this test, too ([`538e01bb`](https://github.com/rabbitmq/rabbitmq-management/commit/538e01bb243b0cc042a7c08fbbdf31f8b3682580))
* Ensure content-type is only set once ([`95a86710`](https://github.com/rabbitmq/rabbitmq-management/commit/95a86710e93bbd5156393b3b2568ecc6ec35e282))
* adjust the dropdown width ([`86525f4b`](https://github.com/rabbitmq/rabbitmq-management/commit/86525f4b6bed978a7888f12bc21fbfc2bad78dbb))
* Travis CI: Update config from rabbitmq-common ([`e1ffddda`](https://github.com/rabbitmq/rabbitmq-management/commit/e1ffddda740a1fcf716ee0a4658509cc82ae4ffd))
* Update rabbitmq-components.mk ([`63abcd1a`](https://github.com/rabbitmq/rabbitmq-management/commit/63abcd1a9241b0cd0fe6b4ded9963590c9a4c92f))
* Update rabbitmq-components.mk ([`ce2b5187`](https://github.com/rabbitmq/rabbitmq-management/commit/ce2b5187e420e7d330d74a71c7e75a13d265e988))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.1`:

* Fix node & rows selector post jQuery 1.12 upgrade ([`8dffdad`](https://github.com/rabbitmq/rabbitmq-top/commit/8dffdadc75418c7a7cb21e1ffc5ac7dd8c5f82d6))
* Travis CI: Update config from rabbitmq-common ([`18e27a1`](https://github.com/rabbitmq/rabbitmq-top/commit/18e27a1c3b9bbc53ba387e56bbe6c6b06be3f173))
* Update rabbitmq-components.mk ([`b901d9d`](https://github.com/rabbitmq/rabbitmq-top/commit/b901d9d3f667631fd5407a19df1c68827bfb3e57))
* Update rabbitmq-components.mk ([`33a58d4`](https://github.com/rabbitmq/rabbitmq-top/commit/33a58d44657c157851149afb170164d1f9bf707c))

# Changes since RabbitMQ 3.7.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.1`:

* Bump (c) year ([`41be090`](https://github.com/rabbitmq/rabbitmq-common/commit/41be090061b4ca3b7a8665784268d740584b689b))
* rabbitmq-tools.mk: Add `commits-since-release` target ([`4ec7081`](https://github.com/rabbitmq/rabbitmq-common/commit/4ec70815c5a796493329b7804e6bb7ac38d104cb))
* Introduce rabbit_data_coercion:{to_map/1, to_proplist/1} ([`7317e4d`](https://github.com/rabbitmq/rabbitmq-common/commit/7317e4dad7fbb8e523833b0adf8e258c3b53711a))
* Travis CI: `stable` was renamed to `v3.6.x` ([`6a9c4c9`](https://github.com/rabbitmq/rabbitmq-common/commit/6a9c4c91e51162297be775c17149b2775c6ad624))
* rabbitmq-components.mk: Switch base branch to `v3.6.x` ([`1e68e43`](https://github.com/rabbitmq/rabbitmq-common/commit/1e68e437258d34169f462dd03258ca3f1685aa4c))
* rabbitmq-components.mk: Import changes from `master` ([`837e09b`](https://github.com/rabbitmq/rabbitmq-common/commit/837e09bbc732fbd27952d089025634e0a827ecdb))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.1`:

* Temporarily raise log high water mack when node boots ([`b33701345`](https://github.com/rabbitmq/rabbitmq-server/commit/b33701345218207454191afe2242107372a9cace))
* Make sure this user is actually passwordless ([`43c59a2f0`](https://github.com/rabbitmq/rabbitmq-server/commit/43c59a2f05b692e21d4ab6821b04ff6bfce79d23))
* Improve test coverage for rabbit_auth_backend_internal:set_tags/3 ([`8068b5cbc`](https://github.com/rabbitmq/rabbitmq-server/commit/8068b5cbcfe1d790abd2a0dc58f324736aa0df2f))
* rabbitmq.conf.example: 3.7.x uses 10 TLS acceptors by default ([`bef969eab`](https://github.com/rabbitmq/rabbitmq-server/commit/bef969eabcd44b5acf358bb67d78cea882fa5f3f))
* rabbitmq.conf.example: update MQTT keys related to anonymous connections ([`e47387cc1`](https://github.com/rabbitmq/rabbitmq-server/commit/e47387cc1d34ca9948dcffce8eff76aac15aa309))
* rabbitmq.conf.example: re-arrange and edit logging configuration ([`d3da65445`](https://github.com/rabbitmq/rabbitmq-server/commit/d3da6544595f953652f9765c2879fb1c2339ec5c))
* Log message typos ([`e091696e1`](https://github.com/rabbitmq/rabbitmq-server/commit/e091696e1e73b5d04efe4d71e0a29b5bd45a9f49))
* Cosmetics ([`0845abb5a`](https://github.com/rabbitmq/rabbitmq-server/commit/0845abb5ae95fc080bf29b10d91cd3027970749e))
* Prevent internal authN backend from accepting blank passwords ([`bd4047505`](https://github.com/rabbitmq/rabbitmq-server/commit/bd40475057446c841c9531515d452df532841ec0))
* Explain the heads in rabbit_auth_backend_internal:user_login_authentication/2. ([`82ed78914`](https://github.com/rabbitmq/rabbitmq-server/commit/82ed78914bf0c121f1ba367c15966b51219e142e))
* Do not quote RABBITMQ_CTL_ERL_ARGS and ignore shellcheck warning ([`eed0d3955`](https://github.com/rabbitmq/rabbitmq-server/commit/eed0d39554e78af942512f3027d259645ba6305e))
* Run escript and use RABBITMQ_CTL_ERL_ARGS env variable ([`f2960e445`](https://github.com/rabbitmq/rabbitmq-server/commit/f2960e4452b75cda5763d7b33ffb4013c04f815d))
* log.rabbit => log.exchange ([`6bd51a015`](https://github.com/rabbitmq/rabbitmq-server/commit/6bd51a0153660d21c1ed9d573ce40d58f7d90af4))
* Add lager backend that logs to amq.rabbitmq.log ([`946893151`](https://github.com/rabbitmq/rabbitmq-server/commit/9468931517d9e51fc9167d35432f37744c195908))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.1`:

* Correct a merge done via GitHub UI ([`96c2670`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96c267001b400f496c884ffbbcfd935f191bbb0e))
* Add missing [single value] LDAP config properties to Cuttlefish schema ([`938130a`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/938130ad95c98a308b77cd00c5eef4fec9549120))
* Travis CI: Update config from rabbitmq-common ([`283f833`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/283f8332ccef9f51e6d413e7d25eace89e086fd7))
* Update rabbitmq-components.mk ([`2a1fac2`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/2a1fac2f05aa617d79d0152f30282737f45cb7bf))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.1`:

* Ignore debug/* ([`318a967`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/318a967b5d7bec5183c42e53599c28b60bb69a13))
* Support maps as well as proplists when fetching global runtime params ([`7577a31`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7577a312fd42b9a80964fef235b7b9150e6379b6))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.1`:

* Restore option order here ([`feaca0f8`](https://github.com/rabbitmq/rabbitmq-management/commit/feaca0f8f40c0ebbe5c91de12565c5786b2249aa))
* Set up password dropdown based on user password presence ([`41aa96c0`](https://github.com/rabbitmq/rabbitmq-management/commit/41aa96c007cff9e1c0176a3096e34f3e6925caff))
* Update user tags when password is cleared ([`e41d580a`](https://github.com/rabbitmq/rabbitmq-management/commit/e41d580a80586087d215244818d96bee62ef49a6))
* Definition import: coerce maps to proplists ([`ae3a3e61`](https://github.com/rabbitmq/rabbitmq-management/commit/ae3a3e6116eeeb104a6611f6ae451ae56b847cd2))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`844f8840`](https://github.com/rabbitmq/rabbitmq-management/commit/844f88408046e786a86b3c78cb558a742192b583))
* rabbit_mgmt_http_SUITE: compute number of pages here ([`103f8c1c`](https://github.com/rabbitmq/rabbitmq-management/commit/103f8c1c00441847d7871ea1c9c7e2fd36d48b69))
* More rabbit_mgmt_http_SUITE stability improvements ([`ae989792`](https://github.com/rabbitmq/rabbitmq-management/commit/ae989792e24c701d2cda13f93fa2639fd231f89e))
* As of rabbitmq/rabbitmq-server#1459 amq.rabbitmq.log is no longer declared by default ([`03941207`](https://github.com/rabbitmq/rabbitmq-management/commit/03941207cde7067fe016d2283386b21c17808433))
* Give stats a chance to refresh in this test, too ([`538e01bb`](https://github.com/rabbitmq/rabbitmq-management/commit/538e01bb243b0cc042a7c08fbbdf31f8b3682580))
* Ensure content-type is only set once ([`95a86710`](https://github.com/rabbitmq/rabbitmq-management/commit/95a86710e93bbd5156393b3b2568ecc6ec35e282))
* adjust the dropdown width ([`86525f4b`](https://github.com/rabbitmq/rabbitmq-management/commit/86525f4b6bed978a7888f12bc21fbfc2bad78dbb))
* Travis CI: Update config from rabbitmq-common ([`e1ffddda`](https://github.com/rabbitmq/rabbitmq-management/commit/e1ffddda740a1fcf716ee0a4658509cc82ae4ffd))
* Update rabbitmq-components.mk ([`63abcd1a`](https://github.com/rabbitmq/rabbitmq-management/commit/63abcd1a9241b0cd0fe6b4ded9963590c9a4c92f))
* Update rabbitmq-components.mk ([`ce2b5187`](https://github.com/rabbitmq/rabbitmq-management/commit/ce2b5187e420e7d330d74a71c7e75a13d265e988))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.7.1`:

* Fix node & rows selector post jQuery 1.12 upgrade ([`8dffdad`](https://github.com/rabbitmq/rabbitmq-top/commit/8dffdadc75418c7a7cb21e1ffc5ac7dd8c5f82d6))
* Travis CI: Update config from rabbitmq-common ([`18e27a1`](https://github.com/rabbitmq/rabbitmq-top/commit/18e27a1c3b9bbc53ba387e56bbe6c6b06be3f173))
* Update rabbitmq-components.mk ([`b901d9d`](https://github.com/rabbitmq/rabbitmq-top/commit/b901d9d3f667631fd5407a19df1c68827bfb3e57))
* Update rabbitmq-components.mk ([`33a58d4`](https://github.com/rabbitmq/rabbitmq-top/commit/33a58d44657c157851149afb170164d1f9bf707c))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.2`:

* Add package changelog entries for 3.7.3-rc.1 ([`f523c00`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f523c008fe502c61b4f0190009caeaf49156d9d6))
