# hedwig

## What 8club is

8club is an invite-only social club app built around **Hotspots** — curated offline
experiences (dinners, house gatherings, parties, picnics, travel) that members get invited
to, check into, and post about afterwards. Membership itself is gated: users apply, get
waitlisted, and are approved (or rejected) before they can use the app. The core social loop
is invite → attend → post → get discovered by others through the home feed.

## What this repo is about

Hedwig is 8club's chat server: a fork of [Tinode](https://github.com/tinode/chat) (Go module
`github.com/tinode/chat`). It owns every chat message, 1:1 (p2p) and group topic, and
subscription; CoS keeps no message text in its database. Almost all of the code is upstream
Tinode. 8club's own code is a few hundred lines that tie it to CoS (listed under "What 8club
changed"). The name is a nod to Hedwig, the owl that carries messages.

## Working with this repo

**CoS** (the main backend monolith) is the one repo to keep in mind alongside this one:

- **CoS is the identity provider.** Hedwig has no users of its own: the app logs in with
  Tinode's `rest` auth scheme and its CoS JWT as the secret, and Hedwig asks CoS who that is
  (REST auth callbacks under CoS's `/v1/chat`, see "How things flow").
- **CoS sends chat pushes, not Hedwig.** Hedwig's `rest` push adapter POSTs every push
  receipt to CoS (`POST /v1/chat/notifications`). CoS picks the receivers (`chat/push.py`)
  and queues the `send_chat_notifications` Celery task on its own SQS queue
  (`HEDWIG_NOTIFICATIONS_QUEUE_NAME`), which fetches FCM tokens from Patronus and sends FCM
  itself (`chat/tasks.py`). If the token lookup fails the push is dropped. Only the send is
  outside Patronus, by design.
- **CoS manages hotspot group chats** over gRPC (`grpcx/clients/hedwig/` in CoS, to
  `HEDWIG_GRPC_URL`) as a root user: it creates host and guest group topics, adds and
  removes members, sets admin and block modes, archives chats, and reads a reported message.
  It also opens short websocket sessions (`chat/service.py`, `ChatWebSocket`) to register a
  user's chat account.
- **CoS reports avatar changes** to Hedwig's one 8club-only HTTP endpoint,
  `POST {api_path}v0/internal/avatar-updated`.
- CoS keeps only pointers: `User.hedwig_id` (the Tinode user id without `usr`),
  `HotspotV2.host_gc_topic_id`/`guest_gc_topic_id`, and chat report ids. It does log each
  push callback's body, message text included, at INFO (`chat/routers/v1/chat.py`), and a
  reported message's text goes into a Slack alert. See the `chat/` + `grpcx/` entry in
  CoS's `AGENTS.md` for its side.
- **Branches.** 8club's line is `rebase/onto-upstream-devel`: Tinode up to `cc3a133e`
  (2026-06-16) with 8club's commits on top; PRs merge into it. `origin/master` (the remote's
  default branch) is plain upstream Tinode with none of 8club's code, and `origin/main` is the
  older 8club line from before the rebase (it has `push/rest` but not the later changes).
  Upstream has moved on since the base (security fixes, an `auth_rest` fix, pgx v5; see
  `git log HEAD..origin/master`). Pulling upstream means rebasing 8club's commits
  (`git log cc3a133e..HEAD`) onto newer Tinode. Expect two overlaps: upstream's `2df008b1`
  is the same nil-`Extra` fix in `session.go` (drop 8club's `93db3923`), and upstream's
  `c310c5c8` adds `httpClient` (5 s timeout) to `auth_rest.go`, on the same lines as 8club's
  Bearer change (`28972ee8`). Keep `a.httpClient` when resolving, or the timeout is lost.
- **Keep 8club changes small and separate** from upstream files so rebases stay easy: new
  files (`hdl_internal.go`, `push/rest/`) over edits to Tinode's own.

## What 8club changed

Everything else is upstream Tinode; `docs/API.md` and `server/tinode.conf`'s comments
document it.

- `server/push/rest/push_rest.go` — the `rest` push adapter. Sends each `push.Receipt` as
  JSON to `endpoint`, with the recipients' ids as `usrXXX`.
- `server/auth/rest/auth_rest.go` — the REST authenticator gained `auth_token` (sent as
  `Authorization: Bearer <auth_token>`) and `headers`, so CoS can check that callbacks come
  from Hedwig. Tested in `auth_rest_test.go`; documented in `auth/rest/README.md`.
- `server/hdl_internal.go` — `POST {api_path}v0/internal/avatar-updated`, for CoS only.
  Tested in `hdl_internal_test.go` (mock store, no DB).
- `server/main.go` — imports the `rest` push adapter and mounts the avatar route.
- `server/session.go` — `dispatch` no longer dereferences a nil `msg.Extra` (gRPC and
  websocket messages without `extra`).
- `server/tinode.conf` — a sample, disabled `rest` push block. Its comment on `auth_token`
  ("Bearer xyz, Basic xyz etc.") is wrong: the code always adds `Bearer `, so give the bare
  secret.
- `start.sh`, `.gitignore` — run the server from `server/` with `tinode.final.conf`, which
  is gitignored and holds the real settings.

## Architecture

```mermaid
flowchart TB
    App["📱 Client app"]

    subgraph CoSBox["CoS — Python monolith"]
        ChatAPI["/v1/chat REST auth callbacks<br/>+ /v1/chat/notifications"]
        Push["send_chat_notifications<br/>(Celery, SQS)"]
        Grpc["grpcx hedwig client<br/>(root user)"]
        Avatar["publish_avatar_updated<br/>(Celery)"]
    end

    subgraph HedwigBox["Hedwig — Tinode fork (Go)"]
        WS["Websocket / long poll<br/>/v0/channels"]
        GrpcSrv["gRPC (grpc_listen)"]
        Auth["rest authenticator"]
        RestPush["rest push adapter"]
        Internal["/v0/internal/avatar-updated"]
    end

    DB[("Tinode DB<br/>users, topics, subs, messages")]
    Patronus["Patronus<br/>(FCM tokens)"]
    FCM["FCM"]

    App <-->|"chat (login scheme 'rest',<br/>secret = CoS JWT)"| WS
    Auth -->|"auth / link / rtagns<br/>Bearer secret"| ChatAPI
    RestPush -->|"every push receipt<br/>Bearer secret"| ChatAPI
    ChatAPI --> Push
    Push -->|"token lookup"| Patronus
    Push --> FCM
    FCM -.->|push| App
    Grpc -->|"create / join / modes / block / archive"| GrpcSrv
    Avatar -->|"API key + root Basic auth"| Internal
    WS --> DB
    GrpcSrv --> DB
    Internal -.->|"{info what=avatar} on 'me'"| WS
```

## How things flow

### Login and account creation

1. The app, or CoS's `register_hedwig_user` task, sends `{login scheme="rest"}` with the
   base64 CoS JWT as the secret. CoS queues that task after commit when a user without a
   `hedwig_id` submits their application (`POST /v1/users/application/submit`), passing the
   JWT through Celery. The task doesn't check the login reply and has no retries, so a
   failed pre-registration is silent and the account is made on the app's first login.
2. Hedwig POSTs `{endpoint, name, secret, addr}` to CoS `/v1/chat/auth`. If the user has a
   `hedwig_id`, CoS returns that uid (`authlvl: "auth"`, `features: "V"`). Otherwise CoS
   returns `newacc` (name, avatar URL and `cos_id` in public, tag `cos_id:<id>`, auth
   `JRWPA`, anon `N`) and Hedwig creates the account, then calls `/v1/chat/link` with the
   new uid in `rec`. CoS saves it as `User.hedwig_id`, refuses a uid that belongs to someone
   else or to the root user (`HEDWIG_ROOT_USER_ID`), and queues the user's chat block sync.
   If `link` fails, Hedwig hard-deletes the account it just made.
3. A non-2xx reply or any `{"err": …}` fails the login: CoS answers 400 for a bad JWT and 404
   for an unknown user.
4. CoS answers `checkunique`, `add`, `upd`, `gen` and `del` with `{"err": "unsupported"}`, so
   accounts are only made through `auth`, and Tinode refuses to delete a user (405 from the
   auth records step in `user.go`; with `permanent_accounts` on, a user deleting themselves
   gets 422 before that): chat accounts can't be deleted through Hedwig.
5. `rtagns` returns the restricted tag namespaces `rest` and `email`, plus a regex
   (`^[a-z0-9_]{3,8}$`) for `rest:` search tags. Hedwig calls it **once at startup** and
   caches it; if the call fails the server exits.

Every callback goes through CoS's `verify_hedwig_callback`: it expects the `auth_token`
value as a Bearer token (CoS `HEDWIG_CALLBACK_SECRET`) and, until
`HEDWIG_CALLBACK_SECRET_ENFORCED` is on, only logs calls without it. Once enforced, a
missing or wrong token gets 401, and an empty `HEDWIG_CALLBACK_SECRET` rejects every
callback, so Hedwig can't start.

The auth callbacks use Go's default HTTP client, with **no timeout**: a stalled CoS stalls
chat logins, and Hedwig's startup at `rtagns`.

CoS writes a user's chat `public` (name, photo URL, `cos_id`) only when the account is
created and never updates it; later name changes don't reach Hedwig, and avatar changes
arrive only as the version event below. `cos_id` is not a restricted namespace, so the
`cos_id:` tag and `public` can be edited by the user; CoS identifies chat users only by
`hedwig_id`.

**Chat access isn't tied to CoS account state.** CoS decodes the JWT without checking
expiry and finds the user by phone number with no status check, so waitlisted or rejected
users can log in to chat. After a `rest` login Hedwig also hands out its own `token` login,
valid for `auth_config.token.expire_in` (14 days in the sample), which ending a CoS session
doesn't revoke.

### Message → push

1. On a new message Tinode builds a receipt (`server/push.go`, `pushForData`) for every
   member whose joint mode has both `R` and `P` (a member who muted the chat, `P` taken out
   of their want, is left out), with `delivered` = their live sessions (the sender counts as
   1 even when offline) and the full message `content`. Subscription changes
   (`what: "sub"`) and read receipts (`what: "read"`) make receipts too.
2. The `rest` adapter's worker starts a new goroutine per receipt, with no cap and no
   ordering, that POSTs it to `endpoint` (CoS `/v1/chat/notifications`). A non-2xx answer or
   a network error is retried `max_retries` times, waiting `retry_delay × attempt` seconds
   (linear, despite the code comment), then dropped with a log line. A slow CoS therefore
   piles up goroutines rather than filling `buffer_size`, and `Stop` doesn't wait for sends
   in flight, so they are lost on shutdown.
3. CoS ignores anything but `what: "msg"`, never pushes the sender, and pushes only members
   with `delivered == 0`. It sends nothing for card messages (Drafty content: waves, shared
   posts, invites, co-host requests) or for guests' messages in a hotspot guest list chat
   (only the host's and co-hosts' are pushed), and applies its own wording,
   `is_chat_notif_enabled` and quiet hours. It answers 200 with `{"err": "<reason>"}` for
   skips and its own errors, so those are never retried; a 401 from the secret check is.
4. The same callback feeds CoS's guest-question tracking (`record_guest_group_message` for
   group messages), so if the push adapter is off or broken, CoS's unanswered-question
   nudges to hosts stop too.

