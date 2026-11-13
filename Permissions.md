# Permissions

`@elysiumjs/olympus/cerberus` decides what an actor may do, with [CASL](https://casl.js.org) abilities. It works in three parts:

1. Each domain declares its **rules**, as a class listed in its module.
2. The app gives the **facts** of an actor: its id, roles, plan, anything the rules read.
3. Cerberus **composes** the rules of every domain over those facts into one ability, caches it, and checks it on routes, actions and queries.

Rules read only the facts, never a service or the database. That is what lets a built ability be cached and shared between instances.

## Facts and subjects

Declare the facts and the subject names once, by declaration merging:

```ts
declare module '@elysiumjs/olympus/cerberus' {
	interface AbilityFacts {
		userId: string;
		roles: string[];
	}

	interface AbilitySubjects {
		Post: true;
		Comment: true;
	}
}
```

## Rules

A rules class implements `define(facts, can, cannot)` and is registered with `@Abilities.rules(domain)`. List it in the `services` of its module.

```ts
import type { AbilityFacts, AbilityRules, GrantRule } from '@elysiumjs/olympus/cerberus';

import { Abilities } from '@elysiumjs/olympus/cerberus';

@Abilities.rules('posts')
export class PostRules implements AbilityRules {
	public define(facts: AbilityFacts, can: GrantRule, cannot: GrantRule) {
		can('read', 'Post', { status: 'published' });
		can('update', 'Post', { authorId: facts.userId });
		if (facts.roles.includes('moderator')) can('delete', 'Post');
		cannot('delete', 'Post', { locked: true });
	}
}
```

`Abilities.compose(facts)` builds one ability from the rules of every domain, in the order of their modules. As in CASL, a later rule wins over an earlier one. In a domain's tests, `Abilities.from(new PostRules())` answers a function that builds an ability from those rules alone: `Abilities.from(new PostRules())({ userId: 'u1', roles: [] })`.

A check on a class instance reads its `static subjectName`. Tag a plain object with `Abilities.subject('Post', post)`. Class names are never read, since bundlers rename them.

## Giving the facts

`CerberusModule` loads the facts of an actor. Each answer has a version that changes whenever a fact the rules read changes, such as a counter the app bumps in the same transaction as the change:

```ts
import { CerberusModule } from '@elysiumjs/olympus/cerberus';

CerberusModule.with({
	facts: async (userId) => {
		const user = await users.find(userId);
		return user?.active
			? { version: user.abilityVersion, facts: { userId, roles: user.roles } }
			: null; // no ability: every check fails
	},
	cache: () => Cache.store('redis'), // the memory cache of MnemosyneModule by default; false for none
	ttl: 604_800, // seconds a cached ability is kept
	rulesVersion: env.BUILD_COMMIT
});
```

`Abilities.of(actorId)` answers the ability of an actor, from the cache when it was built for the same version of the facts and the same rules. The rules part of the cache key is `Abilities.fingerprint()`, a digest of every `define` method and of `rulesVersion`. When rules read helpers or constants defined elsewhere, set `rulesVersion` to something that changes with each build, such as the commit.

Cache entries are kept per tenant. A cache that fails costs a rebuild, never a wrong answer. `Abilities.forget(actorId)` drops a cached ability early, once a change of facts has committed.

## Checking

The checks read the ability of the current actor. By default that is the user that [[Themis|Authentication and Security]] put in the request: `Auth.currentUser()`, or its `id`. Pass `actor` to `CerberusModule` to find it another way.

### On routes

```ts
import { Http } from '@elysiumjs/olympus';
import { Cerberus } from '@elysiumjs/olympus/cerberus';
import { Auth } from '@elysiumjs/olympus/themis';

@Http.controller('/posts')
@Auth()
class PostsController {
	@Http.post('/')
	@Cerberus.can('create', 'Post') // 403 FORBIDDEN otherwise
	public create() {}
}
```

`@Cerberus.cannot()` does the opposite. A check on a subject name passes when some rule allows the action on some subjects of that name, whatever its conditions. It answers "may this actor ever do this?", which fits a route.

### On records

Once the record is loaded, check the record itself. Check what is stored, never the input: a caller chooses what it sends.

```ts
@Action.register({
	input: UpdatePostInput,
	errors: [ForbiddenError],
	authorize: Cerberus.may('update', 'Post')
})
class UpdatePost extends Action<Static<typeof UpdatePostInput>> {
	public async handle(input: Static<typeof UpdatePostInput>) {
		const post = await posts.find(input.id);
		if (!post || !(await Cerberus.check('update', Abilities.subject('Post', post)))) {
			return new ForbiddenError('You cannot update this post.');
		}
		// ...
	}
}
```

`Cerberus.may()` is an `authorize` hook for [[actions and queries|Actions and Events]]: the call is refused with `CALL_FORBIDDEN` unless the actor may do the action. It also takes a function of the input, but the input is what the caller sent, so keep record checks inside the handler. `Cerberus.ability()` answers the ability of the current actor, built once per request.

### In SQL

`rulesToDrizzle()` from `@elysiumjs/drizzle` turns the same rules into a SQL condition, so a list answers only the rows the actor may act on:

```ts
import { rulesToDrizzle } from '@elysiumjs/drizzle';

// postsTable is the Drizzle table of posts.
const ability = await Cerberus.ability();
const editable = await db
	.select()
	.from(postsTable)
	.where(rulesToDrizzle(ability, 'update', 'Post', postsTable));
```

Rule fields are the properties of the table's columns. No ability, or no rule that allows the action, gives `false`. The supported operators are `$eq`, `$ne`, `$in`, `$nin`, `$lt`, `$lte`, `$gt`, `$gte`, `$exists`, `$and`, `$or` and `$not`; anything else throws `UntranslatableRuleError`.

## Sending abilities to clients

`Abilities.pack(ability)` gives a compact form of the rules, for a token or a response, and `Abilities.unpack(packed)` turns it back into an ability, such as in a front end that hides the buttons a user cannot use.

## Reference

- [Abilities](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#abilities) in the olympus README
- [Abilities as SQL](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/drizzle#abilities-as-sql) in the drizzle README
