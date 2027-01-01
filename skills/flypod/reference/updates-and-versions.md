# Updates, versions, and rollback

Every command here acts on a site that already exists, so none of them forks it.
All take `--json`, and under `--json` every failure is `{"ok":false,"code":…}`
on stdout (see `reference/troubleshooting.md` for the codes). If the deploy
receipt said `"link_saved": false`, add `--site <site_id>` to each of these:
the `next` block in that receipt already has the exact commands.

```sh
flypod update                 # ship this folder as a new version
flypod update ./dist          # same, with an explicit path
flypod versions               # every version, newest first, live one marked
flypod rollback <version>     # undo an update: its previous_version_id (or a prefix)
flypod rollback               # the version made just before the live one
```

Every update's JSON has `previous_version_id`, the version it replaced, and
`next.rollback` is the command that undoes it. Use that one. A bare
`flypod rollback` takes the version *made* before the live one, which after
another rollback is not the one that was live. A rollback always restores a whole
version. To bring back one file:
`flypod pull <site_id> ../flypod-earlier --version <version>`, then
`cd ../flypod-earlier && flypod update --only index.html`.

## How flypod knows which site

flypod remembers which folder maps to which site, in its own config directory
under your home, never in the repo, so there is nothing to `.gitignore` and
nothing to commit. From the folder you deployed, these need no id and no flags.

`FLYPOD_CONFIG_DIR` relocates that memory, which is how you isolate CI runs.

## When the folder memory isn't there

Stateless, in a different directory, or holding a `site_id` from an earlier
deploy? Target the site:

```sh
flypod update    --site <site_id> ./dist
flypod versions  --site <site_id>
flypod rollback  --site <site_id> <version_id>
flypod forget    [--site <site_id>]   # drop the folder→site memory
```

`flypod ./dist --site <site_id>` is read as `flypod update --site <site_id> ./dist`
(same checks, same credentials), and its JSON says so in `ran_as`. With
`--new` or `--comments` it is refused instead: those belong to a new site.

Sites you own authorize with your login. A **temporary** site acted on from a
machine that does not remember it authorizes with its manage token:

```sh
flypod update --site <site_id> --token <manage_token> ./dist
```

`flypod token [--site <id>]` prints that token on stdout for a site this machine
remembers: the one case that needs the plaintext. Treat it like a password: it
authorizes updates, rollbacks, and claims, and it cannot be rotated.

## Changing one file without the rest

A plain update replaces the **whole** site with the folder: every file not in
it stops being served. The receipt names what went (`files_removed`,
`removed_paths`), and when more than half of the site goes it warns
`most_files_dropped`. If that was not meant, run the `flypod rollback <version>`
it names.

To change a few files of a site whose folder is not here (another machine, a
chat, a site an agent made elsewhere), do not pull the whole site first. Send
only what changed and keep every other file of the live version (flypod
0.43.0 or later; with an older server it fails `server_too_old` and changes
nothing):

```sh
flypod update --site <site_id> --only index.html --json    # in a folder that has index.html
flypod update --only index.html,css/site.css --json        # several: commas or repeat --only
flypod update --only blog --json                           # mirror a folder: deleted files go too
flypod update --remove old.html --json                     # take a file off; --only not needed
flypod pull --list --json                                  # the paths the live site has
```

