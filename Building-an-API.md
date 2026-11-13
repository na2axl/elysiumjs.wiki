# Building an API

## Routes and request values

Route parameters receive the parts of the request. Their schemas, written with TypeBox (`t`), validate the request before the handler runs and document the route in OpenAPI.

```ts
import { Http, type Static, t } from '@elysiumjs/olympus';

const PostInput = t.Object({ title: t.String({ minLength: 1 }), body: t.String() });

@Http.controller('/posts')
export class PostController {
	@Http.patch('/:id')
	public update(
		@Http.param('id') id: string,
		@Http.body(PostInput) input: Static<typeof PostInput>,
		@Http.query(t.Object({ notify: t.Optional(t.String()) })) query: { notify?: string }
	) {
		return { id, ...input };
	}
}
```

A body or a query that does not match its schema answers 422 `VALIDATION_FAILED`. Missing or malformed headers answer 400 `BAD_REQUEST`.

## Responses and problems

A route declares the schema of its result in `response` and the problems it can answer in `errors`. Errors are RFC 9457 problem details with a stable `code`. A handler returns a `DomainError` as a value, without throwing it:

```ts
import { DomainError, Http, Service, t } from '@elysiumjs/olympus';

export class PostLocked extends DomainError.for('POST_LOCKED', 409) {}

const Post = t.Object({ id: t.String(), title: t.String() });

@Http.controller('/posts')
export class PostController {
	constructor(@Service.inject() private readonly posts: PostRepository) {}

	@Http.post('/:id/publish', { response: Post, errors: [PostLocked] })
	public async publish(@Http.param('id') id: string) {
		const post = await this.posts.find(id);
		if (post.locked) return new PostLocked('This post is locked.');
		return post;
	}
}
```

## Views

A view shows a resource on the wire: a schema and a static `render` from what the handler returns, such as a model instance. A route names it as its `response`: `PostView` for one item, `PostView.list` for a list and `PostView.page` for a page of a listing.

```ts
import { Http, NotFoundError, t, View, type ViewOutput } from '@elysiumjs/olympus';

export class PostView extends View(
	t.Object({ id: t.String(), title: t.String(), publishedAt: t.String({ format: 'date-time' }) })
) {
	public static override render(post: PostModel): ViewOutput<typeof PostView.schema> {
		return { id: post.id, title: post.title, publishedAt: post.publishedAt };
	}
}

@Http.get('/:id', { response: PostView, errors: [NotFoundError] })
public async show(@Http.param('id') id: string) {
	return (await this.posts.find(id)) ?? new NotFoundError('No such post.');
}
```

Dates are written as ISO strings, the view's schema is documented in OpenAPI, and typed clients receive it. `styx make:view --name Post` writes a new view.

A view renders JSON unless it names another media type. A view of HTML, CSV or a feed sets `contentType` and renders a string or bytes: the response is sent as rendered with that `content-type`, and OpenAPI documents it as the media type of the route.

```ts
export class PostPage extends View(t.String()) {
	public static override readonly contentType = 'text/html; charset=utf-8';

	public static override render(post: PostModel): string {
		return `<article><h1>${escapeHtml(post.title)}</h1>${post.html}</article>`;
	}
}
```

## Results

A call that may fail returns a `Result`: the value it passed with, or the `DomainError` it failed with. `check()` narrows it, and `orThrow()`, `orError()` and `errorOr()` unwrap it. A handler may return a result as it is: a passed one answers its value, a failed one its problem.

```ts
const author = await mayEdit(post, user);
if (!author.check()) return author.error;
```

## Middlewares, interceptors and filters

Middlewares run before a handler and can refuse the request. Interceptors wrap the handler's result. Filters turn thrown errors into responses. All three apply to the application, a module, a controller or a route.

## Going further

- [Request values](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#request-values), [Responses and problems](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#responses-and-problems) and [Views](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#views) and [Results](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#results) in the olympus README.
- [[Actions and Events]] for writes that must be validated, transactional and retried.
- `styx` generates typed clients from your routes: see [Typed clients](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/styx#typed-clients).
