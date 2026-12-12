# Tasks

Tasks is the first module. The tab "Tasks" (`/tasks`) holds a form for new tasks, "To do" and "Done recently" (the last 7 days). The home page shows a card with the next open tasks.

## Rights

| | Parent | Child | Creator |
|---|---|---|---|
| Create a task | yes | yes | – |
| Tick off / reopen any task of the family | yes | yes | yes |
| Change or delete a task | yes | only their own | yes |

A task is for one member or for everyone, and can have a due date. Overdue tasks show their date in red.

## Notifications

When someone other than the creator ticks a task off, the creator gets a push notification on every device where they turned notifications on ("Max finished a task" with the task's title, in the creator's language). Tapping it opens the task page.

- Turn on: the card "Notifications" on the home page, once per device. It disappears once notifications are on.
- **iPhone/iPad:** only in the installed app (iOS 16.4 or later). Install it first (Share → "Add to Home Screen"), open it from the home screen, then turn on notifications there.
- Signing out turns notifications off for that device.
- Technically: Web Push with VAPID (`WebPushSender`, keys from the environment), a Laravel notification channel (`WebPushChannel`), sent after the response. The server only sends to the push services of the browsers (Google, Mozilla, Apple, Microsoft). Subscriptions the push service reports as gone are deleted.

## Offline

FamilyOS is an installable web app (PWA):

- **Install:** iPhone/iPad: Safari → Share → "Add to Home Screen". Android/Chrome: menu → "Install app".
- The service worker (`public/sw.js`) keeps the last loaded home page, the task page and the app's files on the device. Without a network they open from there.
- Ticking off, reopening, creating and deleting work offline. The change shows immediately and waits in a queue on the device (IndexedDB). As soon as the device is online again, the queue is sent in order and the list reloads with the server's state.
- The API is never cached. Signing out deletes the stored list and the queue.
- Without JavaScript the page still works with plain forms (online only).

Conflicts are simple: ticking off is first come, first served; the last change to a title or assignee wins; a change to a task someone deleted meanwhile is dropped.