### Avatar updates

CoS (only with `AVATAR_UPDATE_EVENTS_ENABLED` and `USE_CELERY_BROKERS` on, from its
`publish_avatar_updated` Celery task) POSTs `{chat_id, user_id, avatar_version}`
with the API key (`X-Tinode-APIKey`) and `X-Tinode-Auth: Basic <base64 user:password>` of a
root user. `serveAvatarUpdated` checks POST (else 405), the API key (403), the login (401),
root level (403) and the body (≤4 KiB, `usr` id, positive `user_id` and `avatar_version`,
else 400), answers **202 at once**, and then in a goroutine sends
`{info topic="me" what="avatar"}` with payload
`{"type": "profile.avatar_updated", "user_id", "avatar_version"}` to:

- every member of the user's p2p and group topics (not channels), where both the user's
  subscription and the member's can read (`R` in given ∧ want) and have `P` in their given
  mode — a block takes `P` from given, a mute only from want, so muted chats still get it;
- the user's own other sessions, even if loading their chats failed.

Only sessions attached to `me` get it; offline users miss it, and clients compare
`avatar_version` when they load a profile. Members are read per topic with the adapter's
`max_results` cap (1024 in the sample), so bigger groups are cut off. Hedwig only relays
the version; the avatar itself is fetched from CoS.

