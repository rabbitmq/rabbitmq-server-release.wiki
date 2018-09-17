# Changes since RabbitMQ 3.7.8-rc.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.8-rc.3`:

* Make dialyzer ignore missing gen_event:start_link/2 ([`78b34ed`](https://github.com/rabbitmq/rabbitmq-common/commit/78b34edc7bef731f8caef86c6c9d91501382c0a4))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.8-rc.3`:

* Clarify ([`2fb786d89`](https://github.com/rabbitmq/rabbitmq-server/commit/2fb786d892a848d9318182524c66ed594ce7b66f))
* Combine two clauses here ([`31e2d8027`](https://github.com/rabbitmq/rabbitmq-server/commit/31e2d8027ccaa0e64a6ea1c9dc6e060e11838a24))
* Make pg_local:member_died/2 more resilient ([`2288f5448`](https://github.com/rabbitmq/rabbitmq-server/commit/2288f544857ef49cbde43bbf60f635ba873d784c))
* Format errors and warnings with regard to config files in a manner similar to lager ([`45f4c249a`](https://github.com/rabbitmq/rabbitmq-server/commit/45f4c249acbb59f701e53d3f5270ab4976be4a8b))
* Merge pull request #1694 from rabbitmq/lrb-fix-badmatch-file-extension ([`9cca5a7dc`](https://github.com/rabbitmq/rabbitmq-server/commit/9cca5a7dc5846fb8eecf2c0743f2ee6dc1a3864a))
* Update git-commit-msgs link ([`3b5c441b7`](https://github.com/rabbitmq/rabbitmq-server/commit/3b5c441b78e02774083d67f9a452b4a3a1c02214))
* Remove a couple of sentences that may be slightly misleading now ([`e45fe1e8e`](https://github.com/rabbitmq/rabbitmq-server/commit/e45fe1e8e3f3c054c255b71ea73cd3ed18c9db4b))
* Idempotent binding removal ([`d2e79c87a`](https://github.com/rabbitmq/rabbitmq-server/commit/d2e79c87ab15d3258cc13840bcdb2e87d72097a9))
* Don't error when a queue that's being deleted has no bindings to remove ([`114eab57b`](https://github.com/rabbitmq/rabbitmq-server/commit/114eab57b0abb9e3c607f4885045b14e1a30f92e))
* Move schema dir creation to the point it's going to be used. ([`671145dad`](https://github.com/rabbitmq/rabbitmq-server/commit/671145dad4c56e508d65fc53c246806251789bfe))
* Remove typo ([`ecf000f87`](https://github.com/rabbitmq/rabbitmq-server/commit/ecf000f87e4de272f2610cec382743c033c80b39))
* Add extension to default advanced config file name on windows ([`211ee2eec`](https://github.com/rabbitmq/rabbitmq-server/commit/211ee2eec98cca75e7bf2ff51fc8d6bef202eece))
* Batch file syntax errors. Config check error format ([`90b936424`](https://github.com/rabbitmq/rabbitmq-server/commit/90b936424385c915d21197250563f2967d9622d3))
* Use file:consult to check if .conf is of the old format. Add more errors to the .config check ([`5bd62b9df`](https://github.com/rabbitmq/rabbitmq-server/commit/5bd62b9df28b8c1ce84d6f2e17c04da73d5ac9d7))
* Improve the error message when a config file is not in the correct format ([`77ac380cb`](https://github.com/rabbitmq/rabbitmq-server/commit/77ac380cb6174f3fb31758608cadc6bcd0b6ce58))
* Move file with no extension variable assignment before it's used ([`a1cfb5365`](https://github.com/rabbitmq/rabbitmq-server/commit/a1cfb5365e005fabc57525372abfd099035cfa42))
* Do not add ./ to NOEX files if the file is in the current dir ([`b2ac91c93`](https://github.com/rabbitmq/rabbitmq-server/commit/b2ac91c93509ea93997259694b079d51e72a7c4f))
* Do not show non-existent .conf file as a configuration file in logs ([`1f98b156c`](https://github.com/rabbitmq/rabbitmq-server/commit/1f98b156cfb192e35c01886bd16c350d869693cd))
* Better warning and error messages in scripts. ([`848e96c75`](https://github.com/rabbitmq/rabbitmq-server/commit/848e96c759eada22a9cd27be4998b07275651a42))
* Fix function removing extension. ([`88e47f35d`](https://github.com/rabbitmq/rabbitmq-server/commit/88e47f35df37d41882aff98236d58cde67ae4448))
* Simple validation for config file content and extension. ([`f455fbb10`](https://github.com/rabbitmq/rabbitmq-server/commit/f455fbb10f68cf1a74172ab9f9c8a12b1c9a424b))
* Expect extensions in config filename arguments ([`2023bcfde`](https://github.com/rabbitmq/rabbitmq-server/commit/2023bcfde93c6ff489ea5aa2b08871441f841e5e))
* Refactor config file discovery. Make advanced config load if no old format config is used ([`d3f54b8b6`](https://github.com/rabbitmq/rabbitmq-server/commit/d3f54b8b682bf8d22e0dcca083a4e55447ddc752))
* Change example to use parameter that exists ([`f0ce6256a`](https://github.com/rabbitmq/rabbitmq-server/commit/f0ce6256a19a9b7e706005f66b5a313b844649c2))
* Use process status to pass the auto_delete flag ([`a443844f5`](https://github.com/rabbitmq/rabbitmq-server/commit/a443844f5455d75492016fc3edc26c3ba6e391d8))
* Increase performance of auto_delete queues deletion on channel down ([`88d5e3aaa`](https://github.com/rabbitmq/rabbitmq-server/commit/88d5e3aaaf115d53f4024f8324508aace1214337))
* Merge pull request #1673 from rabbitmq/lrb-add-channel_max-detail ([`8622fc77b`](https://github.com/rabbitmq/rabbitmq-server/commit/8622fc77b50b77552af0f8aae91fed722e4fea06))
* Handle generic data structures in priority queue info callback ([`cd0e2b2e9`](https://github.com/rabbitmq/rabbitmq-server/commit/cd0e2b2e98a38301434f8be709d9f745969c110a))
* Merge pull request #1666 from rabbitmq/lrb-ssl_dist_optfile-windows-159602360 ([`6ae7f6895`](https://github.com/rabbitmq/rabbitmq-server/commit/6ae7f68954c8d931eebf7df5585a96ff1c99b2f4))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.8-rc.3`:

* OTP 19.3 compatibility ([`67691c7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/67691c794c4813ff1ad732235314c0b2af5cb425))
* translate_filters tests ([`1a09bb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1a09bb4f990af4892205e4edec3aef6ef505272e))
* fix dialyzer errors ([`ef029e8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/ef029e83d714ea57b530353682f01f95bf636790))
* export attach_receiver_link/6 ([`f227860`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f2278608fef47db4db218f21740372e3486262de))
* export filter type and add comment ([`3ee0924`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/3ee0924f87b435cc2ab4d6600b3bcf05083794ef))
* test azure filtering ([`a87a9f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a87a9f3bda8574a27ce600a9d652c408d766a908))
* more readable formatting ([`fdf743d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fdf743d5f9b6f2955d8777d43225529af2b4fb2d))
* Allow passing of filters in attach receiver ([`191f618`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/191f6181a496b26bdf5263654c10e6e4cae3a777))
* URI decode user and password when parsing ([`f9e5f05`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f9e5f0525125e8e7240422b0839d5f0bbafc1735))
* improve URI support ([`a6fd67f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a6fd67f7928e91103816893887fbea00961b224e))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.8-rc.3`:

* Make chi squared test an observation we log, not an assertion ([`787bb0c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/787bb0c3e7cdb8f0b14647b40ab9f87e5f7516dd))
* Remove table locking ([`ef61d8f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ef61d8f8ed62c796592ec8880a5dec4a2f95c838))
* Create a new map with the updated buckets ([`3c86e92`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3c86e922c17f3af5eb499fe5af86ec946b10697c))
* Update git-commit-msgs link ([`151309a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/151309a27f767f3dc55aa04ed77653daa727cc96))
* Use only a subset of queues in routing tests ([`139f374`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/139f374394483a60af0077c6e6f05a8212b8e410))
* Commit a new header file ([`0f7b017`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/0f7b017fc89a3a403294d707bf18cde7c4723e3b))
* More tests, more idempotent binding management operations ([`29cf633`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/29cf633f8c946aa2797cf6baf618bb34983d7994))
* Store hash ring state in a single table ([`1c1e4c9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/1c1e4c9d614be7ae4713e93e7649a42a2a1eb975))
* Ignore debug/* ([`d00d8b2`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d00d8b22fc1ea78cc7d0de21bec30fb2c49f5cd8))
* Explain ([`ebc1432`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ebc143200ca220b51a637f8df1cef1c69cabf760))
* Update bucket numbers for each queue just once ([`ffdf916`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ffdf9160a51b153a617e41a113262c6512296d35))
* WIP More hash ring management fixes ([`e7a9945`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/e7a99452ac8d962651134de063a9d2283c5faec6))
* Comments ([`a8c9a15`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a8c9a151ecb0d2bb86525af65d8d97961e3f5887))
* WIP: Hash ring management fixes ([`d5ee06d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d5ee06d0e834e5e44c8eba165997fb481c436c80))
* Correct a PR template typo ([`4136372`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/413637215220141ec77c544956fdfb24f268534a))
* Link to the examples directory ([`eca9821`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/eca9821c727b800fe5f1f96102d27e0734fc931e))
* Examples: correct plugin repo links ([`9a7969b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9a7969b2108e940937a6de64e43440957eca4155))
* Minor README improvements ([`cc69ee6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/cc69ee6a2fae4c3cb0943f7bee6323f2d6e94c5a))
* A typo ([`3d69dee`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3d69deece51f1455697e82876683b89aa7a89408))
* Executable examples for Ruby ([`d8de1f6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d8de1f65990ed088938eed19016cf31fb7febc8a))
* README: Unify Ruby examples ([`fc26668`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fc26668c3ea0d39fd32a3c4d912aa5c13b34c28a))
* Executable examples for Python ([`b125342`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b125342d9ea8338bb8c370dc72021555c249121c))
* Increase sample count to pass Chi squared test in more environments, reorganise tests ([`8809296`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/88092968041c91372e84033419d89eb36e935a36))
* Bring back the Chi squared test assertion, bump the number of samples ([`72b3665`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/72b366526bf5cea50efb00d2ad78ca478d66508b))
* Fix a warning ([`9c62b4e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9c62b4e6a50fb89fbbd597cefd9d14e41a716997))
* Use an OTP 19.3 compatible seed generation algorithm ([`463c064`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/463c06402e4c77ca356212f2060bfede649c6f0d))
* Don't assert on Chi squared test value ([`d75bb9a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d75bb9ad5073f17fc58d1cb3e4d87fcfec2b0cbe))
* Erlang/OTP 19.3 compatibility for #37 ([`f71d5ba`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f71d5bab31e8f98ba7d928e772df2f7f1fdca97a))
* Test suite improvements ([`4db7f0f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/4db7f0f7e2d27afe6914b3e231f54f515156f899))
* Don't try to parse every routing key as an integer ([`678fdf9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/678fdf958925d743f018236fbe4f288318ac0790))
* A typo ([`af2ed25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/af2ed2565ee2f33f882f0c5ccd3b32ffe67ea858))
* A typo ([`350311b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/350311b23d9ab6a7dfe2ef08e11801d1ba216db3))
* Add Ch-squared test results to implementation details ([`81637e5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/81637e5708e87ad6d12ad3beb9dd8148e38789d5))
* Extract a few test helpers ([`d2a0479`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d2a047955c260dae9706eeb1ceb0a67b1afa4c53))
* More code examples in Java, minor doc edits ([`9dda5c0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9dda5c0af46de81d15eb90f78040b6a7aa6d27ee))
* Add a Java code example ([`18e4dcc`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/18e4dcc06002bf0013d84b88d0b0feef1c4a32b2))
* Test different bucket sizes ([`82b2685`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/82b2685ceb90636ab8e0a97901b133e3de374034))
* Test - and fix - binding cleanup ([`bf0a84d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bf0a84d2d4a9c6f70ef3c57e1e7cebbdb63b2d8b))
* More code examples, minor edits ([`a5bc664`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a5bc664415243c36db7ed22e212c21a5de18310b))
* Code examples in more languages for the header routing example ([`6796406`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/6796406cb36d1e1cdc38fd35a10474cfe8fada01))
* Provide examples in Python and Ruby ([`9f7a23f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9f7a23ffedc3c8eedd5e19dc8b4d0b86709dd651))
* More documentation updates ([`ce06de0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ce06de02d87281e4278a9dec7f3e5bdacdf320f7))
* Documentation updates ([`1426521`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/1426521e9a4a54eb43bc760a2f8fc45b9ee60b53))
* Verify distribution using chi-square test ([`8a9e767`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/8a9e767886cbec4835c709f267cea4ae8c5cef70))
* Generate an intermediate hash value for every non integer value to hash ([`92c718d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/92c718d9ccfb46de220ca8cf4aa93d6682b24a3c))
* Fix routing on jump consistent hashing ([`c54712a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c54712afbaecc3c8242fa03bd50bc389b937da60))
* Rework bucket management, use jump consistent hashing ([`043efc1`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/043efc13871b0b49a5b3a10415a4ca3cf97b4e6f))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.8-rc.3`:

* Drive by change: use more modern version of Elixir in .travis.yml ([`f83b76e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f83b76e8c4fc3e1c82a8209479f0295d2468c1d1))
* Use eunit macros for assertions ([`1131882`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/1131882cc979516c0faef215977dd4ea348e116d))
* Delete exchange when unregistering/disabling plugin ([`bbb613d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bbb613d145203a9c8288ab8cb32f7c309f0c9e67))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.8-rc.3`:

* Session flag must be calculated before declaring the queue ([`abf1850`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/abf185083cb2f8d17b7b4c0bae6f10fdc2428897))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.8-rc.3`:

* Explain why each group uses a dedicated node ([`747e7cb`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/747e7cb0567788da0315651163b0e4b4de5e2ecf))
* Start a node per test group ([`9333b81`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9333b81ee2eae901fc4c3ff526127d89779a2887))
* Don't assert on function name ([`c129230`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c129230d8740da38b40829ff2609c56130e7c70f))
* Tear down whitelisted certificate dir between group runs ([`9eb59ba`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9eb59ba7cf2a33d3d2df651a860e8d07e94cf696))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.8-rc.3`:

* Include stream handlers into debug log message ([`291ffa1`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/291ffa1fae3bf41e873e8e3a740eba79e6d0fb68))
* Replace compress option by cowboy_compress_h ([`10e0f3f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/10e0f3f8e9ee687c6bc537a4b0bc541e6ac0ef39))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.8-rc.3`:

* Add tests for /cli & /api redirects ([`9f070250`](https://github.com/rabbitmq/rabbitmq-management/commit/9f070250218160608a967381ad9e99c8e0379d2b))
* Use redirects for /api and /cli ([`24b28d31`](https://github.com/rabbitmq/rabbitmq-management/commit/24b28d311ad98231584f0656224b965a42001098))
* Use the base tag so that rabbitmqadmin href is built correctly ([`e09ac3c7`](https://github.com/rabbitmq/rabbitmq-management/commit/e09ac3c7f8c542ba8fb7e3bfc337768204748d2c))
* Use absolute link for rabbitmqadmin ([`937a354a`](https://github.com/rabbitmq/rabbitmq-management/commit/937a354ab8b0d90c89d5730ae7a956bcdf84c243))
* Make sure listener has a port even if it's not provided in the config ([`3118fa72`](https://github.com/rabbitmq/rabbitmq-management/commit/3118fa7256a15d944191cdfe2dbe3aa59f7fc94b))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.8-rc.3`:

* move amqp1.0 dependency to TEST_DEPS ([`3c2b3c6`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3c2b3c6ce9c9227f9156d228a4dae872bedf3d22))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.8-rc.3`:

* One more config schema test case ([`4ffed1e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4ffed1e59cb411fd0f047be9e23fd72f279b19fb))
* Retrieve ws path from config ([`f8ae558`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f8ae558c5903706b04d7406b6a006304c993a8ce))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.8-rc.3`:

* Make WebSocket endpoint configurable ([`93a25c4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/93a25c421182dcddf2ad37070efeb155c4804f24))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.8-rc.3`:

* Simplify ([`574a4a3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/574a4a3cdac1631d7a35363de0a007a0ef0a83cc))
* Whitespace, add a couple tests for cluster name with slash ([`87ba0ae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/87ba0ae41728eadd6f041c1a2a3a5fa2b7536b53))
* Extract node name from a /nodes/{name} sequence ([`01ab0ec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/01ab0ec8d05366fb826b7d5edd1d31eeed43a0fa))
* Failing tests for #14 ([`286941b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/286941b9cc85a9f345d362d90ea7315c1ba1b9a6))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.8-rc.3`:

* Use 32768 as the default open files limit ([`62b6b36`](https://github.com/rabbitmq/rabbitmq-server-release/commit/62b6b366455e7bf00b82ed6112fa14dd7e7df12d))
* Merge pull request #86 from rabbitmq/rabbitmq-server-release-85 ([`4d24bd0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4d24bd0156d190d995d5937b1aa8a1d6f0cdf3f3))
* debian/control: Mark Erlang 22+ as incompatible ([`3d679fa`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3d679fa50f8d5c53f458fe78f6c65f63d07fcc33))
* debian/control: Replace erlang-nox by "leaf" packages ([`10a008d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/10a008dde1bb00abd8c90e7830791ac1e059d6fb))
* Revert "Change to 2750" ([`9134832`](https://github.com/rabbitmq/rabbitmq-server-release/commit/91348322f58c8caa8fa5c3cf98f15c4329fda059))
* scripts/rabbitmq-server-ha.ocf: Fix comment to be consistent with `master` ([`844f4aa`](https://github.com/rabbitmq/rabbitmq-server-release/commit/844f4aa9884a66ac7cc34b6140bc5115fbf9d2f5))
* packaging/standalone/Makefile: Copy `no_dot_erlang.boot` to the package ([`73b49af`](https://github.com/rabbitmq/rabbitmq-server-release/commit/73b49afb28ca3ee2a54bdbaad54a8e7e1d72f829))
* upgrade: Testsuite was moved to rabbitmq-ci ([`a9bf1e2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9bf1e26913efea91d2aed669eb2e934ef4a96b5))

# Changes since RabbitMQ 3.7.7

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.7`:

* Make dialyzer ignore missing gen_event:start_link/2 ([`78b34ed`](https://github.com/rabbitmq/rabbitmq-common/commit/78b34edc7bef731f8caef86c6c9d91501382c0a4))
* Make rabbit_event:notify NOT fail if rabbit_event is not started yet. ([`405adb9`](https://github.com/rabbitmq/rabbitmq-common/commit/405adb93de7593d7a3dd4f572bc947aeff5934c2))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.7`:

* Clarify ([`2fb786d89`](https://github.com/rabbitmq/rabbitmq-server/commit/2fb786d892a848d9318182524c66ed594ce7b66f))
* Combine two clauses here ([`31e2d8027`](https://github.com/rabbitmq/rabbitmq-server/commit/31e2d8027ccaa0e64a6ea1c9dc6e060e11838a24))
* Make pg_local:member_died/2 more resilient ([`2288f5448`](https://github.com/rabbitmq/rabbitmq-server/commit/2288f544857ef49cbde43bbf60f635ba873d784c))
* Format errors and warnings with regard to config files in a manner similar to lager ([`45f4c249a`](https://github.com/rabbitmq/rabbitmq-server/commit/45f4c249acbb59f701e53d3f5270ab4976be4a8b))
* Merge pull request #1694 from rabbitmq/lrb-fix-badmatch-file-extension ([`9cca5a7dc`](https://github.com/rabbitmq/rabbitmq-server/commit/9cca5a7dc5846fb8eecf2c0743f2ee6dc1a3864a))
* Update git-commit-msgs link ([`3b5c441b7`](https://github.com/rabbitmq/rabbitmq-server/commit/3b5c441b78e02774083d67f9a452b4a3a1c02214))
* Remove a couple of sentences that may be slightly misleading now ([`e45fe1e8e`](https://github.com/rabbitmq/rabbitmq-server/commit/e45fe1e8e3f3c054c255b71ea73cd3ed18c9db4b))
* Idempotent binding removal ([`d2e79c87a`](https://github.com/rabbitmq/rabbitmq-server/commit/d2e79c87ab15d3258cc13840bcdb2e87d72097a9))
* Don't error when a queue that's being deleted has no bindings to remove ([`114eab57b`](https://github.com/rabbitmq/rabbitmq-server/commit/114eab57b0abb9e3c607f4885045b14e1a30f92e))
* Move schema dir creation to the point it's going to be used. ([`671145dad`](https://github.com/rabbitmq/rabbitmq-server/commit/671145dad4c56e508d65fc53c246806251789bfe))
* Remove typo ([`ecf000f87`](https://github.com/rabbitmq/rabbitmq-server/commit/ecf000f87e4de272f2610cec382743c033c80b39))
* Add extension to default advanced config file name on windows ([`211ee2eec`](https://github.com/rabbitmq/rabbitmq-server/commit/211ee2eec98cca75e7bf2ff51fc8d6bef202eece))
* Batch file syntax errors. Config check error format ([`90b936424`](https://github.com/rabbitmq/rabbitmq-server/commit/90b936424385c915d21197250563f2967d9622d3))
* Use file:consult to check if .conf is of the old format. Add more errors to the .config check ([`5bd62b9df`](https://github.com/rabbitmq/rabbitmq-server/commit/5bd62b9df28b8c1ce84d6f2e17c04da73d5ac9d7))
* Improve the error message when a config file is not in the correct format ([`77ac380cb`](https://github.com/rabbitmq/rabbitmq-server/commit/77ac380cb6174f3fb31758608cadc6bcd0b6ce58))
* Move file with no extension variable assignment before it's used ([`a1cfb5365`](https://github.com/rabbitmq/rabbitmq-server/commit/a1cfb5365e005fabc57525372abfd099035cfa42))
* Do not add ./ to NOEX files if the file is in the current dir ([`b2ac91c93`](https://github.com/rabbitmq/rabbitmq-server/commit/b2ac91c93509ea93997259694b079d51e72a7c4f))
* Do not show non-existent .conf file as a configuration file in logs ([`1f98b156c`](https://github.com/rabbitmq/rabbitmq-server/commit/1f98b156cfb192e35c01886bd16c350d869693cd))
* Better warning and error messages in scripts. ([`848e96c75`](https://github.com/rabbitmq/rabbitmq-server/commit/848e96c759eada22a9cd27be4998b07275651a42))
* Fix function removing extension. ([`88e47f35d`](https://github.com/rabbitmq/rabbitmq-server/commit/88e47f35df37d41882aff98236d58cde67ae4448))
* Simple validation for config file content and extension. ([`f455fbb10`](https://github.com/rabbitmq/rabbitmq-server/commit/f455fbb10f68cf1a74172ab9f9c8a12b1c9a424b))
* Expect extensions in config filename arguments ([`2023bcfde`](https://github.com/rabbitmq/rabbitmq-server/commit/2023bcfde93c6ff489ea5aa2b08871441f841e5e))
* Refactor config file discovery. Make advanced config load if no old format config is used ([`d3f54b8b6`](https://github.com/rabbitmq/rabbitmq-server/commit/d3f54b8b682bf8d22e0dcca083a4e55447ddc752))
* Change example to use parameter that exists ([`f0ce6256a`](https://github.com/rabbitmq/rabbitmq-server/commit/f0ce6256a19a9b7e706005f66b5a313b844649c2))
* Use process status to pass the auto_delete flag ([`a443844f5`](https://github.com/rabbitmq/rabbitmq-server/commit/a443844f5455d75492016fc3edc26c3ba6e391d8))
* Increase performance of auto_delete queues deletion on channel down ([`88d5e3aaa`](https://github.com/rabbitmq/rabbitmq-server/commit/88d5e3aaaf115d53f4024f8324508aace1214337))
* Merge pull request #1673 from rabbitmq/lrb-add-channel_max-detail ([`8622fc77b`](https://github.com/rabbitmq/rabbitmq-server/commit/8622fc77b50b77552af0f8aae91fed722e4fea06))
* Handle generic data structures in priority queue info callback ([`cd0e2b2e9`](https://github.com/rabbitmq/rabbitmq-server/commit/cd0e2b2e98a38301434f8be709d9f745969c110a))
* Merge pull request #1666 from rabbitmq/lrb-ssl_dist_optfile-windows-159602360 ([`6ae7f6895`](https://github.com/rabbitmq/rabbitmq-server/commit/6ae7f68954c8d931eebf7df5585a96ff1c99b2f4))
* Remove requirement that ip or host be set, since the default is 127.0.0.1 ([`c5f449484`](https://github.com/rabbitmq/rabbitmq-server/commit/c5f449484fabf57e9ed9d7b0fa3564eadbb18457))
* Add translation to support .host and .ip setting syslog.dest_host ([`322389001`](https://github.com/rabbitmq/rabbitmq-server/commit/322389001a748c6dd02c468dfadff499374fbcbc))
* Add support for syslog server hostname ([`83b9ce177`](https://github.com/rabbitmq/rabbitmq-server/commit/83b9ce177be5cb729fd38f42f4ae719e0fba7ec5))
* Max number of atoms hasn't changed in 118b448631a699736f1380d7990989c7e61f94ff, back out my changes ([`da7d6e4df`](https://github.com/rabbitmq/rabbitmq-server/commit/da7d6e4dfc2d69e140d296b57ddcbe4f4c38b9e2))
* Correct resource limit defaults: Erlang distribution buffer size and others ([`b8d5ca8a8`](https://github.com/rabbitmq/rabbitmq-server/commit/b8d5ca8a8a014b508ea7573ac06c9918e1042947))
* Cosmetics ([`e1c9dce47`](https://github.com/rabbitmq/rabbitmq-server/commit/e1c9dce472da633c8f389889a6991d6fa7fb9376))
* Prepare bindings table in a separate recover function. ([`fff18f938`](https://github.com/rabbitmq/rabbitmq-server/commit/fff18f9389df7681dc8c6c5215a5f3c765eff556))
* Compile from scratch ([`bdd5120ac`](https://github.com/rabbitmq/rabbitmq-server/commit/bdd5120ac1849476a0367820cc593057b5d057fd))
* Cancel synchronisation when memory alarm is triggered ([`871dfc71e`](https://github.com/rabbitmq/rabbitmq-server/commit/871dfc71ecd10601c651864da7f8aecd6cd3d06e))
* Ninja fix: correct a type spec typo ([`ea6a1f1b0`](https://github.com/rabbitmq/rabbitmq-server/commit/ea6a1f1b0151c394dc02174afbba03b3048344e9))
* rabbitmqctl.8: Wrap a long line ([`d6f7ff024`](https://github.com/rabbitmq/rabbitmq-server/commit/d6f7ff024198090db24d5ab283dd58bbd2a2a392))
* Updates based on feedback in PR #1641 ([`f280ce1f6`](https://github.com/rabbitmq/rabbitmq-server/commit/f280ce1f600cf7e5bfc08b1359833dd6cafe6a9c))
* Additional info for `rabbitmqctl rename_cluster_node` man page ([`307caed32`](https://github.com/rabbitmq/rabbitmq-server/commit/307caed3249220f3e384a4a23baa9f7d738ff70b))
* Merge pull request #1643 from rabbitmq/rabbitmq-server-1642 ([`4eadacf68`](https://github.com/rabbitmq/rabbitmq-server/commit/4eadacf684834b1d1924e90c565b2c894869767c))
* This test requires code_server_cache to be started ([`afae8da05`](https://github.com/rabbitmq/rabbitmq-server/commit/afae8da05327095db123483f06d6e22324547ab2))
* Add code_server cache to prevent code:get_object_code abuse ([`5ce676481`](https://github.com/rabbitmq/rabbitmq-server/commit/5ce67648197d3ca959ffd897ed22aee9e3930532))
* Log which module in the chain successfully authenticated the user ([`6cd67d1d2`](https://github.com/rabbitmq/rabbitmq-server/commit/6cd67d1d2a9d7760d83c591331b51a5bc7299492))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.7`:

* OTP 19.3 compatibility ([`67691c7`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/67691c794c4813ff1ad732235314c0b2af5cb425))
* translate_filters tests ([`1a09bb4`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/1a09bb4f990af4892205e4edec3aef6ef505272e))
* fix dialyzer errors ([`ef029e8`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/ef029e83d714ea57b530353682f01f95bf636790))
* export attach_receiver_link/6 ([`f227860`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f2278608fef47db4db218f21740372e3486262de))
* export filter type and add comment ([`3ee0924`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/3ee0924f87b435cc2ab4d6600b3bcf05083794ef))
* test azure filtering ([`a87a9f3`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a87a9f3bda8574a27ce600a9d652c408d766a908))
* more readable formatting ([`fdf743d`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/fdf743d5f9b6f2955d8777d43225529af2b4fb2d))
* Allow passing of filters in attach receiver ([`191f618`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/191f6181a496b26bdf5263654c10e6e4cae3a777))
* URI decode user and password when parsing ([`f9e5f05`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f9e5f0525125e8e7240422b0839d5f0bbafc1735))
* improve URI support ([`a6fd67f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a6fd67f7928e91103816893887fbea00961b224e))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.7.7`:

* Fix formatting ([`d3e1d83`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d3e1d83895b103e58a3925458c5dd907877c0bca))
* Doc edits ([`c275349`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c275349fd557cdc28a0525e3ffe585134c6cf4b1))
* Documentation improvements ([`427afe0`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/427afe0ae5e60d4b4d3e505864915e9415aa0836))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.7.7`:

* More README edits ([`594f668`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/594f6689ec4118f802e5c68454730e0300106457))
* Wording and README edits ([`efd9599`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/efd9599ba9bfdffce012a6ad104a7c04c8cf9b1c))
* * Updated Readme. ([`824cda8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/824cda8f7008aabfa6a9683c7d76e39ccc7eb34b))
* * Added standard logging. * Changed user checked response for correct tags placement. ([`e91ac2e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/e91ac2e155c24f920c565b0829ffaac2ed4e2b24))
* ASP .NET Core 2.1 example ([`26a049d`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/26a049d0ceae99aece43ae7e7972b42311bdc21a))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.7.7`:

* Make chi squared test an observation we log, not an assertion ([`787bb0c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/787bb0c3e7cdb8f0b14647b40ab9f87e5f7516dd))
* Remove table locking ([`ef61d8f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ef61d8f8ed62c796592ec8880a5dec4a2f95c838))
* Create a new map with the updated buckets ([`3c86e92`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3c86e922c17f3af5eb499fe5af86ec946b10697c))
* Update git-commit-msgs link ([`151309a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/151309a27f767f3dc55aa04ed77653daa727cc96))
* Use only a subset of queues in routing tests ([`139f374`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/139f374394483a60af0077c6e6f05a8212b8e410))
* Commit a new header file ([`0f7b017`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/0f7b017fc89a3a403294d707bf18cde7c4723e3b))
* More tests, more idempotent binding management operations ([`29cf633`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/29cf633f8c946aa2797cf6baf618bb34983d7994))
* Store hash ring state in a single table ([`1c1e4c9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/1c1e4c9d614be7ae4713e93e7649a42a2a1eb975))
* Ignore debug/* ([`d00d8b2`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d00d8b22fc1ea78cc7d0de21bec30fb2c49f5cd8))
* Explain ([`ebc1432`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ebc143200ca220b51a637f8df1cef1c69cabf760))
* Update bucket numbers for each queue just once ([`ffdf916`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ffdf9160a51b153a617e41a113262c6512296d35))
* WIP More hash ring management fixes ([`e7a9945`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/e7a99452ac8d962651134de063a9d2283c5faec6))
* Comments ([`a8c9a15`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a8c9a151ecb0d2bb86525af65d8d97961e3f5887))
* WIP: Hash ring management fixes ([`d5ee06d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d5ee06d0e834e5e44c8eba165997fb481c436c80))
* Correct a PR template typo ([`4136372`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/413637215220141ec77c544956fdfb24f268534a))
* Link to the examples directory ([`eca9821`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/eca9821c727b800fe5f1f96102d27e0734fc931e))
* Examples: correct plugin repo links ([`9a7969b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9a7969b2108e940937a6de64e43440957eca4155))
* Minor README improvements ([`cc69ee6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/cc69ee6a2fae4c3cb0943f7bee6323f2d6e94c5a))
* A typo ([`3d69dee`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3d69deece51f1455697e82876683b89aa7a89408))
* Executable examples for Ruby ([`d8de1f6`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d8de1f65990ed088938eed19016cf31fb7febc8a))
* README: Unify Ruby examples ([`fc26668`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fc26668c3ea0d39fd32a3c4d912aa5c13b34c28a))
* Executable examples for Python ([`b125342`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b125342d9ea8338bb8c370dc72021555c249121c))
* Increase sample count to pass Chi squared test in more environments, reorganise tests ([`8809296`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/88092968041c91372e84033419d89eb36e935a36))
* Bring back the Chi squared test assertion, bump the number of samples ([`72b3665`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/72b366526bf5cea50efb00d2ad78ca478d66508b))
* Fix a warning ([`9c62b4e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9c62b4e6a50fb89fbbd597cefd9d14e41a716997))
* Use an OTP 19.3 compatible seed generation algorithm ([`463c064`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/463c06402e4c77ca356212f2060bfede649c6f0d))
* Don't assert on Chi squared test value ([`d75bb9a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d75bb9ad5073f17fc58d1cb3e4d87fcfec2b0cbe))
* Erlang/OTP 19.3 compatibility for #37 ([`f71d5ba`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/f71d5bab31e8f98ba7d928e772df2f7f1fdca97a))
* Test suite improvements ([`4db7f0f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/4db7f0f7e2d27afe6914b3e231f54f515156f899))
* Don't try to parse every routing key as an integer ([`678fdf9`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/678fdf958925d743f018236fbe4f288318ac0790))
* A typo ([`af2ed25`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/af2ed2565ee2f33f882f0c5ccd3b32ffe67ea858))
* A typo ([`350311b`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/350311b23d9ab6a7dfe2ef08e11801d1ba216db3))
* Add Ch-squared test results to implementation details ([`81637e5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/81637e5708e87ad6d12ad3beb9dd8148e38789d5))
* Extract a few test helpers ([`d2a0479`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d2a047955c260dae9706eeb1ceb0a67b1afa4c53))
* More code examples in Java, minor doc edits ([`9dda5c0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9dda5c0af46de81d15eb90f78040b6a7aa6d27ee))
* Add a Java code example ([`18e4dcc`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/18e4dcc06002bf0013d84b88d0b0feef1c4a32b2))
* Test different bucket sizes ([`82b2685`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/82b2685ceb90636ab8e0a97901b133e3de374034))
* Test - and fix - binding cleanup ([`bf0a84d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/bf0a84d2d4a9c6f70ef3c57e1e7cebbdb63b2d8b))
* More code examples, minor edits ([`a5bc664`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a5bc664415243c36db7ed22e212c21a5de18310b))
* Code examples in more languages for the header routing example ([`6796406`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/6796406cb36d1e1cdc38fd35a10474cfe8fada01))
* Provide examples in Python and Ruby ([`9f7a23f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/9f7a23ffedc3c8eedd5e19dc8b4d0b86709dd651))
* More documentation updates ([`ce06de0`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/ce06de02d87281e4278a9dec7f3e5bdacdf320f7))
* Documentation updates ([`1426521`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/1426521e9a4a54eb43bc760a2f8fc45b9ee60b53))
* Verify distribution using chi-square test ([`8a9e767`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/8a9e767886cbec4835c709f267cea4ae8c5cef70))
* Generate an intermediate hash value for every non integer value to hash ([`92c718d`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/92c718d9ccfb46de220ca8cf4aa93d6682b24a3c))
* Fix routing on jump consistent hashing ([`c54712a`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c54712afbaecc3c8242fa03bd50bc389b937da60))
* Rework bucket management, use jump consistent hashing ([`043efc1`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/043efc13871b0b49a5b3a10415a4ca3cf97b4e6f))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.7.7`:

* Drive by change: use more modern version of Elixir in .travis.yml ([`f83b76e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/f83b76e8c4fc3e1c82a8209479f0295d2468c1d1))
* Use eunit macros for assertions ([`1131882`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/1131882cc979516c0faef215977dd4ea348e116d))
* Delete exchange when unregistering/disabling plugin ([`bbb613d`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/bbb613d145203a9c8288ab8cb32f7c309f0c9e67))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.7.7`:

* avoid multiple creation of upstream queue name when defining upstream exchange name. Use that already held in the link state. ([`bc7bd23`](https://github.com/rabbitmq/rabbitmq-federation/commit/bc7bd23d97ff22982dbc34bed3e926f1825de33d))
* acquire upstream & downstream connection names once per exchange or queue link initialization ([`b250c08`](https://github.com/rabbitmq/rabbitmq-federation/commit/b250c089f546e93b6a916d1c87e12fbc4d565fe0))
* make federation util name/1 helper for resource translation more explicit (it translates both exchange and queue resources, from both links) ([`950009b`](https://github.com/rabbitmq/rabbitmq-federation/commit/950009bc67148729c1e6b335dcc6d296088abb2b))
* fix exchange link child-spec release handling module ([`4ce1a1e`](https://github.com/rabbitmq/rabbitmq-federation/commit/4ce1a1ef576198fb8e3a59fe689c19d59f3fc3aa))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.7.7`:

* Session flag must be calculated before declaring the queue ([`abf1850`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/abf185083cb2f8d17b7b4c0bae6f10fdc2428897))
* Don't await a logger process that won't ever be started on OTP 21 ([`63586ac`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/63586ac321a4347399a56b76af6a1e5b94e3177d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.7`:

* Add rabbit_stomp_connection_info module ([`a1ea5d9`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a1ea5d90786fc459ff4f3424844b49853446dc84))
* Python test suite: compatibility with Python 3.5+ ([`93b0677`](https://github.com/rabbitmq/rabbitmq-stomp/commit/93b06771123b64bfcf26cd184054086f246439e9))
* Don't await a logger process that won't ever be started on OTP 21 ([`b6e1c19`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b6e1c193e7831bd0b83fdb2388a4a58e722dd328))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.7.7`:

* Explain why each group uses a dedicated node ([`747e7cb`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/747e7cb0567788da0315651163b0e4b4de5e2ecf))
* Start a node per test group ([`9333b81`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9333b81ee2eae901fc4c3ff526127d89779a2887))
* Don't assert on function name ([`c129230`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c129230d8740da38b40829ff2609c56130e7c70f))
* Tear down whitelisted certificate dir between group runs ([`9eb59ba`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/9eb59ba7cf2a33d3d2df651a860e8d07e94cf696))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.7.7`:

* Include stream handlers into debug log message ([`291ffa1`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/291ffa1fae3bf41e873e8e3a740eba79e6d0fb68))
* Replace compress option by cowboy_compress_h ([`10e0f3f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/10e0f3f8e9ee687c6bc537a4b0bc541e6ac0ef39))
* Extra debug logging for HTTP[S] listeners ([`200db58`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/200db5838dab7870d4067c49366647033019bdb4))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.7.7`:

* Remove duplicates from proplists in one more case ([`14cf61e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/14cf61ec7c71077e2a6e2faa62844018157a31c6))
* Avoid duplicate keys in rabbit_mgmt_format:strip_pids/1 ([`8c4d529`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/8c4d529ce0d368cbcfea20be3f13029fc1eabd48))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.7`:

* Add tests for /cli & /api redirects ([`9f070250`](https://github.com/rabbitmq/rabbitmq-management/commit/9f070250218160608a967381ad9e99c8e0379d2b))
* Use redirects for /api and /cli ([`24b28d31`](https://github.com/rabbitmq/rabbitmq-management/commit/24b28d311ad98231584f0656224b965a42001098))
* Use the base tag so that rabbitmqadmin href is built correctly ([`e09ac3c7`](https://github.com/rabbitmq/rabbitmq-management/commit/e09ac3c7f8c542ba8fb7e3bfc337768204748d2c))
* Use absolute link for rabbitmqadmin ([`937a354a`](https://github.com/rabbitmq/rabbitmq-management/commit/937a354ab8b0d90c89d5730ae7a956bcdf84c243))
* Make sure listener has a port even if it's not provided in the config ([`3118fa72`](https://github.com/rabbitmq/rabbitmq-management/commit/3118fa7256a15d944191cdfe2dbe3aa59f7fc94b))
* Expose more Cowboy listener options in Cuttlefish schema ([`4616881c`](https://github.com/rabbitmq/rabbitmq-management/commit/4616881cee703f6f6227efbbb469c52461717f8f))
* Expose more Cowboy listener options in Cuttlefish schema ([`83acc51e`](https://github.com/rabbitmq/rabbitmq-management/commit/83acc51e79b6f367cff3b5e9a6b422a1834c7ab9))
* Expose more Cowboy listeners in Cuttlefish schema (WIP) ([`53c42f32`](https://github.com/rabbitmq/rabbitmq-management/commit/53c42f32e2ea115a1183db3feaa6a5c0c2d92672))
* Expose Cowboy listeners in Cuttlefish schema (WIP) ([`8c67b4ea`](https://github.com/rabbitmq/rabbitmq-management/commit/8c67b4ea81846c3d472bcaac46433e5fe9222dcd))
* Fix typo in www/js/global.js ([`5e4b6138`](https://github.com/rabbitmq/rabbitmq-management/commit/5e4b6138be2667577b5dfae9fa473f1c3d6e8374))
* Merge pull request #595 from rabbitmq/rabbitmq-management-593 ([`0abf417e`](https://github.com/rabbitmq/rabbitmq-management/commit/0abf417e0f74a17500e11b9579c42711f5d9b995))
* Bumping vhost start timeout ([`57ce4faf`](https://github.com/rabbitmq/rabbitmq-management/commit/57ce4faf99cd65eb190738df23ed1ba37e7f6537))
* Naming ([`41b2017b`](https://github.com/rabbitmq/rabbitmq-management/commit/41b2017b09facb09eddf7fd2e9de47684b0f1f19))
* Return result from waiting for vhost to start in put_vhost function. ([`53090555`](https://github.com/rabbitmq/rabbitmq-management/commit/5309055503161f6dbf6018f64d371147dd3207e1))
* Await for virtual host to fully initialise on all nodes when it is added ([`9726a56b`](https://github.com/rabbitmq/rabbitmq-management/commit/9726a56b620285f2108d3bf88bdff8e1f1297ab3))
* Merge pull request #590 from rabbitmq/scroll-to-top-after-navigate ([`15abb691`](https://github.com/rabbitmq/rabbitmq-management/commit/15abb6912cd4c0549b9bc6a3793d2fec720bb9a5))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.7`:

* move amqp1.0 dependency to TEST_DEPS ([`3c2b3c6`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3c2b3c6ce9c9227f9156d228a4dae872bedf3d22))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.7.7`:

* Filter out option username and password ([`ed8639f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ed8639fe7904f6c8e32b45e8a6dcb8f09423cf6c))
* Naming ([`5befef7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5befef7ad516eda88685e2a4402d26a78a189762))
* /n/ => /nodes/ in API endpoint list ([`44fe367`](https://github.com/rabbitmq/rabbitmq-tracing/commit/44fe36705d48033117acd87d1692abf58c9df0a2))
* /n/ => /node/ in routes ([`66c30ff`](https://github.com/rabbitmq/rabbitmq-tracing/commit/66c30ff272e1b58ec269c7b191fa48774783da03))
* Document prefix HTTP api calls with node with '/n/' to distinguish from the others ([`42dc870`](https://github.com/rabbitmq/rabbitmq-tracing/commit/42dc870cecda5ddb74bf34ae6c1af3319428ff20))
* Provide consumer username and password in HTTP api ([`1f01029`](https://github.com/rabbitmq/rabbitmq-tracing/commit/1f01029b1f92feef28938bc180d61d5c3a1db5f8))
* Prefix HTTP api calls with node with '/n/' to distinguish from the others ([`53953d7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/53953d7117f0952b74f7426b2b5187cb2ef75f4b))
* Include node in HTTP API and UI ([`ec82201`](https://github.com/rabbitmq/rabbitmq-tracing/commit/ec8220133ae971fafa8360d8fadc4b6b2050072e))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.7.7`:

* One more config schema test case ([`4ffed1e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/4ffed1e59cb411fd0f047be9e23fd72f279b19fb))
* Retrieve ws path from config ([`f8ae558`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/f8ae558c5903706b04d7406b6a006304c993a8ce))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.7`:

* Make WebSocket endpoint configurable ([`93a25c4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/93a25c421182dcddf2ad37070efeb155c4804f24))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.7.7`:

* Ditto ([`358fe32`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/358fe32737205f90f158cfdbd6abf254809e56bf))
* Example README edits ([`3cbe028`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3cbe028181b54888823304baf9c8c61bd917546c))
* More comments and links in the stateful sets example ([`cc61755`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/cc61755a1f1941c67a16efa150f42d0bad361193))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.7`:

* Simplify ([`574a4a3`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/574a4a3cdac1631d7a35363de0a007a0ef0a83cc))
* Whitespace, add a couple tests for cluster name with slash ([`87ba0ae`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/87ba0ae41728eadd6f041c1a2a3a5fa2b7536b53))
* Extract node name from a /nodes/{name} sequence ([`01ab0ec`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/01ab0ec8d05366fb826b7d5edd1d31eeed43a0fa))
* Failing tests for #14 ([`286941b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/286941b9cc85a9f345d362d90ea7315c1ba1b9a6))
* Be explicit about supported etcd versions ([`c122ac9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c122ac9f6365d0cbe16f0a9b6b083315eeac0162))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.7`:

* Use 32768 as the default open files limit ([`62b6b36`](https://github.com/rabbitmq/rabbitmq-server-release/commit/62b6b366455e7bf00b82ed6112fa14dd7e7df12d))
* Merge pull request #86 from rabbitmq/rabbitmq-server-release-85 ([`4d24bd0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4d24bd0156d190d995d5937b1aa8a1d6f0cdf3f3))
* debian/control: Mark Erlang 22+ as incompatible ([`3d679fa`](https://github.com/rabbitmq/rabbitmq-server-release/commit/3d679fa50f8d5c53f458fe78f6c65f63d07fcc33))
* debian/control: Replace erlang-nox by "leaf" packages ([`10a008d`](https://github.com/rabbitmq/rabbitmq-server-release/commit/10a008dde1bb00abd8c90e7830791ac1e059d6fb))
* Revert "Change to 2750" ([`9134832`](https://github.com/rabbitmq/rabbitmq-server-release/commit/91348322f58c8caa8fa5c3cf98f15c4329fda059))
* scripts/rabbitmq-server-ha.ocf: Fix comment to be consistent with `master` ([`844f4aa`](https://github.com/rabbitmq/rabbitmq-server-release/commit/844f4aa9884a66ac7cc34b6140bc5115fbf9d2f5))
* packaging/standalone/Makefile: Copy `no_dot_erlang.boot` to the package ([`73b49af`](https://github.com/rabbitmq/rabbitmq-server-release/commit/73b49afb28ca3ee2a54bdbaad54a8e7e1d72f829))
* upgrade: Testsuite was moved to rabbitmq-ci ([`a9bf1e2`](https://github.com/rabbitmq/rabbitmq-server-release/commit/a9bf1e26913efea91d2aed669eb2e934ef4a96b5))
* Add package changelog entries for 3.7.8-rc.3 ([`8beab97`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8beab97d907dd39b0b58ceecfe41b966b2b42268))
* Add package changelog entries for 3.7.8-rc.2 ([`2a62c4c`](https://github.com/rabbitmq/rabbitmq-server-release/commit/2a62c4c0e18e25fdcc223ab517edc860464fb4b3))
* Add package changelog entries for 3.7.8-rc.1 ([`9d787d8`](https://github.com/rabbitmq/rabbitmq-server-release/commit/9d787d8b6eb71a559284f89d2e1b23fecf9808b4))
* debian/control: Remove package revision from version requirement ([`cfbdabf`](https://github.com/rabbitmq/rabbitmq-server-release/commit/cfbdabf073a0ce865b658fdb059963c553ef9b14))
