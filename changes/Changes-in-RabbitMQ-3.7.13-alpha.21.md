# Changes since RabbitMQ 3.7.13-rc.2

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.13-rc.2`:

* Fix rabbit_pbe for OTP-22 ([`2cb748b`](https://github.com/rabbitmq/rabbitmq-common/commit/2cb748b68d4046f6832a9eb72683e2583da86178))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.13-rc.2`:

* Add roundtrip to 091 test ([`7a8ee4d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/7a8ee4de5c03c71fd90c26316c7c5ede74004dbd))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.13-rc.2`:

* v3.7.x backport ([`9870352`](https://github.com/rabbitmq/rabbitmq-federation/commit/9870352765cfbc894dd2cd1cc241dd082f2a154d))
* Merge pull request #85 from rabbitmq/mk-idempotent-rabbit_federation_exchange_link_sup_sup ([`fc3bf93`](https://github.com/rabbitmq/rabbitmq-federation/commit/fc3bf939c9a942ceb69d0c63c6c48b5acb67b0a0))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.13-rc.2`:

* Merge pull request #75 from rabbitmq/management_terminated_queue_status ([`9233c31`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9233c317f4020640a7a819d95aadd74bf3012a75))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.13-rc.2`:

* Merge pull request #670 from rabbitmq/rabbitmq-management-666-docs ([`e4ec8457`](https://github.com/rabbitmq/rabbitmq-management/commit/e4ec84571903bad793210b49a7a84240986907a4))
* Merge pull request #669 from rabbitmq/remove-unused-put-from-vhost-limits-endpoint ([`59110905`](https://github.com/rabbitmq/rabbitmq-management/commit/591109053af23f57210f79e3fa5a0d6a44aa0655))
* Merge pull request #668 from rabbitmq/rabbitmq-management-667 ([`1807aa12`](https://github.com/rabbitmq/rabbitmq-management/commit/1807aa121c09a8afa1aab1d8177115eb4ef981e0))
* Merge pull request #664 from rabbitmq/management_terminated_queue_status ([`2abe8c04`](https://github.com/rabbitmq/rabbitmq-management/commit/2abe8c048c4abec60b3d41c66b72cb67e1618f76))
* Change stats merge function to concatenat strings ([`ac57af55`](https://github.com/rabbitmq/rabbitmq-management/commit/ac57af558f15ff9f8432ae3dba4b51b8c605d118))

# Changes since RabbitMQ 3.7.12

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.12`:

* Fix rabbit_pbe for OTP-22 ([`2cb748b`](https://github.com/rabbitmq/rabbitmq-common/commit/2cb748b68d4046f6832a9eb72683e2583da86178))
* Introduce rabbit_runtime:gc_all_processes/0 ([`a94a7b5`](https://github.com/rabbitmq/rabbitmq-common/commit/a94a7b5f06b1f7749bc1cb04d74023b12635cf4a))
* Try to make node name mismatch message clearer, provide a hint ([`503b841`](https://github.com/rabbitmq/rabbitmq-common/commit/503b84111fc1d7b35ab956c9847fb32ab4174b8b))
* Fix additional Dialyzer errors ([`57604f8`](https://github.com/rabbitmq/rabbitmq-common/commit/57604f8f133994db241939cc7ec12c1275ef0f03))
* Fix errors reported by Dialyzer ([`1285d48`](https://github.com/rabbitmq/rabbitmq-common/commit/1285d485e58f943d4445cae2a2a2c203e0b521a7))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12`:

* Merge pull request #1902 from rabbitmq/rabbitmq-server-1901 ([`a124288c1`](https://github.com/rabbitmq/rabbitmq-server/commit/a124288c12d9687aa995317ce3ad1b2962e67952))
* Remove file added by mistake ([`20160cf2f`](https://github.com/rabbitmq/rabbitmq-server/commit/20160cf2f23cbbe4787fe9096b9bde9c2674ac7e))
* Merge pull request #1898 from rabbitmq/defend-conn-created-tracking ([`147731601`](https://github.com/rabbitmq/rabbitmq-server/commit/14773160122937d5025f971ad1714cc7911f6b70))
* rabbitmq-env: Pass remote node name ro child rabbitmqctl(8) ([`815b182c0`](https://github.com/rabbitmq/rabbitmq-server/commit/815b182c056b861879eae9fe2478ccce60c210a2))
* Update rabbit_peer_discovery.erl ([`fd72f6e12`](https://github.com/rabbitmq/rabbitmq-server/commit/fd72f6e120575d0aadadbe29eaf2270c1b92552a))
* Fix additional Dialyzer errors ([`187f5967f`](https://github.com/rabbitmq/rabbitmq-server/commit/187f5967fd34d8e270b0c61e6ca999c8f0538234))
* Improve queue index migration ([`cef66a334`](https://github.com/rabbitmq/rabbitmq-server/commit/cef66a33407141076d2a9c9a33aa2ebb8c5b67d5))
* Fix errors reported by Dialyzer ([`5f9aff606`](https://github.com/rabbitmq/rabbitmq-server/commit/5f9aff606338c263fd46c8a2381e952a8a34fdd8))
* add test for 'network' type arbitrary channel sources ([`88f6a891f`](https://github.com/rabbitmq/rabbitmq-server/commit/88f6a891fdac6e95f992c200e95a90684837480a))
* store and retrieve channel source from state ([`8f70a505c`](https://github.com/rabbitmq/rabbitmq-server/commit/8f70a505c41494e1e11bf895af3d8ca179a47c2b))
* Introduce originating source to channels, to help avoid synchronous channel requests back to the connection process ([`e6fed3326`](https://github.com/rabbitmq/rabbitmq-server/commit/e6fed3326b323276e38507128cc7974afc5dec3b))
* Fix a spec that caused two warnings ([`e592adc52`](https://github.com/rabbitmq/rabbitmq-server/commit/e592adc52685a73629ec1cea6073daa98fb1a846))
* Fix more Dialyzer warnings ([`d8a6dacdf`](https://github.com/rabbitmq/rabbitmq-server/commit/d8a6dacdff1e4199a6808f43cf464b30cd125f61))
* Remove commented out code ([`a3233ed67`](https://github.com/rabbitmq/rabbitmq-server/commit/a3233ed673236024c81db6809a6442d701373c4f))
* Fix many Dialyzer warnings ([`cdb438917`](https://github.com/rabbitmq/rabbitmq-server/commit/cdb4389178cf95c749993b4063e99ea92a0aeedc))
* Merge pull request #1888 from rabbitmq/rabbitmq-server-1887 ([`bd46898b5`](https://github.com/rabbitmq/rabbitmq-server/commit/bd46898b5923c92873f4b9ff0c3ac9df3cb0a1aa))
* Revert "Merge pull request #1888 from rabbitmq/rabbitmq-server-1887" ([`89c293dff`](https://github.com/rabbitmq/rabbitmq-server/commit/89c293dff9d2f60e173ca536802186daa78564c0))
* Merge pull request #1888 from rabbitmq/rabbitmq-server-1887 ([`70ced1b7c`](https://github.com/rabbitmq/rabbitmq-server/commit/70ced1b7c8ceeb2dadd7cf72632d65a5dd52a05e))
* Revert error handling removal for backwards compatibility. ([`42dcc9557`](https://github.com/rabbitmq/rabbitmq-server/commit/42dcc9557e86021f504096b6c72b5fc20301dfbf))
* Do not fail on bind/unbind operations if the binding records are inconsistent. ([`e653f5007`](https://github.com/rabbitmq/rabbitmq-server/commit/e653f5007768760f0ddd45f610e3b34466b3a1c9))
* Cosmetics, reduce delta with master ([`a38d77187`](https://github.com/rabbitmq/rabbitmq-server/commit/a38d77187ded3055c2ba46f6f9cb1d733849b641))
* Filter duplicate default exchange binding in `rabbit_binding:list_for_destination/1` ([`f4a893e28`](https://github.com/rabbitmq/rabbitmq-server/commit/f4a893e281c53b40d7133cf783ddd40456403fe3))
* Recover bindings for all durable queues including failed to recover ([`02d88dfd4`](https://github.com/rabbitmq/rabbitmq-server/commit/02d88dfd4e0641e7e8b5e00f4dbc903c589bc32e))
* Backport implicit bindings for forward-compatibility with 3.8. ([`501027a0d`](https://github.com/rabbitmq/rabbitmq-server/commit/501027a0d74e6c63914e49efa84e1c0ea65d17a9))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.12`:

* Provide scheme defualts when parsing URIs ([`22ed0c5`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/22ed0c548b16851eaaee625cb67faaa5aa24081c))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.7.12`:

* Add roundtrip to 091 test ([`7a8ee4d`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/7a8ee4de5c03c71fd90c26316c7c5ede74004dbd))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.12`:

* README updates ([`731befa`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/731befaaeabdc8a04c2d56d67fcf1aa2f6556a37))
* Post space-separated tags, add tests ([`1055031`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/10550310f60a2c9f2bf58c5e49321e1d33023674))
* Bump Spring Boot dependency ([`03172cf`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/03172cf2e3d48646152f0b9eb14f66162aaf899f))
* Pass tags to http backends ([`95a8ae1`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/95a8ae11b7a87b65fcbb8594972cd259a8a78ec8))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.12`:

* v3.7.x backport ([`9870352`](https://github.com/rabbitmq/rabbitmq-federation/commit/9870352765cfbc894dd2cd1cc241dd082f2a154d))
* Merge pull request #85 from rabbitmq/mk-idempotent-rabbit_federation_exchange_link_sup_sup ([`fc3bf93`](https://github.com/rabbitmq/rabbitmq-federation/commit/fc3bf939c9a942ceb69d0c63c6c48b5acb67b0a0))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.12`:

* Fixed rabbitmq-plugins link ([`270beb5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/270beb5124ed5548902e8fdea046dfca02bee2a5))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.12`:

* Merge pull request #70 from rabbitmq/rabbitmq-trust-store-68 ([`b43268d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b43268da49278f2caa287aa6adaba7adbf67518f))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.12`:

* Merge pull request #75 from rabbitmq/management_terminated_queue_status ([`9233c31`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/9233c317f4020640a7a819d95aadd74bf3012a75))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.12`:

* Merge pull request #670 from rabbitmq/rabbitmq-management-666-docs ([`e4ec8457`](https://github.com/rabbitmq/rabbitmq-management/commit/e4ec84571903bad793210b49a7a84240986907a4))
* Merge pull request #669 from rabbitmq/remove-unused-put-from-vhost-limits-endpoint ([`59110905`](https://github.com/rabbitmq/rabbitmq-management/commit/591109053af23f57210f79e3fa5a0d6a44aa0655))
* Merge pull request #668 from rabbitmq/rabbitmq-management-667 ([`1807aa12`](https://github.com/rabbitmq/rabbitmq-management/commit/1807aa121c09a8afa1aab1d8177115eb4ef981e0))
* Merge pull request #664 from rabbitmq/management_terminated_queue_status ([`2abe8c04`](https://github.com/rabbitmq/rabbitmq-management/commit/2abe8c048c4abec60b3d41c66b72cb67e1618f76))
* Change stats merge function to concatenat strings ([`ac57af55`](https://github.com/rabbitmq/rabbitmq-management/commit/ac57af558f15ff9f8432ae3dba4b51b8c605d118))
* set channel source (as ?MODULE) for the rabbit_channel:handle_method/6 rpc call executed in rabbit_mgmt_util. ([`1934e04a`](https://github.com/rabbitmq/rabbitmq-management/commit/1934e04ab880a8a2ac3381086a1d6e3f620a5873))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.12`:

* Add package changelog entries for 3.7.13-rc.2 ([`fa1f166`](https://github.com/rabbitmq/rabbitmq-server-release/commit/fa1f1660089a9e4ed665d10b98d78d82a0182acb))
* Add package changelog entries for 3.7.13-rc.1 ([`50e8245`](https://github.com/rabbitmq/rabbitmq-server-release/commit/50e82452436a4000025474269672e8ac39581426))
* Add package changelog entries for 3.7.13-beta.1 ([`480815a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/480815a6836959aed93cfc5a6a666a11afafce22))
* Debian, RPM: Don't source `/etc/profile` in the `postinst` script ([`8397a4a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8397a4a796572ba66dd41464678f7197217a3bda))
