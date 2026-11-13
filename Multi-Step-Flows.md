# Multi-Step Flows

`@elysiumjs/olympus/ariadne` runs flows that take several requests, such as a sign-up with an email code or a checkout. The state stays on the server, each step names the steps that may follow, and a step sent again with the same id answers the same result without running twice.

## A flow

A flow is a controller. Each `@Flow.step()` method is a `POST` route; `@Flow.initial()` builds the state before the first step.

```ts
import { runtime } from '@elysiumjs/bun';
import { Application, DomainError, Http, Module, t } from '@elysiumjs/olympus';
import { AriadneModule, Flow, MemoryFlowStore } from '@elysiumjs/olympus/ariadne';

class WrongCodeError extends DomainError.for('WRONG_CODE', 422) {}

type SignUpState = { attempts: number; email?: string; code?: string };

const EmailBody = t.Object({ email: t.String({ format: 'email' }) });
const CodeBody = t.Object({ code: t.String() });

@Flow.controller('sign-up', { ttl: 900, owner: 'guest' })
class SignUpFlow {
	@Flow.initial()
	public initial(): SignUpState {
		return { attempts: 0 };
	}

	@Flow.step({ next: ['code'] })
	public async email(@Http.body(EmailBody) { email }: { email: string }, @Flow.state() state: SignUpState) {
		const code = await mailer.sendCode(email);
		return Flow.advance({ ...state, email, code }, { sentTo: email });
	}

	@Flow.step({ back: ['email'] }) // no next: the flow ends here
	public async code(@Http.body(CodeBody) { code }: { code: string }, @Flow.state() state: SignUpState) {
		if (code !== state.code) {
			const attempts = state.attempts + 1;
			return Flow.refuse({ ...state, attempts }, new WrongCodeError('This code is wrong.'), {
				end: attempts >= 5
			});
		}
		const user = await users.create({ email: state.email! });
		return Flow.advance(state, { userId: user.id });
	}
}

@Module.register({ controllers: [SignUpFlow] })
class AccountsModule extends Module {}

@Application.register({
	runtime,
	modules: [AriadneModule.with({ store: new MemoryFlowStore() }), AccountsModule]
})
class App extends Application {}
```

- `Flow.advance(state, answer)` moves on: `state` is what the next step receives, `answer` what the client receives.
- `Flow.refuse(state, error)` answers the error and keeps the new state, such as one more wrong attempt. With `{ end: true }` the flow is deleted.
- `next` can be a function of the state, to branch. `back` lists earlier steps the client may submit again.
- `owner: 'guest'` flows belong to whoever holds the owner token answered at start. `owner: 'user'` flows belong to the signed-in user, read from [[Themis|Authentication and Security]].

## The routes

A flow named `sign-up` answers on `/flows/sign-up` (set `path` to change it):

| Route | Headers | Answers |
| --- | --- | --- |
| `POST /flows/sign-up` | | `201` with `flowKey`, `owner` (guest flows) and `nextSteps` |
| `POST /flows/sign-up/{step}` | `x-flow-key`, `x-flow-step`, and `x-flow-owner` for guest flows | `answer`, `nextSteps`, `backSteps` |
| `GET /flows/sign-up` | `x-flow-key`, and `x-flow-owner` for guest flows | where the flow stands, and the last answer |

The client makes up the `x-flow-step` id of each submission, such as a UUID, and sends the same id when it retries after a network error: the step runs once, and the retry gets the same answer.

```bash
curl -X POST https://api.example.com/flows/sign-up
# {"flowKey":"6f1c…","owner":"Qm9i…","nextSteps":["email"],"backSteps":[]}

curl -X POST https://api.example.com/flows/sign-up/email \
  -H 'x-flow-key: 6f1c…' -H 'x-flow-owner: Qm9i…' -H 'x-flow-step: 1b2e…' \
  -H 'content-type: application/json' -d '{"email":"ada@example.com"}'
# {"answer":{"sentTo":"ada@example.com"},"nextSteps":["code"],"backSteps":[]}
```

| Problem | When |
| --- | --- |
| 409 `FLOW_UNEXPECTED_STEP` | the step is not one the flow accepts now; the problem lists the steps it does |
| 409 `FLOW_STEP_IN_PROGRESS` | the same step id is still running |
| 410 `FLOW_EXPIRED` / `FLOW_COMPLETED` | the flow is gone, or already finished |
| 403 `FORBIDDEN` | the flow belongs to someone else |
| 400 `BAD_REQUEST` | a flow header is missing |

## Stores

| Store | Package |
| --- | --- |
| `MemoryFlowStore` | olympus (one process: development and tests) |
| `RedisFlowStore` | `@elysiumjs/redis` |
| `durableFlowStore()` | `@elysiumjs/workers`, one Durable Object per flow |

```ts
import { Redis, RedisFlowStore } from '@elysiumjs/redis';

AriadneModule.with({
	store: new RedisFlowStore({ connection: () => Redis.getConnection(), prefix: 'flow:' })
});
```

## Reference

- [Flows on Redis](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/redis#flows) and [in Durable Objects](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#flows-in-durable-objects)
