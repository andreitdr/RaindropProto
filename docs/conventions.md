# Conventions

## Packages and files

- One package, `raindrop.v1`, in `raindrop/v1/`. A breaking redesign would be `raindrop.v2` beside it,
  served alongside v1 for as long as clients need it. It would not be an edit to v1.
- One service per domain, one domain per file. `payload.proto` and `device_sync.proto` are the exceptions: they have no
  service. The first describes the plaintext inside an MLS message, which never crosses the wire unencrypted.
  The second is what two of a person's devices send each other over a direct connection on their network
  ([device sync](../../RaindropCrypto/docs/device-sync.md)), which no server sees.
- `option csharp_namespace = "RaindropServer.Grpc.Protocol"` on every file, so the server's generated
  types never collide with its domain types of the same name (`UserService`, `Channel`, …).

## Requests and responses

- Every RPC has its own `<Rpc>Request` and `<Rpc>Response` (buf STANDARD), including empty ones, so either
  can grow a field without affecting another RPC.
- A response that returns one entity wraps it (`CreateChannelResponse { Channel channel = 1; }`), which
  leaves room for metadata next to it later.
- Lists are returned in full, except three paged calls: message history (`GetHistory`), message updates
  (`ListMessageUpdates`) and reports (`ListReports`). They use opaque `next_cursor` (older) and, for a
  history page read around a message, `newer_cursor` (newer) strings that clients pass back untouched and
  never parse.
- Nothing sensitive goes in metadata except the session token (`authorization: Bearer <token>`). The
  one other header is `raindrop-presence: hidden` on the event stream (see [streams](streams.md)).
  Usernames, ids and sign-in signatures travel in request bodies, inside TLS.

## Types

| Kind of value | Wire type | Why |
|---|---|---|
| UUID | `string`, canonical lower case | Certificates and attestations sign ids as text, so the exact text matters |
| Instant | `google.protobuf.Timestamp` | |
| Duration | `google.protobuf.Duration`, or `int64 …_ms` inside signed or client-only payloads | |
| Opaque crypto blob (MLS message, certificate, signature, vault, ciphertext hash) | `bytes` | Produced and checked by RaindropCrypto; the server never parses most of them |
| Size, count, epoch | `int64` (sizes, epochs), `int32` (small counts, positions) | |

## Open and closed sets

**Open sets are strings.** A plugin or a newer build can add to them, and a client ignores or
generically renders a value it does not know:
- permission names (`view_channel`, …), driven by the server's `PermissionNames` table. Each server
  build lists the ones it knows in `RoleService.ListPermissions`, with a `title` and a `category` (itself
  an open set: `general`, `text`, `voice`, `channels`, `moderation`, `administration`), so a role editor
  draws only from that list and can show a permission the client was never built with. A server older
  than those two fields sends neither: derive a title from the name and file it under "other". A role
  carries only the names its server's build knows; one saved by a newer build keeps the rest on the
  server, unsent and ungranted, until that build runs again
- channel types (`text`, `voice`, `direct`)
- voice leave reasons and transport names
- capability names
- payload types (`text`, `files` for messages; `edit`, `reaction` for message updates)
- plugin event types

**Closed sets are enums** that only a protocol change can extend: `Presence`, `UserState`, `RoleKind`,
`AttachmentKind`, `UploadState`, `PushPlatform` and `ReportStatus`.
- Each has `<ENUM>_UNSPECIFIED = 0`. proto3 enums are open, so a value from a newer server decodes to
  something a client does not recognise, which it treats as `UNSPECIFIED`.
- `Presence` is sorted by the client's own display order, never by its numbers. A new presence value
  takes the next free number, whatever its place in a roster.

## Absent versus empty

proto3 scalars and repeated fields cannot say "absent". Where absent means something different from
empty, the field is `optional` (scalars) or a wrapper message (lists):

