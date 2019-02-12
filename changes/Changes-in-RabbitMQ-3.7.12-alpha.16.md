# Changes since RabbitMQ 3.7.12-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.12-rc.1`:

* fix whitespaces ([`6f5c190`](https://github.com/rabbitmq/rabbitmq-common/commit/6f5c190a58660c87c61d866f566c0658317a7b66))
* rabbit_log_ldap external sink was added ([`bfccdb1`](https://github.com/rabbitmq/rabbitmq-common/commit/bfccdb10351444c8b61311f45d66abbb7b495759))
* Handle empty binary payload when delivering message ([`96735aa`](https://github.com/rabbitmq/rabbitmq-common/commit/96735aa85df2cb37f8c8f3ab3873aae77816be58))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12-rc.2`:

* rabbitmq-diagnostics(8): wording ([`37fbc130b`](https://github.com/rabbitmq/rabbitmq-server/commit/37fbc130be5bb9963db65ac0b52a92d3f8267e2f))
* rabbitmq.conf.example: minor edits ([`b4c1d09ac`](https://github.com/rabbitmq/rabbitmq-server/commit/b4c1d09acbb56594f297b930e0998b772f225729))
* Default num_acceptors.ssl is 10 ([`2c31b3b7a`](https://github.com/rabbitmq/rabbitmq-server/commit/2c31b3b7ac0df9ebbc678b0e1c5ca47d1cbd0753))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.11`:

* Fixed typo ([`9077b95`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9077b955efbf0b690778fd24c0d52c810ccf701f))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.12-rc.1`:

* Drive by change: use a Bionic VM to run OpenLDAP for tests ([`78909e9`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/78909e9e9b54cb5da3b345db74120ed45d57a689))
* Drive by change: Lager adds a trailing new line ([`b30bced`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b30bced93b5d36ce734b5059d81be01ce527d378))
* replace rabbit_log by rabbit_log_ldap ([`231e652`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/231e652cd48a8602142dc0e046c648f84a551da7))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.12-rc.1`:

* Wording ([`313ad34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/313ad34a584abc1ef12fc6ddfa4c0d1b48a261dd))
* Handle duplicate CONNECT frame ([`d445654`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d445654d08274f1ad1ef81453c80523885601f46))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.12-rc.2`:

* Add tests to for AMQP1.0 shovel message properties parsing. ([`14f0e83`](https://github.com/rabbitmq/rabbitmq-shovel/commit/14f0e8347c7e4fd8ce4bb339e992e4e801aedd04))
* Fix error when trying to set properties for AMQP 1.0 ([`b647d07`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b647d0771457f60671b605bf8a05c0f88e80c1e8))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.12-rc.2`:

* Use rabbit_mgmt_util:read_complete_body/1 in several more places ([`5d5857b4`](https://github.com/rabbitmq/rabbitmq-management/commit/5d5857b46fa37b65d445d68f84fdf34eca26df2b))
* Consume request body in full ([`b2422ee6`](https://github.com/rabbitmq/rabbitmq-management/commit/b2422ee6903add6863535256d4100db953116401))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.12-rc.2`:

* Use more parameters in the HTTP API tests to create AMQP1.0 shovels. ([`3a8f756`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3a8f756a084b07a477f5436b357cb0c1ed5f8350))

# Changes since RabbitMQ 3.7.11

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.11`:

* fix whitespaces ([`6f5c190`](https://github.com/rabbitmq/rabbitmq-common/commit/6f5c190a58660c87c61d866f566c0658317a7b66))
* rabbit_log_ldap external sink was added ([`bfccdb1`](https://github.com/rabbitmq/rabbitmq-common/commit/bfccdb10351444c8b61311f45d66abbb7b495759))
* Handle empty binary payload when delivering message ([`96735aa`](https://github.com/rabbitmq/rabbitmq-common/commit/96735aa85df2cb37f8c8f3ab3873aae77816be58))
* Fix many Dialyzer warnings ([`484295f`](https://github.com/rabbitmq/rabbitmq-common/commit/484295fbd340ee278aa58f587ea584e92aa684ab))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.11`:

* rabbitmq-diagnostics(8): wording ([`37fbc130b`](https://github.com/rabbitmq/rabbitmq-server/commit/37fbc130be5bb9963db65ac0b52a92d3f8267e2f))
* rabbitmq.conf.example: minor edits ([`b4c1d09ac`](https://github.com/rabbitmq/rabbitmq-server/commit/b4c1d09acbb56594f297b930e0998b772f225729))
* Default num_acceptors.ssl is 10 ([`2c31b3b7a`](https://github.com/rabbitmq/rabbitmq-server/commit/2c31b3b7ac0df9ebbc678b0e1c5ca47d1cbd0753))
* Update unit_log_config_SUITE now that we have an LDAP sink ([`937e4ce3e`](https://github.com/rabbitmq/rabbitmq-server/commit/937e4ce3e91ccf75329fb9b75b71bf46877f5934))
* rabbitmq-diagnostics(8): format examples correctly ([`7fe42d047`](https://github.com/rabbitmq/rabbitmq-server/commit/7fe42d047224a70b70fe8fdaeab835f69c16c634))
* New man page: rabbitmq-diagnostics(8) ([`ed4f058e7`](https://github.com/rabbitmq/rabbitmq-server/commit/ed4f058e78aac0b52dc0223f48ab55099fe36392))
* Actually help exits successfully ([`4e7b6249c`](https://github.com/rabbitmq/rabbitmq-server/commit/4e7b6249c7ce00e68c9424284d4fdfc966646d65))
* rabbitmq-diagnostics man page WIP ([`550ffb9db`](https://github.com/rabbitmq/rabbitmq-server/commit/550ffb9dbbcd0527d6ba44733fcac8210f55ba58))
* Wording ([`d4d90c9b4`](https://github.com/rabbitmq/rabbitmq-server/commit/d4d90c9b48057e8d68f07a0b417c857d9956e3fd))
* rabbitmqctl(8) WIP ([`e6aed34ea`](https://github.com/rabbitmq/rabbitmq-server/commit/e6aed34ea15f8336a7ca6f3a427c09172762f148))
* rabbitmq-diagnostics(8) WIP ([`a70a37656`](https://github.com/rabbitmq/rabbitmq-server/commit/a70a37656b736533c81a0ff970bd7a7ffbf54db4))
* While at it, update the PR template as well ([`59a4f6c6e`](https://github.com/rabbitmq/rabbitmq-server/commit/59a4f6c6e0d9e363f4b0c2100ae222258a2b9bc0))
* Wording ([`66b789de1`](https://github.com/rabbitmq/rabbitmq-server/commit/66b789de1c45a34f915da04f536f20d3824cb1ea))
* fix template because variable-width font is used ([`7a8b36edd`](https://github.com/rabbitmq/rabbitmq-server/commit/7a8b36eddb8f5f838cf5029b065f4ad427323c5e))
* Make the GitHub issue template shorter and more to the point ([`5ce2a53eb`](https://github.com/rabbitmq/rabbitmq-server/commit/5ce2a53ebf055c5339fe701d311b890004e79351))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.11`:

* Fixed typo ([`9077b95`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/9077b955efbf0b690778fd24c0d52c810ccf701f))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.11`:

* Drive by change: use a Bionic VM to run OpenLDAP for tests ([`78909e9`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/78909e9e9b54cb5da3b345db74120ed45d57a689))
* Drive by change: Lager adds a trailing new line ([`b30bced`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b30bced93b5d36ce734b5059d81be01ce527d378))
* replace rabbit_log by rabbit_log_ldap ([`231e652`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/231e652cd48a8602142dc0e046c648f84a551da7))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.11`:

* Wording ([`313ad34`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/313ad34a584abc1ef12fc6ddfa4c0d1b48a261dd))
* Handle duplicate CONNECT frame ([`d445654`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d445654d08274f1ad1ef81453c80523885601f46))
* Formatting ([`668809b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/668809b78004675b61f8898e8a9a8bb0efcde6ff))
* Handle socket write failures and log them ([`52dbaae`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/52dbaae254ce64bc905957f743d6cf080eb3bd68))
* Cosmetics ([`cce7f25`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cce7f2534d6bce48d47790ba1c10d97dba4e821d))
* New tests for retainer translation. ([`fb66b0f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/fb66b0f820ea2cb9e09f02bd9266dd05214e1d7e))
* Use translation for retained messages. ([`84bc848`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/84bc84816efad952dfdc2c7c229bd8244cc38a97))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.11`:

* Add tests to for AMQP1.0 shovel message properties parsing. ([`14f0e83`](https://github.com/rabbitmq/rabbitmq-shovel/commit/14f0e8347c7e4fd8ce4bb339e992e4e801aedd04))
* Fix error when trying to set properties for AMQP 1.0 ([`b647d07`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b647d0771457f60671b605bf8a05c0f88e80c1e8))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.11`:

* Use rabbit_mgmt_util:read_complete_body/1 in several more places ([`5d5857b4`](https://github.com/rabbitmq/rabbitmq-management/commit/5d5857b46fa37b65d445d68f84fdf34eca26df2b))
* Consume request body in full ([`b2422ee6`](https://github.com/rabbitmq/rabbitmq-management/commit/b2422ee6903add6863535256d4100db953116401))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.11`:

* Use more parameters in the HTTP API tests to create AMQP1.0 shovels. ([`3a8f756`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3a8f756a084b07a477f5436b357cb0c1ed5f8350))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.11`:

* Add package changelog entries for 3.7.12-rc.2 ([`9d9fcfc`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9d9fcfce6f0c332b735b7730ba0901c5d7c5046b))
* Add package changelog entries for 3.7.12-rc.1 ([`fe38c49`](https://github.com/rabbitmq/rabbitmq-server-release/commit/fe38c49351a864025c3df02c869e302894ed28e0))
