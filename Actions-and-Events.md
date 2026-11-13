# Actions and Events

`@elysiumjs/olympus/moirai` holds the writes of an application and what follows from them.

## Actions

An action is a write: its input is validated, it runs in a unit of work (one transaction), and it can be retried and made idempotent. What must happen once the write commits, such as the domain events it publishes or the jobs it dispatches, is written to the outbox in the same transaction, then relayed after the commit.

```ts
import { Service, type Static, t } from '@elysiumjs/olympus';
import { Action, Event } from '@elysiumjs/olympus/moirai';

const PublishInput = t.Object({ postId: t.String() });

@Action.register({
	input: PublishInput,
	result: t.Object({ id: t.String() }),
	errors: [PostLocked],
	idempotent: true // a call must carry an idempotency key
})
export class PublishPost extends Action<Static<typeof PublishInput>> {
	constructor(@Service.inject() private readonly posts: PostRepository) {
		super();
	}

	public async handle(input: Static<typeof PublishInput>) {
		const post = await this.posts.find(input.postId);
		if (post.locked) return new PostLocked('This post is locked.');
		await this.posts.update(post.id, { publishedAt: new Date() });
		await Event.publish('post.published', { postId: post.id });
		return { id: post.id };
	}
}
```

Run it with `Moirai.execute()`, which answers a result. An idempotent action needs a key, here from the `idempotency-key` header: a call repeated with the same key answers the first result instead of running again, and a call without one answers 400 `IDEMPOTENCY_KEY_REQUIRED`.

```ts
@Http.post('/posts/:id/publish', { response: PublishPost.result, errors: PublishPost.errors })
public publish(@Http.param('id') postId: string, @Http.header('idempotency-key') key: string) {
	return Moirai.execute(PublishPost, { postId }, { idempotencyKey: key });
}
```

An `authorize` hook refuses a call before it runs (see [[Permissions]]). `Moirai.enqueue()` runs an action later as a background job (see [Queued actions](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#queued-actions)).

## Queries

A query is a read with a validated input and typed problems, registered with `@Query.register()` and run with `Moirai.ask()`.

## Domain events

A domain event says what happened. It is published in the unit of work that made it happen, and each handler gets it once, after the commit, with its own retries:

```ts
declare module '@elysiumjs/olympus/moirai' {
	interface EventCatalogue {
		'post.published': { postId: string };
	}
}

await Event.publish('post.published', { postId: post.id });

@Service.register()
class Subscribers {
	@Event.on('post.published', { consumer: 'mail.notify-subscribers' })
	public async notify(payload: { postId: string }) {}
}
```

Delivery needs the `outbox` and `inbox` stores of `MoiraiModule`: the outbox keeps what a unit of work published until it is relayed, and the inbox records which handler already received which event. `@elysiumjs/drizzle` provides them for PostgreSQL:

```ts
import { DrizzleIdempotencyStore, DrizzleInboxStore, DrizzleOutboxStore, moiraiTables } from '@elysiumjs/drizzle';
import { Lock } from '@elysiumjs/olympus';
import { MoiraiModule } from '@elysiumjs/olympus/moirai';

export const tables = moiraiTables();

MoiraiModule.with({
	idempotency: () => new DrizzleIdempotencyStore({ table: tables.idempotencyKeys }),
	outbox: () => new DrizzleOutboxStore({ table: tables.outbox }),
	inbox: () => new DrizzleInboxStore({ table: tables.inbox }),
	lock: () => Lock.for('postgres')
});
```

Event-sourced aggregates, streams, projections and reactors are also part of moirai.

## Reference

- [Moirai tables and stores](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/drizzle#moirai-tables) in the drizzle README
