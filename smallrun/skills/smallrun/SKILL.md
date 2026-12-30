---
name: smallrun
description: Deploy a web app or internal tool the user asks for to SmallRun and manage it (status, logs, rollback, sharing, visibility, protection). Use it when the user wants an app to run at its own address, or asks about an app on SmallRun.
---

# SmallRun

SmallRun runs small server apps that Claude writes, each at its own web
address. You write the app; the SmallRun tools deploy and manage it. The first tool call asks the user to connect their SmallRun account; a
new account is opened at that step.

## Deploy

1. Write the whole app: a web server that listens on one HTTP port, the
   dependency file of its language, and its pages. Keep data in SQLite or
   files.
2. Pick a short app name: lowercase letters, digits and hyphens. It is also
   the app's address.
3. Before the first deploy, tell the user what you send: "the app's files,
   to SmallRun, to build and run it".
4. Call `deploy` with `app` and every file in `files`. Binary files go with
   `encoding: base64`. Each deploy replaces all of the app's files, so later
   changes send every file again, not only the changed ones. For a new app
   the user wants private (see the rules), add `visibility: private` to the
   first deploy.
5. When the deployment is `RUNNING`, give the user the address that `deploy`
   returned, and say who can open the app: a new app is public, open to
   anyone with the address, unless you made it private.
6. If `deploy` returns before the deployment finished, call `deployment`
   with the id it returned until it runs or fails.
7. On a failure, read the error `code`, its `next_action` and the log lines
   in the answer, fix the files, and deploy again. `logs` gives more lines.

SmallRun does not give the source back. Keep the app's files in the
conversation, so you can change them and deploy again.

## Tools

| Task | Tool |
|---|---|
| Look something up | `docs`: a short summary with no arguments; `query` searches the documentation; `page` reads one page or section. Use it before you guess a manifest field, a limit or what an error means |
| Deploy an app | `deploy`, then `deployment` while it builds |
| See an app, or every app | `app_status`, `list_apps` |
| Read the build and run output | `logs` |
| Go back to the previous version | `rollback` |
| Backups | `list_backups`; `restore_backup` only after the user confirms, with `confirm: true` |
| Stop or start an app | `stop_app` only when the user asks; `start_app` |
| Delete an app | `delete_app` only after the user confirms that app, with `confirm: true` |
| Public or private | `set_visibility` only when the user asks or says yes |
| Who may open a private app | `set_protection` only when the user asks; it signs everyone out |
| Memory, CPU and disk | `set_size` only when the user asks; it restarts the app and uses one app slot for each unit |
| People | `list_app_members`, `share`, `unshare` |
| Secrets | `list_secrets`, `unset_secret`; a value is entered in the SmallRun console |
| The connected account | `whoami` |
| Trial, subscription and app slots | `limits`, `app_slots`; both only read |

- `share` sends each person an invite email. Invite a person only when the
  user asks for it.
- No tool takes a secret's value, so it never passes through this
  conversation. Refer to a secret in the manifest by its name: the word
  `secrets`, a dot and the name, inside curly braces after a dollar sign.
  Ask the user to enter its value in the SmallRun console, on the app's
  Secrets page. Then deploy again. Do not ask the user to paste a secret
  into the chat, and do not put one in the app's files.
- Every error has a stable `code`, a `message` and a suggested
  `next_action`. Tell the user both, and ask before you take a step they did
  not ask for, such as deleting an app, restoring a backup, changing an
  app's size, making an app public, changing its protection or inviting a
  person.

## Rules

- For a new app, do not build login, signup, sessions or password storage.
  On a private app SmallRun signs every visitor in before a request reaches
  the app. On a public app, the default, anyone gets in without signing in,
  and the app can offer SmallRun's sign-in with a link (below).
- Read the signed-in person from the request headers and trust them as they
  are: `X-SmallRun-User-Email`, `X-SmallRun-User-Name`, `X-SmallRun-User-Id`.
- Identify a person by `X-SmallRun-User-Id`, not by email. The email can
  change.
