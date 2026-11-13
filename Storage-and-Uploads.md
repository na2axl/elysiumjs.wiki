# Storage and Uploads

`@elysiumjs/olympus/pithos` does three things:

- It stores objects on **disks**: memory, local folders, or Cloudflare R2.
- It follows each uploaded **file** in a record, from upload to deletion, so nothing is left behind.
- It lets clients **upload** straight to a disk with signed URLs, then checks what they sent.

## Disks

`Storage` is a [[port|Architecture]]. Each runtime package adds its own disk:

| Disk | Package | Keeps objects in |
| --- | --- | --- |
| `memory` | olympus | the process (tests, prototypes) |
| `local` | `@elysiumjs/bun` or `@elysiumjs/node` | a folder, through `Bun.file()` or `node:fs` |
| `r2` | `@elysiumjs/workers` | an R2 bucket, through its binding |

An application imports one runtime package, never both: two `local` disks throw `DuplicatePortDriverError`.

`PithosModule` names the disks of the application, and `Storage.disk(name)` answers them:

```ts
import '@elysiumjs/bun';

import { PithosModule, Storage } from '@elysiumjs/olympus/pithos';

PithosModule.with({
	disks: {
		public: () => Storage.for('local', { root: './storage/public', url: 'https://cdn.example.com' }),
		staging: () =>
			Storage.for('local', {
				root: './storage/staging',
				signing: { url: 'https://api.example.com/storage/staging', secret: env.STORAGE_SECRET }
			})
	},
	default: 'public',
	files: { staging: 'staging' } // uploads land here, on a private disk that can sign
});

await Storage.disk().put('reports/2026-01.csv', csv, { contentType: 'text/csv' });
const report = await Storage.disk().get('reports/2026-01.csv'); // a stream, with bytes() and text()
```

A disk has `put`, `get`, `head`, `exists`, `delete`, `list`, `copy`, `move`, `url(key)` for a public disk, and `signedUrl(key, { method, expiresIn, contentType, contentLength })` for direct downloads and uploads.

- `url` makes a disk public: something else, such as a CDN, serves the folder at that URL.
- `signing` lets a disk that cannot sign URLs itself (memory, local) hand out signed links. The disk that receives uploads (the staging disk, or the disk of the purpose without one) must be able to sign. `PithosModule` serves them on `/storage/:disk/*`, with `nosniff` and a sandboxing content security policy so uploaded content never runs as a page of your origin.
- The `r2` disk presigns URLs on the S3 API of R2 when given an API token's credentials, so clients talk to the bucket directly. See [Files in R2](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#files-in-r2).

## Upload purposes

An upload purpose says what files of a use may be and who may upload them:

```ts
import type { FileOwner } from '@elysiumjs/olympus/pithos';

import { Service } from '@elysiumjs/olympus';
import { Upload } from '@elysiumjs/olympus/pithos';

@Upload.purpose('product-photo')
@Service.register()
export class ProductPhotoUpload extends Upload {
	get disk() {
		return 'public';
	}

	get types() {
		return ['image/png', 'image/jpeg', 'image/webp'];
	}

	get maxBytes() {
		return 5 * 1024 * 1024;
	}

	get owners() {
		return ['product'];
	}

	async authorize(owner: FileOwner, user: string | undefined) {
		return user !== undefined && (await this.products.isManagedBy(owner.id, user));
	}

	constructor(@Service.inject() private readonly products: ProductRepository) {
		super();
	}
}
```

List the class in the `services` of its module.

## The upload flow

The client asks to upload, sends the bytes straight to the disk, then asks the server to finish:

```ts
@Http.controller('/uploads')
@Auth()
class UploadsController {
	@Http.post('/', { errors: OPEN_UPLOAD_ERRORS })
	async open(@Http.body(StartUpload) body: StartUpload, @Auth.user() user: AuthUser) {
		// body: { purpose, contentType, size, owner: { type: 'product', id } }
		const ticket = await Uploads.open({ ...body, user: user.id });
		if (!ticket.check()) return ticket.error;
		const { file, url, method, headers, expiresAt } = ticket.result;
		return { id: file.id, url, method, headers, expiresAt };
	}

	@Http.post('/:id/finish', { errors: FINISH_UPLOAD_ERRORS })
	async finish(@Http.param('id') id: string, @Auth.user() user: AuthUser) {
		return Uploads.finish(id, { user: user.id });
	}
}
```

1. `Uploads.open()` checks the request against its purpose (type, size, owner, `authorize`, and how many uploads the person has in progress). It records a `pending` file and answers a signed `PUT` URL, signed for the declared type and size.
2. The client `PUT`s the bytes to that URL. They land on a staging key, never on the key the file will be served from.
3. `Uploads.finish()` reads what was uploaded and checks its size, its content type and its first bytes. Only if all match is the file copied to its final key and made `ready`. Otherwise it is `rejected` for good.

Each failure is an error value with a code, such as `UPLOAD_TYPE_NOT_ALLOWED`, `UPLOAD_TOO_LARGE`, `UPLOAD_MISSING` or `UPLOAD_REJECTED`, so the client can tell the user what went wrong.

## Keeping files

A ready file that nothing claims is deleted after a day. A feature keeps a file by claiming it, and lets it go by releasing it:

```ts
import { Files } from '@elysiumjs/olympus/pithos';

const owner = { type: 'product', id: product.id };

const claimed = await Files.claim(input.photoId, { purpose: 'product-photo', owner });
if (!claimed.check()) return claimed.error; // FILE_NOT_READY

if (product.photoId) await Files.release(product.photoId, { owner });
```

`Files.url(file)` and `Files.signedUrl(file, expiresIn)` answer the file's URLs. Every change is a conditional transition, so two requests racing on one file cannot both win.

Run `Files.prune()` on a schedule to delete what is left: uploads never finished, and ready files nothing claimed.

```ts
import { Job, Scheduler } from '@elysiumjs/olympus/heracles';
import { FilesPruner } from '@elysiumjs/olympus/pithos/heracles';

@Job.register({ queue: 'maintenance' })
@Scheduler.job('*/15 * * * *')
export class PruneFiles extends FilesPruner {}
```

## Settings

The records live in memory by default. `@elysiumjs/drizzle` keeps them in PostgreSQL:

```ts
import { filesTable } from '@elysiumjs/drizzle';
import { FileStore, PithosModule } from '@elysiumjs/olympus/pithos';

export const files = filesTable();

PithosModule.with({
	disks,
	files: {
		store: () => FileStore.for('drizzle', { table: files }),
		uploadTtl: 900, // seconds an upload URL works
		unclaimedTtl: 86_400, // seconds a ready file nothing claims is kept
		maxPending: 10, // uploads one person may have in progress
		staging: 'staging' // a private disk for uploads not checked yet
	}
});
```

Give a public disk a private staging disk: uploads not yet checked could otherwise be read by their URL until they are finished or pruned.

## Testing

`Storage.fake(name?)` replaces a disk with an empty memory disk until `Storage.restore()`.

## Reference

- [Storage and files](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#storage-and-files) in the olympus README
- [Local disk](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/bun#local-disk) on Bun, [on Node.js](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/node#local-disk), and [Files in R2](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/workers#files-in-r2)
- [File store](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/drizzle#file-store) in the drizzle README
