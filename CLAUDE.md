# dev.localimageco.com — Project Handoff for Claude Code

Handoff written on Dec 14, 2026 when moving this project from Cursor to Claude Code. It covers both custom codebases on the site, where they live, how they deploy, how they were built, and what is still open.

The same file is committed in both repos (theme and plugin), so whichever one you open has the full picture.

---

## 1. What this is

`https://dev.localimageco.com` is an internal Local Image WordPress site, hosted on WPMU DEV. It is private: logged-out visitors see nothing except the sign-in screen. Two custom codebases run on it:

| Codebase | Purpose | Local path (inside `wp-content`) |
|---|---|---|
| **LI Dev Theme** (`li-dev-theme`) | Client sign-off system for website builds: projects, phases, magic-link client sign-in, signatures, PDF receipts, email through Microsoft 365. | `themes/li-dev-theme` |
| **LI Client Directory** (`li-client-directory`) | Private, searchable directory of Local Image clients: hosted sites, businesses, domains, people, services, origins. Front-end app at `/client-directory/`. | `plugins/li-client-directory` |

Everything else in `wp-content` (Forminator, Defender, Hummingbird, Smush Pro, SmartCrawl/`wpmu-dev-seo`, WPMU DEV Dashboard, `twentytwentyfive`) is third-party. Don't edit it.

---

## 2. Where everything lives

### Local
- Workspace root (this is `wp-content`, not a git repo): `C:\Projects\Websites\dev.localimageco.com`
- Theme repo: `C:\Projects\Websites\dev.localimageco.com\themes\li-dev-theme`
- Plugin repo: `C:\Projects\Websites\dev.localimageco.com\plugins\li-client-directory`
- Dev machine: Windows, PowerShell. PHP 8.2 CLI for linting: `C:\Users\scott\AppData\Local\Microsoft\WinGet\Packages\PHP.PHP.8.2_Microsoft.Winget.Source_8wekyb3d8bbwe\php.exe`

### Server
- Site: `https://dev.localimageco.com`
- Remote `wp-content`: `/home/localimage-dev-site/li-dev/public_html/wp-content`
- SFTP connection details (host, port, username, password) are in `.vscode/sftp.json` at the workspace root. **That file holds a plaintext password. Never commit it or copy its contents into docs.**

### GitHub
| Repo | URL | Visibility | Local branch → remote |
|---|---|---|---|
| Theme | https://github.com/scotthill04210/website-developers-projects-theme | **Public** | `master` tracks `origin/main` |
| Plugin | **No GitHub repo yet.** Local git only. | — | `master`, no remote |

The plugin tracks seed and review CSVs (`data/seed/*.csv`, `data/review/*.csv`) containing about 600 people with names, emails, phones, and addresses. **If the plugin ever gets a GitHub repo, it must be private**, or remove `data/` from history first.

GitHub CLI (`gh`) is installed and signed in as `scotthill04210` (active) and `LocalImageBuilder`.

---

## 3. Deploying

### SFTP (how both codebases have been deployed so far)
Edits are uploaded straight to the server after each change. The user asked for this ("upload after each change"). Use Posh-SSH in PowerShell:

```powershell
Import-Module Posh-SSH
$cfg  = Get-Content "C:\Projects\Websites\dev.localimageco.com\.vscode\sftp.json" -Raw | ConvertFrom-Json
$cred = New-Object System.Management.Automation.PSCredential($cfg.username, (ConvertTo-SecureString $cfg.password -AsPlainText -Force))
$sftp = New-SFTPSession -ComputerName $cfg.host -Port $cfg.port -Credential $cred -AcceptKey
$base = ($cfg.remotePath.TrimEnd('/')) + "/plugins/li-client-directory"
Set-SFTPItem -SessionId $sftp.SessionId -Path "C:\Projects\Websites\dev.localimageco.com\plugins\li-client-directory\assets\js\directory.js" -Destination ($base + "/assets/js") -Force
Remove-SFTPSession -SessionId $sftp.SessionId | Out-Null
```

**Gotcha:** `-Destination` must be the remote *directory*, not the full remote file path.

Assets are cache-busted by `filemtime`, but tell the user to hard-refresh after a deploy.

### Theme updates from GitHub
The theme includes its own updater (`inc/class-lidev-github-updater.php`). When the latest commit SHA on `main` differs from the installed one, WordPress offers a theme update (it checks about every 30 minutes; Dashboard → Updates → Check again forces it). An admin has to click Update; it does not auto-install.

**Danger:** the server copy of the theme can be ahead of GitHub, because edits get SFTP'd before they're committed. If someone clicks Update while GitHub `main` is behind the server, those SFTP-only edits get overwritten. Commit and push theme changes before anyone updates from GitHub.