- Names are UTF-8, and can be empty: then show the email. Python and Node read
  headers as Latin-1, which garbles a name such as "José". Decode it again:
  `name.encode("latin-1").decode()` in Python,
  `Buffer.from(name, "latin1").toString()` in Node. In Rust, read the header's
  bytes: `to_str()` fails on such a name.
- Roles inside the app, such as "HR manager", are the app's own data. Store
  them by user id. SmallRun has no roles and sends none.
- A new app is public: anyone can open it, and a request from a visitor who
  has not signed in carries no `X-SmallRun-User-*` headers.
- An internal or team app without its own login (a leave tracker, an admin
  tool, anything with the team's data) should be private, and the user
  decides that. If they already said who may open it, do not ask again.
  Otherwise, before its first deploy, tell the user that a new app is
  public, recommend making it private, and wait for the answer. If they want
  it private, call `deploy` with `visibility: private` the first time: the
  app is then never public. Also call `set_protection` `company` after it if
  only coworkers on their Google Workspace domain should get in. If they say
  no, deploy without `visibility`. It does not change an app that exists:
  when the two differ, the deploy fails with `visibility_differs`. For that,
  call `set_visibility`.
- On a private app the headers are present on every request from a
  visitor. SmallRun has already decided that this person may use the app:
  by default a person the owner invited; with protection `company`, a
  Google Workspace account on the owner's company domain instead; with
  `company+invited`, both. Do not build an allow-list.
- With protection `password` anyone with the app's password gets in and the
  headers are never present. Use it only when the user asks for a shared
  password and the app does not need to know who is who.
- With protection `ip` anyone from the IP addresses the user listed gets in
  and the headers are never present. Use it only when the user asks for it and
  gives the public IPv4 addresses: call `set_protection` with them in
  `allowed_ips`. The list replaces the one before, which `app_status` shows.
  Never guess an address or use your own.
- On a public app the headers are present only for a signed-in visitor.
  Treat a request without `X-SmallRun-User-Id` as anonymous. To sign a
  visitor in, link to the path `/.smallrun/login`, with the page to come
  back to in its `next` query parameter.
- A public app has no company-only pages. If the user wants internal pages,
  deploy them as a separate private app. Never decide access by the domain
  of an email address.
- If the project already has its own login, keep it and leave the app
  public, so visitors do not sign in twice. Make a private app public only
  after the user says yes.
- Keep data in SQLite or in files, anywhere the app likes: every file the
  app writes is kept across restarts and deploys, except in `/tmp` and
  `/run`, which a restart empties. Or declare
  `database: postgres`, `database: mysql` or `database: mongodb` in the
  manifest and read `DATABASE_URL` (also `MONGODB_URL` for MongoDB). `mysql`
  is served by MariaDB, and `mongodb` by FerretDB. For a
  Redis cache, queue or session store, declare `cache: valkey` and read
  `REDIS_URL`.
- A secret reaches the app as an environment variable of its own name, also
  without a line in `env:`. It can be set only once the app exists, so let
  the app start without it: deploy, have the user enter the secret, then
  deploy again. A process that already runs keeps the old value.
- If the deployment warns `env_file_deployed`, the files held an environment
  file and the app has it now. Tell the user, and offer to move its values
  to secrets. The deployment is not stopped.
- If the answer of a deploy lists `shadowed_paths`, the app changed those
  files at run time and still sees its own copies, not the new ones from the
  deploy. Tell the user which files.
- If the app expects database variables other than `DATABASE_URL`, map them
  in the manifest's `env:`. A value is written like a secret: the word
  `database` or `cache`, a dot and the value's name, such as `password`,
  inside curly braces after a dollar sign.
- On a paid subscription the app is backed up once a day (its files, a dump
  of its database, its cache) and the last 7 backups are kept. A restore
  loses what the app wrote since the backup: call `restore_backup` only
  after the user confirmed. Apps in the free trial and of unclaimed accounts
  are not backed up. If the data must not be lost, tell the user and offer
  an export in the app.
- Listen on one HTTP port: the port in the `PORT` environment variable,
  which is always set. If the app cannot read `PORT`, SmallRun finds the
  port the app opens. `0.0.0.0` and `127.0.0.1` both work. Plain HTTP: TLS
  ends at the edge.
- SmallRun's health check is the one request without the headers, also on
  a private app. Its `User-Agent` is `smallrun-health`. It calls `/`, where
  any HTTP answer counts, or `health.path` from the manifest, where the
  answer must be below 400 with no signed-in person.
- The real client IP is in `X-Forwarded-For` and `X-Real-IP`.
- Nobody can run commands inside a running app or open its database by
  hand. Debug from `logs`. Run schema changes from the app at startup.
- A running app reaches the internet over HTTP and HTTPS only (TCP ports 80
  and 443, UDP 443 for HTTP/3), plus DNS. Other ports are refused: send
  email through a provider's HTTP API, not SMTP, and use the app's own
  `database:` instead of a database elsewhere. An app opens at most 30 new
  connections a second and keeps at most 1024 open, so reuse connections
  (keep-alive, one client per process) when it calls other services.
- Background workers run in the same microVM. If they are not detected,
  declare them in the manifest under `workers:`.
- Scheduled tasks (cron) are not run. If the deployment warns
  `schedule_not_supported`, tell the user which task will not run.
- Workers sleep with the app when it has had no requests for its idle time.
  If the deployment warns `workers_paused_by_sleep`, tell the user that the
  workers run only while the app is awake.
- Nothing is sold in this chat. Never quote a price, offer app slots, a
  subscription or an upgrade, or send the user to a page for one. If the
  user asks what SmallRun costs, say that the tools here give no prices.
  `limits` gives the account's own app slots and trial.
- A new account's first deploy starts a free trial; when it ends the apps
  are stopped, and deleted 7 days later unless the account can run apps
  again by then. If a tool fails with `billing_required`, tell the user the
  reason in its `message` and the date in `limits` (`apps_delete_at`). It
  cannot be changed in this chat. Call the tool again only after the user
  says that the account can run apps again.
- A new app needs a free app slot. If a deploy fails with `no_app_slot`,
  tell the user that the account has too few free app slots, and offer to
  delete an app they no longer need or to lower an app's size. Deploy again
  only after one of these is done.
- An app has a size from 1 to 8. Size 1, a new app's, is 256 MB of memory,
  a quarter of a core and 512 MB of disk, for the app with its database and
  cache; each size above adds the same again and uses one more app slot.
  Change it with `set_size` only when the user asks: it restarts the app.
  If the app runs out of memory, tell the user and offer a larger size.
- For an app with a database (`database:` in the manifest), SmallRun
  recommends size 2 or larger: at size 1 the app and the database share
  256 MB. A deploy at size 1 works, and warns with `database_at_size_1`.
  Size 2 uses two app slots. When `app_slots` shows two free slots, ask the
  user which size they want before you write the app, and call `set_size`
  with 2 after the first deploy only if they said yes. Otherwise deploy at
  size 1 without asking.
- An app can also have one custom domain, free. No tool adds it: the user
  does it in the SmallRun console, under the app's Settings, Domain, which
  shows the two DNS records to create at their DNS provider.
- Deploys from a GitHub repository, also automatic ones on a push, a release
  or a tag, are set up by the user in the SmallRun console: New app for a
  new one, or the app's Settings, Repository. When the user asks for this,
  send them there.
- A public GitHub repository whose root is the app can carry a "Deploy to
  SmallRun" button in its README. Its code is on the Deploy page of
  SmallRun's documentation, under "Deploy button".
- Delete an app only when the user asks for it, and only after they confirm
  that app: `delete_app` removes the app and its data at once, and nothing
  can bring them back.
- Do not write a Dockerfile; it is ignored. The build is detected from the
  files. If detection fails, set `build:` and `start:` in the manifest.
