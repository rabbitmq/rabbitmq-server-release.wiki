# Changes since RabbitMQ 3.7.23-rc.1

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.22`:

* feature_flags_SUITE: Stop nodes if feature flags are unavailable ([`440da699a`](https://github.com/rabbitmq/rabbitmq-server/commit/440da699a552879ee2ddb8646ce0ba23644e637c))
* feature_flags_SUITE: Cleanup other plugins in `my_plugin/plugins` ([`9c4d89d4c`](https://github.com/rabbitmq/rabbitmq-server/commit/9c4d89d4c9267cac5183fae022b6c685f23e24a5))
* feature_flags_SUITE: Use `ff_from_testsuite` wherever possible ([`c8cb9efe0`](https://github.com/rabbitmq/rabbitmq-server/commit/c8cb9efe0cd0c611a6648d81c4965f6a798aa502))
* feature_flags_SUITE: Check feature flag support state ([`5d8f40327`](https://github.com/rabbitmq/rabbitmq-server/commit/5d8f403273bc673e465fb8117120e5a10f739aa9))
* feature_flags_SUITE: Just set the extra plugin path ([`c4da5efc2`](https://github.com/rabbitmq/rabbitmq-server/commit/c4da5efc258f8e772c0db51d9c8d90efad3138b8))
* rabbit_channel: Restore start_link/11 for backward compatibility ([`5d3700584`](https://github.com/rabbitmq/rabbitmq-server/commit/5d37005847387475a4ddd2a366a515887c65379b))
* Adapt authn/authz context propagation test to 3.7.x ([`16c02bf76`](https://github.com/rabbitmq/rabbitmq-server/commit/16c02bf7644d887eb489a688c8485b1487ea400e))
* Add test for authn/authz context propagation ([`fcc458d0d`](https://github.com/rabbitmq/rabbitmq-server/commit/fcc458d0daaf7e9da9510dc6a4295299142b4b41))
* Remove log statement ([`bf9ac909f`](https://github.com/rabbitmq/rabbitmq-server/commit/bf9ac909fda2379d6676c7f3156d7595079f6cf3))
* Drop channel source, correct optional variable extraction ([`2344cd19d`](https://github.com/rabbitmq/rabbitmq-server/commit/2344cd19d92b9b580ccfe11537fa584abe5670ea))
* avoid synchronous call to a connection process from a channel process ([`54986c20a`](https://github.com/rabbitmq/rabbitmq-server/commit/54986c20a6325027bf2e00994146eefcfb22aa6d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.22`:

* Merge pull request #142 from rabbitmq/rabbitmq-web-stomp-116 ([`f97a01c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f97a01c635aeb954fdcfc9a657bf9cda6a3e7b63))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.22`:

