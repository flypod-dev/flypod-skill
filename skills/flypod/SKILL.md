---
name: flypod
description: 'Deploy a folder of static files or Markdown to a live share link anyone with it can open: no account, no config. Use it when the user asks to deploy, publish, or share something built; when a build has just finished and someone else needs to look at it; when a report, research write-up, or set of Markdown notes should become a browsable site instead of a file; or when a screenshot or a local dev server will not do because the recipient must open it themselves. Static output only: flypod serves files, and does not run a server or build them.'
---

# Deploy with flypod

flypod turns a folder into a live share link with one command. You bring the
files; flypod serves them. Anyone with the link can open it; without an account
the link is unlisted (search engines are told not to index it) and expires after
14 days.

## Deploy

1. Build first, if the project has a build: flypod serves files, it does not
   make them. You want a folder whose contents *are* the finished site.
2. Deploy it. **The first time**, `flypod` makes the site:

   ```sh
   npx flypod ./dist --json
   ```

   **Every later deploy** from the same folder updates that site: plain
   `flypod` again (or `flypod update`, the explicit spelling) ships a new
   version to the URL the user already has, and the receipt says
   `"action": "updated"` (`"unchanged"` when nothing differed; see
   "Shipping a change"). `flypod --new` makes a
   separate site; run it only when the user asks for one.

3. Read `url` from the JSON and give it to the user.

**Done when** the user has the URL, and `warnings` is empty or you have told
them what is in it.

Omit the path and flypod auto-detects a build folder, trying `dist`, `build`,
`out`, `.output/public`, `.vercel/output/static`, `public`, `_site`. Each of
them must hold an `index.html` (or one app folder that does, as Angular's
`dist/<app>/browser`). A folder with an `index.html` and no `package.json` deploys
as it is. Pass the path whenever you know it. `flypod update` with no path
deploys the folder the site was last deployed from.

A single file deploys too: `flypod report.html`. For several, deploy the folder.

No `flypod` binary? `npx flypod ...` downloads and runs it on the fly, and that
is the normal path rather than a fallback. To install once: `npm install -g flypod`.

## The result

```json
{
  "ok": true,
  "action": "created",
  "url": "https://a3f1c2d4e5b60789.flypod.page",
  "site_id": "a3f1c2d4e5b60789",
  "version_id": "…",
  "expires_at": 1782929906088,
  "healed": ["spa-fallback"],
  "warnings": [],
  "link_saved": true,
  "next": { "update": "flypod update", "versions": "flypod versions", "rollback": "flypod rollback", "keep": "flypod login --json" }
}
```

- `action`: `"created"` on a folder's first deploy, `"updated"` when the
  folder already had a site and this run added a version to it, `"unchanged"`
  when nothing in the folder differed from the live version (no version made).
  With `"replayed": true`, this run published nothing: the same update was
  sent in the last 10 minutes, and `action` describes that earlier send.
- `url`: the live site. Give it to the user. Read it from the JSON rather than
  assembling it: every site is served at `https://<site_id>.flypod.page`, on a
  different domain from the API and docs (`flypod.dev`).
- `warnings`: problems that survived the deploy, each with a `code` and a
  `fix_recipe` naming the change to make. A deploy exits 0 and still serves a
  broken site; this array is how you find out before the user does.
- `healed`: problems flypod fixed for you, e.g. `spa-fallback`.
- `site_id`: names the site for `--site <id>` from any other folder.
- `expires_at`: epoch **milliseconds** while the site is temporary, `null` once
  it belongs to an account.
- `next`: the literal commands for what comes after. `next.update` is how a
  change is shipped to this same URL. `next.keep`, while the site is
  temporary, is how it is kept (see below).
- `link_saved`: whether `flypod update` works from this folder with no flags.
  When it is `false` (a read-only config dir, typical of CI), the `next`
  commands carry `--site <id>` and the receipt also has a `manage_token`:
  that is the only copy, so pass it as `--token` on later commands and keep it
  out of chat, commits, logs, and PR descriptions.
- `skipped`: present only when flypod left something out: `.env`,
  `.env.*`, private keys and credential files, `.git`, `node_modules`, OS
  litter, links that lead outside the folder, and anything matched by a
  `.flypodignore` in the folder. Each entry has a `path` and a `reason`.
  If the site needs a file listed here, tell the user.
- an `outside-links-left-out` entry in `warnings`: the home page or most of
  the files are links that lead outside the folder, so the site is incomplete.
  Check where they lead with the user before following the fix. When an update
  would take files off the live site this way it stops with `invalid_upload`
  and lists them in `paths`.
- a `secret-file-uploaded` entry in `warnings`: the site now has a file
  that usually holds secrets. The CLI uploads one only when a `!` line in
  `.flypodignore` puts it back. Tell the user at once.