### Git habits
- **Do not commit unless the user asks.** Deploying is SFTP; committing is a separate, explicit request.
- Commit message style so far: `feat: ...` (conventional commits).

---

## 4. LI Dev Theme (sign-off system)

Version **1.2.0** in `style.css`. Composer vendor folder is committed (`dompdf` for PDF receipts).

### What it does
- Team members create **projects** for clients, with **phases** (wireframe, design, pre-launch review). They send each phase to the client for approval.
- Clients sign in with an emailed **magic link** (no password), review the phase, and **sign** (typed or drawn signature). Each signoff row stores a self-contained snapshot: project, domain, phase, link, team message, exact approval statement, signer name, email, and IP.
- Signed approvals produce **PDF receipts** (dompdf, "Approval Signature" label, team message as fine print).
- **Activity log**, **archive** (with confirmation), and per-project progress percentages.
- **Sign-off settings** (tabbed; each tab saves on its own) hold default email templates per phase, with placeholders like `{client_name}` and a light WYSIWYG editor. On send, the team can add an optional extra message (plain textarea) and see an email preview in a popup.
- Logged-out visitors are redirected to `/` for all public content (posts, pages, archives, search, feeds, REST user and post endpoints). Only administrators use wp-admin.
- Sign-in screen: Client login on the left (magic link), Development Team login on the right (password plus lost-password flow). All auth emails are branded.
- Defender plus Cloudflare Turnstile protect the login and were made compatible.

### Roles and capabilities
- `lidev_team` ("Local Image Team"): `lidev_manage_projects`, `lidev_view_all_projects`, `lidev_send_phases`, `lidev_view_activity`, `lidev_create_clients`
- `lidev_client` ("Client"): `read`, `lidev_view_own_projects`. Clients only see their own projects and activity.
- Administrators get all staff caps plus `lidev_manage_settings`.
- The Client Directory plugin adds `lidir_manage` to `lidev_team` and administrators.

### Routes (rewrite rules)
`/project/new`, `/project/{id}`, `/project/{id}/edit`, `/project/{id}/phase/{phase_id}`, `/signoff-settings`, `/documentation`, `/activity`, `/archived`, `/access`

### Email (Microsoft Graph)
All sign-off mail goes through Microsoft Graph, sent as the shared mailbox (`development@…`), via `inc/signoffs/class-lidev-graph-mailer.php`. The values live in `wp-config.php` on the server (not in the repo): `LIDEV_GRAPH_TENANT_ID`, `LIDEV_GRAPH_CLIENT_ID`, `LIDEV_GRAPH_CLIENT_SECRET`, `LIDEV_GRAPH_SENDER`, `LIDEV_GRAPH_SAVE_TO_SENT`.

### WP-CLI
- `wp lidev mail-test`
- `wp lidev send-test-phase-email <email> <phase_id>`
- Reminders run on the `lidev_send_reminders` cron hook, or `wp eval 'lidev_run_reminders();'`

### Main files
- `functions.php`: bootstrap, nav (Dashboard, Client Database, Documentation links with icons)
- `inc/signoffs/*`: install/schema (tables: phases, signoffs, activity, magic links), roles, routing, auth, magic link, mail, PDF, settings, repositories, CLI, privacy
- `template-parts/signoffs/*`: screens

---

## 5. LI Client Directory (plugin)

Version **1.0.0**, PHP 8.2+, `declare(strict_types=1)`. Front-end app on the page `/client-directory/` (shortcode `[li_client_directory]`, created on activation, `noindex`). Access requires `lidir_manage`; others get a 403. The theme's nav shows a **Client Database** link to users with that cap.

### Data model (custom tables, prefix via `lidir_table()`)
`businesses`, `sites` (hosted sites), `domains`, `people`, `business_person`, `site_person`, `domain_person`, `services`, `business_service`, `audit`. Deletes are **soft** (`archived_at`); the Archive tab restores rows or purges them permanently.

### Business rules the user has settled on
- **Hosted sites are the source of truth for active clients.** They come from `hosted_sites.csv`. Every Active hosted site with a business attached marks that business as a current client.
- **Origin, services, and current-client status belong to the business.** The Hosted Clients tab displays them from the linked business, so origin only shows once a business is attached.
- **Current client** on businesses: **All** (default), **Yes**, **No** (`current_client=0 AND needs_review=0`), **Needs review** (`needs_review=1`). Saving the checkbox clears `needs_review`.
- **Origin** filter: **All** is a real option (`value=all`) and the default; the server ignores `origin=all`. Origins are editable under Settings.
- **White label partners** in dropdowns come **only** from the Settings → White label partners list.
- A hosted site that is Active, not a tempurl, has a primary domain, and **has a business attached** must also have a row in **Domains** (`mapping = hosted_site`). This is enforced on import, when a site is mapped to a business, and when the Hosted Clients tab loads (a full sync at most every 15 minutes, plus the visible rows). See `lidir_ensure_hosted_site_domain_record()` in `includes/api.php`.
- People with no name show **"No name"** or a name inferred from the email, so they stay editable.

