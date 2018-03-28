# Changes since RabbitMQ 3.7.4

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.4`:

* Check process before getting amqp_params ([`b220b4a`](https://github.com/rabbitmq/rabbitmq-common/commit/b220b4acbdda80bdc72d6ba0081c83213996c030))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.4`:

* Remove a test that need reworking to be more predictable ([`75d5193a3`](https://github.com/rabbitmq/rabbitmq-server/commit/75d5193a3f5d32038e3a3af45cc77e82793bdfcf))
* Improve background_gc docs in example config files ([`5f7b7cd66`](https://github.com/rabbitmq/rabbitmq-server/commit/5f7b7cd66b9c0274e7b0b52494f320da7b5798fb))
* Make is_booted function compatible with pre-3.7.4 remote nodes ([`4f3131053`](https://github.com/rabbitmq/rabbitmq-server/commit/4f3131053eb80d11787c4772e421507a653354cc))
* Check that default vhost is started on all nodes after restart ([`5d88f5a40`](https://github.com/rabbitmq/rabbitmq-server/commit/5d88f5a4064d310333f2a1df6253a76dd2aaee04))
* Compile from scratch ([`539ed2d97`](https://github.com/rabbitmq/rabbitmq-server/commit/539ed2d9708d70dd299d4e5cab4d61b7cb3157e9))
* Include current node to the to-start list ([`fb0f71b3e`](https://github.com/rabbitmq/rabbitmq-server/commit/fb0f71b3e5523e7a0f0e4348d44cc14f0bc1ebdc))
* Wording ([`06afc7fe3`](https://github.com/rabbitmq/rabbitmq-server/commit/06afc7fe367e2635221b96ec5081b811c5883211))
* Clarify ([`b7a756c5e`](https://github.com/rabbitmq/rabbitmq-server/commit/b7a756c5ec573c88582a8a713920b762b1cb2d4c))
* Test concurrent application start with no data. ([`854c89049`](https://github.com/rabbitmq/rabbitmq-server/commit/854c89049219d5c1cc954b952dd0f1305583f239))
* Do not try to start a vhost supervisors on not fully booted nodes. ([`1aa737b71`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa737b714595f219baf86bd2ddfe9bbf6730134))
* Add special case in handle_other for normal TCP port exit ([`fbddd66e9`](https://github.com/rabbitmq/rabbitmq-server/commit/fbddd66e964eaca136b8e3f147df7b9f3790fdce))
* Wording, compile from scratch ([`0e57c034e`](https://github.com/rabbitmq/rabbitmq-server/commit/0e57c034e31fe7f5ad6f05f144afa38f24a0676d))
* Make error message when refusing to delete non-empty message less radical. ([`e06da65ff`](https://github.com/rabbitmq/rabbitmq-server/commit/e06da65ff3f25ad622fcf777b0a8a146d2bcddbd))
* Force-delete queues, which have no live master or slave processes. ([`97db801ae`](https://github.com/rabbitmq/rabbitmq-server/commit/97db801ae37b610b69c232e2333daa3f6ce75b61))
* Check process before getting amqp_params ([`5b5b06be3`](https://github.com/rabbitmq/rabbitmq-server/commit/5b5b06be3b9dde1032d366744da653acbb444b61))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.4`:

* One more doco example ([`c82c0bc`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c82c0bc30f7e6dde6c1c9c3362c1099fc15a8d80))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.4`:

* README edits, references #65 ([`be097b2`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/be097b27f2436a4ba499699601ac6879577bfcb0))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.4`:

* Make it possible to configure TLS options via auth_ldap.ssl_options ([`353bed5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/353bed5852ad9a010dcb015b881a9971feac479f))
* Make it possible to configure group_lookup_base via new style config file ([`6828b45`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6828b45b20ea579e15fa066b28263face9b5f004))
* Ninja fix for #86 ([`a88e47b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a88e47bba8a84534052b91b6418b4e00ae3f0f41))
* Timeouts are in milliseconds ([`9df989d`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9df989d0cc302f30491bedd9ec5333eae7adc5d6))
* Change idle_timeout default to 300 seconds ([`61a1682`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/61a1682669b638e5947f06deebdcac5c314ecbf2))
* Recreate LDAP connection and retry on all TCP socket errors ([`ce033b8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ce033b8c7828088549d0b1cf00b078d147af5e84))
* Explain how to override LDAP server port for running tests locally ([`a6a5667`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a6a5667329937f50f65078f5b1c41e83d4facf61))
* Correct target directory path in Vagrantfile ([`96988c6`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96988c6b2c6b12fb8c684f283b53550d9969ad57))
* A more sensible TESTING.md ([`a86b412`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a86b41219939bd347ba888624dca26a00009a626))
* README-tests.md => TESTING.md ([`0c1f7e3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/0c1f7e3a7d7688962d26419d57dde246633b2443))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.4`:

* Don't depend on transient metrics; use the same counter as everywhere else ([`21ca6584`](https://github.com/rabbitmq/rabbitmq-management/commit/21ca6584ea01920b9a5968022f02bdbac6cad6db))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.4`:

* Add support for a listener configuration parameter that uses the cuttlefish ip datatype, and associated tests ([`080da9e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/080da9efe41c0fd0482dbdf209d07f75ba8a5ed0))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.4`:

* Remove an unused default key ([`bfb335d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/bfb335d2ac54965f68cdc8b2aaa8af59dfb6ec51))
* Begin updating schema tests ([`a360799`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/a360799809eb554dd00b945b11372747a6fa2bee))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.4`:

* Compute API endpoint TLD from configured region ([`7a7160f`](https://github.com/rabbitmq/rabbitmq-aws/commit/7a7160fbabf98f05c6d7f6c7d39ba8a7b1f1678b))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.4`:

* Makefile: Load Erlang.mk early plugins ([`e2d11ec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e2d11ec57a1f8296d4422d7539b3da2ea70b363b))
* Explain test prerequisites ([`d854598`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d854598e859b5e15e854abaf53f10caafa2da1cb))
* integration_SUITE: Initial cluster formation testsuite ([`320b29b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/320b29babd0ff55852813776484c6e25290a7e64))
* Take all hostnames from an `instancesSet` ([`d4a5141`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d4a51410b8f70c120657ad9923d9349d81edefcc))

# Changes since RabbitMQ 3.7.4

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.4`:

* Check process before getting amqp_params ([`b220b4a`](https://github.com/rabbitmq/rabbitmq-common/commit/b220b4acbdda80bdc72d6ba0081c83213996c030))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.4`:

* Remove a test that need reworking to be more predictable ([`75d5193a3`](https://github.com/rabbitmq/rabbitmq-server/commit/75d5193a3f5d32038e3a3af45cc77e82793bdfcf))
* Improve background_gc docs in example config files ([`5f7b7cd66`](https://github.com/rabbitmq/rabbitmq-server/commit/5f7b7cd66b9c0274e7b0b52494f320da7b5798fb))
* Make is_booted function compatible with pre-3.7.4 remote nodes ([`4f3131053`](https://github.com/rabbitmq/rabbitmq-server/commit/4f3131053eb80d11787c4772e421507a653354cc))
* Check that default vhost is started on all nodes after restart ([`5d88f5a40`](https://github.com/rabbitmq/rabbitmq-server/commit/5d88f5a4064d310333f2a1df6253a76dd2aaee04))
* Compile from scratch ([`539ed2d97`](https://github.com/rabbitmq/rabbitmq-server/commit/539ed2d9708d70dd299d4e5cab4d61b7cb3157e9))
* Include current node to the to-start list ([`fb0f71b3e`](https://github.com/rabbitmq/rabbitmq-server/commit/fb0f71b3e5523e7a0f0e4348d44cc14f0bc1ebdc))
* Wording ([`06afc7fe3`](https://github.com/rabbitmq/rabbitmq-server/commit/06afc7fe367e2635221b96ec5081b811c5883211))
* Clarify ([`b7a756c5e`](https://github.com/rabbitmq/rabbitmq-server/commit/b7a756c5ec573c88582a8a713920b762b1cb2d4c))
* Test concurrent application start with no data. ([`854c89049`](https://github.com/rabbitmq/rabbitmq-server/commit/854c89049219d5c1cc954b952dd0f1305583f239))
* Do not try to start a vhost supervisors on not fully booted nodes. ([`1aa737b71`](https://github.com/rabbitmq/rabbitmq-server/commit/1aa737b714595f219baf86bd2ddfe9bbf6730134))
* Add special case in handle_other for normal TCP port exit ([`fbddd66e9`](https://github.com/rabbitmq/rabbitmq-server/commit/fbddd66e964eaca136b8e3f147df7b9f3790fdce))
* Wording, compile from scratch ([`0e57c034e`](https://github.com/rabbitmq/rabbitmq-server/commit/0e57c034e31fe7f5ad6f05f144afa38f24a0676d))
* Make error message when refusing to delete non-empty message less radical. ([`e06da65ff`](https://github.com/rabbitmq/rabbitmq-server/commit/e06da65ff3f25ad622fcf777b0a8a146d2bcddbd))
* Force-delete queues, which have no live master or slave processes. ([`97db801ae`](https://github.com/rabbitmq/rabbitmq-server/commit/97db801ae37b610b69c232e2333daa3f6ce75b61))
* Check process before getting amqp_params ([`5b5b06be3`](https://github.com/rabbitmq/rabbitmq-server/commit/5b5b06be3b9dde1032d366744da653acbb444b61))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.4`:

* One more doco example ([`c82c0bc`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c82c0bc30f7e6dde6c1c9c3362c1099fc15a8d80))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.4`:

* README edits, references #65 ([`be097b2`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/be097b27f2436a4ba499699601ac6879577bfcb0))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.7.4`:

* Make it possible to configure TLS options via auth_ldap.ssl_options ([`353bed5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/353bed5852ad9a010dcb015b881a9971feac479f))
* Make it possible to configure group_lookup_base via new style config file ([`6828b45`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/6828b45b20ea579e15fa066b28263face9b5f004))
* Ninja fix for #86 ([`a88e47b`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a88e47bba8a84534052b91b6418b4e00ae3f0f41))
* Timeouts are in milliseconds ([`9df989d`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/9df989d0cc302f30491bedd9ec5333eae7adc5d6))
* Change idle_timeout default to 300 seconds ([`61a1682`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/61a1682669b638e5947f06deebdcac5c314ecbf2))
* Recreate LDAP connection and retry on all TCP socket errors ([`ce033b8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/ce033b8c7828088549d0b1cf00b078d147af5e84))
* Explain how to override LDAP server port for running tests locally ([`a6a5667`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a6a5667329937f50f65078f5b1c41e83d4facf61))
* Correct target directory path in Vagrantfile ([`96988c6`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96988c6b2c6b12fb8c684f283b53550d9969ad57))
* A more sensible TESTING.md ([`a86b412`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a86b41219939bd347ba888624dca26a00009a626))
* README-tests.md => TESTING.md ([`0c1f7e3`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/0c1f7e3a7d7688962d26419d57dde246633b2443))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.4`:

* Don't depend on transient metrics; use the same counter as everywhere else ([`21ca6584`](https://github.com/rabbitmq/rabbitmq-management/commit/21ca6584ea01920b9a5968022f02bdbac6cad6db))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.4`:

* Add support for a listener configuration parameter that uses the cuttlefish ip datatype, and associated tests ([`080da9e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/080da9efe41c0fd0482dbdf209d07f75ba8a5ed0))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.4`:

* Remove an unused default key ([`bfb335d`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/bfb335d2ac54965f68cdc8b2aaa8af59dfb6ec51))
* Begin updating schema tests ([`a360799`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/a360799809eb554dd00b945b11372747a6fa2bee))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.7.4`:

* Compute API endpoint TLD from configured region ([`7a7160f`](https://github.com/rabbitmq/rabbitmq-aws/commit/7a7160fbabf98f05c6d7f6c7d39ba8a7b1f1678b))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.7.4`:

* Makefile: Load Erlang.mk early plugins ([`e2d11ec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/e2d11ec57a1f8296d4422d7539b3da2ea70b363b))
* Explain test prerequisites ([`d854598`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d854598e859b5e15e854abaf53f10caafa2da1cb))
* integration_SUITE: Initial cluster formation testsuite ([`320b29b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/320b29babd0ff55852813776484c6e25290a7e64))
* Take all hostnames from an `instancesSet` ([`d4a5141`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d4a51410b8f70c120657ad9923d9349d81edefcc))