The receipt carries no credentials otherwise; the CLI has saved what it needs,
keyed by the folder you deployed from. `--json --verbose` adds tokens, file
and byte counts, and timing, for the rare job that needs them.

`-q` prints the URL alone, for a shell variable: `URL=$(npx flypod ./dist -q)`.

## Temporary, then yours

A deploy with no account is **temporary** and expires in **14 days**, right for
previews, demos, and throwaways. `flypod login` makes every temporary site this
machine deployed **yours**, listed by `flypod list`. On the free plan, a site
is kept for 6 months after its last deploy; deploying again starts the 6 months
over. Pro and Studio keep sites for as long as the plan is active. In
`flypod list` each site carries `kept_until`: epoch ms when it will be
removed, or `null` on Pro and Studio. To keep a free site past that date,
update it or move to Pro.

## Was it opened?

When the user asks whether anyone looked at a site, the answer is in
`views_7d` (page views over the last 7 UTC days: browsers opening one of
its pages or files) and `view_days_7d` (how many of those days had one): on
`flypod update --json` (the count before that update), `flypod versions
--json` and each site of `flypod list --json`. `views_since` (epoch ms)
is there when the count covers less than 7 days (a new site; counting began
on 1 Jan 2027). Visitors are not identified, so there is no "who".

- **0** means no page views were counted. Say "no page views counted in the
  last 7 days", never "nobody opened it": people on some VPNs, cloud desktops
  and company networks, and Safari before 16.4, are not counted.
- **`views_unavailable: true`** (no numbers) means the count could not be
  read just now. Say so; do not say it was not opened.
- **Not counted:** link previews, bots, opens from or through cloud servers
  (mail scanners, hosted browsers; some VPNs, cloud desktops and company
  networks), and everything opened in a browser where the owner has opened
  the site from their account page (that marks the browser for 400 days).
  **Counted:** every other open, the owner's own from any other browser
  included, and yours: a browser you drive (Playwright, Claude in Chrome, a
  preview pane) is a page view. To check a page, fetch it with `curl` or `fetch`, which is
  not counted, and never tell the user a client opened it because the number
  went up after you looked.

A temporary site in its last 3 days that had page views on at least 2 of them
also carries `still_opened`, a sentence such as "Still being opened: page
views on 3 of the last 3 days (UTC). It stops working on 7 Jan 2027." Tell the
user, beside how to keep it (`flypod login`, free).

When the user wants to hear the moment someone opens the link, `flypod
notify on` (flypod Pro) emails the owner the first time the site is opened
after each deploy or rollback, at most 3 a day; `flypod notify off` stops
it. The email says when, never who. Tell the user where it goes (`email_to`)
and the `say` sentence. After turning it on, do not open the site in a
browser to check it: that is an open, and the email goes on you. Check with
`curl`. Later, `flypod notify --json` gives `open_notice_say` and
`first_open` (`email`: `sent`, or why not, such as `daily_cap` or
`email_limit`; `at` in epoch ms); `open_notice_paused` means the plan
ended and nothing is sent. With the notice off there is no `first_open`.
`first_open.maybe_owner: true` means it came within 2 minutes of the deploy:
it may have been the user or a link checker, so never report it as the
client's open. `email_held` (`daily_cap` or `email_limit`) means a first
open now is recorded but not emailed: do not promise an email.
`previous_open` is an earlier deploy's first open that was never emailed:
tell the user it was opened (the sentence is in `open_notice_say`). The
update and rollback answers carry the same fields. Use it when
asked, not as a suggestion after a deploy. Without Pro it fails with
`pro_required`: say the view counts above are on every plan, then give the
`upgrade_url`.

Because login claims them all at once and not just the last one, the honest
advice is "deploy now, log in whenever you want to keep these." Raise it when
the user will still want the site next week, and let it go otherwise. `flypod
login` is how a site is kept; the tokens above are never the answer.

For agents and CI, set a session token and every deploy is attributed to the
account from the start, with no browser:

```sh
FLYPOD_TOKEN=<session-token> npx flypod ./dist --json
```

When the user wants to keep the site and you have no browser, run the
receipt's `next.keep`, which is `flypod login` with `--json` (without it, in
a terminal, login waits for a browser):

```sh
flypod login --json
# {"ok":false,"code":"interactive_login_required","error":"…","fix":"…","verification_uri":"https://…","verification_uri_complete":"https://…","user_code":"ABCD-1234","device_code":"…","expires_in":600,"interval":5}
```

It exits at once (code 2). Give the user `verification_uri_complete` and the
`user_code` and ask them to confirm. That is all; there is nothing to poll.
Once they have confirmed, your next flypod command of any kind (a deploy,
`flypod list`) finishes signing in by itself, keeps every temporary site this
machine deployed, and runs signed in.

