# Changes since RabbitMQ 3.9.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-common/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-common/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-common/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-common/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-common/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-common/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-common/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-common/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-common/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-common/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-common/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-common/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-common/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-common/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-common/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-server/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-server/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-server/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-server/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-server/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-server/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-server/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-server/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-server/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-server/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-server/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-server/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-server/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-server/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-server/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-federation/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-federation/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-federation/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-federation/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-federation/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-federation/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-federation/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-federation/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-federation/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-federation/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-federation/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-federation/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-federation/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-sharding/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-sharding/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-sharding/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-sharding/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-shovel/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-shovel/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-shovel/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stomp/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stomp/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stomp/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stream`](https://github.com/rabbitmq/rabbitmq-stream)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stream/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stream/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stream/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stream/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stream/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stream/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stream/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stream/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stream/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stream/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stream/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stream/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stream/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stream/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stream/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stream-management`](https://github.com/rabbitmq/rabbitmq-stream-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-top/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-top/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-top/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-top/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-top/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-top/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-top/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-top/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-top/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-top/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-top/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-top/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-top/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-top/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-top/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-tracing/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-tracing/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-tracing/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [``](https://github.com/rabbitmq/)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq//commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq//commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq//commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq//commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq//commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq//commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq//commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq//commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq//commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq//commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq//commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq//commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq//commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq//commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq//commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

# Changes since RabbitMQ 3.9.3

## [`rabbitmq-common`](https://github.com/rabbitmq/rabbitmq-common)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-common/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-common/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-common/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-common/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-common/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-common/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-common/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-common/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-common/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-common/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-common/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-common/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-common/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-common/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-common/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-server`](https://github.com/rabbitmq/rabbitmq-server)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-server/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-server/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-server/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-server/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-server/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-server/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-server/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-server/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-server/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-server/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-server/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-server/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-server/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-server/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-server/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-amqp1.0`](https://github.com/rabbitmq/rabbitmq-amqp1.0)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-amqp1.0/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-cache`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-cache/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-http`](https://github.com/rabbitmq/rabbitmq-auth-backend-http)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-http/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-ldap`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-ldap/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-backend-oauth2`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-backend-oauth2/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-auth-mechanism-ssl`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-auth-mechanism-ssl/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-consistent-hash-exchange`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-consistent-hash-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-event-exchange`](https://github.com/rabbitmq/rabbitmq-event-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-event-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-federation`](https://github.com/rabbitmq/rabbitmq-federation)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-federation/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-federation/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-federation/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-federation/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-federation/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-federation/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-federation/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-federation/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-federation/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-federation/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-federation/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-federation/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-federation/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-federation/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-federation-management`](https://github.com/rabbitmq/rabbitmq-federation-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-federation-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-jms-topic-exchange`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-jms-topic-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-management`](https://github.com/rabbitmq/rabbitmq-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-management-agent`](https://github.com/rabbitmq/rabbitmq-management-agent)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-management-agent/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-mqtt`](https://github.com/rabbitmq/rabbitmq-mqtt)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-mqtt/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-aws`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-aws/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-common`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-common/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-consul`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-consul/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-etcd`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-etcd/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-peer-discovery-k8s`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-prometheus`](https://github.com/rabbitmq/rabbitmq-prometheus)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-prometheus/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-random-exchange`](https://github.com/rabbitmq/rabbitmq-random-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-random-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-recent-history-exchange`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-recent-history-exchange/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-sharding`](https://github.com/rabbitmq/rabbitmq-sharding)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-sharding/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-sharding/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-sharding/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-sharding/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-sharding/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-sharding/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-sharding/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-sharding/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-sharding/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-sharding/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-shovel`](https://github.com/rabbitmq/rabbitmq-shovel)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-shovel/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-shovel/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-shovel/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-shovel/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-shovel/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-shovel/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-shovel/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-shovel/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-shovel/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-shovel/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-shovel-management`](https://github.com/rabbitmq/rabbitmq-shovel-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-shovel-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stomp`](https://github.com/rabbitmq/rabbitmq-stomp)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stomp/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stomp/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stomp/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stomp/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stomp/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stomp/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stomp/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stomp/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stomp/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stomp/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stomp/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stream`](https://github.com/rabbitmq/rabbitmq-stream)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stream/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stream/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stream/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stream/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stream/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stream/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stream/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stream/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stream/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stream/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stream/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stream/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stream/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stream/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stream/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-stream-management`](https://github.com/rabbitmq/rabbitmq-stream-management)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-stream-management/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-top`](https://github.com/rabbitmq/rabbitmq-top)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-top/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-top/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-top/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-top/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-top/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-top/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-top/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-top/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-top/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-top/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-top/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-top/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-top/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-top/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-top/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-tracing`](https://github.com/rabbitmq/rabbitmq-tracing)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-tracing/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-tracing/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-tracing/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-tracing/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-tracing/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-tracing/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-tracing/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-tracing/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-tracing/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-tracing/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-trust-store`](https://github.com/rabbitmq/rabbitmq-trust-store)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-trust-store/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-dispatch`](https://github.com/rabbitmq/rabbitmq-web-dispatch)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-dispatch/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-mqtt`](https://github.com/rabbitmq/rabbitmq-web-mqtt)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-mqtt/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-mqtt-examples`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-mqtt-examples/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-stomp`](https://github.com/rabbitmq/rabbitmq-web-stomp)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-stomp/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [`rabbitmq-web-stomp-examples`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq/rabbitmq-web-stomp-examples/commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))

