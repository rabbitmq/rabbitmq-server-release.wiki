# Changes since RabbitMQ 3.8.2-rc.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.2-rc.1`:

* Bump Ra to 1.0.5 ([`34cbceb`](https://github.com/rabbitmq/rabbitmq-common/commit/34cbcebe6f117be236eb2ed53205715a0f29e0f9))
* Merge pull request #340 from rabbitmq/lrb-epmd-starter-tweak ([`955b7a2`](https://github.com/rabbitmq/rabbitmq-common/commit/955b7a249e0ffb35ad7402082f4e45684ba9f424))
* Extract parse_bool/1 and parse_int/1 from rabbit_mgmt_util ([`9350ed4`](https://github.com/rabbitmq/rabbitmq-common/commit/9350ed42913cea4b125a4bcd0999d9bce3c62ccc))
* Merge pull request #339 from rabbitmq/rabbitmq-management-749 ([`409cd77`](https://github.com/rabbitmq/rabbitmq-common/commit/409cd77b922db21b47dd5b30955bde43b35228a4))
* Merge pull request #342 from rabbitmq/rabbitmq-common-341 ([`045bded`](https://github.com/rabbitmq/rabbitmq-common/commit/045bded150af94d6a153d681e7c3258e7c74d8cc))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.2-rc.1`:

* Merge pull request #2176 from rabbitmq/duplicated-consumers-metric ([`9565fca54`](https://github.com/rabbitmq/rabbitmq-server/commit/9565fca54fae851f660813988a17dd476190f966))
* feature_flags_SUITE: Cleanup other plugins in `my_plugin/plugins` ([`cf0cf5289`](https://github.com/rabbitmq/rabbitmq-server/commit/cf0cf5289ab28a7ce23ddc191a14b00a999445b0))
* feature_flags_SUITE: Use `ff_from_testsuite` wherever possible ([`c27c25b45`](https://github.com/rabbitmq/rabbitmq-server/commit/c27c25b45cc3adbd166b7c65ba24ef9f1d0e7806))
* feature_flags_SUITE: Check feature flag support state ([`232a958d7`](https://github.com/rabbitmq/rabbitmq-server/commit/232a958d7c227b422f79443f7774be751dcb6add))
* feature_flags_SUITE: Just set the extra plugin path ([`12f4774b9`](https://github.com/rabbitmq/rabbitmq-server/commit/12f4774b9c9afd2bf2c9950aee4f0a3e8ebe3b73))
* Merge pull request #2165 from rabbitmq/mgmt-less-improvements ([`467f14d73`](https://github.com/rabbitmq/rabbitmq-server/commit/467f14d736ca72b11db006d290aca707db1d46b1))
* Update rabbitmq-components.mk ([`cca5d9b75`](https://github.com/rabbitmq/rabbitmq-server/commit/cca5d9b75f213e22aafff145a0c876541f4b1bca))
* rabbit_channel: Restore start_link/11 for backward compatibility ([`22492826d`](https://github.com/rabbitmq/rabbitmq-server/commit/22492826d4f12d082f53d74dc54bc5b200cb9e23))
* Add test for authn/authz context propagation ([`60f6237ed`](https://github.com/rabbitmq/rabbitmq-server/commit/60f6237ed5eb666dd0dbc0dd9fcd6c464bf623b4))
* Merge pull request #2167 from rabbitmq/basic-get-sac-qq ([`9aae45a63`](https://github.com/rabbitmq/rabbitmq-server/commit/9aae45a632a19b2b28bdda0c7238e50b45a8c9f2))
* Merge pull request #2172 from rabbitmq/velimir-avoid-get-amqp-params-call ([`b3510fe8e`](https://github.com/rabbitmq/rabbitmq-server/commit/b3510fe8e6aac8dd43db9ac99776abd62fcbc29c))
* Merge pull request #2171 from rabbitmq/rabbitmq-server-2170 ([`a9faf63af`](https://github.com/rabbitmq/rabbitmq-server/commit/a9faf63afe22837a1d1967995f01f9955f188671))
* Fix a rabbit_mgmt_util extraction leftover ([`27b2aaa74`](https://github.com/rabbitmq/rabbitmq-server/commit/27b2aaa74656a02b5cbd05a255ff1574290463b8))
* Merge pull request #2160 from rabbitmq/rabbitmq-management-749 ([`5226eaf98`](https://github.com/rabbitmq/rabbitmq-server/commit/5226eaf98ac8081054f7b3a3fb8a351366ab98db))
* Merge pull request #2146 from rabbitmq/qq-local-delivery ([`0458986a1`](https://github.com/rabbitmq/rabbitmq-server/commit/0458986a1b50166f4bb4cc0706ca056bedf4b147))
* Merge pull request #2163 from rabbitmq/consumer-timeout-schema ([`1ff203957`](https://github.com/rabbitmq/rabbitmq-server/commit/1ff203957e618c3a5b1f1645accc473455d190d8))
* Merge pull request #2162 from rabbitmq/rabbitmq-server-2161-empty-metadata-on-upgrade ([`2e4b07b6b`](https://github.com/rabbitmq/rabbitmq-server/commit/2e4b07b6b5bb3b6e9f60c53b9acfee0588ee3129))
* Merge pull request #2154 from rabbitmq/improve-error-handling-qq ([`92f90d239`](https://github.com/rabbitmq/rabbitmq-server/commit/92f90d239d9aa3299392a9d0aaa500a5ba3d5d50))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`965482f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/965482f293b1bbf9ea2a93b3a49dd66b83280ade))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`2c94df7`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c94df7c71542c533e233b92964f34ec14490143))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`6b986ad`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/6b986adc48aa5d100c85ceb0891ff77ca7e0caa5))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`1de459a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/1de459a72297a9f32b70292fe27e45c1aca96adf))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`7105ce9`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7105ce98353a20ac6fc7a7fd565464d444c3de9d))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`178a03a`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/178a03aae6cf6087efe5ac59c99345ad7cb29cad))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`f41857d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/f41857d9b865c7c417ed8e293a22257c317e708e))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`dc6c722`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dc6c722ef7badff1bae4a19b6c7c5a9b9673bc13))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`568d005`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/568d00517af289a7aeb41f085deab0189e500b27))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`e5b82d7`](https://github.com/rabbitmq/rabbitmq-federation/commit/e5b82d7817c02b7712b6ec68daa5eeda03576514))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`76ac5ac`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/76ac5ac9bff7335190d4c74ba750672acb701625))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`43e2f4b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/43e2f4be1693c8d768f1580bfe04d1d9e1d21299))
* Merge pull request #223 from rabbitmq/velimir-avoid-get-amqp-params-call ([`80d7079`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/80d70792a24f4c5e3769b2a057bb61157dde7a5e))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`071a242`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/071a242aab60cc7bc91f41d5ce87f76f863b828b))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`01db35d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/01db35d20a9e1e5fa0715887df43747e811bb6bb))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`4fb9c2d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/4fb9c2d983ded97aec0445c76c56b067d2b7f889))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`033cf21`](https://github.com/rabbitmq/rabbitmq-shovel/commit/033cf21af5d6a43ad6c9bd5d727319456edd5643))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.2-rc.1`:

* Merge pull request #142 from rabbitmq/rabbitmq-web-stomp-116 ([`68c201d`](https://github.com/rabbitmq/rabbitmq-stomp/commit/68c201d0e29a6c4124f880b668b7efbaf7eaa1a2))
* Update rabbitmq-components.mk ([`73afbbf`](https://github.com/rabbitmq/rabbitmq-stomp/commit/73afbbf64247507f6a1201a95fd287ee76a5c92f))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`a6cfa87`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a6cfa873a5dc837018aeb30430e1177333f9c644))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`d33af6b`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d33af6bac7ef08bc7bdf3dda719fec4ee2bc669e))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.2-rc.1`:

* Merge pull request #88 from rabbitmq/mgmt-less-improvements ([`b96d328`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b96d3284e54a8c32468ffb3d1905f042be245a96))
* Update rabbitmq-components.mk ([`160ebba`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/160ebba45c6ad199d57ef61f1a7e8502842a7bf3))
* Merge pull request #89 from rabbitmq/rabbitmq-management-749 ([`4aabc2c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/4aabc2cb05c6ac57e0fd5b0c2b5a63b1173fb36c))
* Merge pull request #87 from rabbitmq/rabbitmq-management-agent-86 ([`c3053f9`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c3053f9b8df311c653956c702c9d4e33a11954bd))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.2-rc.1`:

* Merge pull request #753 from rabbitmq/mgmt-less-improvements ([`8e361b5d`](https://github.com/rabbitmq/rabbitmq-management/commit/8e361b5db6cfbab8100225e9b289111fa128af01))
* A follow-up to 7b44510fc03139df0917686cce8c28da12846032, rabbitmq/rabbitmq-server#2171 ([`f76904a9`](https://github.com/rabbitmq/rabbitmq-management/commit/f76904a99476af097ab55aee10fed4e9be633a53))
* Adapt another test for rabbitmq/rabbitmq-server#2171 ([`9633d9b9`](https://github.com/rabbitmq/rabbitmq-management/commit/9633d9b9e2b3c1780d372fd360aa6e354da9854b))
* Update rabbitmq-components.mk ([`c4875c70`](https://github.com/rabbitmq/rabbitmq-management/commit/c4875c709b5a73e6d4acf5f74c128bb1bc0d87a9))
* Merge pull request #755 from velimir/replace-chsrc-with-authz-context ([`5dc45abc`](https://github.com/rabbitmq/rabbitmq-management/commit/5dc45abc7f8d498dd190d282f8e2260c94da5e15))
* Adapt a test for rabbitmq/rabbitmq-server#2171 ([`92008642`](https://github.com/rabbitmq/rabbitmq-management/commit/92008642bbb67d4852fb0beb07ffe5719fe86480))
* Forward more functions moved to rabbit_misc ([`6ea7e2ce`](https://github.com/rabbitmq/rabbitmq-management/commit/6ea7e2ceaa321232c940e2d231c25dd3cb4cedf0))
* Merge pull request #750 from rabbitmq/rabbitmq-management-749 ([`660f6061`](https://github.com/rabbitmq/rabbitmq-management/commit/660f606147e14474d6e08e78f854a52fc0768827))
* Memory breakdown: clarify ([`9e36b5e7`](https://github.com/rabbitmq/rabbitmq-management/commit/9e36b5e7699714ef95a42f4ba853aaa6856c7b67))
* Use decent language to refer to follower mirrored queue replicas ([`e6db410d`](https://github.com/rabbitmq/rabbitmq-management/commit/e6db410dd16aa002cfefd3cada5f05b4c3504a74))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`dd9f8f5`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/dd9f8f562b2017dc9ff7aaeb52cba055d89a0e4b))
* Use a more compact h target view ([`1db283d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1db283db9d82df3c1e3dd5907deb3fb19b113d81))
* Update metrics doc with new queue metrics, improve formatting ([`af2b027`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/af2b02747a451a387b4880d4a1044aa27be613a5))
* Merge pull request #20 from rabbitmq/fix-queue-metrics-refs ([`fab39a7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fab39a7d311b4d47ca6ae421006cd78029f132cf))
* Merge pull request #17 from MarcialRosales/master ([`7b4c1fd`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/7b4c1fdde43a38dba6a56f56a16b743bba0a12af))
* Ignore test/config_schema_SUITE_data/schema/ ([`30d4237`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/30d4237b534edc2a638b80eea33ed4415d300693))
* Update README.md (cherry picked from commit b75abd99afd5361e7359a17e0ac7ecea21f2e7cf) ([`f469a38`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/f469a38e945bb17a098b8a4438d9a618e702de1f))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`4901208`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/4901208c802b5a25ee40127c4e51ddda36bca232))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`6cf495f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/6cf495fc50408225d2896843ec98b30f9349c7b5))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`b29b4b2`](https://github.com/rabbitmq/rabbitmq-top/commit/b29b4b2909b4fecfb1d65438a72f62349aa5d577))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`06f476a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/06f476a2a0adee3212479cd6739c8374ec30be24))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`d876ed1`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d876ed10dfc8afe9e08b48ade116a88709bf3a78))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`0dace7d`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/0dace7dca2030f09db1e9243b26b17e7b2be19fa))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.2-rc.1`:

* Merge pull request #117 from rabbitmq/rabbitmq-web-stomp-116 ([`3d915d7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3d915d707caff02f860ce9c9d5bb8aec65011a22))
* Update rabbitmq-components.mk ([`8f5098c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/8f5098ced4452a77d0ab3712103e030d1803c948))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`3d46a6e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3d46a6e9ba2de958472a1e10bbbeb7223ef53901))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`c48946c`](https://github.com/rabbitmq/rabbitmq-aws/commit/c48946c55666ceda6ea29197fdfcb48773932919))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`4d6ec0c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4d6ec0cd19e5c3a31950394ec34a3bad501a7a61))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`4a0de64`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/4a0de648043a97bbc4dc58b499855e9ddb8faecf))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.2-rc.1`:

* examples/minikube: adapt README to latest Make file changes ([`84864a9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/84864a97c2a597c056893964dbd16fc75331a2d9))
* Make default minikube example make target wait for cluster formation ([`114f266`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/114f2661154b05b4b3ed0a7151a0dc434ff31fcd))
* List formatting ([`c86ec3a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c86ec3a95ad45f09e0914ddd1ceb1cc543530fb1))
* Merge pull request #60 from rabbitmq/convert-examples-to-minikube ([`25767cf`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/25767cf568fec63a2978ec04f85bd45b84b8f379))
* Update rabbitmq-components.mk ([`734b9b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/734b9b778e656542b1392b1d406a35b065e02b20))
* Sync the stateful set example with master ([`544a606`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/544a606554ca5636d33a566da2de7cf992b2fc4d))
* Merge pull request #59 from linehrr/master fixed statefulSet deployment to be compatible to new k8s definition (cherry picked from commit c725987c9ec98b81289692ecb596682881be42c9) ([`237a668`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/237a66820918429030f0f511e618325ba7d27b53))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`bed8ad0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bed8ad0c7db9a3ebd2748ed1c64bfbb965ddbae4))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`dd8622b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/dd8622b40517cde905b1afe7da861455313a2f11))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.2-rc.1`:

* Update rabbitmq-components.mk ([`1c15e27`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1c15e2724624a9f722d289d1f12602a42dbd5311))

# Changes since RabbitMQ 3.8.1

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.8.1`:

* Bump Ra to 1.0.5 ([`34cbceb`](https://github.com/rabbitmq/rabbitmq-common/commit/34cbcebe6f117be236eb2ed53205715a0f29e0f9))
* Merge pull request #340 from rabbitmq/lrb-epmd-starter-tweak ([`955b7a2`](https://github.com/rabbitmq/rabbitmq-common/commit/955b7a249e0ffb35ad7402082f4e45684ba9f424))
* Extract parse_bool/1 and parse_int/1 from rabbit_mgmt_util ([`9350ed4`](https://github.com/rabbitmq/rabbitmq-common/commit/9350ed42913cea4b125a4bcd0999d9bce3c62ccc))
* Merge pull request #339 from rabbitmq/rabbitmq-management-749 ([`409cd77`](https://github.com/rabbitmq/rabbitmq-common/commit/409cd77b922db21b47dd5b30955bde43b35228a4))
* Merge pull request #342 from rabbitmq/rabbitmq-common-341 ([`045bded`](https://github.com/rabbitmq/rabbitmq-common/commit/045bded150af94d6a153d681e7c3258e7c74d8cc))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.8.1`:

* Merge pull request #2176 from rabbitmq/duplicated-consumers-metric ([`9565fca54`](https://github.com/rabbitmq/rabbitmq-server/commit/9565fca54fae851f660813988a17dd476190f966))
* feature_flags_SUITE: Cleanup other plugins in `my_plugin/plugins` ([`cf0cf5289`](https://github.com/rabbitmq/rabbitmq-server/commit/cf0cf5289ab28a7ce23ddc191a14b00a999445b0))
* feature_flags_SUITE: Use `ff_from_testsuite` wherever possible ([`c27c25b45`](https://github.com/rabbitmq/rabbitmq-server/commit/c27c25b45cc3adbd166b7c65ba24ef9f1d0e7806))
* feature_flags_SUITE: Check feature flag support state ([`232a958d7`](https://github.com/rabbitmq/rabbitmq-server/commit/232a958d7c227b422f79443f7774be751dcb6add))
* feature_flags_SUITE: Just set the extra plugin path ([`12f4774b9`](https://github.com/rabbitmq/rabbitmq-server/commit/12f4774b9c9afd2bf2c9950aee4f0a3e8ebe3b73))
* Merge pull request #2165 from rabbitmq/mgmt-less-improvements ([`467f14d73`](https://github.com/rabbitmq/rabbitmq-server/commit/467f14d736ca72b11db006d290aca707db1d46b1))
* Update rabbitmq-components.mk ([`cca5d9b75`](https://github.com/rabbitmq/rabbitmq-server/commit/cca5d9b75f213e22aafff145a0c876541f4b1bca))
* rabbit_channel: Restore start_link/11 for backward compatibility ([`22492826d`](https://github.com/rabbitmq/rabbitmq-server/commit/22492826d4f12d082f53d74dc54bc5b200cb9e23))
* Add test for authn/authz context propagation ([`60f6237ed`](https://github.com/rabbitmq/rabbitmq-server/commit/60f6237ed5eb666dd0dbc0dd9fcd6c464bf623b4))
* Merge pull request #2167 from rabbitmq/basic-get-sac-qq ([`9aae45a63`](https://github.com/rabbitmq/rabbitmq-server/commit/9aae45a632a19b2b28bdda0c7238e50b45a8c9f2))
* Merge pull request #2172 from rabbitmq/velimir-avoid-get-amqp-params-call ([`b3510fe8e`](https://github.com/rabbitmq/rabbitmq-server/commit/b3510fe8e6aac8dd43db9ac99776abd62fcbc29c))
* Merge pull request #2171 from rabbitmq/rabbitmq-server-2170 ([`a9faf63af`](https://github.com/rabbitmq/rabbitmq-server/commit/a9faf63afe22837a1d1967995f01f9955f188671))
* Fix a rabbit_mgmt_util extraction leftover ([`27b2aaa74`](https://github.com/rabbitmq/rabbitmq-server/commit/27b2aaa74656a02b5cbd05a255ff1574290463b8))
* Merge pull request #2160 from rabbitmq/rabbitmq-management-749 ([`5226eaf98`](https://github.com/rabbitmq/rabbitmq-server/commit/5226eaf98ac8081054f7b3a3fb8a351366ab98db))
* Merge pull request #2146 from rabbitmq/qq-local-delivery ([`0458986a1`](https://github.com/rabbitmq/rabbitmq-server/commit/0458986a1b50166f4bb4cc0706ca056bedf4b147))
* Merge pull request #2163 from rabbitmq/consumer-timeout-schema ([`1ff203957`](https://github.com/rabbitmq/rabbitmq-server/commit/1ff203957e618c3a5b1f1645accc473455d190d8))
* Merge pull request #2162 from rabbitmq/rabbitmq-server-2161-empty-metadata-on-upgrade ([`2e4b07b6b`](https://github.com/rabbitmq/rabbitmq-server/commit/2e4b07b6b5bb3b6e9f60c53b9acfee0588ee3129))
* Merge pull request #2154 from rabbitmq/improve-error-handling-qq ([`92f90d239`](https://github.com/rabbitmq/rabbitmq-server/commit/92f90d239d9aa3299392a9d0aaa500a5ba3d5d50))
* Merge pull request #2159 from rabbitmq/rabbitmq-server-2158 ([`101d9a25d`](https://github.com/rabbitmq/rabbitmq-server/commit/101d9a25d811e344630ef1b5d2b3b39531e0b0eb))
* Warn about HiPE deprecation ([`a78518702`](https://github.com/rabbitmq/rabbitmq-server/commit/a7851870291a8839e8ec97d98b1b735571ad1129))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`965482f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/965482f293b1bbf9ea2a93b3a49dd66b83280ade))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`2c94df7`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/2c94df7c71542c533e233b92964f34ec14490143))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`6b986ad`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/6b986adc48aa5d100c85ceb0891ff77ca7e0caa5))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`1de459a`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/1de459a72297a9f32b70292fe27e45c1aca96adf))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`7105ce9`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7105ce98353a20ac6fc7a7fd565464d444c3de9d))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`178a03a`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/178a03aae6cf6087efe5ac59c99345ad7cb29cad))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`f41857d`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/f41857d9b865c7c417ed8e293a22257c317e708e))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`dc6c722`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/dc6c722ef7badff1bae4a19b6c7c5a9b9673bc13))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`568d005`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/568d00517af289a7aeb41f085deab0189e500b27))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`e5b82d7`](https://github.com/rabbitmq/rabbitmq-federation/commit/e5b82d7817c02b7712b6ec68daa5eeda03576514))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`76ac5ac`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/76ac5ac9bff7335190d4c74ba750672acb701625))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`43e2f4b`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/43e2f4be1693c8d768f1580bfe04d1d9e1d21299))
* Merge pull request #223 from rabbitmq/velimir-avoid-get-amqp-params-call ([`80d7079`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/80d70792a24f4c5e3769b2a057bb61157dde7a5e))
* Merge pull request #217 from velimir/cache-topic-access ([`afb1430`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/afb143063b461a9a0ed62eefb8f7905c4a8c7549))
* Merge pull request #216 from velimir/convert-cache ([`7a7d6ea`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7a7d6ead87eeb21b6b138ed514f3b9b62909ab35))
* Merge pull request #215 from rabbitmq/rabbitmq-mqtt-214 ([`7f99edc`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7f99edc04ed142b2a07fd120144497648a56bffe))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`071a242`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/071a242aab60cc7bc91f41d5ce87f76f863b828b))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`01db35d`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/01db35d20a9e1e5fa0715887df43747e811bb6bb))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`4fb9c2d`](https://github.com/rabbitmq/rabbitmq-sharding/commit/4fb9c2d983ded97aec0445c76c56b067d2b7f889))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`033cf21`](https://github.com/rabbitmq/rabbitmq-shovel/commit/033cf21af5d6a43ad6c9bd5d727319456edd5643))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.8.1`:

* Merge pull request #142 from rabbitmq/rabbitmq-web-stomp-116 ([`68c201d`](https://github.com/rabbitmq/rabbitmq-stomp/commit/68c201d0e29a6c4124f880b668b7efbaf7eaa1a2))
* Update rabbitmq-components.mk ([`73afbbf`](https://github.com/rabbitmq/rabbitmq-stomp/commit/73afbbf64247507f6a1201a95fd287ee76a5c92f))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`a6cfa87`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a6cfa873a5dc837018aeb30430e1177333f9c644))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`d33af6b`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d33af6bac7ef08bc7bdf3dda719fec4ee2bc669e))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.8.1`:

* Merge pull request #88 from rabbitmq/mgmt-less-improvements ([`b96d328`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b96d3284e54a8c32468ffb3d1905f042be245a96))
* Update rabbitmq-components.mk ([`160ebba`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/160ebba45c6ad199d57ef61f1a7e8502842a7bf3))
* Merge pull request #89 from rabbitmq/rabbitmq-management-749 ([`4aabc2c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/4aabc2cb05c6ac57e0fd5b0c2b5a63b1173fb36c))
* Merge pull request #87 from rabbitmq/rabbitmq-management-agent-86 ([`c3053f9`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c3053f9b8df311c653956c702c9d4e33a11954bd))
* Merge pull request #84 from rabbitmq/exometer-slide-remove-orddict ([`fc2924a`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/fc2924a0c74b98fbcd52ab6166c0a4ef8d04a629))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.8.1`:

* Merge pull request #753 from rabbitmq/mgmt-less-improvements ([`8e361b5d`](https://github.com/rabbitmq/rabbitmq-management/commit/8e361b5db6cfbab8100225e9b289111fa128af01))
* A follow-up to 7b44510fc03139df0917686cce8c28da12846032, rabbitmq/rabbitmq-server#2171 ([`f76904a9`](https://github.com/rabbitmq/rabbitmq-management/commit/f76904a99476af097ab55aee10fed4e9be633a53))
* Adapt another test for rabbitmq/rabbitmq-server#2171 ([`9633d9b9`](https://github.com/rabbitmq/rabbitmq-management/commit/9633d9b9e2b3c1780d372fd360aa6e354da9854b))
* Update rabbitmq-components.mk ([`c4875c70`](https://github.com/rabbitmq/rabbitmq-management/commit/c4875c709b5a73e6d4acf5f74c128bb1bc0d87a9))
* Merge pull request #755 from velimir/replace-chsrc-with-authz-context ([`5dc45abc`](https://github.com/rabbitmq/rabbitmq-management/commit/5dc45abc7f8d498dd190d282f8e2260c94da5e15))
* Adapt a test for rabbitmq/rabbitmq-server#2171 ([`92008642`](https://github.com/rabbitmq/rabbitmq-management/commit/92008642bbb67d4852fb0beb07ffe5719fe86480))
* Forward more functions moved to rabbit_misc ([`6ea7e2ce`](https://github.com/rabbitmq/rabbitmq-management/commit/6ea7e2ceaa321232c940e2d231c25dd3cb4cedf0))
* Merge pull request #750 from rabbitmq/rabbitmq-management-749 ([`660f6061`](https://github.com/rabbitmq/rabbitmq-management/commit/660f606147e14474d6e08e78f854a52fc0768827))
* Memory breakdown: clarify ([`9e36b5e7`](https://github.com/rabbitmq/rabbitmq-management/commit/9e36b5e7699714ef95a42f4ba853aaa6856c7b67))
* Use decent language to refer to follower mirrored queue replicas ([`e6db410d`](https://github.com/rabbitmq/rabbitmq-management/commit/e6db410dd16aa002cfefd3cada5f05b4c3504a74))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`dd9f8f5`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/dd9f8f562b2017dc9ff7aaeb52cba055d89a0e4b))
* Use a more compact h target view ([`1db283d`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/1db283db9d82df3c1e3dd5907deb3fb19b113d81))
* Update metrics doc with new queue metrics, improve formatting ([`af2b027`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/af2b02747a451a387b4880d4a1044aa27be613a5))
* Merge pull request #20 from rabbitmq/fix-queue-metrics-refs ([`fab39a7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fab39a7d311b4d47ca6ae421006cd78029f132cf))
* Merge pull request #17 from MarcialRosales/master ([`7b4c1fd`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/7b4c1fdde43a38dba6a56f56a16b743bba0a12af))
* Ignore test/config_schema_SUITE_data/schema/ ([`30d4237`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/30d4237b534edc2a638b80eea33ed4415d300693))
* Update README.md (cherry picked from commit b75abd99afd5361e7359a17e0ac7ecea21f2e7cf) ([`f469a38`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/f469a38e945bb17a098b8a4438d9a618e702de1f))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`4901208`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/4901208c802b5a25ee40127c4e51ddda36bca232))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`6cf495f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/6cf495fc50408225d2896843ec98b30f9349c7b5))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`b29b4b2`](https://github.com/rabbitmq/rabbitmq-top/commit/b29b4b2909b4fecfb1d65438a72f62349aa5d577))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`06f476a`](https://github.com/rabbitmq/rabbitmq-tracing/commit/06f476a2a0adee3212479cd6739c8374ec30be24))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`d876ed1`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d876ed10dfc8afe9e08b48ade116a88709bf3a78))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`0dace7d`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/0dace7dca2030f09db1e9243b26b17e7b2be19fa))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.8.1`:

* Merge pull request #117 from rabbitmq/rabbitmq-web-stomp-116 ([`3d915d7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3d915d707caff02f860ce9c9d5bb8aec65011a22))
* Update rabbitmq-components.mk ([`8f5098c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/8f5098ced4452a77d0ab3712103e030d1803c948))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`3d46a6e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3d46a6e9ba2de958472a1e10bbbeb7223ef53901))

## [`rabbitmq-aws`](https://github.com/rabbitmq/rabbitmq-aws)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`c48946c`](https://github.com/rabbitmq/rabbitmq-aws/commit/c48946c55666ceda6ea29197fdfcb48773932919))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`4d6ec0c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/4d6ec0cd19e5c3a31950394ec34a3bad501a7a61))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`4a0de64`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/4a0de648043a97bbc4dc58b499855e9ddb8faecf))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.8.1`:

* examples/minikube: adapt README to latest Make file changes ([`84864a9`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/84864a97c2a597c056893964dbd16fc75331a2d9))
* Make default minikube example make target wait for cluster formation ([`114f266`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/114f2661154b05b4b3ed0a7151a0dc434ff31fcd))
* List formatting ([`c86ec3a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c86ec3a95ad45f09e0914ddd1ceb1cc543530fb1))
* Merge pull request #60 from rabbitmq/convert-examples-to-minikube ([`25767cf`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/25767cf568fec63a2978ec04f85bd45b84b8f379))
* Update rabbitmq-components.mk ([`734b9b7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/734b9b778e656542b1392b1d406a35b065e02b20))
* Sync the stateful set example with master ([`544a606`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/544a606554ca5636d33a566da2de7cf992b2fc4d))
* Merge pull request #59 from linehrr/master fixed statefulSet deployment to be compatible to new k8s definition (cherry picked from commit c725987c9ec98b81289692ecb596682881be42c9) ([`237a668`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/237a66820918429030f0f511e618325ba7d27b53))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`bed8ad0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/bed8ad0c7db9a3ebd2748ed1c64bfbb965ddbae4))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`dd8622b`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/dd8622b40517cde905b1afe7da861455313a2f11))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.8.1`:

* Update rabbitmq-components.mk ([`1c15e27`](https://github.com/rabbitmq/rabbitmq-server-release/commit/1c15e2724624a9f722d289d1f12602a42dbd5311))
* Add package changelog entries for 3.8.2-rc.1 ([`d3e55db`](https://github.com/rabbitmq/rabbitmq-server-release/commit/d3e55dbd5dda6b3482082438bc29a2bdc22eb6bc))
