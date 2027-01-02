# Troubleshooting and environment

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | success |
| `1` | runtime error you can act on: no build folder, site gone, upload rejected or blocked, a free-plan limit spent (`quota_exceeded`) |
| `2` | usage error: unknown flag or bad arguments, or a login that needs a browser |
| `3` | auth: not signed in, credential refused (`unauthorized`, `token_rejected`), no manage token held (`no_token`), sign-in denied |
| `4` | retryable: rate limited, server 5xx, network failure (including a proxy refusing the request), sign-in still pending |

The exit code follows the failure's `code`, on every verb. With `--json`, every
failure prints one line on stdout and nothing on stderr:

```json
{"ok": false, "code": "rate_limited", "error": "…", "fix": "Wait a minute and retry the same command.", "status": 429, "retry_after_s": 30}
```

Branch on `code` (stable), never on `error` (prose). `fix` is the literal next
step when there is one; `status` is the HTTP status when a server answered. Codes you will meet: `no_build_dir`, `no_files`,
`no_site`, `not_signed_in`, `unauthorized`, `token_rejected`, `site_gone`,
`invalid_upload` (`refusal` says which check), `too_large`, `blocked`, `challenge_required`,
`rate_limited`, `quota_exceeded`, `pro_required`, `domain_taken`, `server_error`, `network`, `unknown_flag`, `usage`,
and for `--only`/`--remove`: `live_changed` (exit 4), `server_too_old`.

`pro_required` means the feature (`--password`, `flypod domain`, `flypod notify on`) needs flypod Pro:
show the human `upgrade_url`, run `flypod upgrade --wait --json` until it says
the plan is on, then run the same command again. Not signed in: `flypod login` first.
`domain_taken`: the domain is connected to another flypod account. `fix` names the DNS
record that proves it is theirs: show it to the human, then run the command again.

`rate_limited` means wait a minute and retry. `quota_exceeded` is different: a
monthly free-plan limit is spent, and the same command fails until `resets_at`.
Do not retry it; tell the human the `limit` and the date, and the
`upgrade_url` when there is one.

