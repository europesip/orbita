# Release history

**English** · [Español](CHANGELOG.es.md)

## Unreleased · New apps, photos, landing page and news (#3–#6, #14, #18)

Four new apps (HR communication, People, My documents, Surveys), photos in People, a landing page with news from
HCL DX WCM and the illustrated manual, contributed by **Justo Jiménez** (EUROPESIP) in pull requests #7, #15, #22 and
#24, integrated on top of 4.0.1 (own site, authenticated users only, Simple-based theme, `dxPersistence`, `WAS_*`
cookies and Artifact Hub are unchanged).

**With the 4.0.x site and theme:**
- The new pages (`portada`, `comunicacion`, `encuestas`, `personas`, `documentos`) come from `pages.items` like the
  others: with `pages.mode: site`, **Home** (`portada`) is the first page of the site, so the site opens on it. Each new
  page gets its own site area in the `orbita` library, and the footer of a new installation links to them (an existing
  footer, changed in the Setting page, is kept).
- The **photo of the signed-in user** is part of the ÓRBITA header component (`orbita-header-top`, updated by the
  chart on every upgrade), next to the assistant button; `theme.userPhoto: false` removes it.
- The news step (`files/noticias.mjs`) runs after `sitio.mjs` in the scriptapps Job and accepts the `WAS_*` session
  cookies of 3.2.0. It needs the DX DAM for the demo news images.
- The header colours of 4.0.x stay as they are (changed in the Setting page): the `theme.headerBackground` value of
  these pull requests was removed in 4.0.0 and is not added back. The new ÓRBITA logo (`company-logo.png`, DX blue) is
  uploaded on new installations only; on an existing one, upload a new version in the DAM collection `orbita`.
- New values: `theme.userPhoto` and `news.*`.

### Landing page and news

- New app **Home** (page `portada`, the first one): company **news** from **HCL DX WCM**, HR notices to acknowledge,
  upcoming events and holidays, celebrations and recognition, the open survey and quick links. With `pages.mode:
  site` it is the first page of the site.
- **WCM set up by the chart** (`news.*`, idempotent): library `orbita-noticias` (everybody reads; `news.editors` get
  Editor), four sections, five authoring templates with presentation templates (news item, short news item, event,
  welcome, team achievement) and six demo news with images in the DAM.
- **Eleven designs** for any news item, chosen in the form with visual thumbnails: classic, full-page image, two
  columns, poster, highlight (the standfirst as a quote), magazine (newspaper headline, drop cap, two-column text),
  cinema (black, vignette, huge gradient headline), giant headline, diagonal (cut image and a tilted colour band), countdown
  (days, hours and minutes to an event, live) and celebration (confetti, centred, round image). Stored in the WCM element `Diseno` (added to existing
  templates on upgrade); each template suggests one (an event, the countdown; a welcome or an achievement, the celebration).
- **Sixteen landing page designs**: classic, magazine, mosaic, carousel, timeline, headlines (with a breaking-news
  ticker), dashboard, wall, night, focus, and three showpieces: **orbit** (the featured story as a glowing planet, the
  others as satellites on two rotating orbits that stop on hover), **neon** (glowing grid, flickering neon headlines,
  glass cards and a rotating gradient border) and **stories** (each story full screen with a fixed background, appearing
  as you scroll, with a dot index and a reading progress bar), **constellation** (stories as twinkling stars joined by
  lines that light up on hover), **3D carousel** (cards on a ring spinning in perspective, with a floor reflection) and
  **bubbles** (stories floating as bubbles of different sizes that grow on hover). Animations honour *reduce motion*. HR chooses the company design; each person can choose another one for themselves
  and go back to the company one. Previewed live behind the chooser. Stored in the new table `AJUSTE` (`V9__ajustes.sql`).
- **Propose a news item**: anybody chooses a WCM template and fills a form generated from it (headline, section,
  standfirst, image, dates, place, link and a rich-text body with a simple editor), previews it and sends it for review.
