# golang-queue

A Go library for running background jobs on a pool of goroutines. Start with the built-in in-memory ring buffer, then switch to a message broker when you need one.

## Quick start

Requires Go 1.26.10 or above.

```sh
go get github.com/golang-queue/queue@latest
```

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/golang-queue/queue"
)

func main() {
	q := queue.NewPool(5)
	defer q.Release() // drain pending tasks, then stop

	if err := q.QueueTask(func(ctx context.Context) error {
		fmt.Println("Hello, Gopher!")
		return nil
	}); err != nil {
		log.Println(err)
	}
}
```

See the [full documentation](https://github.com/golang-queue/queue#readme) for retries, timeouts and metrics.

## Backends

| Backend | Package |
| --- | --- |
| Ring buffer (in-memory, default) | [queue](https://github.com/golang-queue/queue) |
| NSQ | [nsq](https://github.com/golang-queue/nsq) |
| NATS | [nats](https://github.com/golang-queue/nats) |
| Redis Pub/Sub | [redisdb](https://github.com/golang-queue/redisdb) |
| Redis Streams | [redisdb-stream](https://github.com/golang-queue/redisdb-stream) |
| RabbitMQ | [rabbitmq](https://github.com/golang-queue/rabbitmq) |

External backends use `Queue` with serialized messages; `QueueTask` closures only run in-process.

## How it works

The default backend is an in-memory ring buffer.

![Tasks passing through the default ring buffer queue](https://user-images.githubusercontent.com/21979/229392960-a779504a-802d-40e8-9db3-1595f27726ac.svg)

Replace it with an external service such as NSQ, NATS or Redis.

![Tasks passing through an external queue service](https://user-images.githubusercontent.com/21979/229392964-7e78fb0e-a9e4-45bc-8f66-934f78512c04.svg)

Run multiple producers and consumers.

![Multiple producers and consumers sharing a queue service](https://user-images.githubusercontent.com/21979/229641872-270c6352-3e0d-4ad5-bcda-e29e22cd8dac.svg)

## More

- [example](https://github.com/golang-queue/example): runnable examples
- [contrib](https://github.com/golang-queue/contrib): logger integrations
- [benchmark](https://github.com/golang-queue/benchmark): queue implementation benchmarks