The receipt says `"base": "live"`, `base_version_id`, `files_added`,
`files_changed`, `files_removed`, `removed_paths` and `files_kept` (in a
terminal: `1 file changed · 47 kept · same link`). Check `files_kept`:
every file you did not name stays live, which is the point, and also the one
way this goes wrong, so a page meant to go needs `--remove`. `"action":
"unchanged"` means nothing differed and no version was made. Warnings to act
on: `linked_file_missing` (a file you sent links to a file neither sent nor
live; its `paths` name it, add it with `--only`), `linked_file_removed`
(a file of the new version still links to a file this update removed, a page
included, e.g. `--only assets` after a rebuild dropped the old script the
live index.html loads: `pages` and `paths` say which; send the pages too,
edit a page that still links there (after `--remove` of a page, sending
it unchanged changes nothing), or undo with the `flypod rollback <version>`
it names). Links are read from the first 2 MB of
pages, stylesheets and Markdown: `src`/`href` quoted or not,
`srcset` and `imagesrcset`, `url()` in styles, `@import`, Markdown links, images and `[id]: url`;
not markup a script builds, `url()` in page text, or Markdown code. `markdown_pages_dropped` (an index.html sent to a
Markdown site replaced the rendered pages). `home_page_source` is a note: index.html kept its content
and stopped, or started, following the one page it equals. `"remerged": true`: another
version went live while the update was on its way, and the files were laid
over that one (`base_version_id`).