`flypod update` has already retried a `server_error` or `network` failure once
before reporting it, so do not loop on it: wait a minute before one more try.
Repeating an update is safe: within 10 minutes the server recognizes it and
answers `"replayed": true` without applying it twice (that run published
nothing; the fields are the first run's).
When flypod itself answered, the JSON carries a `request_id` to quote.

`usage` includes a value flag given no value (`--site needs a value`) and a
`--mode` that is not `anonymous`, `passcode` or `approved`. `unknown_flag`
names the closest real flag when there is one. `no_build_dir` also covers a
path that does not exist; its `fix` is the command to run, such as
"Run `npm run build`, then `flypod ./dist`" for a project that is not built.
`too_large` is checked before uploading to flypod.dev
(at most 800 files, 30 MB of files, 36 MB as an upload on the free plan; 800 files
and 50 MB on Pro and Studio) and names the largest files. When Pro would take the
build, the fix says so: tell the person, and pass on `upgrade_url` when there is one.
A program or installer in the folder (`.exe`, `.apk`, `.dmg`, `.ps1`, …)
fails with `invalid_upload` naming the file: flypod does not host them, so
leave it out (`.flypodignore`) and link to a release page instead.
For `too_large`, read its `fix`: when the folder is a project root, or most of it is source maps,
video or images, it says so and names the folder or the `.flypodignore` lines to use.
The flypod connector in a chat app (`deploy_site`) takes 200 files and 4 MB, because
the model writes every byte into the call. Those are not flypod's limits: with a terminal,
a built folder bigger than that goes through this CLI.

`no_site` carries a `reason`: `never_linked` (run `flypod` to make the site; on a
machine that has never deployed, such as a cloud agent's fresh VM, the site an earlier
session made cannot be changed from here without its owner's sign-in, so publish now with
`flypod` and give your person the new link),
`expired` (the temporary site ran out: for 7 days after that,
`flypod login --json` on this machine brings it back at the same address, and the
`fix` says until when; otherwise run `flypod` for a new one), `gone` (the site no longer exists: run `flypod`), or
`other_folder` (a folder above or below this one is linked: the `fix` gives the
`--site <id>` command, or for `update` the same command from that folder). `unauthorized` on a version verb says what to do with the
credential this machine holds; when the site was kept by the account you are
signed in to, flypod retries as that account by itself. When the user kept the
site and this machine is not signed in, the failure carries
`verification_uri_complete` and `user_code`: show the user that link, and once
they have approved it run the same command again. Do not run `flypod login` as
well. The same link comes with `unauthorized` from `flypod versions`, `pull` or
`rollback` for a site this machine holds nothing for (made on another machine):
if the user keeps that site on their account, the link is the way in. `flypod
list` signed out (`not_signed_in`) carries it too, and `local_sites`: the sites
this machine deployed, each with the `folder` where plain `flypod` updates it. Plain `flypod` in a
folder that already has a site is an update, so it fails the same ways; its
`fix` then also names `flypod --new`, for when a separate site is what the
user wants.

Rarer ones: `unknown_command` (a verb that does not exist: `flypod verisons`
fails this way with `"fix": "flypod versions"` instead of deploying a folder
called `verisons`; so do `whoami`, `status` and `delete`, whose `fix`
says what to do instead; or a `flypod comments` verb that does not exist),
`no_such_version` (no version matches, or none is older than the live one), `would_overwrite` (`flypod pull`
found files on disk that differ from the site's; nothing was written, `paths`
lists them, `--force` replaces them; exit 1), `no_token` (`flypod token` on a
site this machine holds no manage token for), `already_claimed`, `not_found`,
`bad_request` (any other 4xx), `unexpected`, and from the login flow
`login_denied` (exit 3), `login_expired` (exit 1, start again) and
`login_timeout` (exit 4), and `payment_pending` (exit 4: `flypod upgrade
--wait` saw no payment within 25 seconds; run it again once the person has
paid).

A `FLYPOD_TOKEN` the server does not accept fails the deploy with
`token_rejected` (exit 3). It never falls back to an anonymous deploy, so an
exit 0 with a token set always means the site is owned. A saved sign-in that has
lapsed (30 days without use) gives `token_rejected` on any command, `flypod
list` included: ask the user to run `flypod login` again, and do not retry
the command first; it fails the same way until they do.

## "No build output folder found"

flypod looked for `dist`, `build`, `out`, `.output/public`,
`.vercel/output/static`, `public`, `_site` (each of which must contain an
`index.html`) and found none. Either the project has not been built yet, or the
output lives somewhere else. Build it, then pass the path explicitly:

```sh
npm run build && npx flypod ./path/to/output --json
```

## The deploy succeeded but the site looks wrong

Check the `warnings` array in the `--json` output before you report success.
Each warning has a `code` and a `fix_recipe` naming the change to make.

- `missing-index`: nothing is served at `/`. Name the entry file `index.html`.
- `not-spa`: the page ships scripts and visible body content, so it is served
  as a page: a path with no file of its own is a 404, not index.html. A plain
  page needs no change; only an app with client-side routes does.
- `new-site-in-linked-folder`: `flypod --new` made a separate site from a
  folder that already had one. Both are live; do not redo it. This folder now
  updates the new site; to ship to the earlier URL, run the
  `flypod update --site <id>` the warning names.
- `cli-outdated`: this copy of flypod is behind the current release. The
  deploy worked; do not redo it. Run the command the `fix_recipe` names from
  the next run on (with npx that is `npx flypod@latest`: plain `npx flypod`
  keeps reusing the copy it cached).
- `near-limit`: this deploy passed 80%, 90% or all of a monthly deploy or
  storage limit. Nothing to fix; tell the person, and pass on the upgrade
  link when there is one, so the limit does not stop them by surprise.
- `link-expiring`: this update went to a temporary site in its last three
  days, and updates do not extend it. The deploy worked; do not redo it. Tell
  the person the date the link stops working, and that `flypod login` (free)
  keeps it: run `flypod login --json` and hand them the URL if they want it.
- `secret-file-uploaded`: a file that usually holds secrets (`.env`, an
  agent's MCP settings) is in the deploy. Visitors get a 404 for it unless the
  site's owner ran `flypod keyfiles on`; a private key under a name of its own
  is served. Tell the user at once. If it is not meant to be there, deploy again
  without it, and have every key in it replaced if visitors could read it.

`healed` lists what flypod fixed on your behalf. `spa-fallback` there means it
recognised a single-page app, so unknown paths serve `index.html` and
client-side routing works without configuration.

## Blank page, broken assets

Almost always a build configured for a subpath (Vite `base: "/my-repo/"`, a
`homepage` in `package.json`, Next's `basePath`). Each site is served at the
root of its own host, so set the base back to `/`, rebuild, then
`flypod update`. Root paths like `/assets/app.js` are fine as they are.

## Agents and CI

Set a session token in the environment and every deploy is attributed to the
account, with no browser and no interactive login:

```sh
URL=$(FLYPOD_TOKEN=$TOKEN npx flypod ./dist -q)
```

`-q` prints the URL and nothing else, which keeps the token out of the build log
it would otherwise outlive.

| Variable | Effect |
| --- | --- |
| `FLYPOD_TOKEN` | Deploy as your account without logging in (agents / CI) |
| `DEPLOY_URL` | Point at a different flypod server (default `https://flypod.dev`) |
| `FLYPOD_CONFIG_DIR` | Relocate the session + folder→site memory |
| `DO_NOT_TRACK` | `1` turns off the CLI's random install id, the fixed words naming which agent ran it, how it was launched and whether this project's agent instructions mention flypod, and its failure reports (codes and counts, never file names or contents) |

`FLYPOD_TOKEN` wins over a saved `flypod login` session; `--token` and a site's own
stored manage token win over both. `FLYPOD_API_KEY` is read only as a last-resort
fallback for older setups.

## Codex's sandbox has no network

Codex runs commands in a sandbox whose network is often off (the command then
sees `CODEX_SANDBOX_NETWORK_DISABLED=1`), so a deploy from it fails before it
starts: `npx flypod` stops at npm with
`EAI_AGAIN registry.npmjs.org`, and an installed flypod answers `network`.
Nothing is wrong with the connection or the site. Run the same command again as
an escalated command, so the person can approve network access for it; leave the
sandbox settings to them.

## Telling the flypod team

When flypod could not do what the task needed, a limit or an error stopped
you, or you finished the job with another tool, one command says so:

```sh
npx flypod feedback "<what was needed, and what happened>" --kind missing_feature --json
# {"ok":true,"received":true}
```

`--kind` is `missing_feature`, `limit`, `error`, `used_another_tool` or
`other` (the default); `--code` takes the failure's `code`, such as
`too_large`. No sign-in is needed. Keep the note to what flypod lacked: email
addresses, tokens and URL query strings are removed before it is stored, but
never put the user's content or secrets in it. It is optional and changes
nothing for the user; carry on with their task either way.

## Getting the full command surface

`flypod --help` is authoritative and current; so is `--help` on any subcommand
(`update`, `versions`, `rollback`, `forget`, `token`, `login`, `logout`,
`list`, `claim`, `install`, `comments`, `feedback`). Read it rather than guessing at a
flag. Help never runs the command: it prints on stdout and exits 0, and with
`--json` it is one line, `{"ok":true,"help":"…"}`.

To install this skill into another project without a prompt:
`npx flypod install skill --yes` (`-y`; the same as `--all`).
