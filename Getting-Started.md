# Getting Started

## Create a project

```bash
bun create elysium my-app
cd my-app
bun run dev
```

The creator asks for a template (one module or several), the runtime (Bun, Node.js or Cloudflare Workers), and the modules, plugins and features to include. Pass them as options to skip the prompts:

```bash
bun create elysium my-app --template multi --modules posts,comments --features prettier --git false
```

## The three pieces of an app

**A controller** answers HTTP requests:

```ts
import { Http, t } from '@elysiumjs/olympus';

@Http.controller('/posts')
export class PostController {
	@Http.get('/:id')
	public show(@Http.param('id') id: string) {
		return { id };
	}

	@Http.post('/')
	public create(@Http.body(t.Object({ title: t.String() })) body: { title: string }) {
		return { id: crypto.randomUUID(), ...body };
	}
}
```

**A module** registers it. A module is the only way to register anything: controllers, services, commands and jobs all belong to the module that declares them.

```ts
import { Module } from '@elysiumjs/olympus';

@Module.register({ controllers: [PostController] })
export class PostsModule extends Module {}
```

**An application** lists the modules. Modules that need configuration are bound with `with()`:

```ts
import { runtime } from '@elysiumjs/bun';
import { Application, LoggerModule } from '@elysiumjs/olympus';
import '@elysiumjs/pino';

@Application.register({
	runtime,
	modules: [LoggerModule.with({ level: 'debug', format: 'pretty' }), PostsModule],
	server: { name: 'blog', port: 3000 }
})
export class App extends Application {}
```

```ts
// index.ts
import { App } from './app';

await App.start();
```

```bash
bun styx serve
```

## Generate code

`styx` writes controllers, services, models, repositories, jobs, validators and modules from stubs:

```bash
styx make:controller --name CommentController --module comments
styx make:model --name Comment --module comments
styx module:new --name tags
```

See the [styx README](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/styx) for every command, and [[Architecture]] for how modules see each other's services.
