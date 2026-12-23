# Errors

A failed call ends with a gRPC status, never with an error field in a response:

- **status code**: the broad class (below), for generic handling and logs.
- **status message**: a human-readable sentence, safe to show to the user.
- **`grpc-status-details-bin`** trailer: a `google.rpc.Status` whose `details` holds one
  `google.rpc.ErrorInfo` with
  - `domain = "raindrop"`
  - `reason =` the error code, e.g. `username_taken`. **This is what clients branch on.**

  Codes are open strings: a client that does not know one shows the message.

The `google/rpc/status.proto` and `google/rpc/error_details.proto` definitions come from
[googleapis](https://github.com/googleapis/googleapis). They are not imported by any file here, because no
Raindrop message contains them; each side generates or ships them for decoding the trailer.

## Status codes

The server's domain layer throws `ApiException` with a kind; the gRPC layer maps the kind to a status:

| Kind | gRPC status | Typical reasons |
|---|---|---|
| bad request | `INVALID_ARGUMENT` | `invalid_username`, `invalid_mls_message`, `message_too_long` |
| unauthorized | `UNAUTHENTICATED` | `missing_token`, `invalid_session`, `invalid_credentials` |
| forbidden | `PERMISSION_DENIED` | `missing_permission`, `device_required`, `banned`, `invite_required` |
| not found | `NOT_FOUND` | `channel_not_found`, `attachment_not_found`, `report_not_found` |
| conflict | `FAILED_PRECONDITION` | `username_taken`, `epoch_conflict`, `stale_epoch`, `report_mismatch`, `upload_offset_mismatch`, `camera_limit_reached`, `screen_share_limit_reached` |
| too large | `RESOURCE_EXHAUSTED` | `chunk_too_large` |
| unavailable | `UNAVAILABLE` | `voice_unavailable`, `push_unavailable`, `notifications_disabled` |
| anything unexpected | `INTERNAL` | `internal_error` |

Clients must not branch on the status code where a reason exists. Several reasons share a status, and
the reason is the contract.

## How the event stream ends

`EventService.Connect` never ends with OK while the server is running. Its final status says what to do:

| Reason | Status | Client should |
|---|---|---|
| `session_ended` | `UNAUTHENTICATED` | sign in again with the device key |
| `invalid_session`, `missing_token` | `UNAUTHENTICATED` | the same, when the stream was refused at the start |
| `too_slow` | `RESOURCE_EXHAUSTED` | reconnect (it fell more than the outbox behind) |
| `server_stopping` | `UNAVAILABLE` | reconnect with backoff |
| `connection_lost` | `UNAVAILABLE` | reconnect; no heartbeat arrived within the timeout |
| `removed_from_server` | `PERMISSION_DENIED` | stop and do not reconnect: a moderator kicked or banned this member. Signing in again fails with `banned` |
| `invalid_frame` | `INVALID_ARGUMENT` | a client bug: it sent something other than a heartbeat, resubscribe or presence frame |

A transport failure with no `ErrorInfo` at all (network gone, TLS refused) is handled by the client's own
connection logic: backoff for the network, and certificate-change handling for a refused pin.

## Reasons

These are every reason the server produces today, by area. The exact meaning of each is documented with
the endpoint that produces it in `RaindropServer/docs/`.

**Requests in general**
`invalid_payload` (a malformed field, e.g. an id that is not a UUID),
`invalid_frame` (a stream frame out of order), `internal_error`

**Sessions and accounts**
`missing_token`, `invalid_session`, `invalid_credentials`, `invalid_user_id`, `invalid_username`,
`username_taken`, `already_registered`, `invalid_challenge` (a sign-in nonce that is unknown, used, lapsed
or issued for another UUID), `auth_unavailable` (the server has no identity key for devices to sign
against), `auth_busy` (too many sign-in challenges outstanding), `rate_limited` (too many session-less calls from
one address this minute, or, for a signed-in caller, too many calls of one kind from this account;
`RESOURCE_EXHAUSTED`, with a `google.rpc.RetryInfo` saying how long to wait), `authenticator_required`, `invalid_authenticator_code`,
`authenticator_locked` (too many wrong codes; wait), and for a device waiting to get in without an
authenticator code (`RequestRecovery`): `recovery_pending` (the wait is still running; `CompleteAuth`
without a code), `recovery_cancelled` (one of the account's devices cancelled this device's wait),
`recovery_unavailable` (this server lets nobody in without a code), `recovery_not_needed` (the account has
no authenticator, so the device can simply sign in), `too_many_recoveries` (five devices are already
waiting), `invalid_claim` (a claim code that is wrong, spent, lapsed or for another account), and for
replacing the identity with the recovery words (`CompleteAuth.identity_replacement`): `invalid_replacement`
(the same answer for every refusal before the signature is checked, and for a replacement sent along with a
`claim_code`; `authenticator_required` and `invalid_authenticator_code` apply to it too), and for
`DeviceService.RotateRecoveryAuthority`: `invalid_rotation` (the account has no authority, or the
signature is not the current one's; the code errors above apply to it too)

**Roles and members**
`invalid_role_name`, `role_name_taken`, `role_not_found`, `invalid_permission`, `role_immutable`,
`role_not_assignable`, `last_owner`, `member_not_found`, `missing_permission`

**Removing members and invites** (`MemberService`, and joining a server)
`banned` (`PERMISSION_DENIED`; a ban or a kick in force for this account. `ErrorInfo.metadata["until"]` is
the ISO-8601 UTC end of a kick and is absent for a ban), `invite_required` (`PERMISSION_DENIED`; the server
only lets people in with an invite and none was given), `invite_invalid` (`PERMISSION_DENIED`; the code is
unknown, used up, expired or withdrawn, and the server does not say which), `cannot_remove_member`
(`PERMISSION_DENIED`; the target is the caller, an owner, or holds a permission the caller lacks),
`member_not_found` (`NOT_FOUND`; also for unbanning or removing someone unknown), `invalid_removal`
(`INVALID_ARGUMENT`; a kick without an end, an end in the past or beyond the server's maximum, a ban with an
end, an unspecified kind, or a reason over 500 characters), `invalid_invite` (`INVALID_ARGUMENT`;
`max_uses` below 1, or an expiry not in the future). `removed_from_server` (`PERMISSION_DENIED`) is how the
event stream ends for a member who was just kicked or banned, see above. `profile_too_large`
(`INVALID_ARGUMENT`; a sealed profile over 64 KiB) and `too_many_profiles` (`INVALID_ARGUMENT`; more than 12
members in one `GetProfiles`).

**Channels and messages**
`invalid_channel_type`, `channel_type_unsupported`, `invalid_channel_name`, `channel_name_taken`,
`channel_not_found`, `wrong_channel_type`, `invalid_message`, `message_too_long`, `message_not_found`,
`invalid_cursor`, `encryption_required`, `not_encrypted`, `invalid_reason`, `invalid_attestation`,
`too_many_updates` (`FAILED_PRECONDITION`; the sender, or everyone but the author, has used up the updates a
message takes), `update_not_found` (`NOT_FOUND`; an update that is not there, or a report of something that
is not an edit of that message by its author), `too_many_pins` (`FAILED_PRECONDITION`; the channel already
has 50 pinned messages), `topic_too_long` (`INVALID_ARGUMENT`; over 1024 characters),
`invalid_category_name` (`INVALID_ARGUMENT`; empty, over 64 characters, or with control characters),
`category_not_found` (`NOT_FOUND`), `too_many_categories` (`FAILED_PRECONDITION`; 50 already),
`invalid_arrangement` (`INVALID_ARGUMENT`; more than 500 channels or categories in one call, a channel or
category named twice, or a position outside 0 to 100000), `direct_messages_disabled`
(`FAILED_PRECONDITION`; the server's owner turned direct messages off), `invalid_direct`
(`INVALID_ARGUMENT`; a direct channel or a block with oneself, or a direct channel in an arrangement),
`invalid_disappearing_time` (`INVALID_ARGUMENT`; not 0, a day, a week or four weeks, or a channel that is not
text), `report_not_found` (`NOT_FOUND`; `ResolveReport` named a report that is not there),
`invalid_report_status` (`INVALID_ARGUMENT`; `ResolveReport` with `REPORT_STATUS_UNSPECIFIED` or a status the
server does not know). Posting plaintext where messages disappear is `encryption_required`, since deleted
plaintext is archived for the server's owner. A resolution note over 500 characters is `invalid_reason`, and a
`ListReports` cursor the server did not hand out is `invalid_cursor`. A report with an empty `body` for a message
without files is `invalid_message`, and a revealed file key that is not 32 bytes is `invalid_attachment`

**Notifications** (`NotificationService`)
`notifications_disabled` (the server's owner has notifications off; `UNAVAILABLE`, returned for every call),
`invalid_mute` (an `until` that has already passed, or no scope), `invalid_push_target` (an unknown
platform, a `payload_key` that is not 32 bytes, or an empty or over-long `gateway_token` or `tag`),
`push_unavailable` (this server has no push gateway configured; `UNAVAILABLE`). A channel the caller
cannot see is `channel_not_found`, and a message not in the channel `message_not_found`.

**End-to-end encryption**
`device_required`, `invalid_certificate`, `identity_mismatch`, `device_exists`, `device_not_found`,
`too_many_devices`, `too_many_users`, `no_challenge`, `invalid_signature`,
`invalid_vault`, `vault_not_found`, `invalid_authenticator`, `invalid_authority` (a recovery authority of the wrong
shape), `authority_exists` (the account already has one, or the lookup id is taken), `authority_not_found` (none under that lookup id),
`invalid_pairing`, `pairing_not_found`, `pairing_busy`, `invalid_mls_message`, `wrong_group`, `group_not_found`, `group_exists`,
`epoch_conflict`, `stale_epoch`, `not_allowed_in_group`, `too_many_key_packages`, `invalid_welcome`,
`certificate_mismatch`, and for recovering a broken group (`DeliveryService.ResetGroup`, `CreateGroup`):
`report_mismatch` (the reported hash is neither a logged commit at that epoch nor the group info),
`group_info_pending` (the group info has not had time to catch up with the epoch yet), `group_reserved` (only
the device that reset the group may create its new generation yet) and `rate_limited` (the member reset the
channel's group a moment ago). `wrong_group` also covers a message for an earlier generation of the channel's
group, and `not_allowed_in_group` a device or account a channel manager banned from it.

**Attachments**
`attachments_disabled`, `invalid_attachment`, `file_type_not_allowed`, `file_too_large`,
`too_many_pending_uploads`, `upload_offset_mismatch`, `chunk_too_large`, `upload_incomplete`,
`upload_finished`, `hash_mismatch`, `too_many_attachments`, `attachment_already_sent`,
`attachment_not_found`, `attachment_unavailable`, `invalid_offset` (a download asked to start past the
end of the file)

**Voice**
`voice_unavailable`, `channel_full`, `not_in_voice`, `camera_limit_reached` (every camera place in the
call is taken; turning a camera on without the `video` permission is `missing_permission` instead),
`screen_share_limit_reached` (every sharing place in the call is taken; sharing without the
`screen_share` permission is `missing_permission` instead). A share with no kind, or a screen share
asking for sound, is `invalid_payload`.

**Event stream**
`session_ended`, `too_slow`, `server_stopping`, `connection_lost`, `removed_from_server`

## Client-side codes

A client also produces codes of its own that never come from a server: `certificate_mismatch` (the pin
refused the certificate), `network_error` and `unknown_error`. They share the same `code` field in the
client's `ApiException`, so UI code treats every failure the same way.