## [``](https://github.com/rabbitmq/)

Commits since `v3.9.3`:

* 3.9.4 release notes wording ([`d60ec76443`](https://github.com/rabbitmq//commit/d60ec76443a3c429aac4d097018da25ed5858257))
* Introduce TLS-related rabbitmq.conf settings for definition import ([`fb0a7f64ce`](https://github.com/rabbitmq//commit/fb0a7f64ce4b053ae6e6f05405c4a10b43b18b7c))
* Refactor definition import to allow for arbitrary sources ([`3506ca4860`](https://github.com/rabbitmq//commit/3506ca4860c1f9865e61a052bce6758c93ca0413))
* Change metric names in release notes too ([`3e39601b2c`](https://github.com/rabbitmq//commit/3e39601b2c66999f24d616ab4cea9f5c9b6e7376))
* Prometheus: alarm-related metric naming ([`d7487e1ba5`](https://github.com/rabbitmq//commit/d7487e1ba5cc942ddc54ff47e8177b064259d539))
* Add alarms prometheus collector. ([`22446b6048`](https://github.com/rabbitmq//commit/22446b60486fb28f73c4bbde34fce3fed2eae67e))
* Initial 3.9.4 release notes ([`96fa8bf57e`](https://github.com/rabbitmq//commit/96fa8bf57ebdc9353789cc1c975649cbdbd50342))
* Log a warning when Erlang cookie is overriden using an env variable ([`cd3f6e44fa`](https://github.com/rabbitmq//commit/cd3f6e44faf93f6197f9d08e7d887dc7e1192638))
* Add support for $RABBITMQ_ERLANG_COOKIE env var ([`5c924f19a8`](https://github.com/rabbitmq//commit/5c924f19a8254e10a06807938b3fb55470b181a8))
* Add support for $RABBITMQ_DEFAULT_{USER,PASS,VHOST} env vars ([`c1596d074f`](https://github.com/rabbitmq//commit/c1596d074f2074997c9d3e973761185443a508db))
* rabbit_env: Add $RABBITMQ_DEFAULT_{USER,PASS,VHOST} and $RABBITMQ_ERLANG_COOKIE vars ([`a465cd094c`](https://github.com/rabbitmq//commit/a465cd094cfe964bb4d262b8b536a43cc34f9a77))
* Merge pull request #3300 from rabbitmq/comment-why-logging-burst-limit-is-disabled ([`b21148fcd7`](https://github.com/rabbitmq//commit/b21148fcd7409df543e8e2f7ae787ee6d1e98d66))
* Logging: Disable burst limit if the log level is set to `debug` ([`b1df295628`](https://github.com/rabbitmq//commit/b1df29562800e7c49eea1491395b277c7e375c03))
* Break down metrics by node in all RabbitMQ-Stream pie charts ([`7b3f8938ce`](https://github.com/rabbitmq//commit/7b3f8938ceaed1977e227964c618e66732d46ee2))
* Add tests for the regression introduced in #3041 ([`b69f5a8780`](https://github.com/rabbitmq//commit/b69f5a87801bc6d9b7a8f08f36f79dd31fec600d))