| Field | Absent means | Empty means |
|---|---|---|
| `UpdateRoleRequest.permissions` (`PermissionSet`) | leave the role's permissions alone | the role grants nothing |
| `AttachmentPolicy.allowed_extensions` (`ExtensionList`) | any extension that is not blocked | no extension is allowed |
| `ReportMessageRequest.attested_files` (`AttestedFiles`) | a v1 attestation | a v2 attestation over no files |
| `SetMuteRequest.mute` (`Mute`) | unmute | — (`Mute.until` absent: muted until turned off) |
| Any `optional` scalar | not set / unknown / not applicable | — |

## Waiting and machine-readable facts

- **A refusal that waiting will fix carries `google.rpc.RetryInfo`.** It sits in the
  `grpc-status-details-bin` trailer next to the `ErrorInfo`; its `retry_delay` is how long to wait.
  `rate_limited` always has it. A client should wait at least that long before trying again.
- **`ErrorInfo.metadata` may carry machine-readable facts** about a refusal, as string pairs. The `reason`
  stays the contract and the status message stays the text for people; clients that do not know a key
  ignore it.

## Member profiles

A member's picture and "about" line (`ProfileContent` in `payload.proto`) are sealed on their device, so the
server only stores bytes: `SetProfile` takes the sealed blob (at most 64 KiB, empty removes it) and
`GetProfiles` returns it for up to 12 members at a time, for those who are active members and have one.
Capability `members.profiles.v1`.

- `Member.profile_updated_at` says when a member's profile last changed, and `member_profile` (`ServerEvent`
  35) is sent to every member when one is set (with `updated_at`) or removed (without it). A client fetches the
  profile again.
- The key that opens a profile is not on the server. It travels as `MessagePayload.profile_key` (field 9, 32
  bytes) inside a member's encrypted text and files messages, never an update. A client trusts it only as the
  key of the member MLS proves sent the message; it is not part of the attestation.
- A picture is a square JPEG, and an about line is at most 190 characters. Only clients enforce these.
- Errors: `profile_too_large` and `too_many_profiles`, see [errors](errors.md).

## Replacing an identity

A person whose paired device was stolen while unlocked can put a new identity in the old one's place with
their recovery words. Capability `identity.replacement.v1`. The account keeps its id, username, roles and
authorship; its devices, vault and authenticator are dropped, all at once.

- `DeviceService.PutRecoveryAuthority` (bound session, once per account), `GetRecoveryAuthorityStatus` (bound)
  and `GetRecoveryAuthority` (anonymous, by `lookup_id`) carry a `RecoveryAuthority`: an Ed25519 public key
  and the private half sealed so only the words open it.
- `DeviceService.RotateRecoveryAuthority` (bound session) puts an authority for new recovery words in the
  current one's place, so the old words can no longer replace the identity. It carries `next`, the current
  authority's `signature` over it (good once, as the authority it names is gone afterwards) and, when the
  account has an authenticator, `authenticator_code`.
