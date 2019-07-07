# Changes since RabbitMQ 3.7.16-rc.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.16-rc.3`:

* rabbitmq-mix.mk: Moved to rabbitmq-server-release ([`845049e`](https://github.com/rabbitmq/rabbitmq-common/commit/845049e57302b72eb07857c441a1dca5432983de))
* rabbitmq-*test.mk: Fix latest regressions on our side w.r.t *-on-concourse ([`a3a809f`](https://github.com/rabbitmq/rabbitmq-common/commit/a3a809f3861aec3f0ae8d4dbab5adf3e866280c1))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.16-rc.3`:

* Merge pull request #2047 from rabbitmq/rabbitmq_cli_log_commands ([`8c4d0ef2e`](https://github.com/rabbitmq/rabbitmq-server/commit/8c4d0ef2ec33b8fbf3c9430346e4d24dd539f1d1))
* channel_source_SUITE: Wait for server channel ([`a1a904a3f`](https://github.com/rabbitmq/rabbitmq-server/commit/a1a904a3f435b1f26e6e08795d0da8cf79f7ac60))
* fixup ([`21da95af9`](https://github.com/rabbitmq/rabbitmq-server/commit/21da95af9894159d9be44141cfaea4733bada7f5))
* Merge pull request #2049 from rabbitmq/pt-166962656-stats-failure-38-lre ([`e4bac3a81`](https://github.com/rabbitmq/rabbitmq-server/commit/e4bac3a819e7f1b969388bb33a45dac258876296))
* fix cleanup of exclusive queues in case of restart or partition ([`8cc35f639`](https://github.com/rabbitmq/rabbitmq-server/commit/8cc35f639aacb39f2372df67d336bdcf74ca0ef6))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.16-rc.3`:

* Merge branch 'd21d3q-master' ([`77adb24`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/77adb241f6a50f2b28c86e6c335a3d3d07633092))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.16-rc.3`:

* Merge pull request #81 from rabbitmq/pt-166962656-stats-failure-38-lre ([`3346534`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3346534c5f03c34bc2534350b727ad8dcabf6a4d))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.16-rc.3`:

* rabbitmq-mix.mk: Still set `$HOME` in addition to `$MIX_HOME` ([`43a2864`](https://github.com/rabbitmq/rabbitmq-server-release/commit/43a286476ecf54e405866550c03f97af8c800743))
* rabbitmq-mix.mk: Set `$MIX_HOME` instead of `$HOME` ([`481a177`](https://github.com/rabbitmq/rabbitmq-server-release/commit/481a1777f3b3b8bae10b023b5c8f810031191aff))
* packaging: Set `$XDG_*_HOME` variables on Make command lines ([`1c8ddcc`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1c8ddcc51965e2c21a206ba187016f723cb92f51))
* rabbitmq-mix.mk: Ensure `$HOME` does not come from the command line ([`74058bb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/74058bbbe7d6088a8ca1c8f86f2931ddb8ff6f29))
* packaging/generic-unix: Make tarball suffix configurable ([`a8496ac`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a8496ac401e0eae579d9b43c88950bd9b7af3705))
* packaging: Set `$HOME` on Make command lines ([`058348d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/058348dc0e9eb1abf7319164339346d583d444b1))
* packaging: Log Elixir version before compiling ([`76bae9f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/76bae9f8eabf3c34d09acb64e336ede2d80087af))
* Add package changelog entries for 3.7.16-beta.1 ([`f59673d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f59673da5eb324c8a20bfa11909f366a7b59c67a))

# Changes since RabbitMQ 3.7.15

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.15`:

* rabbitmq-mix.mk: Moved to rabbitmq-server-release ([`845049e`](https://github.com/rabbitmq/rabbitmq-common/commit/845049e57302b72eb07857c441a1dca5432983de))
* rabbitmq-*test.mk: Fix latest regressions on our side w.r.t *-on-concourse ([`a3a809f`](https://github.com/rabbitmq/rabbitmq-common/commit/a3a809f3861aec3f0ae8d4dbab5adf3e866280c1))
* Merge pull request #329 from rabbitmq/rabbitmq-server-2030 ([`629d808`](https://github.com/rabbitmq/rabbitmq-common/commit/629d8082909e3cc98bd7b19534bf592f45ae3c84))
* Merge pull request #328 from rabbitmq/rabbitmq-shovel-60 ([`34e48f9`](https://github.com/rabbitmq/rabbitmq-common/commit/34e48f9b2dcbc14feebd75e3f8a76023fb5ff0b4))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.15`:

* Merge pull request #2047 from rabbitmq/rabbitmq_cli_log_commands ([`8c4d0ef2e`](https://github.com/rabbitmq/rabbitmq-server/commit/8c4d0ef2ec33b8fbf3c9430346e4d24dd539f1d1))
* channel_source_SUITE: Wait for server channel ([`a1a904a3f`](https://github.com/rabbitmq/rabbitmq-server/commit/a1a904a3f435b1f26e6e08795d0da8cf79f7ac60))
* fixup ([`21da95af9`](https://github.com/rabbitmq/rabbitmq-server/commit/21da95af9894159d9be44141cfaea4733bada7f5))
* Merge pull request #2049 from rabbitmq/pt-166962656-stats-failure-38-lre ([`e4bac3a81`](https://github.com/rabbitmq/rabbitmq-server/commit/e4bac3a819e7f1b969388bb33a45dac258876296))
* fix cleanup of exclusive queues in case of restart or partition ([`8cc35f639`](https://github.com/rabbitmq/rabbitmq-server/commit/8cc35f639aacb39f2372df67d336bdcf74ca0ef6))
* Replace spaces by underscores when forging module name ([`5316f7659`](https://github.com/rabbitmq/rabbitmq-server/commit/5316f765907a7db8724a632f02872c6a92e6ede7))
* Merge pull request #1982 from rabbitmq/rabbitmq_prelaunch_ipv6 ([`f3de582a9`](https://github.com/rabbitmq/rabbitmq-server/commit/f3de582a935d686ce9610c8a0103761dd2c57a1a))
* Merge pull request #2034 from rabbitmq/rabbitmq-server-2030 ([`22f34d5ea`](https://github.com/rabbitmq/rabbitmq-server/commit/22f34d5ea40f1d327fc23db4f6e99524c6f52036))
* Merge pull request #2033 from rabbitmq/rabbitmq-cli-330 ([`71e830fa9`](https://github.com/rabbitmq/rabbitmq-server/commit/71e830fa90b3d67bc00deb3f2e602da8a94104ae))
* Merge pull request #2031 from rabbitmq/rabbitmq-shovel-60 ([`e4960d3ba`](https://github.com/rabbitmq/rabbitmq-server/commit/e4960d3bada243c8c2fa3bb252a3420ce63c8c65))
* Reject a message before discarding it from BQ. ([`7399b798f`](https://github.com/rabbitmq/rabbitmq-server/commit/7399b798f56f7fa9b9e5b19f71bc5d7ec9382494))
* Head message timestamp: make the test more robust ([`b15d151b6`](https://github.com/rabbitmq/rabbitmq-server/commit/b15d151b6b3268176b7896969db7a5b692a5b89a))
* Reference a public IPv4 that has a PTR record ([`6c6ff7ef8`](https://github.com/rabbitmq/rabbitmq-server/commit/6c6ff7ef8e55800460df4e1563b2086f8562c783))
* Merge pull request #2018 from rabbitmq/rabbitmq-cli-302 ([`8abcd89ad`](https://github.com/rabbitmq/rabbitmq-server/commit/8abcd89ad483fafd420008c7ebfb0455ef6ff6ea))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.15`:

* Merge branch 'd21d3q-master' ([`77adb24`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/77adb241f6a50f2b28c86e6c335a3d3d07633092))
* Update error message in the assertion ([`e17ad0a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e17ad0a210ad3fb219591e8b45a8fe2f032224dc))
* Error message wording ([`3036c49`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3036c49f43076aa0efdfbfe8970024ccfec19a83))
* Merge pull request #91 from mentels/do-not-error-on-deny-from-http-server ([`d2d1a45`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d2d1a4520900718e3c9a4df9df6ca4221c90acfd))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.15`:

* Merge pull request #61 from rabbitmq/rabbitmq-shovel-60 ([`6c0070c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6c0070cfbda30ccd9c36d6444fbe42dbe209241b))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.15`:

* Merge pull request #72 from rabbitmq/rabbitmq-trust-store-69 ([`16a3d00`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/16a3d00e215caa738f2d39524169e19217ace7cb))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.15`:

* Merge pull request #81 from rabbitmq/pt-166962656-stats-failure-38-lre ([`3346534`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3346534c5f03c34bc2534350b727ad8dcabf6a4d))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.15`:

* Merge pull request #711 from rabbitmq/definitions_import_timeout ([`b0472381`](https://github.com/rabbitmq/rabbitmq-management/commit/b04723811e4495a7c8f5626b29a9176cb183dd02))
* Merge pull request #710 from rabbitmq/multiple_definitions_import_error ([`7013f96e`](https://github.com/rabbitmq/rabbitmq-management/commit/7013f96e172222089258962affd63b08ebf78c22))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.15`:

* Add connection info module ([`853b633`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/853b63355948e6789d6fb47830f74dbe70b1fd5b))
* Merge pull request #56 from rabbitmq/rabbitmq-web-mqtt-55 ([`ae53175`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/ae53175908ac34518ceb0a63c7ff6a7921eae1c4))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.15`:

* Merge pull request #114 from rabbitmq/rabbitmq-web-stomp-113 ([`62edc40`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/62edc40af03ee91b806f883d830e0765026eb716))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.15`:

* rabbitmq-mix.mk: Still set `$HOME` in addition to `$MIX_HOME` ([`43a2864`](https://github.com/rabbitmq/rabbitmq-server-release/commit/43a286476ecf54e405866550c03f97af8c800743))
* rabbitmq-mix.mk: Set `$MIX_HOME` instead of `$HOME` ([`481a177`](https://github.com/rabbitmq/rabbitmq-server-release/commit/481a1777f3b3b8bae10b023b5c8f810031191aff))
* packaging: Set `$XDG_*_HOME` variables on Make command lines ([`1c8ddcc`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1c8ddcc51965e2c21a206ba187016f723cb92f51))
* rabbitmq-mix.mk: Ensure `$HOME` does not come from the command line ([`74058bb`](https://github.com/rabbitmq/rabbitmq-server-release/commit/74058bbbe7d6088a8ca1c8f86f2931ddb8ff6f29))
* packaging/generic-unix: Make tarball suffix configurable ([`a8496ac`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a8496ac401e0eae579d9b43c88950bd9b7af3705))
* packaging: Set `$HOME` on Make command lines ([`058348d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/058348dc0e9eb1abf7319164339346d583d444b1))
* packaging: Log Elixir version before compiling ([`76bae9f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/76bae9f8eabf3c34d09acb64e336ede2d80087af))
* Add package changelog entries for 3.7.16-beta.1 ([`f59673d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f59673da5eb324c8a20bfa11909f366a7b59c67a))
* Add package changelog entries for 3.7.16-rc.3 ([`e3806f1`](https://github.com/rabbitmq/rabbitmq-server-release/commit/e3806f14bfdb04881ca74f5cfd86f949113bb9f1))
* Revert "Manual change log updates for 3.7.16~rc.1" ([`7f9f6f7`](https://github.com/rabbitmq/rabbitmq-server-release/commit/7f9f6f76fb1097574c4083dbee486dc050399b21))
* Manual change log updates for 3.7.16~rc.1 ([`79df744`](https://github.com/rabbitmq/rabbitmq-server-release/commit/79df744a649e7de74d2f23b6f0e53eb07e1efc99))
* Revert "Add package changelog entries for 3.7.16-beta.1" ([`3ade5e2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3ade5e2fe9a605e46266910d81ff47e124a4290e))
* Add package changelog entries for 3.7.16-beta.1 ([`f9d907d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f9d907db1d9339bf98dc74fe6c23914c085dffa1))
* Merge pull request #104 from walro/patch-1 ([`ce85230`](https://github.com/rabbitmq/rabbitmq-server-release/commit/ce8523073bd064e642ba3cc99dc6ca6b38f7a0a0))
