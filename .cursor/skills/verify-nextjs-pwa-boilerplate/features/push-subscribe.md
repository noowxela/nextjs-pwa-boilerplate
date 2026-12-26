# Push subscribe panel

The `Push Notifications` section lets a user subscribe this browser to VAPID web push, then send a test notification to it.

## Sub-features

- `push-unsubscribed` shows the not-subscribed state with a `Subscribe` button.
- `push-subscribe` subscribes and shows the subscribed state.
- `push-send` sends a test notification.
- `push-unsubscribe` removes the subscription.

## How to get to it (user POV)

- Open `/`; the section is below `Notification settings check`.

## Driving it with verify-web

Preconditions: the app is healthy at `http://127.0.0.1:4711`.

- **Unsubscribed state.** Run `$V browser goto /` and `$V browser text`. Expect `Push Notifications` and a `Subscribe` button.
- **Subscribe.** Click `Subscribe` (mark it with `data-verify` as shown in SKILL.md, then `$V browser click`). Expect the subscribed state or a clear error message.
- **Proof.** Screenshot before and after; also check the side effect: `data/` subscriptions file on the server (read-only `ls -la data`).

## Gotchas

- Subscribing needs notification permission, a service worker and NEXT_PUBLIC_VAPID_PUBLIC_KEY; without them the click ends in an error message. Record that message as the observed state and report the subscribed flow as unverified.
- Do not write real keys into the repo to make this pass.
