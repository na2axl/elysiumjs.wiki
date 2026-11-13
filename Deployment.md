# Deployment

The same Elysium app runs on Bun, Node.js and Cloudflare Workers. The runtime is a value passed to `Application.register`, and `styx build` (through `@elysiumjs/hephaestus`) bundles the app for each target.

| Target | Runtime package | Build | Run |
| --- | --- | --- | --- |
| A standalone binary | `@elysiumjs/bun` | `styx build` | `./dist/my-app serve` |
| Node.js | `@elysiumjs/node` | `styx build --target node` | `node dist/server.js serve` |
| Cloudflare Workers | `@elysiumjs/workers` | `styx build --target workers` | `wrangler deploy` |

Install the build tools as a dev dependency. Styx loads their commands on its own:

```bash
bun add -d @elysiumjs/styx @elysiumjs/hephaestus
```

## Choosing a runtime

Each runtime package exports `runtime`, which the application registers:

```ts
import { runtime } from '@elysiumjs/node'; // or '@elysiumjs/bun', '@elysiumjs/workers'
import { Application } from '@elysiumjs/olympus';

@Application.register({ runtime, modules: [AppModule] })
export class App extends Application {}
```

A runtime package also brings what only that runtime can do: the `local` disk of [[Storage and Uploads]] on Bun and Node.js, Argon2id passwords on Bun, and the bindings, queues, KV, Durable Objects and R2 on Workers. Import one runtime package per app, never two.

## A binary, with Bun

`styx build` compiles the app into one executable with `bun build --compile`. It reads `hephaestus.config.ts` (`styx create my-app --features hephaestus` writes one), where you set the output name, the platforms and the files to embed:

```bash
styx build                          # for the current platform
styx build --platform linux-arm64   # for another one
styx build --all-platforms          # for every platform of the config
```

`styx hephaestus:docker` writes a Dockerfile for the binary, from the `docker` section of the config: its build and runtime images, the exposed ports and a health check.

## A bundle, for Node.js

`styx build --target node` bundles the app into one ES module, with every dependency inside except those listed in `node.external`. The entry, `src/server.ts` by default, starts the app:

```ts
import { App } from './app';

await App.start();
```

```bash
styx build --target node
node dist/server.js serve
```

The bundler emits the decorator metadata the container reads, so no `tsc` step is needed. This target needs no config file.

## A Worker, on Cloudflare

A Worker has an entry that builds the app with `createWorker()` and exports its handlers. `styx create` writes it, with a `wrangler.jsonc`, when you choose the Workers runtime:

```ts
// src/worker.ts
import { createWorker } from '@elysiumjs/workers';

import { App } from './app';

const worker = await createWorker(new App());

export const app = worker.app; // compiled ahead of time by the build

export default worker; // fetch, queue and scheduled handlers
```

Workers forbid generating code at runtime, which Elysia does for validators unless the app is compiled ahead of time. `styx build --target workers` compiles `src/worker.ts` that way into `dist/worker.js` and refuses a bundle that still generates code. Then deploy with wrangler:

```bash
styx build --target workers
wrangler deploy
```

Enable the `nodejs_compat` flag; the generated config does. Environment variables come from the Worker's vars and secrets.

On Workers, most backing services have a Cloudflare counterpart in `@elysiumjs/workers`:

| Need | On Workers |
| --- | --- |
| [[Background Jobs]] | Cloudflare Queues, handled by the Worker's `queue` handler |
| Schedules | cron triggers, with `@Workers.cron()` |
| Cache | `KeyvWorkersKV` over a KV namespace |
| Sessions | `KvSessionStore` |
| Locks and [[Multi-Step Flows]] | Durable Objects |
| Files | the `r2` disk |

Services that need a binding read it per invocation, so they are request-scoped. See [The Worker entry](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#the-worker-entry) for the details of the isolate model.

## Before going live

- **Migrations.** Run `styx migration:run` against the production database as a release step, before the new version takes traffic.
- **Workers for jobs.** On Bun or Node.js, run `styx heracles:work --id worker-1 --queues mail,maintenance` as its own process next to the server when jobs use Redis, with `HeraclesRedisModule` in the app. See [[Background Jobs]].
- **The scheduler.** Scheduled jobs fire only while `styx heracles:schedule` runs, as one more process.
- **Secrets.** `ThemisModule` refuses a secret shorter than 32 bytes. Keep the app secret, the JWT and storage secrets, and cipher keys in the environment.
- **Locks.** When several instances run the scheduler, give `HeraclesModule` a lock, such as `Lock.for('redis', { connection: 'default' })`, so each tick is dispatched once.
- **Rules version.** Set `rulesVersion` of `CerberusModule` to the build's commit, so cached abilities are rebuilt with new [[rules|Permissions]].

## Reference

- [hephaestus README](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/hephaestus#usage): build targets and config
- [workers README](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers): the Worker entry, bindings, queues, KV, Durable Objects, R2 and AOT
- [node README](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/node#usage) and [bun README](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/bun#usage)