### Tabs (front end)
| Tab (`?tab=`) | Label | Notes |
|---|---|---|
| `sites` | **Hosted Clients** | Default tab, Active by default. Site column falls back to `primary_domain` and has an external HTTPS link icon. The Domain column deep-links to the Domains tab (`?tab=domains&domains_domain=…`). "Add business" appears inline when a row has no business. |
| `businesses` | Businesses | Slide-out drawer to add and edit (AJAX save, then the drawer closes; changes reflect on every tab). Services shown as removable chips. "Is White Label" checkbox reveals "White label client of". Merge businesses. |
| `domains` | Domains | **New domain** button and a drawer to add and edit. "Primary site" column. |
| `people` | People | **New person** button and a drawer: name, email, business dropdown or create a new business. |
| `needs` | Needs mapping | Queues for unmapped sites, with high/medium confidence suggestions, accept, and "Not this match". |
| `archive` | Archive | Restore, or purge selected rows permanently. |
| `settings` | Settings | Sections with their own nav: Services, White label partners, Origins. |

Toolbar buttons: **New business** (hidden on People and Domains), **New person** (People only, `data-new-person`), **New domain** (Domains only, `data-new-domain`). Don't use `data-add-person` for the drawer; that attribute already belongs to the "link person" button.

Per-page options: 20 / 50 / 100 / all.

### URL state (front end, `assets/js/directory.js`)
- Global params: `tab`, `page`, `per_page`, `orderby`, `order` (`queue` is only used on Needs and Archive).
- Filters are prefixed per tab: `sites_*`, `businesses_*`, `domains_*`, `people_*` (`tabFilterKey(tab, field)`).
- `remember()` **clears every tab-prefixed param first**, then writes only the fields the active tab actually uses (`queryParamsByTab`, `tabPersistFields`). This fixed URLs that kept growing as you switched tabs.
- **Switching tabs resets that tab's filters to defaults.** Only explicit links (for example a domain in Hosted Clients) carry a filter across.

### REST API (`lidir/v1`, nonce `wp_rest`)
Businesses (list, get, create, update, merge), sites (list, map, accept, reject-suggestion, create business from a site, bulk), domains (list, get, create, update), people (list, get, create, update), services (CRUD), white-label-partners, origins (CRUD), `suggest` (typeahead: business, hosted_site, person…), `needs`, `archive`, `archive/purge`, `restore`, `export`. Route table at the top of `includes/rest.php`.

### WP-CLI and scripts
- `wp lidir import [--dry-run]`: imports the seed CSVs (idempotent)
- `wp lidir link_sites [--dry-run|--apply|--revert]`: links Active hosted sites to businesses (certain matches only, with a change log and revert)
- One-off scripts, run with `wp eval-file wp-content/plugins/li-client-directory/scripts/<name>.php`:
  - `sync-hosted-site-domains.php`: backfill Domains rows from mapped hosted sites
  - `link-people-businesses.php`: relate people to businesses by name or email domain
  - `link-site-businesses.php`, `map-current-client-businesses.php`, `import-current-clients.php`, `apply-launch-queue.php`, `fix-launch-warp-weft-labels.php`, `merge-*.php`: historical data-cleanup passes

### Main files
- `li-client-directory.php`: bootstrap, page, guard, assets, shortcode, wp-admin import screen
- `includes/schema.php`, `roles.php`, `audit.php`, `origins.php`
- `includes/api.php`: domain logic (create, update, map, link, sync, archive, people/business inference)
- `includes/rest.php`: REST routes and list queries (`lidir_query_sites`, `lidir_query_domains`, …)
- `includes/import.php`: CSV import
- `includes/site-business-link.php`: hosted site ↔ business matching
- `templates/directory.php`: toolbar, filters, panels
- `assets/js/directory.js`: the whole front-end app (tabs, filters, tables, drawers, typeahead, URL state)
- `assets/css/directory.css`

---

## 6. Timeline

