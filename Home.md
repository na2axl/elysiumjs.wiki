# Elysium.js

Elysium.js is a structured web framework built on [ElysiaJS](https://elysiajs.com/). The same application runs on Bun, Node.js and Cloudflare Workers. An application is made of modules that hold controllers and services, wired by dependency injection and declared with decorators.

These pages are guides: they explain how the parts fit together and walk through common tasks. The package READMEs are the reference for every option.

## Start here

- [[Getting Started]]: create a project, run it, add a route.
- [[Architecture]]: modules, services, ports and drivers, runtimes.

## Guides

| Guide | What it covers |
| --- | --- |
| [[Building an API]] | Controllers, request validation, responses, problems and results |
| [[Data and Caching]] | Models, repositories, transactions, tenancy and caches |
| [[Actions and Events]] | Validated, transactional writes with an outbox, queries and domain events |
| [[Background Jobs]] | Queues, workers and schedules |
| [[Multi-Step Flows]] | Sign-up or checkout flows with server-side state |
| [[Authentication and Security]] | Guards, sessions, CSRF, TOTP, passkeys, passwords, encryption and tokens |
| [[Permissions]] | Rules per domain, route and call checks, rules as SQL |
| [[Notifications]] | Channels with fallbacks, an inbox, mail and queued sends |
| [[Storage and Uploads]] | Disks, file records and direct uploads |
| [[Deployment]] | Building for Bun, Node.js and Cloudflare Workers |

## Packages

| Package | Role |
| --- | --- |
| [`@elysiumjs/olympus`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus) | The framework. Its subpaths hold the domains: `/mnemosyne`, `/moirai`, `/heracles`, `/ariadne`, `/harpocrates`, `/themis`, `/cerberus`, `/hermes`, `/pithos`. |
| [`@elysiumjs/bun`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/bun), [`@elysiumjs/node`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/node), [`@elysiumjs/workers`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers) | Runtimes. Import the one your application runs on. |
| [`@elysiumjs/drizzle`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/drizzle), [`@elysiumjs/redis`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/redis), [`@elysiumjs/pino`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/pino) | Backends: PostgreSQL through Drizzle ORM, Redis, and the pino logger. |
| [`@elysiumjs/styx`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/styx), [`@elysiumjs/hephaestus`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/hephaestus) | The command line tool, and builds and binaries. |
| [`@elysiumjs/argus`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/argus), [`@elysiumjs/plugin-sentry`](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/plugin-sentry) | OpenTelemetry tracing and Sentry error reporting. |
