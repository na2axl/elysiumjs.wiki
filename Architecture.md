# Architecture

## Modules

An application is a tree of modules. Each module declares what it owns: controllers, services, commands and jobs. A module sees its own services, the services that the modules it imports export, and global services. A feature therefore stays in its module and exposes only what others need.

```ts
@Module.register({
	imports: [UsersModule],
	services: [PostService, PostRepository],
	controllers: [PostController],
	exports: [PostService]
})
export class PostsModule extends Module {}
```

A module that needs settings is configurable: `Module.configurable<Config>()` gives it a `with(config)` method, as `LoggerModule.with({...})` or `DrizzleModule.with({...})` show.

## Services and injection

A service is a class registered with `@Service.register()` and injected with `@Service.inject()`. Services are identified by their class, or by a name you give them, never by the class name, so they resolve the same way after a bundler renames classes.

```ts
@Service.register()
export class PostService {
	constructor(@Service.inject() private readonly posts: PostRepository) {}
}
```

A service is a singleton (the default), a factory, or request scoped. Tags group services that several modules contribute, such as health checks. Extension points (`Service.extension()`) add a name and options to each. The [Services section](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#services) of the olympus README covers scopes, tags and extension points.

## Domains

The framework is one package, `@elysiumjs/olympus`. The root export holds the application, modules, injection, HTTP, problems, configuration, lifecycle events, logging and console commands. Each domain is a subpath that you import only when you use it:

| Subpath | Domain |
| --- | --- |
| `/mnemosyne` | Models, repositories, units of work, tenancy, caches |
| `/moirai` | Actions, queries, outbox, inbox, domain events |
| `/heracles` | Background jobs and schedules |
| `/ariadne` | Multi-step flows |
| `/harpocrates` | Password hashing, encryption, JWT, signed URLs |
| `/themis` | Authentication: guards, sessions, CSRF, TOTP, OAuth, passkeys, API keys |
| `/cerberus` | Permissions |
| `/hermes` | Notifications |
| `/pithos` | Storage, files and uploads |

## Ports and drivers

Anything that depends on infrastructure goes through a port: a named extension point whose drivers register by name. `Port(name)` makes a port, `@X.driver(name)` registers a class, and `X.for(name, options)` builds a driver. Names and options are typed by declaration merging, so a typo fails to compile.

The framework's own ports work this way: `Lock`, `PasswordHasher`, `Cipher`, `Storage`, `FileStore`, `NotificationStore`, `MailTransport` and others. Each ships an in-memory or portable driver, and the backend packages add the rest when you import them:

```ts
import '@elysiumjs/redis'; // registers the redis lock driver, among others

const lock = Lock.for('redis');
```

You can make your own ports for your own infrastructure: see [Ports](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#ports).

## Runtimes

The runtime is chosen by the package you import and pass to the application: `runtime` from `@elysiumjs/bun`, `@elysiumjs/node` or `@elysiumjs/workers`. Code outside the runtime packages uses only APIs that every target has, so the same modules run on Bun, Node.js and Cloudflare Workers. Features that need a file system, such as the `local` disk, live in the runtime packages, and both `@elysiumjs/bun` and `@elysiumjs/node` register it under the same name. An application imports one runtime package. See [[Deployment]].