The endpoint is on the same public listener as `v0/channels`, guarded only by the API key
and the root user's password (which Tinode also accepts in `Authorization`, query params or
cookies), so that password must be strong and kept private.

### Group chats and blocks (CoS over gRPC)

CoS opens a new gRPC connection and logs in as root with `basic`
(`HEDWIG_ROOT_USER_NAME`/`_PASSWORD`) for every operation, with a 4 s connect and 2 s reply
timeout (`grpcx/clients/hedwig/config.py`), and acts for a user by setting `extra`
(`on_behalf_of` + `auth_level`); `Session.dispatch` allows that only for root sessions. The
connection uses TLS only when `HEDWIG_GRPC_URL` starts with `https://` or contains `:443`.

This is plain Tinode: nothing in Hedwig knows about hotspots. Which chats exist, who is in
them and who is an admin is decided in CoS (`grpcx/clients/hedwig/service.py`, called from
`hotspots/`, `users/services/block.py` and the chat report route in
`users/routers/v1/user.py`).

- Hotspot groups are created by root, which owns them, with default auth access `RWP`
  (no `J`, so users join only when CoS adds them).
- "Archiving" a chat is not a Tinode feature: CoS joins as each member in turn (skipping
  root) and sets their `private` (the app's inbox category) on their behalf.
- A block subscribes the blocker to the 1:1 topic and sets the blocked user's given mode to
  `JR` (unblock: `JRWPA`). Subscribing creates the p2p topic if the two never chatted.

## Configuration

`start.sh` runs the server with `--config=./tinode.final.conf` (gitignored, not in the repo;
the binary's own default is `tinode.conf`, the annotated upstream sample). What 8club relies
on:

- `auth_config.rest` — `server_url` = CoS `/v1/chat/`, `allow_new_accounts: true`,
  `use_separate_endpoints: true`, `auth_token` = CoS's `HEDWIG_CALLBACK_SECRET`.
- `push` → `rest` — `enabled: true`, `endpoint` = CoS `/v1/chat/notifications`,
  `auth_token` = the same secret (bare, no `Bearer `), plus `method` (default `POST`),
  `headers`, `timeout` (seconds, default 30), `max_retries` (left out it is 0, no retry;
  only a negative value becomes 3), `retry_delay` (seconds, default 5), `buffer_size`
  (default 1024), `health_check_enabled`, `health_url`. `batch_size` and `compress` are
  parsed but unused. The adapter sets no `Content-Type`; put it in `headers`.
- `api_key_salt` — CoS's `HEDWIG_API_KEY` must be a key made with this salt (`keygen`).
- `listen` (`:6060` in the sample), `api_path` (`/`) and `grpc_listen` (`:16060` in the
  sample; gRPC is off when it is empty, and CoS needs it).
- `store_config.use_adapter` — the DB adapter must be compiled in with a build tag; local
  builds use `-tags postgres`.

CoS settings that must match Hedwig:

- `HEDWIG_WS_BASE_URL` — the websocket URL, ending exactly in `v0/channels` (no trailing
  slash): CoS builds the avatar endpoint's URL by swapping that suffix for the path.
- `HEDWIG_GRPC_URL`, `HEDWIG_API_KEY`, `HEDWIG_ROOT_USER_NAME`/`_PASSWORD` (root `basic`
  login), `HEDWIG_ROOT_USER_ID` (that user's `usrXXX`, used to refuse linking it and to skip
  it when archiving), `HEDWIG_ROOT_USER_TOKEN` (the websocket root-login secret; nothing
  uses `ChatWebSocket(root_login=True)` today).
- `HEDWIG_CALLBACK_SECRET` / `HEDWIG_CALLBACK_SECRET_ENFORCED` — see Login above.

## Things worth knowing

- **Hedwig can't start without CoS.** The `rtagns` call at startup must succeed, so CoS must
  be up and accept the `auth_token` before Hedwig (re)starts.
- **Root users.** CoS's gRPC client and the avatar endpoint need a user with root auth
  level and a `basic` login, made with `tinode-db -add_root=<login:password>`.
  `-make_root=usrXXX` only promotes a user that already has a `basic` login, so it fails for
  chat users created through `rest`.
- **The rest push adapter health-checks on every push.** `Handler.Push()` starts
  `testHealthCheck` for each receipt, whatever `health_check_enabled` says: with a
  `health_url` that is an extra GET per push, and without one a warning
  ("health check enabled but no health URL configured") per push.
- **Topic names in receipts.** Message receipts carry the p2p topic as `p2pXXX`, not
  rewritten per recipient as the FCM adapter does; p2p `sub` and `read` receipts carry the
  other user's `usrXXX`.
- **Channel (`chn`) subscription requests** reaching the rest adapter are only logged.
- **Upstream files carry upstream bugs and fixes.** Before changing Tinode code, check
  whether upstream already fixed it; a rebase will bring it in.
- `pbx/` holds the gRPC protobuf (`model.proto`) the server is built from. CoS doesn't use
  this repo's `py_grpc/` bindings: it pins upstream's PyPI package (`tinode-grpc==0.22.3`
  in its `requirements.txt`), so a change to `pbx/` won't reach CoS by itself.
  `rest-auth/`, `chatbot/`, `tn-cli/`, `loadtest/`, `monitoring/` and `docker/` are upstream
  samples and tools; CoS is the REST auth server, not `rest-auth/`.

## Commands

Run each from the repo root.

```bash
# Build the server (the DB adapter needs its build tag)
(cd server && go build -tags postgres -o server .)

# Run it (start.sh isn't executable and doesn't build; needs server/tinode.final.conf)
sh start.sh

# Create or upgrade the database schema, add a root user
(cd tinode-db && go build -tags postgres -o tinode-db . \
  && ./tinode-db -config=../server/tinode.final.conf -upgrade \
  && ./tinode-db -config=../server/tinode.final.conf -add_root=<login:password>)

# Make an API key for a salt (non-root key by default)
(cd keygen && go run . -salt=<api_key_salt>)

# Tests for 8club's code (no DB needed)
go test ./server/auth/rest/
go test -run Avatar ./server/
```

`push/rest` has no tests. `go test ./...` also runs upstream's tests. There is no CI in this
repo (`.github/` holds only issue templates), so run the tests yourself before a PR.