Refusals change nothing. Branch on `code` and, for `invalid_upload`, on
`refusal`: `not_in_live` (a `--remove` path the live site does not have:
`paths`, and `did_you_mean` with the closest ones it has, for a typo: never
remove one of those without checking, a repeated removal gets them too), `sent_and_removed` (the same path in both), `empty` (every file
removed; a site needs one), `merge_too_big`
(send the whole folder instead), `still_home` (`index.html`, when the one page
left has the same content: `/` shows it either way). A `--only` path not in the folder, a glob,
the whole folder (`--only .`, `--remove ./`), or `--only a.html b.html`
(use a comma) fails as `usage`. A comma in a
file's own name is written `\,`, in single quotes: `--only 'x\,y.html'`. `live_changed`
(exit 4): another update kept landing first; run the same command again.
Sending the same update twice is safe: a repeat within 10 minutes publishes
nothing and answers `"replayed": true` (the receipt says `Already live`).
`replayed: true` means nothing was published by this run: every other field,
`action` and the counts included, describes the earlier identical send, and
`first_sent_at` says when it was made (`first_sent_age_ms`: how long ago,
by the server's clock). A repeat of `--password` prints
the password again. Over HTTP it is
`POST /sites/:id/deploys/merge?remove=<path>`.

## Getting a site's files back

The folder a site was deployed from is gone, or the user wants to edit a site
an agent made somewhere else? `flypod pull` downloads the files exactly as
deployed and links the folder, so plain `flypod` in it updates the same site:

```sh
flypod pull <site_id> --json          # into ./<site name>, linked to the site
flypod pull <site_id> ./dir --json    # into ./dir
flypod pull --json                    # in a linked folder: catch up with the live site
flypod pull <site_id> --version <id>  # an earlier version
```

`<site_id>` can also be the site's URL; `flypod list --json` shows the user's
sites. Only sites the user owns (or holds a manage token for) can be pulled.
It never overwrites a file that differs on disk: it fails with
`would_overwrite`, lists them in `paths` and writes nothing. Ask the user
before rerunning with `--force`, which replaces those files with the site's.
Nothing is ever deleted.

## Versions are content-addressed

A version id is a hash of the files, so deploying byte-identical content again
is a no-op: same hash, same version, no new entry in the history. A redundant
`flypod update` is free, and needs no guard.

## How long versions last

The live version stays as long as the site does. Any other version is deleted
seven days after an update or a rollback replaced it, so either can be undone for
a week however old the site is; a site also keeps at most 5 versions. On flypod Pro a site keeps 24, and
for 30 days. `flypod
versions` shows what is still there. Versions share their files, so an update
stores, and on a big site sends, only what changed.

## Free plan limits

flypod.dev is for hobby use. Per person (the signed-in account, or the network
an anonymous deploy comes from): 300 deploys a month (new sites and updates;
any one site at most 300 updates a month), 250 MB of storage (every site and
every kept version, each distinct file once), 10 deploys a minute, and 30 updates an hour to any one
site. There is no limit on how many
sites: notes, Markdown and single pages take a few KB. Each site may serve
5,000 requests a day, then shows a "back at midnight UTC" page. Months and days
are UTC.

Do not redeploy on a timer or use a site as a live data feed: every update
spends the month's deploys. Batch your changes and deploy when they are done.
A spent limit is `quota_exceeded` (exit 1). Do not retry it: tell the human
which limit (`limit`) and when it resets (`resets_at`). For
`limit: "storage"` there is no reset date: suggest smaller images or video,
or deleting sites they no longer need at flypod.dev/account. When the error
carries `upgrade_url`, also show the human that link: a bigger plan raises the
limit (`upgrade_plan` says which), they pay on that page themselves (about 30
seconds), and then you run the same command again. Never try to pay for them.

flypod Pro is $5 a month (or $50 a year): custom domains, password-protected
sites, 2 GB of storage, 1,000 deploys a month, 50 MB and 800 files per deploy,
60 updates per site an hour, and 25,000 requests per site a day.
flypod Studio is $12 a month (or $120 a year): everything in Pro with 25 GB of
storage, 5,000 deploys a month and 120 updates per site an hour, for people
shipping many sites; on Pro the link is a page where the person confirms paying
only the difference. `flypod upgrade --json` (`--studio` for Studio) returns the
payment link (`url`) to show the human whenever they ask for more room;
it charges nothing by itself.

## Private sites and custom domains (Pro)

Password protection and custom domains need flypod Pro. The whole path, in
order (add `--site <site_id>` to every site command when you are not in the
site's folder; `flypod list --json` shows the ids):

1. **Sign in first**, so the site is on the account that pays:
   `flypod login --json`. Without a terminal it exits at once with
   `interactive_login_required`: give the human `verification_uri_complete`
   and `user_code`; your next flypod command finishes the sign-in once they
   confirm. Paying while signed out puts Pro on whatever account they sign in
   to in the browser, not on this machine's sites.
2. **Pay:** `flypod upgrade --json` returns `url`. Show it to the human; they
   pay on that page themselves (about 30 seconds). Never try to pay for them.
3. **Wait for it:** `flypod upgrade --wait --json` (the command in
   `next.wait`) waits up to 25 seconds and returns `{"ok":true,"plan":"pro"}`
   once the payment has landed, or `payment_pending` (exit 4): run it again
   after the human says they have paid. `already_pro: true` from
   `flypod upgrade` also means Pro is on: do not ask them to pay again. Its
   `studio` field is a bigger plan; offer it only when a limit says so.
4. **Domain:** `flypod domain www.example.com --json`. Relay `say` to the
   human as it is (it names their DNS provider, the one record to add, and the
   page to add it on). Check with the command in `poll.command` every
   `check_after_seconds` until `status` is `active`; `url` is then live.
   `pending_certificate` means the DNS is right and HTTPS is on its way. If
   `problem` is set, its `fix` is exactly what to change (`no_zone`: the
   name looks mistyped or unregistered). DNS can take up to an hour: after a
   few minutes, tell the human it is waiting on DNS and stop polling; the same
   command checks it later. Prefer `www.` over a bare domain; a 400 with
   `suggestion` means the provider cannot point the bare one, so run the
   command again with `suggestion` (after asking the human). `moved_from`
   means the domain was taken off another of the account's sites.
5. **Password:** deploy with `--password`, or run `flypod password --json`
   (with no flags it protects the site if it is public). The answer has
   `password`, `share_url` (opens it without typing) and `curl`, all built
   on the live custom domain when the site has one. Give the human the share
   link (or the password), and check with the `curl` line as printed.
   `--new` changes the password, `--set <pw>` picks one, `--off` makes the
   site public.

To see the state without changing anything: `flypod list --json` has the
account's `plan` and each site's `protected` and `domains`, and
`flypod versions --json` has them for one site. A command that needs Pro
without it fails with `pro_required` and `upgrade_url`: go back to step 1 or 2.

## Typical loop

```sh
npm run build && npx flypod ./dist --json   # first deploy, note the url
# … edit, rebuild …
npm run build && npx flypod update --json   # same url, new content
npx flypod versions --json                  # confirm what's live
npx flypod rollback <version>               # undo: previous_version_id of the update
```
