# Changes since RabbitMQ 3.7.17-rc.2

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.17-rc.3`:

* Merge pull request #65 from rabbitmq/rabbitmq-shovel-63 ([`98e2bd1`](https://github.com/rabbitmq/rabbitmq-shovel/commit/98e2bd1b10ee63550264509b13bfbf340b97628a))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.17-rc.2`:

* amqqueue_SUITE: Format protocol version as e.g. "1_0" in test group names ([`5739ccf`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5739ccf5f4c1e4297f45c7fe02d614c0ad6abaad))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.17-rc.2`:

* Fix link to exchange details ([`0b7d5cd5`](https://github.com/rabbitmq/rabbitmq-management/commit/0b7d5cd5a884f003b189fe895a3812003c907d7e))
* Cosmetics ([`2673ded8`](https://github.com/rabbitmq/rabbitmq-management/commit/2673ded87b67d22bffe03185912608e2b5d72206))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.17-rc.2`:

* Merge pull request #32 from rabbitmq/rabbitmq-shovel-management-35-refresh-link-prefix ([`4237289`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/4237289b3871adcd5fcf15d73f3bd3d20e3fa2ba))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.17-rc.2`:

* Merge pull request #38 from rabbitmq/rabbitmq-shovel-management-37 ([`33e0005`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/33e0005395e8bfe6cceafbb78618656ece001b51))
* Merge pull request #36 from rabbitmq/rabbitmq-shovel-management-35-refresh-link-prefix ([`0284d47`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/0284d47f6c9a4c5e2091bbf890dbfb390e3baeef))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.17-rc.2`:

