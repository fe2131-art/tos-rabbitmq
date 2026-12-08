# RabbitMQ for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[RabbitMQ](https://github.com/rabbitmq/rabbitmq-server) — an
open-source message broker — for TerraMaster NAS devices
running TOS 7.0+.

Single container, no external database. Packaged from the
official RabbitMQ management container image,
`rabbitmq:4.4.1-management`. Broker data lives in the TOS
data folder. Only the management interface (web interface and
HTTP API) is published, on port 18147; the AMQP port is not
published, so AMQP clients cannot connect directly — queues,
exchanges and messages are managed through the web interface
and HTTP API.

## License

RabbitMQ is licensed under the **MPL-2.0** license (some files
Apache-2.0); see `upstream-LICENSE.txt`. There is no commercial
carve-out in the shipped image.

## First run

Sign in with the default administrator `guest` / `guest`, then
immediately create your own administrator and delete or change
the guest account. The management interface is plain HTTP, so
use it only on a trusted LAN and never expose it to the
internet. Back up the data folder with the rest of your NAS
data: it holds the broker data.
