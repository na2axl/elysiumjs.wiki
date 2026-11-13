# Authentication and Security

Two domains of `@elysiumjs/olympus` cover who is calling and how secrets are kept:

- `@elysiumjs/olympus/themis` authenticates requests: sessions, guards, CSRF, API keys, one-time codes, OAuth and passkeys.
- `@elysiumjs/olympus/harpocrates` holds the cryptography: password hashing, encryption, JSON Web Tokens and signed URLs.

Both run on Web Crypto and `node:crypto`, so they work on Bun, Node.js and Cloudflare Workers (with the `nodejs_compat` flag).

## Setting up Themis

`ThemisModule` takes a secret and the guards that `@Auth()` may use. The secret signs the session cookie, encrypts cookie sessions and binds CSRF tokens: give it at least 32 random characters, read from the environment.

```ts
import { runtime } from '@elysiumjs/bun';
import { Application, Middleware } from '@elysiumjs/olympus';
import {
	apiKeyGuard,
	CsrfMiddleware,
	jwtGuard,
	sessionGuard,
	SessionMiddleware,
	ThemisModule
} from '@elysiumjs/olympus/themis';

@Application.register({
	runtime,
	modules: [
		ThemisModule.with({
			secret: env.APP_SECRET,
			guards: {
				session: sessionGuard({ user: (id) => users.find(id) }),
				jwt: jwtGuard({ secret: env.JWT_SECRET, user: (claims) => users.find(String(claims.sub)) }),
				apiKey: apiKeyGuard({ find: (hash) => apiKeys.ownerOf(hash), prefix: 'sk' })
			}
		})
	]
})
@Middleware.register(SessionMiddleware, CsrfMiddleware)
class App extends Application {}
```

Declare once what a user looks like, for every guard:

```ts
declare module '@elysiumjs/olympus/themis' {
	interface AuthUser {
		id: string;
		email: string;
	}
}
```

## Guards and `@Auth()`

A guard finds the user of a request, or answers `undefined` when the request carries nothing it reads. Three ship with Themis:

| Guard | Reads | Answers |
| --- | --- | --- |
| `sessionGuard({ user })` | the user id kept in the session by `Auth.login()` | `user(id)`, or the id itself |
| `jwtGuard({ secret, user, ...claims })` | an `Authorization: Bearer` JSON Web Token | `user(claims)`, or the claims |
| `apiKeyGuard({ find, header, prefix })` | the `x-api-key` header, or a bearer token with the prefix | `find(hash)` of the key |

A guard can also be a class that implements `Guard`. It is built through the service container, so its constructor can inject services.

`@Auth()` on a controller or a route tries the guards in order and answers `401 UNAUTHENTICATED` when none finds a user. `@Auth({ guards: ['jwt'] })` limits it to some guards, and `@Auth({ optional: true })` lets anonymous requests through.

```ts
import { Http } from '@elysiumjs/olympus';
import { Auth, type AuthUser } from '@elysiumjs/olympus/themis';

@Http.controller('/me')
@Auth()
class MeController {
	@Http.get('/')
	public show(@Auth.user() user: AuthUser) {
		return { id: user.id, email: user.email };
	}
}
```

Anywhere in the request, `Auth.currentUser()` answers the user, `Auth.check()` whether there is one and `Auth.guard()` the name of the guard that found it.

## Sessions

`SessionMiddleware` loads the session before the handler and saves it after. `Session.current()` reads it in handlers and services: `get`, `set`, `forget`, `pull`, `flash` (a value for the next request only), `regenerate` and `destroy`.

Sessions live in memory by default. Pick a store with `session.store`:

| Store | Package |
| --- | --- |
| `'cookie'` (the whole session in an encrypted cookie) | olympus |
| `RedisSessionStore` | `@elysiumjs/redis` |
| `KvSessionStore` | `@elysiumjs/workers` |

`session.cookie` sets the cookie options (its name defaults to `elysium_session`) and `session.ttl` how long a session lives, 7 days by default.

Log a user in and out for the session guard:

```ts
@Http.post('/login')
@RateLimit({ window: 60_000, max: 10 })
public async login(@Http.body(LoginBody) body: LoginBody) {
	const user = await users.findByEmail(body.email);
	if (!user || !(await Password.verify(body.password, user.passwordHash))) {
		return new InvalidCredentialsError();
	}
	Auth.login(user.id); // a new session id, against session fixation
	return { id: user.id };
}

@Http.post('/logout')
public logout() {
	Auth.logout();
}
```

### CSRF

Cookie sessions need protection against cross-site request forgery. Register `CsrfMiddleware` after `SessionMiddleware`: unsafe requests (anything but `GET`, `HEAD` and `OPTIONS`) that carry a session cookie must send the session's token in the `x-csrf-token` header or the `_csrf` body field, or they answer `403 CSRF_TOKEN_MISMATCH`. Requests without a valid session, such as those with bearer tokens, are not checked. That includes the login request itself, which the `SameSite=Lax` default of the session cookie protects: keep it, and avoid `sameSite: 'none'`. `Csrf.token()` gives the token to put in a form or a meta tag; `csrf.header` and `csrf.field` rename them.