- **Review (HR)**: publish (the browser creates the WCM content with the reviewer's WCM rights), return with a comment
  or reject; HR can correct the text first. Notifications to HR and to the author. Content Composer stays available for
  editors.
- Why the review is in ÓRBITA: in CF238 the WCM REST API only lets administrators move content through a workflow
  (users with the Reviewer role get 403).
- API: `portada.resumen` and `noticias.*`; images of the news redrawn as JPEG (up to 1600 px, no metadata) and served
  by `GET /orbita-api/v1/noticias/imagenes/{id}`; the rich text is cleaned with an allowlist on the server and in the
  browser. Flyway migrations **`V8__noticias.sql`** and **`V9__ajustes.sql`**. Tested on PostgreSQL 17 with 64 automatic checks and end to end on
  the lab cluster (propose, review, publish).
- **Illustrated manual updated** to 3.2 (`docs/manual/`, English and Spanish): the eleven apps with screenshots, the
  landing page and WCM news, the 43 AI tools, OpenID Connect and the 3.x history. Its source is now in the repository
  (`docs/manual/fuente/`: HTML, CSS and screenshots; `node docs/manual/fuente/generar.mjs` prints both PDFs with
  headless Chrome, taking the app icons from `web/src/marca.jsx`).

### Photos in People

- **Photo of each person** in **People**: each person adds, changes or removes their own from their profile (the camera
  button on the photo), and HR can do it for anyone. It is optional: without a photo the initials are shown, as before.
- The browser crops the picture to a square before sending it, and the server checks it (JPG or PNG by its content, 6
  MB and 6,000 px per side at most) and draws it again at 256 px in JPEG: about 20 KB, and nothing of the original file
  is kept (no camera or location data, no hidden content).
- The photo appears wherever ÓRBITA knows who the person is: People (directory, profile, org chart, celebrations,
  recognition), the header of the apps, My intranet, Approvals, Time off, Time tracking, HR communication, My documents
  and Surveys.
- **Integration with DX**: the ÓRBITA header shows the **photo of the signed-in user**, linked to
  their profile in People, and puts it in the profile menu of the DX toolbar instead of its generic icon
  (`theme.userPhoto`, on by default; only on the ÓRBITA pages). Each image is served by the new
  `GET /orbita-api/v1/fotos/{usuario}` (with a DX session; `yo` = the signed-in user), versioned so the browser keeps it
  in its cache until it changes.
- Flyway migration **`V7__fotos.sql`** (table `EMPLEADO_FOTO`, apart from `EMPLEADO`) and illustrated demo photos
  (drawn silhouettes, not real people) for seven of the nine demo people. Tested on PostgreSQL 17 with 35 automatic
  checks.

### Surveys

- The pulse of HR communication becomes its own, more professional app, **Surveys** (page `encuestas`). Existing
  surveys and answers are kept (series `PULSO`); the HR communication tab now leads to the new app.
- **Prepare** (HR): **templates** (monthly pulse, annual engagement, wellbeing, remote work and flexibility, onboarding
  or blank), **eight question types** (agreement scale, 1 to 5 scale, eNPS, yes/no, single choice, multiple choice,
  statement matrix and text), required or optional questions, **sections** and ten **dimensions**; **draft**,
  **preview**, opening **now or scheduled**, **duplicate**, **reminder** to those who have not answered (once a day at
  most) and closing. Up to 30 questions.
- **Answer**: step by step by sections, with a progress bar, a draft kept in the browser and a final screen explaining
  what happens with the answers.
- **Report**: participation (total and by department), **favourability index**, eNPS, **dimensions** with strengths and
  areas to improve, **trend** against the previous survey of the same series, **heat map** by department, results of
  each question, comments with search and frequent words, an **AI summary** (if the assistant is configured) and export
  to **CSV** and **print or PDF**. A manager sees only their department.
- **Action plan**: HR and managers publish actions (dimension, department, owner, deadline and status) that everyone who
  received the survey can see, on a board by status and in the report.
- **Anonymity by design** is unchanged: answers without user or time, a minimum number of answers to see any result and
  protection against deduction by subtraction.
- **AI**: new **`encuestas`** area with `pulso_pendientes`, `pulso_resultados` (now with favourability, dimensions and
  trend) and the new `encuestas_plan_accion` (now **43 tools**, about 7,800 tokens; `readOnly: true` publishes 29). The
  `pulso_*` tools leave the `comunicacion` area.
- Flyway migration **`V6__encuestas.sql`** (new columns in the pulse tables and the `ENCUESTA_ACCION` table) and demo
  data: this year's and last year's engagement surveys, three monthly pulses, a draft, a scheduled survey and an action
  plan. Tested on PostgreSQL 17 with 70 automatic checks and in the browser.

### My documents

- A ninth app, **My documents** (page `documentos`, after People), with each person's documentation:
  - **Payslips with their amounts** (gross, income tax, social security, other deductions and net): the latest one,
    compared with the previous one and with the breakdown of the gross pay, and the **year in a chart** with its totals
    and the average income tax rate.
  - **Social security reports**, **tax withholding certificates**, **contracts**, **certificates** and other
    documents, grouped by year and filtered by type, with a **PDF viewer** and download. New ones are marked until opened.
  - **Receipt**: the publisher can ask for it (contracts, by default); the person signs it in the viewer and the
    publisher is notified. A signed document can no longer be withdrawn.
  - **Send to HR**: doctor's notes, qualifications, bank details and personal documents, which HR **reviews or
    returns** with a reason («Received from staff» inbox).
- **Publish** (HR and Accounting): one by one, with the payslip amounts and the net calculated, or **in a batch**: each
  PDF is assigned to its person by the file name (DX user or full name) and the payslip amounts come in a CSV
  (`usuario;bruto;irpf;ss;otras`). The staff list shows each person's latest payslip and what is not opened or signed.
- **Privacy**: each person sees only their own; HR and Accounting, the company documents; what the staff send, only
  HR. **The manager sees nothing of their team.** Only PDF, JPG and PNG are accepted (checked by their content), up to
  6 MB.
- **My intranet** shows the new payslip and the documents to sign.
- **AI**: new **`documentos`** area with **3 query tools** (now **42**, about 7,500 tokens; `readOnly: true` publishes
  28): `mis_documentos`, `mis_nominas` («how much was I paid in October?») and `documentos_por_revisar` (HR). Signing,
  publishing, sending or reviewing documents stays in the app.
- Flyway migration **`V5__documentos.sql`** (`DOCUMENTO` and `NOMINA` tables) and demo data: PDF payslips of the last
  10 months with the extra payment, social security reports, tax certificates, a contract to sign and documents sent to
  HR in the three states. The PDFs are generated by ÓRBITA and say they are demo documents with no validity. Tested on
  PostgreSQL 17 with 60 automatic checks and in the browser (with real files and a batch with a CSV).

### People

- An eighth app, **People** (page `personas`, after HR communication), with three tabs:
  - **Directory**: search by name, job title, department, office, skill or language (accents and case ignored), with
    filters by department and by **availability today**. The ring around the avatar shows whether each person is in
    the office, working remotely, on a break, not available or out (with the date they are back).
  - **Org chart**: the tree of managers (`EMPLEADO.RESPONSABLE`), collapsible, with search; it opens on the branch of
    the person looking.
  - **Recognition**: public thanks between colleagues with a reason (teamwork, customer first, great idea, always
    helpful, goal achieved); the person and their manager are notified, and the sender (or HR) can remove it.
- **Profile** of each person: contact (email, phone, extension, office and location), length of service, reporting
  line, team, peers, profile (about me, skills, languages, birthday if they make it visible) and the recognition
  received. Everyone **edits their own profile**; **HR adds** the record of a DX user who does not have one yet and
  changes the **organisation details** (job title, department, manager, role, office, holiday days), with no loops in
  the org chart and HR unable to change its own role.
- **Privacy**: the directory never shows the reason for a break or the type of an absence (sick leave shows as «out»),
  nor clocking times, PIN or card; pending absences are not published and a birthday only appears if the person makes
  it visible.
- **Celebrations** of the next 30 days (visible birthdays, work anniversaries and new joiners) in the directory, and a
  **People** card in My intranet with the latest recognition received.
- **AI**: new **`personas`** area with **6 tools** (now **39**, about 6,900 tokens; `readOnly: true` publishes 25):
  `persona_buscar`, `persona_ficha`, `organigrama`, `celebraciones`, `reconocimientos` and `reconocimiento_enviar`.
  Editing the profile and the HR details stay in the app.
- **Own icons for each app** with the ÓRBITA brand (the square with the blue gradient, the orbit, the satellite and
  an own white drawing) in the header, the My intranet shortcuts and the notifications; the small icons of buttons and
  lists are still the IBM Carbon ones DX uses.
- Flyway migration **`V4__personas.sql`** (contact and profile columns in `EMPLEADO` and the `RECONOCIMIENTO` table)
  and demo data; restoring the demo also empties the recognition. Tested on PostgreSQL 17 with 91 automatic checks and
  in the browser (desktop, mobile, Spanish and English).

### HR communication

- A seventh app, **HR communication** (page `comunicacion`, after Approvals), with four tabs: **Notices** from HR to
  everybody, a department or a role, with read tracking, an optional **acknowledgement** with a deadline and reminders
  to whoever is missing; private **Questions to HR** (sent, in progress, resolved; the employee rates and can reopen)
  with **suggested answers** from the FAQ and the notices while typing; anonymous **Pulse** surveys (1–5, eNPS, free
  text); and the **FAQ**, maintained by HR.
- **Privacy**: a question to HR is seen only by the employee and HR, **not by their manager**. **Anonymity by design**
  in the pulse: answers are stored without user or time, results are shown only from a minimum number of answers
  (`minimo`, default 5, never below 3), and a department is hidden when it could be worked out by subtraction. A manager
  sees only their own department.
- **My intranet** shows an HR communication card and a shortcut; the bell notifications open the right tab.
- **AI**: new area **`comunicacion`** with **7 tools** (now **33 tools**, about 5,800 tokens; `readOnly: true` publishes
  20). `solicitud_comentarios` and `solicitud_comentar` also take questions to HR (`clase` = `CONSULTA`). Acknowledging
  a notice, answering the pulse and publishing notices or surveys stay in the app.
- Flyway migration **`V3__comunicacion.sql`** (8 new tables) and demo data for the new app; restoring the demo also
  empties them. Tested on PostgreSQL 17 with 66 automated checks and in the browser.
- **HCL DX Compose look** in all seven apps, with the values measured in its Dashboard, Content Composer and
  Reporting: Inter (the font DX loads), black text at 87 % and 60 %, blue `#0550dc`, thin grey borders and no shadows,
  rectangular buttons (2 px radius; the secondary one is blue outlined), status labels like the "Published" chip,
  section titles in normal weight and a flat white page header. No gradients, no uppercase labels and the **IBM Carbon icons** that DX
  uses (`web/src/iconos.jsx`, Apache 2.0) instead of emojis. The ÓRBITA logo uses DX blue.
- **HR communication** with a corporate intranet design: notices as **news** (featured, side column and list) with
  pending acknowledgements as **tasks**; an open notice as a news page with its **read acknowledgement** block;
  questions with a **"How can we help you?"** search before writing and a **case list** (HR starts in its inbox); the
  pulse as a **form** with numbered questions and the answer distribution in the results; and the FAQ with **search**
  and collapsible sections.
- **Not yet in a release**: the chart still pins the 4.0.1 images, which do not contain these apps. A new release (tag
  `v*`) must build the images before installing them on DX Compose.

## 4.0.1 · 2026-11-28 · Artifact Hub listing (no change to the API or the apps)

Same code as 4.0.0: this release publishes the chart metadata on Artifact Hub (it is read from each new chart
version).

- **README** (#32): Artifact Hub badge and a section on installing from Artifact Hub (EN/ES).

- **Artifact Hub listing** (#30): `Chart.yaml` icon and `artifacthub.io/*` annotations (category, links, maintainers,
  images, changes, screenshots), a chart `README.md` (EN/ES) and `hack/artifacthub/artifacthub-repo.yml` (verified
  publisher). See [Artifact Hub listing](docs/artifact-hub.md). No change to the API or the apps.

## 4.0.0 · 2026-11-24 · One chart: own site, Simple-based theme and WCM settings (#28)

Based on the "ÓRBITA on the Simple theme" work by **Macarena** (EUROPESIP): her installer, WCM content and theme
design, integrated in the chart so one `helm install` / `helm upgrade` does everything (no second installer).
See [Site and theme](docs/site.md).

- **New default `pages.mode: site`**: ÓRBITA gets its own site `/wps/myportal/orbita/` (label `orbita-site`) with one
  page per app and a hidden **Setting** page (administrators only). `pages.mode: home` keeps the layout of 3.x (pages
  below Home, unique names `orbita.<app>`). The apps link to each other with the right base automatically
  (`pages.base` empty = derived).
- **Authenticated users only** (`pages.site.anonymous: false`, default): anonymous users are sent to the login; the
  site and the WCM libraries get read access for all authenticated users and groups only (`theme.access`). `true`
  opens the site (and the libraries) to anonymous users too. The Setting page is always administrators only.
- **Theme**: a copy of the HCL DX **Simple** theme (was Portal 8.5) whose header, footer and `<head>` come from WCM.
  Its `theme.html` is **generated at install time** from the Simple `theme.html` of your portal plus ÓRBITA's parts
  (`files/site/theme/parts/`): no HCL file ships with ÓRBITA. nls files for 32 languages.
- **WCM**: libraries `ThemeDS` (authoring templates without workflow, theme contents) and `orbita` (Setting site
  area with logos, colors, footer, copyright and the ÓRBITA header; one site area per page), read access for
  the users of the site; images in the DAM collection `orbita` or as WCM image components without DAM. Setting fields are filled
  only when empty.
- One step `files/sitio.mjs` replaces `tema.mjs` and `paginas.mjs`; idempotent; `theme.dryRun` only reads.

**Upgrading from 3.x (read before upgrading):**
- The default changes from pages below Home to the own site. **To keep your pages below Home, set
  `pages.mode: home`.**
- The 3.x theme (copy of Portal 8.5) is **migrated** to the Simple-based one (files replaced, old files removed,
  registration updated; same object ID, so the pages keep it).
- With `site`, the 3.x pages below Home and the DAM collection `ÓRBITA` stay (nothing is deleted).
- Removed values: `theme.damCollection`, `theme.logoAlt`, `theme.headerBackground`, `pages.layoutTemplate`. New:
  `pages.mode`, `pages.site`, `pages.pageTemplate`, `theme.languages`, `theme.libraries`, `theme.access`,
  `theme.dryRun`.
- One manual step with DAM (no DX API): tick "Show digital asset resource" in the four image fields of the template
  *Setting Site Area - ST* (the Job log and NOTES say it).

Also in 4.0.0 (merged before the release, listed as unreleased by mistake):

- **MCP identity extension point** (#12): besides the user's DX session, identity providers packaged as separate
  JARs (`ProveedorIdentidadMcp`, loaded from `ORBITA_EXTENSIONS_DIR`) can say on whose behalf an MCP call acts, so an
  assistant outside HCL DX (a Microsoft Teams bot...) uses ÓRBITA as each user. The audit line records the identity
  source. Chart: `extensions` (images with the JARs, copied by an init container), `api.extraEnv` /
  `api.extraEnvFrom`, `mcp.networkPolicy.extraFrom`. Without extensions nothing changes. First unit tests (JUnit). The installed
  `orbita-core` pom has the real version (flatten-maven-plugin), so extensions can depend on it like on any other library.
- **TechDocs for Backstage** (#10): `mkdocs.yml` and a docs home page (`docs/index.md`, `docs/index.es.md`), so the
  EUROPESIP Internal Developer Portal shows the ÓRBITA documentation. Links to files outside `docs/` are absolute
  GitHub links. No change to the chart, the API or the apps.

## 3.2.0 · 2026-11-12 · The PostgreSQL of DX (#8)

- New chart value **`database.type`**: `external` (default, as before) or **`dxPersistence`**, the PostgreSQL that
  HCL DX installs for DAM (`persistence-node`), like the `configuration.database` block of the HCL DX IQ chart. With
  `dxPersistence` the chart takes the host (`<release>-persistence-headless-svc`), port, TLS (none) and superuser
  (`<release>-persistence-user`) of DX: `database.dxPersistence.release`, `.namespace` and `.superuserSecret`.
  Limits: PostgreSQL 16, no TLS, managed by DX, one replica; in another namespace, a copy of the superuser Secret.
- The DX session cookie with OpenID Connect may be `WAS_n...` or `WAS_p...` (the letter depends on the DX): the API
  and the theme step now accept `WAS_*` (default `dx.sessionCookie`: `LtpaToken2,WAS_*`). Before, the theme step
  failed with "DX did not open a session" on a DX whose cookie was `WAS_p...`.
- Tested with DX Compose CF239 (namespace `digital-experience`, persistence PostgreSQL 16.15, Keycloak 26.3) and ÓRBITA
  in its own namespace: database job, Flyway, theme, pages, and a user signed in through Keycloak.

## 3.1.2 · 2026-11-08 · DX with OpenID Connect

- ÓRBITA works when DX users sign in through **OpenID Connect** (Keycloak, Entra ID...): with the OIDC client of
  Liberty the DX session cookie gets a generated name (`WAS_n...`) instead of `LtpaToken2`. `dx.sessionCookie` now takes
  several names and `*` prefixes, by default `LtpaToken2,WAS_n*`. Tested with DX Compose CF239 and Keycloak 26.8.
- New chart value **`dx.oidcSupport`** (default `true`); `false` restores the behaviour of 3.1.1 (only `LtpaToken2` and the
  REST login). `dx.sessionCookie` is now empty by default (it follows `dx.oidcSupport`). To go back to the previous
  release: `helm upgrade orbita ... --version 3.1.1 --reuse-values`.
- **Why:** with the OIDC client feature, Liberty names the SSO cookie `WAS_n<hash>` and it cannot be changed (Open Liberty
  issue 18803); ÓRBITA answered "no DX session" to users who signed in through Keycloak.
- The theme step of the installation also works then: it signs in with the portal login form when the DX REST
  login answers without a session cookie.

## 3.1.1 · 2026-11-07 · Nothing twice with the theme

- With the example theme, nothing appears twice: `ui.header.assistant`, `ui.header.user` and `ui.header.homeLink` are
  `auto` by default and hide the assistant button, the user and the "My intranet" link in the apps when the theme
  shows them.
- **Frequently asked questions** in English and Spanish ([docs/faq.md](docs/faq.md)): cost, installation, theme and DAM,
  AI (also with your own sovereign AI), languages, security, technology and services.
- **Presentation** of ÓRBITA in English and Spanish (PDF, `docs/presentation/`).

## 3.1.0 · 2026-11-06 · An example theme, integrated with DAM

- **ÓRBITA theme** for its pages, deployed by the chart (`theme.*`, on by default): a copy of the HCL DX Portal 8.5
  theme made from your own DX at install time, with an ÓRBITA header showing the **company logo**, **"Powered by HCL
  Software"** and a **button that opens the ÓRBITA assistant**. Assigned to the ÓRBITA pages only; the rest of the
  portal keeps its theme. `theme.enabled: false` keeps your own theme.
- **Fully integrated with DAM**: the theme's images and logos are served from a DAM collection (`ÓRBITA`). Change them
  there, without code, or give the company logo at install time (`theme.logoBase64`). `theme.hclLogo` and
  `theme.assistantButton` can be turned off.

## 3.0.0 · 2026-11-06 · Its own assistant, in English and Spanish

- **ÓRBITA's own AI assistant** (default): the «✨ Ask ÓRBITA» button talks to the model through **LiteLLM** with only
  the ÓRBITA tools, as the user of the DX session. A much smaller prompt than the HCL DX IQ chat, so each question uses
  far fewer tokens. Model configurable (`assistant.model`, by default the same alias as HCL DX IQ,
  `iq-general-purpose`). The HCL DX IQ integration is still available (`assistant.backend: iq`) and is meant for DX
  practitioners.
- **English and Spanish**: interface, messages, dates, amounts and notifications in the language of each user's DX
  profile (`preferredLanguage`), then the page language and the browser. Notifications are stored with their data and
  shown in the reader's language. The demo data stay in Spanish.
- **Settings of each application on its page**: in the DX edit mode, «⚙ Settings of this application» chooses the
  header parts, the footer and the language for that instance only. They are kept on upgrades.
- Upgrades keep the existing pages and their layout. Amounts can be typed as 12,30 or 12.30.
- **From 2.x**: the own assistant needs a LiteLLM; without one, use `assistant.backend: iq` or `none`.

## 2.3.0 · 2026-11-06 · Fits your DX theme

- **`ui.header.*` and `ui.footer`** in the chart values: choose what the apps show in their header (title, home link,
  AI assistant, notifications, user's name and role) and footer, so that nothing appears twice when your DX theme
  already shows it. Everything is shown by default.
- Documented how to install **without pages** (`pages.create: false`) and place the Script Applications yourself.
- **Illustrated manual** in English and Spanish (PDF, `docs/manual/`).
- New **Contact and services** section: optional EUROPESIP services, with the complete code and procedures included.

## 2.2.1 · 2026-11-06 · Ask in English or Spanish

- The «✨ Pregúntale a ÓRBITA» panel answers in the language of each question (English or Spanish; before, always in
  Spanish), and the MCP server tells the model to answer in the user's language and translate ÓRBITA's data.
- English examples in the English documentation (README, Lab 5).

## 2.2.0 · 2026-11-06 · Choose the MCP tools

- **`mcp.tools`** in the chart values: publish only some areas or tools (`enabled`), remove some (`disabled`) or only
  the query ones (`readOnly`). All 26 by default (about 4,700 tokens in every prompt); areas `general`, `fichaje`,
  `vacaciones`, `gastos`, `aprobaciones`. A tool that is not published cannot be called either.
- Installation without registry login (images and chart are public), and Lab 5 in the
  [HCL DX Compose labs](https://github.com/europesip/hcl-dx-compose-labs).

## 2.1.0 · 2026-11-06 · The AI can do much more

- **MCP server with 26 tools** (2 before): my day and notifications, time tracking (status, month, team now, **clock
  in and out**, ask for a correction), time off (balance, requests, team calendar, request, cancel), expenses and travel
  (summary, report detail, **create a report, add expenses, send it**, request or cancel a trip, payments pending for
  Accounting) and approvals (pending, **approve or reject**, read and write comments). Everything that changes data
  asks for confirmation first; paying, restoring the demo, deleting and exporting stay out on purpose.
- **More than 60 example questions** by area: `docs/ai-questions.md` (EN) and `docs/preguntas-ia.md` (ES).
- README: the two ways of adding AI to ÓRBITA (the HCL DX IQ Integrator, or your own chat).
- **Public repository, images and chart**: no registry login or pull Secret is needed any more.

## 2.0.0 · 2026-11-06 · Helm chart

**Installation**
- One Helm chart, **`hcl-dx-orbita`** (`oci://ghcr.io/europesip/charts`), instead of the `k8s/01`–`06` scripts. A Job
  creates the database, a Deployment runs the API, and the subchart `hcl-dx-scriptapp` 0.2.0 pushes the six Script
  Applications and creates the pages. No `kubectl cp`, no volume for the code, no `envsubst`.
- Container images built and tested by CI: **`orbita-api`** (Open Liberty 26.0.0.9, Java 21) and
  **`orbita-scriptapps`** (the built apps), on `ghcr.io/europesip/orbita`.
- **Requires PostgreSQL** (with a superuser Secret, so that the chart creates its database and user). Other databases
  will be supported in later releases.

**Users and security**
- **Who the user is, DX says**: the API forwards the user's DX session cookie to the DX profile API. The LTPA keys
  are no longer copied from the DX Web Engine, the LDAP and basic registry are no longer replicated, and the API
  stores no DX administrator or LDAP bind credentials.
- **The MCP server acts as the IQ chat user**, identified by the DX session that the Integrator forwards. The
  `usuario` argument is gone: the model can no longer choose on whose behalf it acts.
- **Demo users by role**: the demo story is written by roles and each role is played by an existing DX user
  (`demo.people`; default: the labs users `patricia`, `andres`, `macarena`, `eduardo`, `enrique`, `jordi`, `german`).
  Users are no longer added to the OpenLDAP.
- Kiosk key generated by the chart (Secret), instead of a fixed key in the code.

**Data**
- **Flyway migrations** (`V1__esquema.sql`, …) create and upgrade the schema; an upgrade never drops data. Before,
  a schema change dropped every table and reloaded the demo.
- PostgreSQL only (Derby, from the WebSphere Portal times, is gone). Database `orbita`, user `orbita`.
- Restoring the demo empties the tables (`TRUNCATE`) and loads the data again.

**Code and API**
- Repository restructured: `api/` (Maven, Java 21, Jakarta EE 10: `core`, `rest`, `mcp`), `web/`, `images/`, `chart/`,
  `docs/`. Package `com.europesip.orbita`.
- **REST API `/orbita-api/v1`** with real HTTP methods, routes and status codes (401, 422, 404, 405), described in
  `api/rutas.json` and shared by server and interface. Before: `POST /suite-api/api` with `op=…`, always HTTP 200.
- Leftovers of WebSphere Portal 8.5 removed: `portlet/java/com/demo/suite`, `web.xml`, `ibm-web-bnd.xml`, Java 8.
- Portal pages and kiosk key come from the API (`GET /v1/config`), not from the HTML of the Script Applications.

**Licence**: PolyForm Noncommercial 1.0.0 (source-available; use and modification allowed for noncommercial
purposes).

## 1.0.0 · 2026-11-06 · First version for DX Compose

- The intranet suite of WebSphere Portal 8.5 (JSR 286 portlets) migrated to **HCL DX Compose CF238** without
  portlets: six Script Applications and a REST service, `suite-api`, on Open Liberty 26.0.0.8.
- Installation with scripts `k8s/01-construir.sh` … `06-mcp-iq.sh`: local build of the WARs (Java 8), employees added
  to the labs OpenLDAP (`lucia.martin`, `javier.gomez`… with password `demo1234`), database `suite_intranet` in the
  labs PostgreSQL, WARs copied to a volume with `kubectl cp`, Script Applications and pages with DXClient.
- SSO with the LTPA keys copied from the DX Web Engine and the DX registries replicated in the service.
- First MCP server for HCL DX IQ (`vacaciones_saldo`, `vacaciones_solicitar`), with the employee as an argument.
