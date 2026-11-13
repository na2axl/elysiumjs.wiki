# Background Jobs

`@elysiumjs/olympus/heracles` runs work outside the request: on queues, on a schedule, with retries.

## A job

```ts
import { Service } from '@elysiumjs/olympus';
import { Heracles, Job } from '@elysiumjs/olympus/heracles';

@Job.register({ queue: 'mail' })
export class SendWelcome extends Job {
	constructor(private readonly userId: string) {
		super();
	}

	protected async execute(@Service.inject() mailer: Mailer) {
		await mailer.welcome(this.userId);
	}
}

await Heracles.dispatch(SendWelcome, [user.id]);
```

List jobs in the `jobs` of their module, and create the queues with `HeraclesModule`:

```ts
HeraclesModule.with({ queues: { mail: { transport: RedisTransport } } });
```

## Transports and workers

| Where | Transport | Worker |
| --- | --- | --- |
| In the process | `MemoryTransport` | the same process |
| Redis | `RedisTransport` from `@elysiumjs/redis` | `styx heracles:work --id worker-1 --queues mail` |
| Cloudflare Workers | Cloudflare Queues, from `@elysiumjs/workers` | the Worker's `queue` handler |

The `heracles:work` command comes with `HeraclesRedisModule`: list it, with `RedisModule`, in the modules of the application. Give each worker process its own `--id`.

## Schedules

`@Scheduler.job('0 3 * * *')` runs a job on a cron schedule. Scheduled jobs are dispatched by the scheduler, so run `styx heracles:schedule` as a process of its own; `styx heracles:crons` prints the cron triggers they need on Cloudflare Workers. Give `HeraclesModule` a lock, such as `Lock.for('redis', { connection: 'default' })`, when several scheduler processes run, so that each tick is dispatched once. On Cloudflare Workers, cron triggers take the place of the scheduler.

## Encrypted jobs

A job registered with `encrypted: true` has its arguments encrypted before they reach the transport, with the `cipher` of `HeraclesModule`.

## Reference

- [Encrypted jobs](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#encrypted-jobs) and [Jobs in tests](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#jobs-in-tests) in the olympus README
- [Heracles on Redis](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/redis#heracles) and [on Cloudflare Queues](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#heracles-jobs-on-cloudflare-queues)