* Run down queue queries immediately after forcing vhost failure ([`62df694b`](https://github.com/rabbitmq/rabbitmq-management/commit/62df694bbb0a1424008f8d52349ae64eccaaac4b))
* pass authorisation context instead of channel source ([`76e2b373`](https://github.com/rabbitmq/rabbitmq-management/commit/76e2b373321da26e071f07b7d85dff370c037996))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.22`:

* Merge pull request #117 from rabbitmq/rabbitmq-web-stomp-116 Add support for client certificate authentication (cherry picked from commit 00dfc98fcd5f67bb0740fd5c8eab7ca6279dc6cd) ([`5b9eec7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5b9eec7840d865f0ef446c3ec52830293d95bda1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.23-rc.1`:

* Merge pull request #12 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`3512288`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3512288941d1c6908a73a0792c6a34e6488a3d02))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.23-rc.1`:

* Merge pull request #38 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`1d3e75a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/1d3e75aa91b2c24a7b59fde72137c72958e9a75f))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.23-rc.1`:

* Merge pull request #21 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`f3212a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f3212a020d68f098229dfbb252a0bd136edb55bd))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.23-rc.1`:

* Add package changelog entries for 3.7.23 ([`8502a5f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8502a5f753545853d59dca204ae14b7ab361dd12))

# Changes since RabbitMQ 3.7.22

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.22`:

* feature_flags_SUITE: Stop nodes if feature flags are unavailable ([`440da699a`](https://github.com/rabbitmq/rabbitmq-server/commit/440da699a552879ee2ddb8646ce0ba23644e637c))
* feature_flags_SUITE: Cleanup other plugins in `my_plugin/plugins` ([`9c4d89d4c`](https://github.com/rabbitmq/rabbitmq-server/commit/9c4d89d4c9267cac5183fae022b6c685f23e24a5))
* feature_flags_SUITE: Use `ff_from_testsuite` wherever possible ([`c8cb9efe0`](https://github.com/rabbitmq/rabbitmq-server/commit/c8cb9efe0cd0c611a6648d81c4965f6a798aa502))
* feature_flags_SUITE: Check feature flag support state ([`5d8f40327`](https://github.com/rabbitmq/rabbitmq-server/commit/5d8f403273bc673e465fb8117120e5a10f739aa9))
* feature_flags_SUITE: Just set the extra plugin path ([`c4da5efc2`](https://github.com/rabbitmq/rabbitmq-server/commit/c4da5efc258f8e772c0db51d9c8d90efad3138b8))
* rabbit_channel: Restore start_link/11 for backward compatibility ([`5d3700584`](https://github.com/rabbitmq/rabbitmq-server/commit/5d37005847387475a4ddd2a366a515887c65379b))
* Adapt authn/authz context propagation test to 3.7.x ([`16c02bf76`](https://github.com/rabbitmq/rabbitmq-server/commit/16c02bf7644d887eb489a688c8485b1487ea400e))
* Add test for authn/authz context propagation ([`fcc458d0d`](https://github.com/rabbitmq/rabbitmq-server/commit/fcc458d0daaf7e9da9510dc6a4295299142b4b41))
* Remove log statement ([`bf9ac909f`](https://github.com/rabbitmq/rabbitmq-server/commit/bf9ac909fda2379d6676c7f3156d7595079f6cf3))
* Drop channel source, correct optional variable extraction ([`2344cd19d`](https://github.com/rabbitmq/rabbitmq-server/commit/2344cd19d92b9b580ccfe11537fa584abe5670ea))
* avoid synchronous call to a connection process from a channel process ([`54986c20a`](https://github.com/rabbitmq/rabbitmq-server/commit/54986c20a6325027bf2e00994146eefcfb22aa6d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.7.22`:

* Merge pull request #142 from rabbitmq/rabbitmq-web-stomp-116 ([`f97a01c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/f97a01c635aeb954fdcfc9a657bf9cda6a3e7b63))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.22`:

* Run down queue queries immediately after forcing vhost failure ([`62df694b`](https://github.com/rabbitmq/rabbitmq-management/commit/62df694bbb0a1424008f8d52349ae64eccaaac4b))
* pass authorisation context instead of channel source ([`76e2b373`](https://github.com/rabbitmq/rabbitmq-management/commit/76e2b373321da26e071f07b7d85dff370c037996))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.22`:

* Merge pull request #117 from rabbitmq/rabbitmq-web-stomp-116 Add support for client certificate authentication (cherry picked from commit 00dfc98fcd5f67bb0740fd5c8eab7ca6279dc6cd) ([`5b9eec7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5b9eec7840d865f0ef446c3ec52830293d95bda1))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.7.22`:

* Merge pull request #12 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`3512288`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3512288941d1c6908a73a0792c6a34e6488a3d02))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.7.22`:

* Merge pull request #38 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`1d3e75a`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/1d3e75aa91b2c24a7b59fde72137c72958e9a75f))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.7.22`:

* Merge pull request #21 from rabbitmq/rabbitmq-peer-discovery-etcd-20 ([`f3212a0`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/f3212a020d68f098229dfbb252a0bd136edb55bd))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.22`:

* Add package changelog entries for 3.7.23 ([`8502a5f`](https://github.com/rabbitmq/rabbitmq-server-release/commit/8502a5f753545853d59dca204ae14b7ab361dd12))
* Add package changelog entries for 3.7.23-rc.1 ([`4bc8413`](https://github.com/rabbitmq/rabbitmq-server-release/commit/4bc8413240a0e067ccbf35bea44abcd89927610b))