* Add package changelog entries for 3.7.17-rc.3 ([`69a7bdb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/69a7bdb240ca9aab6f62e56c3c468cdf0de2d1a4))

# Changes since RabbitMQ 3.7.16

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.16`:

* rabbitmq-run.mk: Set `$LEAVE_PLUGINS_DISABLED` to start broker without plugins ([`6e363c0`](https://github.com/rabbitmq/rabbitmq-common/commit/6e363c084808bf0f5b9d6affd247734d659ddad8))
* rabbitmq-run.mk: Allow to set `$RABBITMQ_PLUGINS_DIR` when starting a broker ([`3186a99`](https://github.com/rabbitmq/rabbitmq-common/commit/3186a99680b9cb80f4c01c17ab4df4533d8fa0f9))
* rabbitmq-run.mk: Log debug messages when using `make run-broker` ([`1db38ad`](https://github.com/rabbitmq/rabbitmq-common/commit/1db38adb398de5d02dd4794775632f48979d1b5e))
* rabbitmq-run.mk: Configure `$RABBITMQ_FEATURE_FLAGS` ([`4c9066a`](https://github.com/rabbitmq/rabbitmq-common/commit/4c9066a8a3089adefec5f2be91c0963551b79030))
* rabbit_misc: Consider 3.7.x and 3.8.x+ compatible ([`9871b99`](https://github.com/rabbitmq/rabbitmq-common/commit/9871b99492191585237e95e3ee5b11c626be241a))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.16`:

* amqqueue: Backport the new amqqueue API from v3.8.x ([`4a0a77f8b`](https://github.com/rabbitmq/rabbitmq-server/commit/4a0a77f8b8739d5b54a9ede75ea6d0bed787aaf1))
* rabbit_feature_flags: Make it compatible with Erlang 20.x ([`f56847a2b`](https://github.com/rabbitmq/rabbitmq-server/commit/f56847a2bcab762b53a286741b08eceafa2c43a1))
* feature_flags_SUITE: Bump testcase timeout to 10 minutes ([`53da7ecb6`](https://github.com/rabbitmq/rabbitmq-server/commit/53da7ecb6c4b0fd38b695d303de6e76920983ac9))
* rabbit_feature_flags: Export initialize_registry/1 for the testsuite ([`8cfafe81a`](https://github.com/rabbitmq/rabbitmq-server/commit/8cfafe81a613d29ef5a6eda318b92ca0db3ec273))
* feature_flags_SUITE: Do not depend on the `quorum_queue` feature flag ([`e1c28807f`](https://github.com/rabbitmq/rabbitmq-server/commit/e1c28807f4812ceef43e05ae852c40541784786b))
* rabbit_ff_registry: Use erlang:get/2 to hide the hard-coded `false` value ([`9f137851d`](https://github.com/rabbitmq/rabbitmq-server/commit/9f137851d56d147fe2b698cd6f00c9ba0cb043d7))
* rabbit_ff_extra: Use stdout_formatter to display `info()` table ([`aaea8af20`](https://github.com/rabbitmq/rabbitmq-server/commit/aaea8af20a9b7ef7e82316661fc56bdde4ebb918))
* Feature flags: Handle plugins' feature flags only present on some nodes ([`a22ddae01`](https://github.com/rabbitmq/rabbitmq-server/commit/a22ddae01ac1126195306769c771931ca988efaf))
* rabbit_ff_extra: Honor the `UseColors` flag ([`24eae7f68`](https://github.com/rabbitmq/rabbitmq-server/commit/24eae7f68fd24ad81cb2022178a5c2bc564d237c))
* Makefile: Add `feature_flags_SUITE` to the slow testsuites ([`9d80d2461`](https://github.com/rabbitmq/rabbitmq-server/commit/9d80d24617e43259548064caa684eafbbd874f7c))
* unit_SUITE: Set the `feature_flags_file` app parameter ([`b0cab7bb2`](https://github.com/rabbitmq/rabbitmq-server/commit/b0cab7bb254180a714c7ec30b44f0541818a20e4))
* rabbit_feature_flags: Require the `feature_flags_file` app parameter ([`4a40f30e3`](https://github.com/rabbitmq/rabbitmq-server/commit/4a40f30e352d9bd9277d89290a220efc6a5a12eb))
* rabbit: Load plugins and init feature flags before we check cluster consistency ([`e9ddd0ef2`](https://github.com/rabbitmq/rabbitmq-server/commit/e9ddd0ef27a6529e12bd184b0cd1aeecf6f0fdf1))
* rabbit_plugins: Use `rabbit_misc:strict_version_minor_equivalent()` to check compatibility ([`5ca01481b`](https://github.com/rabbitmq/rabbitmq-server/commit/5ca01481b74de655aa0d83ee57263adf3d9bf976))
* New "Feature flags" subsystem to ease upgrades with breaking changes ([`fba523fa8`](https://github.com/rabbitmq/rabbitmq-server/commit/fba523fa8ca22fc04a20b98392ac94deceafb4b9))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.7.16`:

* (c) year ([`f16c0af`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/f16c0afc3dc9553fae9e034e8433d67136f7dd09))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.16`:

* Merge pull request #65 from rabbitmq/rabbitmq-shovel-63 ([`98e2bd1`](https://github.com/rabbitmq/rabbitmq-shovel/commit/98e2bd1b10ee63550264509b13bfbf340b97628a))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.16`:

* amqqueue_SUITE: Format protocol version as e.g. "1_0" in test group names ([`5739ccf`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5739ccf5f4c1e4297f45c7fe02d614c0ad6abaad))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.16`:

* Merge pull request #82 from rabbitmq/rabbitmq-management-701 ([`201ade9`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/201ade9d0f776d2ae948b364ec0e7143eec306b0))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.16`:

* Fix link to exchange details ([`0b7d5cd5`](https://github.com/rabbitmq/rabbitmq-management/commit/0b7d5cd5a884f003b189fe895a3812003c907d7e))
* Cosmetics ([`2673ded8`](https://github.com/rabbitmq/rabbitmq-management/commit/2673ded87b67d22bffe03185912608e2b5d72206))
* Merge pull request #721 from rabbitmq/highlight-leading-and-trailing-whitespace-in-names ([`b435c496`](https://github.com/rabbitmq/rabbitmq-management/commit/b435c496a67e99764b5c8b055e7667bb0b5e3ca0))
* Remove jQuery Migrate plugin ([`622a4cac`](https://github.com/rabbitmq/rabbitmq-management/commit/622a4cace71f4b1a51d7ff03db9078184bc4d181))
* Merge pull request #719 from rabbitmq/rabbitmq-management-714 ([`cd1e6284`](https://github.com/rabbitmq/rabbitmq-management/commit/cd1e6284fde634adea422685b6149dfc13ff2391))
* Merge pull request #718 from rabbitmq/rabbitmq-management-711-part-two ([`6363265b`](https://github.com/rabbitmq/rabbitmq-management/commit/6363265bfe4de921a76274de4bf24ffd6534b8ee))
* Merge pull request #716 from rabbitmq/rabbitmq-management-715 ([`34e75260`](https://github.com/rabbitmq/rabbitmq-management/commit/34e752600617eeb2f30dba479bec8be51373167d))
* feature-flags.ejs: Center `Enable`button in the column ([`0c3d0b44`](https://github.com/rabbitmq/rabbitmq-management/commit/0c3d0b447f7012e31d10e254571fb7a8c0f6690d))
* Add a new admin panel to list and enable feature flags ([`e0dc1139`](https://github.com/rabbitmq/rabbitmq-management/commit/e0dc11394758db9daf5b2e8a80afba2d3e4a287c))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.7.16`:

* Merge pull request #32 from rabbitmq/rabbitmq-shovel-management-35-refresh-link-prefix ([`4237289`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/4237289b3871adcd5fcf15d73f3bd3d20e3fa2ba))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.16`:

* Merge pull request #38 from rabbitmq/rabbitmq-shovel-management-37 ([`33e0005`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/33e0005395e8bfe6cceafbb78618656ece001b51))
* Merge pull request #36 from rabbitmq/rabbitmq-shovel-management-35-refresh-link-prefix ([`0284d47`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/0284d47f6c9a4c5e2091bbf890dbfb390e3baeef))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.16`:

* RabbitMQ 3.6.x has long been out of support ([`79b6960`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/79b6960df904d044618ba88e45152c40b804f43b))
* README edits to match rabbitmq-web-stomp ([`3cf5896`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3cf5896821376c4e34f02968a2eae4a327954c90))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.16`:

* RabbitMQ 3.6.x has long been out of support ([`76a41aa`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/76a41aad76690896b1c25143f5a44aef2e4901d2))
* README edits ([`2a1c7de`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/2a1c7deac20d8dfc203962deee0d0a72025ae5d5))
* Update README.md (cherry picked from commit fdace7d6d661f44588f0afcc9f282e063cdd4eb0) ([`3a3901b`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3a3901b8f8defb02811a1eccbe76b310a36891a3))
* Update README.md ([`cad1ac3`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/cad1ac3b784731d7a4a624441ba79c46c0f39459))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.16`:

* Add package changelog entries for 3.7.17-rc.3 ([`69a7bdb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/69a7bdb240ca9aab6f62e56c3c468cdf0de2d1a4))
* Add package changelog entries for 3.7.17-rc.2 ([`dc715e8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/dc715e83b7d92d51d37fd2f70a992f490347ae17))
* Add package changelog entries for 3.7.17-rc.1 ([`366fbae`](https://github.com/rabbitmq/rabbitmq-server-release/commit/366fbae73a0bf71755540af26470238be6840d01))
* Add package changelog entries for 3.7.17-beta.1 ([`8483cc5`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8483cc59ca9e58e087716cdaae5abf9b4a34b0df))