## API keys

`ApiKeys.generate({ prefix: 'sk' })` answers a key and its hash. Show the key once and store only the hash; `apiKeyGuard` hashes the key it receives and calls `find` with that hash.

```ts
const { key, hash } = await ApiKeys.generate({ prefix: 'sk' });
await apiKeys.insert({ ownerId: user.id, hash });
return { key }; // shown once
```

## Two-factor codes

`Totp` implements time-based one-time codes (RFC 6238), as authenticator apps expect:

```ts
import { BackupCodes, Totp } from '@elysiumjs/olympus/themis';

const secret = Totp.generateSecret();
const uri = Totp.uri({ secret, issuer: 'My Blog', account: user.email }); // show as a QR code

const counter = await Totp.verify(code, secret); // the matching period, or null
if (counter === null || counter <= user.lastTotpCounter) return new InvalidCodeError(); // refuse a replay
await users.update(user.id, { lastTotpCounter: counter });
```

Rate-limit the routes that check codes, as you do the login route, with `@RateLimit({ window: 60_000, max: 5 })` from `@elysiumjs/olympus`. Over the limit, a client gets 429 `RATE_LIMITED`; `RedisRateLimitStore` from `@elysiumjs/redis` shares the counts between instances.

`BackupCodes.generate(10)` answers codes to show once and their hashes to store; `BackupCodes.consume(code, hashes)` checks a code and answers the hashes left.

## OAuth and OpenID Connect

`OAuthClient` signs users in with a provider through the authorization code flow and PKCE. The state, the verifier and the nonce live in the session.

```ts
import { OAuthClient } from '@elysiumjs/olympus/themis';

const provider = new OAuthClient({
	issuer: 'https://accounts.example.com',
	clientId: env.OAUTH_CLIENT_ID,
	clientSecret: env.OAUTH_CLIENT_SECRET,
	redirectUri: 'https://api.example.com/auth/callback'
});

// GET /auth: redirect to (await provider.authorize()).toString()
// GET /auth/callback: const { claims } = await provider.callback(request.url)
```

## Passkeys

`Passkeys` registers passkeys and signs users in with them (WebAuthn). Create one with the options of your site and your `PasskeyRepository`, then call `passkeys.registrationOptions(user)` and `passkeys.verifyRegistration(...)` to add a passkey, and `passkeys.authenticationOptions()` and `passkeys.verifyAuthentication(...)` to sign in. The app stores the passkeys in a `PasskeyRepository` it implements. Challenges live in the session, or with the app when created with `challenges: 'caller'`, such as in the state of a [[multi-step flow|Multi-Step Flows]].

## Passwords

`Password` hashes with scrypt by default, verifies the hashes of every registered driver, and tells when a hash should be replaced:

```ts
import { Password } from '@elysiumjs/olympus/harpocrates';

const hash = await Password.hash(input);

if (await Password.verify(input, user.passwordHash)) {
	if (Password.needsRehash(user.passwordHash)) await users.updateHash(user.id, await Password.hash(input));
}
```

`pbkdf2` ships too, and `@elysiumjs/bun` adds Argon2id through `Bun.password`: call `Password.use('bun')` at startup to make new hashes with it.

## Encryption

`Cipher.for('aes-gcm', { keys, current })` encrypts strings with AES-256-GCM over a keyring. Each ciphertext names its key, so you can add a key, make it current, and still decrypt older values. A context binds a ciphertext to where it belongs:

```ts
import { Cipher } from '@elysiumjs/olympus/harpocrates';

const cipher = Cipher.for('aes-gcm', { keys: { '2026-06': env.DATA_KEY }, current: '2026-06' });

const sealed = await cipher.encrypt(customer.phone, 'customers.phone');
const phone = await cipher.decrypt(sealed, 'customers.phone');
```

The same cipher encrypts the arguments of [[jobs registered with `encrypted: true`|Background Jobs]].

## Tokens and signed links

- `Jwt.sign(claims, { secret, subject, expiresIn })` and `Jwt.verify(token, { secret })` handle JSON Web Tokens.
- `SignedUrl.sign(url, { secret, expiresIn })` signs a link that expires, and `SignedUrl.verify()` / `SignedUrl.assert()` check it.
- `randomToken`, `sha256`, `hmac`, `verifyHmac` and `safeEqual` cover the smaller needs.

## Reference

- [Passwords and encryption](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#passwords-and-encryption) in the olympus README
- [Sessions on Redis](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/redis#sessions) and [in KV](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#sessions-in-kv)
- [Argon2id passwords](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/bun#argon2id-passwords) on Bun
- [[Permissions]] decide what the authenticated user may do.
