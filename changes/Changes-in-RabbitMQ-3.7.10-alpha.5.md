# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* plugins_dist_dir/0 => plugins_dir/0 ([`1fa96f8a9`](https://github.com/rabbitmq/rabbitmq-server/commit/1fa96f8a9bdee8ca7f22345673386d4d5921339d))
* rabbitmq_plugins: export plugins_dist_dir/0, plugins_expand_dir/0, introduce enabled_plugins_file/0 ([`1dfc44a2f`](https://github.com/rabbitmq/rabbitmq-server/commit/1dfc44a2f898819eee6a1f07da8bfbf3015b9865))
* Contributors are welcome on the mailing list ([`1af6e96e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1af6e96e0c7661089b78c390e7ba5666068f3347))
* README updates ([`e1fdcc52a`](https://github.com/rabbitmq/rabbitmq-server/commit/e1fdcc52a5af371bd61fd6060cbad88b1b491ce5))
* Update rabbitmq.conf.example for #1784 ([`f14f48bbb`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f48bbb1b922b5809bd1aa82bbf3f3c035d52d))
* Make it possible to configure kernel.inet_dist_listen_{min,max} via new style config ([`4c5a11364`](https://github.com/rabbitmq/rabbitmq-server/commit/4c5a11364b8610b9f259f5e2a8f70a11ada56666))
* Don't force -q in rabbitmq-plugins ([`aa0aba891`](https://github.com/rabbitmq/rabbitmq-server/commit/aa0aba89194fc97df107f790c7dc27001fb5a56e))
* Don't force --formatter=plugins on rabbitmq-plugins commands ([`d44ab5a3e`](https://github.com/rabbitmq/rabbitmq-server/commit/d44ab5a3ee93e6378f7be8f2092f0aa7b56c8701))
* Merge pull request #1776 from rabbitmq/rabbitmq-cli-276 ([`89ee42bab`](https://github.com/rabbitmq/rabbitmq-server/commit/89ee42bab64307490525dcb52ae23dc6177f3ae4))
* Merge pull request #1778 from rabbitmq/rabbitmq-server-1777 ([`ae2d2818f`](https://github.com/rabbitmq/rabbitmq-server/commit/ae2d2818ff34c3f02e3430f1882fea471024c367))
* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* More tests that use empty publish properties ([`f5dc846`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f5dc8461f95a0ae8929dca7d5a20e41035a5d98a))
* Add a few basic tests that use blank AMQP 0-9-1 publish properties ([`582d1b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/582d1b70af3e224c6cf3da12c55bdb43a19ad0df))
* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.9`:

* README edits ([`66f7eb8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66f7eb819b23813dba87690515567480e9a9a58a))
* Fix enabled plugin ([`5b6206a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5b6206a927a1cc46bef6715d621443a952c248cf))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))

# Changes since RabbitMQ 3.7.9

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.7.9`:

* rabbitmq-run.mk: Fix stop-brokers with NODES > 1 ([`e6e27f5`](https://github.com/rabbitmq/rabbitmq-common/commit/e6e27f5c21443110a1a906f0d69868a9d43709d3))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.7.9`:

* plugins_dist_dir/0 => plugins_dir/0 ([`1fa96f8a9`](https://github.com/rabbitmq/rabbitmq-server/commit/1fa96f8a9bdee8ca7f22345673386d4d5921339d))
* rabbitmq_plugins: export plugins_dist_dir/0, plugins_expand_dir/0, introduce enabled_plugins_file/0 ([`1dfc44a2f`](https://github.com/rabbitmq/rabbitmq-server/commit/1dfc44a2f898819eee6a1f07da8bfbf3015b9865))
* Contributors are welcome on the mailing list ([`1af6e96e0`](https://github.com/rabbitmq/rabbitmq-server/commit/1af6e96e0c7661089b78c390e7ba5666068f3347))
* README updates ([`e1fdcc52a`](https://github.com/rabbitmq/rabbitmq-server/commit/e1fdcc52a5af371bd61fd6060cbad88b1b491ce5))
* Update rabbitmq.conf.example for #1784 ([`f14f48bbb`](https://github.com/rabbitmq/rabbitmq-server/commit/f14f48bbb1b922b5809bd1aa82bbf3f3c035d52d))
* Make it possible to configure kernel.inet_dist_listen_{min,max} via new style config ([`4c5a11364`](https://github.com/rabbitmq/rabbitmq-server/commit/4c5a11364b8610b9f259f5e2a8f70a11ada56666))
* Don't force -q in rabbitmq-plugins ([`aa0aba891`](https://github.com/rabbitmq/rabbitmq-server/commit/aa0aba89194fc97df107f790c7dc27001fb5a56e))
* Don't force --formatter=plugins on rabbitmq-plugins commands ([`d44ab5a3e`](https://github.com/rabbitmq/rabbitmq-server/commit/d44ab5a3ee93e6378f7be8f2092f0aa7b56c8701))
* Merge pull request #1776 from rabbitmq/rabbitmq-cli-276 ([`89ee42bab`](https://github.com/rabbitmq/rabbitmq-server/commit/89ee42bab64307490525dcb52ae23dc6177f3ae4))
* Merge pull request #1778 from rabbitmq/rabbitmq-server-1777 ([`ae2d2818f`](https://github.com/rabbitmq/rabbitmq-server/commit/ae2d2818ff34c3f02e3430f1882fea471024c367))
* Garbage collect after vhost recovery ([`88dea0538`](https://github.com/rabbitmq/rabbitmq-server/commit/88dea053881b12ab33ab6232860350da2a1b95f9))

## [`rabbitmq-amqp1.0-common`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common)

Commits since `v3.7.9`:

* Make amqp_sequence roundtrippable ([`3847870`](https://github.com/rabbitmq/rabbitmq-amqp1.0-common/commit/38478701e69a62f5995dd21f60790d9960debd33))

## [`rabbitmq-amqp1.0-client`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client)

Commits since `v3.7.9`:

* Sync rabbitmq-components.mk with v3.7.x in common ([`8e33365`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/8e33365326d52c2e6573c45173a4a720ef572182))
* Update rabbitmq-components.mk ([`2937e90`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/2937e9063f45903a5be4056270b3204115f12903))
* Add test for large message sizes. ([`f46210f`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/f46210f750faae1e6df2fcc14cd2d079af39f8cd))
* Handle transfer frames without deliver_id ([`a86fd24`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/a86fd2492860360b7c7d1b64cec99f6414871b2a))
* Remove commented out code ([`373bcfb`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/373bcfbe860076a01276b6af5d2d961f95c33b9d))
* Add API for client to pass the drain flag ([`c598052`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/c5980529ac4f500e8cf86e71b49106d8e3c4babc))
* Add amqp10_msg:body_bin/1 function ([`dd477df`](https://github.com/rabbitmq/rabbitmq-amqp1.0-client/commit/dd477df304978851885d0090168e77f9e8eb6d44))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.7.9`:

* More tests that use empty publish properties ([`f5dc846`](https://github.com/rabbitmq/rabbitmq-shovel/commit/f5dc8461f95a0ae8929dca7d5a20e41035a5d98a))
* Add a few basic tests that use blank AMQP 0-9-1 publish properties ([`582d1b7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/582d1b70af3e224c6cf3da12c55bdb43a19ad0df))
* More coercion to proplists, more cases in tests ([`75b394d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/75b394d2241a740715293cf7d817e13011753dbf))
* Convert Shovel definitions to proplists before validating ([`2ea4e7e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/2ea4e7e659f99d294e582da418118fdb4c122bae))
* Update git-commit-msgs link ([`d5a3302`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d5a3302b4a249b82af54ba3f907a603e327cf660))
* Handle amqp encoded body values. ([`6927a8d`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6927a8d1df9ef181997b8d7750647a20162c2f96))
* Wait for credit when setting up destination ([`6742217`](https://github.com/rabbitmq/rabbitmq-shovel/commit/6742217a426199f80e03396b437a5ecf26569036))
* remove unused 'IGNORE_FIELDS' & 'EXTRA_KEYS' macros ([`3d7594a`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3d7594aa311aaca9fff74066f2058d6c93243f9c))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.7.9`:

* Travis: update Elixir version, test on OTP 21.x but not 19.x ([`f24d1fba`](https://github.com/rabbitmq/rabbitmq-management/commit/f24d1fba9591c11146e28f80d34ff2f8108c2079))
* Add a basic definition import case that includes a vhost connection limit param ([`aba68cc1`](https://github.com/rabbitmq/rabbitmq-management/commit/aba68cc1378ff8b8a66309067588ef22fe328e6d))
* Add parameters to vhost definitions export/import. ([`8dc4c0aa`](https://github.com/rabbitmq/rabbitmq-management/commit/8dc4c0aaf17c7fc316224883460e9f540316d980))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.7.9`:

* README edits ([`66f7eb8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/66f7eb819b23813dba87690515567480e9a9a58a))
* Fix enabled plugin ([`5b6206a`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5b6206a927a1cc46bef6715d621443a952c248cf))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.7.9`:

* Drive by cosmetic changes ([`ba3d4a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/ba3d4a805e060f1534e54f4979f87a1df5875b26))
* Refactor Web-STOMP to be closer to Web-MQTT ([`4cb00b4`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/4cb00b48bea1cca724473451ef37f670423dd015))

## [`rabbitmq-server-release`](https://github.com/rabbitmq/rabbitmq-server-release)

Commits since `v3.7.9`:

* Use ocf_attribute_target instead of crm_node ([`f8403e0`](https://github.com/rabbitmq/rabbitmq-server-release/commit/f8403e09da585dc904bcc65d0b2a69853e69190c))
