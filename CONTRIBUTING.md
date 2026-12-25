# Contributing

Thanks for helping improve golang-queue!

## Before you start

- Open issues and pull requests in the repository they affect. For example, NSQ-specific changes belong in [nsq](https://github.com/golang-queue/nsq), and core queue changes in [queue](https://github.com/golang-queue/queue).
- For large changes or changes to the public API, open an issue first to discuss the approach.
- Report vulnerabilities as described in the [security policy](https://github.com/golang-queue/.github/blob/main/SECURITY.md), not in a public issue.

## Development

Use the Go version declared in the repository's `go.mod`. Most repositories provide these commands:

```sh
make fmt   # format the code
make lint  # run golangci-lint
make test  # run the tests
```

If there is no `test` target, run `go test -race ./...`.

### Backend tests

Tests for the NSQ, NATS, Redis and RabbitMQ packages start their services with [Testcontainers](https://golang.testcontainers.org/), so Docker must be running.

The NATS tests also need two servers on fixed ports:

```sh
docker run -d --name nats-1 -p 4222:4222 nats
docker run -d --name nats-2 -p 4223:4222 nats
```

## Pull requests

- Keep each pull request focused on one change.
- Add or update tests for behavior changes, and update the documentation when needed.
- Use [Conventional Commits](https://www.conventionalcommits.org/) style titles, such as `fix: handle empty payload` or `docs(readme): clarify retries`.
- Describe any breaking change clearly.