To finish at once instead (the user has just said they confirmed), pass the
`device_code` (not the `user_code`) from that output:

```sh
flypod login --device-code <device_code> --json
# {"ok":true,"logged_in":true,"attached":[…],"skipped":[]}   or
# {"ok":false,"code":"authorization_pending",…}             exit 4
```

It waits up to 25 seconds for the confirmation. `authorization_pending` means
the user has not confirmed yet: carry on with the work, and the next command
finishes it once they do. `login_expired` means the code is spent (expired,
or already used): if an earlier run printed `"ok":true` you are signed in,
otherwise start again with `flypod login --json`.

A successful login also attaches every temporary site this machine deployed;
`attached` lists them.

## Shipping a change

In a folder that already has a site, plain `flypod` adds a version to it and
the URL holds. `flypod update` does the same and says so outright (it also
takes `--site <id>` from any other folder):

```sh
flypod update ./dist
```

`flypod --new` **forks** the site: a separate site on a new URL, while the link
you already gave the user stays on the earlier one. Run it only when the user
asks for a second site; the receipt then carries `replaced_link` and a
`new-site-in-linked-folder` warning.

### Let a reviewer compare versions

```sh
flypod update --timeline              # with the next deploy
flypod versions --timeline --json     # now, without deploying
flypod versions --no-timeline         # off again
```

`--timeline` (also on `flypod`) puts a History chip on the site's pages that lists
its versions and opens any of them, plus a page that compares two side by
side (`<site url>/_flypod/history`), without changing what is live. Offer it when the user is
choosing between iterations. It is off by default because it makes replaced
versions public: do not turn it on for a site where an earlier version held
something that was removed on purpose. With it on, `--json` carries a
`history_url` to give the user (two versions side by side), and
`flypod versions --json` a `url` for each version. A version that is not live is
deleted seven days after another one replaced it, so the timeline shows about a week.

### Key files answer 404

A site never serves `.env`, `.mcp.json`, `.htpasswd`, Terraform state and the
other names a deploy leaves out, even when an upload carried one. The owner can
switch that: `flypod keyfiles` shows the setting, `flypod keyfiles on` serves
them, `flypod keyfiles off` stops. Run `on` only when the user says the file is
meant to be public: anyone with the link can then read it.

## Where sites live

Every deployed site, temporary or claimed, is served at
`https://<site_id>.flypod.page`. The `flypod.dev` domain is the API, the docs,
the marketing site, and account pages, and it never serves uploaded content.
Splitting them is deliberate: deploys take no account, so anything anyone
uploads can only affect the reputation of a domain flypod does not depend on.
Claiming a site does not move it: the URL you were given is the URL you keep.

A site id is 16 hex characters and flypod picks it; there are no chosen
subdomain names. A site can also answer on the person's own domain with flypod
Pro (`flypod domain <name>`, in `reference/updates-and-versions.md`). Site URLs handed out before
2026-09-14 used `<site_id>.flypod.dev`; those old addresses stopped answering
on 2026-12-13, and the same site id still answers on `flypod.page`.

## What flypod serves

Static files: HTML, CSS, browser JavaScript, assets, Markdown. An app that needs
a server at request time (API routes, server-side rendering, a database call)
belongs somewhere else, and saying so beats shipping a build that breaks on
arrival. Most frameworks have a static export that deploys fine. When the job
goes elsewhere, or flypod got in the way, you can tell the flypod team in one
line: `npx flypod feedback "<what was needed>" --kind used_another_tool --json`.

Each site is served at the root of its own host, so a build's root paths
(`/assets/index.js`, Vite's and most frameworks' default) work as they are:
deploy the build folder unchanged, with no rewriting to relative paths and no
`--base` flag.

Paths resolve the way a static export expects: `/about` serves
`about.html`, `/blog/` serves `blog/index.html`, `/blog` redirects there,
and a `404.html` in the folder is used for missing pages. Nothing to configure.

Every site also answers `/llms.txt` with a list of its pages, generated from
the deploy unless the folder ships its own. Another agent handed the URL can
start there; you do not need to write the file.

## Deeper reference

Open these when the task calls for them.

| File | Read it when |
| --- | --- |
| `reference/updates-and-versions.md` | shipping a change without forking the site, listing and rolling back versions, or getting a site's files back onto disk |
| `reference/publishing-markdown.md` | publishing Markdown: a report, research notes, a changelog, docs |
| `reference/comments.md` | collecting feedback on a preview, or reading reviewer comments back |
| `reference/troubleshooting.md` | a deploy failed or the site looks wrong, or you need exit codes, CI setup, env vars |
