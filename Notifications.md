# Notifications

`@elysiumjs/olympus/hermes` sends notifications on channels: an inbox the app reads back, mail, broadcast events and the log, plus any channel the app adds. A notification can go out right away or through a [[queue|Background Jobs]].

## A notification

A notification is a class built with its data. `channels()` says where it goes. Each channel has a method of the same name that answers the message for that channel. An entry of `channels()` is a channel, or a fallback chain tried in order until one channel delivers.

```ts
import { InboxMessage, LogMessage, MailMessage, Notification } from '@elysiumjs/olympus/hermes';

@Notification.register({ type: 'order.shipped', queue: 'notifications' })
export class OrderShipped extends Notification<{ orderId: string; carrier: string }> {
	public channels() {
		// Always keep it in the inbox, and send a mail, or log it when no mail can go.
		return ['inbox', ['mail', 'log']] as const;
	}

	public inbox() {
		return new InboxMessage({ orderId: this.data.orderId });
	}

	public mail() {
		return new MailMessage()
			.subject('Your order is on its way')
			.greeting('Hello!')
			.line(`Your order was handed to ${this.data.carrier}.`)
			.action('Track the order', `https://shop.example.com/orders/${this.data.orderId}`);
	}

	public log() {
		return new LogMessage(`Order ${this.data.orderId} shipped, with no mail address to send it to`);
	}
}
```

`@Notification.register()` type-checks that the class has a method for each channel it names, answering the message that channel accepts. `canSend(notifiable, channel)` can refuse a channel, such as from the preferences of the user: the next channel of a chain is then tried.

## Recipients

A recipient implements `Notifiable`:

```ts
import type { Notifiable } from '@elysiumjs/olympus/hermes';

export class Customer implements Notifiable {
	constructor(private readonly row: CustomerRow) {}

	get notifiableId() {
		return this.row.id; // the key of its inbox
	}

	get notifiableType() {
		return 'customer';
	}

	routeNotificationFor(channel: string) {
		return channel === 'mail' ? this.row.email : null;
	}

	preferredLocale() {
		return this.row.locale;
	}
}
```

`Notification.route('mail', 'ada@example.com')` reaches someone at an address only, with no inbox.

## Sending

```ts
await Notification.send(customer, new OrderShipped({ orderId, carrier: 'Parcelo' }));
await Notification.route('mail', 'ada@example.com').notify(new OrderShipped({ orderId, carrier }));
```

- `Notification.send()` checks the channels first, so a mistake throws at the call. It queues the notification when it is registered with a `queue`, and delivers it right away otherwise. Inside a unit of work it waits for the commit and is dropped on rollback.
- `Notification.sendNow()` delivers right away and answers which channel delivered each entry.
- A failed delivery does not stop the others. Once they are done, `NotificationDeliveryError` lists the failures.

The channels emit `elysium:hermes:sending`, `elysium:hermes:sent` and `elysium:hermes:failed`, which a listener can use for metrics or auditing.

## Queued notifications

A queued notification becomes one job per recipient and per entry. List `NotificationJob` in a module's `jobs`, next to the queue in `HeraclesModule`:

```ts
import { Module } from '@elysiumjs/olympus';
import { NotificationJob } from '@elysiumjs/olympus/hermes/heracles';

@Module.register({ jobs: [NotificationJob] })
class AppModule extends Module {}
```

The job rebuilds the notification from its type and data, so the data must be JSON. To have the job read the recipient again, with its current address and preferences, register a resolver for its `notifiableType`:

```ts
@Notification.resolver('customer')
@Service.register()
export class CustomerResolver implements NotifiableResolver {
	constructor(@Service.inject() private readonly customers: CustomerRepository) {}

	async resolve(id: string) {
		const row = await this.customers.find(id);
		return row ? new Customer(row) : null; // null drops the notification
	}
}
```

`delay`, `priority` and `maxRetries` in `@Notification.register()` apply to its jobs. Each delivery has an id, so a job that runs twice does not keep two inbox entries, and mail transports receive the id to drop a duplicate.

## Channels

| Channel | Message | What it does |
| --- | --- | --- |
| `inbox` | `InboxMessage` | Keeps the data in the notification store, for recipients with an id. |
| `mail` | `MailMessage` | Renders the message and sends it through the mail transport. |
| `broadcast` | `BroadcastMessage` | Emits `elysium:hermes:broadcast`, for a WebSocket or a stream to forward. |
| `log` | `LogMessage` | Writes a line to the application log. |

Add a channel with a class and its message, declared in `NotificationChannels`:

```ts
export class SmsMessage {
	constructor(public readonly text: string) {}
}

declare module '@elysiumjs/olympus/hermes' {
	interface NotificationChannels {
		sms: SmsMessage;
	}
}

@Notification.channel('sms', { message: SmsMessage })
export class SmsChannel implements NotificationChannel<SmsMessage> {
	async isAvailable(notifiable: Notifiable) {
		return (await notifiable.routeNotificationFor('sms')) !== null;
	}

	async send(notifiable: Notifiable, message: SmsMessage, context: ChannelContext) {
		const to = await notifiable.routeNotificationFor('sms');
		const response = await sms.send(to, message.text, { idempotencyKey: context.id });
		if (response.status === 400) throw new ChannelRejected('Unknown number'); // try the next channel
		return { id: response.id };
	}
}
```

## Inbox and mail setup

`HermesModule.with()` sets the notification store (memory by default), the mail transport (the log by default), the mail renderer and the default sender:

```ts
import { notificationsTable } from '@elysiumjs/drizzle';
import { HermesModule, NotificationStore } from '@elysiumjs/olympus/hermes';

export const notifications = notificationsTable();

HermesModule.with({
	store: () => NotificationStore.for('drizzle', { table: notifications }),
	mail: { transport: () => new SmtpTransport(), from: 'Shop <hello@example.com>' }
});
```

`SmtpTransport` stands for a transport of your app: a class that implements `MailTransportDriver`, over SMTP or the API of a mail provider.

Read an inbox back to show it:

```ts
const owner = { notifiableId: customer.id, notifiableType: 'customer' };
const page = await Notification.store().list(owner, { unread: true, limit: 20 });
await Notification.store().markAsRead(owner, [page.items[0].id]);
```

`Mail.send()` sends a mail outside notifications too.

## Testing

```ts
using notifications = Notification.fake();
using mails = Mail.fake();

await Moirai.execute(ShipOrder, { orderId });

notifications.assertSentTo(customer, OrderShipped, (n) => n.data.orderId === orderId);
mails.assertNothingSent();
```

## Reference

- [Notifications](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/olympus#notifications) in the olympus README
- [Notification store](https://github.com/na2axl/elysiumjs/tree/main/@elysiumjs/drizzle#notification-store) in the drizzle README