- `CompleteAuthRequest.identity_replacement` (field 10) carries the authority's `signature` over the
  replacement (the layout is in RaindropCrypto's wire contracts) and the `next` authority, sealed for the
  new words. It is not sent together with `claim_code`; `authenticator_code` is needed too when the account
  has an authenticator.
- `UserDevices.identity_reset_at` and `identity_reset_reason`, and `IdentityResetEvent.reason`, say when and
  why a key changed: `CLAIMED` (the server's owner) or `RECOVERY_WORDS`. They are the server's word, a reason
  to compare safety numbers and never proof; `UNSPECIFIED` is an older server.
- Errors: `invalid_replacement`, `authority_exists`, `invalid_authority` and `authority_not_found`, see
  [errors](errors.md).

## Disappearing messages

A text channel, or a direct channel, can make its messages disappear a while after they are sent. `SetDisappearingMessages`
takes a `channel_id` and `seconds`: 0 turns it off, and 86400 (a day), 604800 (a week) or 2419200 (four weeks) turn it on,
anything else is `invalid_disappearing_time`. The caller needs `manage_messages` in the channel, or for a direct channel
is one of its two members. Capability `messages.disappearing.v1`.

- `Channel.disappear_after_seconds` (field 11, `optional`) is the current setting; absent means messages stay. Everyone who
  can see the channel gets `channel_updated` when it changes.
- It applies to messages sent afterwards. Each one carries its own `ChannelMessage.expires_at` (field 14), and each
  `MessageUpdate` the same time as its message (`expires_at`, field 9). Messages already sent keep what they had.
- The server removes an expired message with its updates, files and pin, and sends no event when it does. Clients drop a
  message by their own clock and erase their cached copy.
- Posting plaintext where the timer is on is `encryption_required`, see [errors](errors.md).

## Reports

A member reports an encrypted message with `ReportMessage`, revealing its text and the author device's
attestation; the server checks it and keeps it as a `MessageReport`. Clients check the attestation too, and hide
a text, files or edit payload that could not be reported, so a new way of attesting needs a new payload type.
`sender_certificate` (field 11) is the device certificate the encryption proved the sender had: it counts when the
attestation is not by the key registered for that device and the same identity key certified both, and an older
server ignores it. The reported `body` may be as long as an encrypted message (64 KiB of UTF-8 by default). File
names, mentions and the reply target are not covered by the attestation. Capability `moderation.reports.v1` adds
review on top:

- `MessageReport.status` (`ReportStatus`, field 11) is open, resolved or dismissed; `UNSPECIFIED`, from a
  server without the capability, reads as open. A closed report carries `resolved_at`, the `resolution_note`
  if one was given, and `resolved_by`, which is absent when the server owner closed it at the console or the dashboard.
  `direct` (field 15) says the message was in a direct channel.
- `ListReports` is paged, newest reported first, with `before`/`limit` and `next_cursor`, and filtered by
  `statuses` (empty: all). An empty `channel_id` lists every channel's reports, direct channels' included;
  a `channel_id` lists one channel's, and only a channel the caller can see. Either way it needs
  `administrator`.
- `ResolveReport` sets a report's status: `RESOLVED` or `DISMISSED` with an optional note of at most 500
  characters, or `OPEN` to reopen it. Setting the status it already has changes nothing.
- Who may see and close a report is who is sent its events: `message_reported` (`ServerEvent` 4) when it is
  filed and `message_report_updated` (36) when its status changes, to holders of `administrator`, whichever
  channel it came from. `manage_messages` alone does not open reports.
- Files (capability `moderation.report_files.v1`, always advertised): the reporter may send the 32-byte keys of
  the message's files and thumbnails in `ReportMessageRequest.revealed_files`, with an edit's report too. An id
  the message does not carry is ignored, so an author naming a bogus file cannot block reports. `body` may then
  be empty when the message carries files.
- `MessageReport.files` (`ReportedFile`, field 16) is copied from what the server stored, apart from the key,
  and has no file name, because nothing proves one. The key is absent if the reporter sent none, and once the
  server has erased it, a week after the report closed.
- An administrator fetches one with `DownloadRequest.report_id`, see [streams](streams.md).
- Errors: `report_not_found`, `invalid_report_status`, and `invalid_reason` for a long note, see
  [errors](errors.md).

## Evolving the schema

- Add fields with new numbers. Never renumber, retype or reuse a number. Delete a field with
  `reserved <number>; reserved "<name>";`.
- Renaming a field or message does not change the wire, but it breaks the generated code on both sides.
  Do it only as a coordinated server and client change.
- New built-in events get the next free `ServerEvent` number below 100. Number 100 is `PluginEvent`; leave
  room around it.
- `buf lint` must pass. `buf breaking --against '.git#branch=main'` uses WIRE rules, because only
  the binary encoding reaches clients already in the field.
- Bump `GetServerInfoResponse.protocol_version` only for a change old clients cannot survive. Additive
  features are announced as a new capability name instead.