### Nov 5, 2026: theme and sign-off stages 01–07
- Created `li-dev-theme` with the colors, fonts, icons, and logo from the Local Image Timetracker theme. Fixed a "Stylesheet is missing" install issue.
- Ran the staged build prompts (`00-context.md` and stages 01–07, since removed from the repo): roles and schema; team dashboard and send forms; locking down logged-out access; self-contained signoff snapshots; PDF receipts; reminders; and more.
- Dashboard in the nav with an icon, timestamps in the activity log, Defender/Turnstile compatibility on login.
- Released **1.2.0** ("team sign-off dashboard").

### Nov 6, 2026: polish, GitHub, Microsoft 365 mail
- Debugged phase emails (added the CLI mail test). Default phase email templates in settings with placeholders; optional add-on message plus an email preview popup.
- Client IP on approval records; settings split into tabs; Documentation in the nav (logged-in only); light WYSIWYG for templates.
- Activity and logout icons; project archive with confirmation; progress percentage; "Ready to Launch" renamed "Pre-launch review"; PDF label and fine-print tweaks.
- Sign-in layout swap (Client left, Development Team right), lost password, branded auth emails.
- Cleaned the theme (removed `docs/`), pushed to GitHub, added the GitHub updater.
- **Stage 08:** all mail sent through the Microsoft Graph shared mailbox. Deleted the test projects. Fixed a critical error in the Team password-reset flow.

### Dec 1, 2026: Client Directory created
- Built the plugin from a provided prompt and file bundle (`CURSOR_PROMPT.md` plus seed CSVs).
- Client Database link in the theme nav (admins and Team only, with an icon).
- Corrected the model: hosted sites are the client list, and unmatched businesses stay in the database. Removed PHP version and hosting plan, went full width, tightened the UI.
- Fixed the typeahead; added soft-delete archive for every row type with restore; merged duplicate businesses; Clear filters.

### Dec 2, 2026: model alignment and UX
- Sites tab first and default (Active). Services as chips. AJAX drawer whose saves reflect on every tab.
- Origin, services, and status come from the linked business. White label as a checkbox, and as a filter.
- Re-imported hosted sites as the active-client source and cross-checked them with businesses. Applied the Sales List: matched businesses got origin Dojo Digital, and missing businesses were added and mapped with confidence levels.
- Medium confidence queue, "Not this match", launch-list mapping, inline "add business" on site rows, per-page options.
- Per-tab filters; Settings tab (services, white label partners) with its own nav; drawer UI cleanup; removed the seed-import notice; primary contact reuses an existing person by email.

### Dec 4, 2026: settings, people, domains, cleanup
- Archive: checkboxes and permanent delete. White label partners only from Settings. Merged more duplicate businesses.
- Business-column linking fix for the Sites queue (`wp lidir link_sites` with dry run, apply, and revert).
- Origins section and tab in Settings (nice names only). The business drawer closes after any AJAX save.
- People ↔ business linking pass. Removed record-source columns and filters.
- **People drawer** (add/edit, "No name", names inferred from email). Tab renamed **Hosted Clients**.
- Current client: Yes / No / Needs review semantics. Removed many unused filters (hosted site, service match, Google flags, domain, mapped).
- **Domain drawer**, "Primary site" column, mapping column removed. Hosted primary domains synced into Domains (initial backfill of ~176 rows).
- Origin "All" as a real default option. Hosted Clients: site fallback to domain, external link icon, domain deep-link to the Domains tab.
- Fixed growing URL query strings across tabs.
- Hosted Clients with a business now always get a Domains row (auto-sync on load).

### Dec 14, 2026
- Wrote this handoff. Committed it to the theme repo (pushed) and to the plugin repo (local commit, together with all pending Dec 4 work).

---

## 7. State at handoff

### Theme repo
- GitHub `main` = local `master` + this `CLAUDE.md`.
- **Three files are modified locally and deployed via SFTP but NOT committed:** `assets/css/nav.css`, `functions.php` (Client Database nav link, Documentation only when logged in), and `inc/signoffs/class-lidev-front-auth.php` (the sign-in fix). Commit and push these before anyone clicks "Update" on the theme in wp-admin, or the update will remove them from the server.

### Plugin repo
- Local git only. Pending work is committed locally as of Dec 14.
- No remote. If you add one, make it **private** (client PII in `data/`).

### Open ideas, not requested yet
- Settings could also manage PHP/hosting metadata (removed from the UI on purpose).
- Decide whether per-tab filter state should survive tab switches (currently reset by design).

---

## 8. How the user likes to work

- Plain-English requests, often by voice ("Under hosted clients, remove service match from the filter"). Questions phrased as "Question, …" want an **answer, not code changes**.
- Deploy to dev after every change, then say what to hard-refresh and check.
- Keep the UI compact and clean: full width, inline drawers, no oversized elements. Each tab gets its own filters, and every filter should default to "All".
- No commits unless asked. Never put secrets in the repo or in docs.
