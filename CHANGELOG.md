# Osysharp.Notifications — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `MarkAllNotificationsRead()` → `MyNotifications.MarkAllRead()`
  - `MarkNotificationRead(…)` → `MyNotifications.MarkRead(…)`
  - `Mention(…)` → `Notifier.Mention(…)`
  - `MyNotificationLines(…)` → `MyNotifications.Lines(…)`
  - `NotifierName(…)` → `Notifier.NameOf(…)`
  - `Notify(…)` → `Notifier.Notify(…)`
  - `NotifyAll(…)` → `Notifier.NotifyAll(…)`
  - `OpenNotification(…)` → `MyNotifications.Open(…)`
  - `PushPublicKey()` → `PushSubscription.PublicKey()`
  - `SaidOf(n)` → `n.Sentence()`
  - `SubscribeToPush(…)` → `PushSubscription.Subscribe(…)`
  - `UnreadNotificationLines(…)` → `MyNotifications.UnreadLines(…)`
  - `UnreadNotifications()` → `MyNotifications.UnreadCount()`
  - `UnsubscribeFromPush(…)` → `PushSubscription.Unsubscribe(…)`
- No longer public, so a project cannot call them: `Base64Url(…)`, `ChannelWaitAfter(…)`, `Clipped(…)`, `Deliver(…)`, `KitSentence(…)`, `LastReadIn(…)`, `LineOf(…)`, `MailIfUnread(…)`, `MailLanguageOf(…)`, `MailLines(…)`, `MailLink(…)`, `MailNotifications(…)`, `MailOf(…)`, `MarkRead(…)`, `NotificationChannelNamed(…)`, `NotificationInitials(…)`, `NotificationLineOf(…)`, `NotificationsAppName()`, `OriginOf(…)`, `PurgeNotifications(…)`, `PushOf(…)`, `PushTo(…)`, `QueueChannelSends(…)`, `RememberLanguage()`, `SendDigests(…)`, `SendOnChannel(…)`, `SweepNotifications(…)`, `TellAbout(…)`, `TheWebPush()`, `VapidToken(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Notifications@2;`, then the calls above.
