# Changes since RabbitMQ 3.7.13-beta.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.12`:

* Introduce rabbit_runtime:gc_all_processes/0 ([`a94a7b5`](https://github.com/rabbitmq/rabbitmq-common/commit/a94a7b5f06b1f7749bc1cb04d74023b12635cf4a))
* Try to make node name mismatch message clearer, provide a hint ([`503b841`](https://github.com/rabbitmq/rabbitmq-common/commit/503b84111fc1d7b35ab956c9847fb32ab4174b8b))
* Fix additional Dialyzer errors ([`57604f8`](https://github.com/rabbitmq/rabbitmq-common/commit/57604f8f133994db241939cc7ec12c1275ef0f03))
* Fix errors reported by Dialyzer ([`1285d48`](https://github.com/rabbitmq/rabbitmq-common/commit/1285d485e58f943d4445cae2a2a2c203e0b521a7))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12`:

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

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.13-beta.1`:

* Fixed rabbitmq-plugins link ([`270beb5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/270beb5124ed5548902e8fdea046dfca02bee2a5))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.12`:

* Merge pull request #70 from rabbitmq/rabbitmq-trust-store-68 ([`b43268d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b43268da49278f2caa287aa6adaba7adbf67518f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.12`:

* set channel source (as ?MODULE) for the rabbit_channel:handle_method/6 rpc call executed in rabbit_mgmt_util. ([`1934e04a`](https://github.com/rabbitmq/rabbitmq-management/commit/1934e04ab880a8a2ac3381086a1d6e3f620a5873))

# Changes since RabbitMQ 3.7.12

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.12`:

* Introduce rabbit_runtime:gc_all_processes/0 ([`a94a7b5`](https://github.com/rabbitmq/rabbitmq-common/commit/a94a7b5f06b1f7749bc1cb04d74023b12635cf4a))
* Try to make node name mismatch message clearer, provide a hint ([`503b841`](https://github.com/rabbitmq/rabbitmq-common/commit/503b84111fc1d7b35ab956c9847fb32ab4174b8b))
* Fix additional Dialyzer errors ([`57604f8`](https://github.com/rabbitmq/rabbitmq-common/commit/57604f8f133994db241939cc7ec12c1275ef0f03))
* Fix errors reported by Dialyzer ([`1285d48`](https://github.com/rabbitmq/rabbitmq-common/commit/1285d485e58f943d4445cae2a2a2c203e0b521a7))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.12`:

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

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.12`:

* Fixed rabbitmq-plugins link ([`270beb5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/270beb5124ed5548902e8fdea046dfca02bee2a5))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.12`:

* Merge pull request #70 from rabbitmq/rabbitmq-trust-store-68 ([`b43268d`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b43268da49278f2caa287aa6adaba7adbf67518f))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.12`:

* set channel source (as ?MODULE) for the rabbit_channel:handle_method/6 rpc call executed in rabbit_mgmt_util. ([`1934e04a`](https://github.com/rabbitmq/rabbitmq-management/commit/1934e04ab880a8a2ac3381086a1d6e3f620a5873))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.12`:

* Add package changelog entries for 3.7.13-beta.1 ([`480815a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/480815a6836959aed93cfc5a6a666a11afafce22))
* Debian, RPM: Don't source `/etc/profile` in the `postinst` script ([`8397a4a`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8397a4a796572ba66dd41464678f7197217a3bda))
