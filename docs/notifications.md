# Notifications

`NotificationService` (`raindrop/v1/notifications.proto`) is announced by the capability
`notifications.v1`. A server announces it, and runs `NotificationService`, only while its owner has turned
notifications on (off by default); without the capability a client shows no unread state and offers no
mute, and a call to a server that has them off fails with `notifications_disabled` (`UNAVAILABLE`).
Every call needs a session; registering a push target needs one bound to a device.

## What each server keeps per account

A Raindrop server is independent of every other, so each one keeps an account's notification state
for its own channels only:

- **Read markers.** Each marker is a `MessagePosition {sent_at, message_id}` per channel.
  - Positions are compared by `sent_at`, then by `message_id` as text, which is the timeline's own
    order. A message id alone says nothing about order.
  - A marker only moves forward. A channel the account never marked counts as read up to the moment
    the account first joined (`message_id` empty).
  - Sending a message moves the sender's own marker to it.
- **Mutes.** A mute applies to one channel, or to the whole server (`ServerScope`), with an optional
  `until`. A channel is quiet while either the channel or the server is muted.
- **Push targets.** There is at most one per device (see below).

Because the state lives on the server, every device of the account sees the same state. A change from
any device is sent to all of the account's own event streams: `read_markers_updated` (many markers at
once for `MarkServerRead`) and `mute_updated`. Nobody else ever sees these.

## Unread

`GetNotificationState` returns, for every channel the caller can see:
- `latest`: the newest message the caller did not write and that is not deleted;
- `read_up_to`: the caller's marker;
- `mute`, if any.

A channel is unread when `latest` is after `read_up_to`. A client keeps this current from the stream:
- `message_created` from someone else moves `latest`;
- `read_markers_updated` moves `read_up_to`;
- `message_deleted` of the latest message calls for a re-read;
- every `ready` calls for a re-read.

Muted channels are still tracked; the client decides not to show them.

## Following servers in the background

Clients that notify keep an event stream open to every server they are signed in to. Those streams
are opened with the header `raindrop-presence: hidden`, so they do not show the member online.
`SetPresence{visible: true}` is sent for the server the person is actually looking at. See
[streams](streams.md).

## Phone push

Self-hosted servers cannot hold the app's APNs or FCM credentials. One **push gateway**, run by
whoever publishes the app, holds them, and servers name it in `GetServerInfoResponse.push_gateway_url`.

```
phone ── register {platform, token} ──────────────▶ gateway   ⇒ gateway_token (sealed; servers
phone ── RegisterPushTarget {gateway_token,                          never see the raw token)
          payload_key, tag} ──────────────────────▶ server
server ── push {gateway_token, AES-GCM(payload_key, PushPayload), collapse_id, kind} ─▶ gateway
gateway ── APNs / FCM ─────────────────────────────▶ phone   decrypts locally and shows it
```

- **When it pushes.** A server pushes a message to a device only when all of these hold:
  - the device has no event stream open (a device with one shows its own notification);
  - its user can see the channel and did not write the message;
  - neither the channel nor the server is muted.
- **What it carries.** A `PushPayload` in the proto3 JSON mapping, encrypted with AES-256-GCM under
  the device's `payload_key` as `nonce ‖ ciphertext ‖ tag`.
  - It holds who wrote where (`PushMessage`), never the message text, which the server cannot read
    anyway. For a direct message `direct` is true and the channel name means nothing.
  - The gateway, Apple and Google see only ciphertext and a `collapse_id` that is an HMAC of the
    channel.
- **Clearing.** When the account reads a channel up to its newest message, the server sends a
  `PushClear` to the account's other devices, and they remove that channel's notifications. This is
  best effort.
- **Device lifecycle.** Revoking a device, leaving or being erased removes its target. So does the
  gateway reporting the token gone.

## History around a message

Opening a notification jumps to its message, which may be older than the newest page.
`GetHistoryRequest.around_message_id` returns the page centred on that message (capability
`history.around.v1`):
- `next_cursor` continues into the past as usual;
- `newer_cursor`, passed back as `after`, continues towards the present until it is absent.
