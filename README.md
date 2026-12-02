<p align="center"><img src="web/marca/orbita-logo.svg" alt="ÓRBITA" width="430"></p>

# ÓRBITA · Time tracking, Time off, Expenses and Approvals for HCL DX

<p align="center"><a href="https://artifacthub.io/packages/helm/orbita/hcl-dx-orbita"><img src="https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/orbita" alt="Artifact Hub"></a></p>

**English** · [Español](README.es.md) · [Manual (PDF)](docs/manual/orbita-explained.en.pdf) · [Presentation (PDF)](docs/presentation/orbita-presentation.en.pdf) · [FAQ](docs/faq.md) · [Release history](CHANGELOG.md) · [Contact](#contact-and-services)

**ÓRBITA** is an intranet suite for **HCL DX Compose** (CF239) by **EUROPESIP**. Its React interface is published as
ten **Script Applications**; the logic and the data live in a REST API (**`orbita-api`**, Open Liberty) with
PostgreSQL, which also includes an **MCP server** so that **HCL DX IQ** can answer questions and act for the user.
Everything is installed with **one Helm chart**, `hcl-dx-orbita`.

<p align="center"><img src="docs/images/theme-home.en.jpg" alt="ÓRBITA in HCL DX Compose: the My intranet page with the example theme" width="100%"></p>

> **Version 4.0.0** (own site for authenticated users, Simple-based theme with WCM settings). Requires **PostgreSQL** (see [Requirements](#requirements)); other databases will be supported
> in later releases. The interface is in **English and Spanish**, in the language of each user's DX profile.
> It has its **own AI assistant** ([below](#ask-the-ai-about-órbita)), and the integration with HCL DX IQ is optional.

| Page (signed-in users only) | URL in the HCL DX Compose labs |
|---|---|
| My intranet | https://dx-demo.apps.promox.europesip-lab.com/wps/myportal/Home/mi-intranet |
| Time tracking | .../wps/myportal/Home/fichaje |
| Time off | .../wps/myportal/Home/vacaciones |
| Expenses and travel | .../wps/myportal/Home/gastos |
| Approvals | .../wps/myportal/Home/aprobaciones |
| HR communication | .../wps/myportal/Home/comunicacion |
| Surveys | .../wps/myportal/Home/encuestas |
| People | .../wps/myportal/Home/personas |
| My documents | .../wps/myportal/Home/documentos |
| Time clock kiosk | .../wps/myportal/Home/quiosco |

## Contents

- [Demo users](#demo-users) · [Features](#features) · [Architecture](#architecture)
- [Ask the AI](#ask-the-ai-about-órbita) · [Requirements](#requirements) · [Installation with Helm](#installation-with-helm) ([sandbox: my own DX Compose](#sandbox--set-up-my-own-dx-compose)) · [HCL DX IQ integration](#hcl-dx-iq-integration-the-mcp-server)
- [Upgrade and uninstall](#upgrade-and-uninstall) · [Repository](#repository) · [Development](#development)
- [Release history](CHANGELOG.md) · [FAQ](#faq) · [Licence](#licence) · [Contact and services](#contact-and-services)
- **Illustrated manual (PDF)**: [English](docs/manual/orbita-explained.en.pdf) · [Español](docs/manual/orbita-explicada.es.pdf)

## Demo users

The demo story (who asks for time off, who forgets to clock out, who approves, who pays) is written by **roles**, and
each role is played by a **DX user that already exists**: no users have to be added to the directory. The cast is the
chart value `demo.people`; by default, the users of the [labs](https://github.com/europesip/hcl-dx-compose-labs)
OpenLDAP:

| Role | User (labs) | Role in ÓRBITA | Kiosk PIN |
|---|---|---|---|
| `rrhh` | `patricia` | HR: sees everybody, exports, restores the demo | 1000 |
| `ventas-responsable` | `andres` | Sales manager: approves their team | 2001 |
| `ventas-1` | `macarena` | Sales | 1111 |
| `ventas-2` | `eduardo` | Sales | 2222 |
| `tecnologia-responsable` | `enrique` | IT manager | 3001 |
| `tecnologia-1` | `jordi` | Developer | 3333 |
| `administracion` | `german` | Accounting: pays the expense reports | 6001 |
| `tecnologia-2`, `tecnologia-3` | (fictitious) | In the data; nobody signs in with them | 4444, 5555 |

To run the demo again from scratch: HR › *Time tracking* › *Reports* › **Restore demo data**. The data are
relative to the day they are loaded.

## Features

- **Assistant «✨ Ask ÓRBITA»** (header of every app, or of the example theme): ÓRBITA's own assistant in a side
  panel, with the portal session (or the HCL DX IQ chat, see [Three ways to put AI on ÓRBITA](#three-ways-to-put-ai-on-órbita)).
  It answers with the ÓRBITA MCP tools as the user asking («How many days of holiday do I have left?»).
- **Home** (landing page): company **news**, which are **HCL DX WCM content** (a library, sections and five templates
  that the chart creates: news item, short news item, event, welcome and team achievement), the HR **notices** to
  acknowledge, upcoming **events and holidays**, celebrations and recognition from People, the open survey and quick
  links. Anybody **proposes a news item** from a template (form generated from the WCM template, image upload and a
  simple rich-text editor); **HR reviews it** in ÓRBITA (publish, return with a comment or reject) and publishes it in
  WCM from the browser, with their own WCM editor rights. Editors can also write in Content Composer.
- **My intranet**: quick clock-in, hours of the last six weeks, time-off balance, expenses by category, pending
  approvals, who is away in the next 14 days and the latest notifications.
- **Time tracking**, **time off**, **expenses and travel** (receipts with in-browser OCR), **approvals** with
  conversations, **notifications** and a **time clock kiosk** (PIN or QR card).
- **HR communication**: notices from HR to everybody, a department or a role (with read and acknowledgement
  tracking), private **questions to HR** that only the employee and HR see (with suggested answers while typing) and
  the **FAQ**.
- **Surveys**: **anonymous** engagement surveys with **templates** (monthly pulse, annual engagement, wellbeing, remote
  work, onboarding), **eight question types** (agreement scale, scale, eNPS, yes/no, single and multiple choice,
  matrix and text), **dimensions** and sections, drafts, **preview** and **scheduled opening**. Staff answer step by
  step, with a progress bar and a draft kept in the browser. The **report** shows participation, the **favourability
  index**, each dimension with its **trend** against the previous survey, a **heat map** by department, eNPS and the
  comments (with their themes and an optional AI summary), and can be exported to CSV or PDF. Results are only shown
  above a minimum number of answers. The **action plan** tells staff what is being done with them.
- **People**: the staff **directory** with search (name, job title, skill, language or office) and everyone's
  **availability today** (in the office, working remotely, on a break, out and when they are back, never the reason),
  their **profile** (contact, reporting line, team, a profile each person edits, an optional **photo**), the **org chart**, **celebrations**
  (visible birthdays, work anniversaries and new joiners) and public **recognition** between colleagues. HR adds new
  records and changes the organisation details.
- **My documents**: each person's documentation. **Payslips** with their amounts (the latest one compared with the
  previous one, and the year in a chart with gross, income tax, social security and net), **social security reports**,
  **tax withholding certificates**, **contracts** and **certificates**, with a PDF viewer and a **receipt** to sign
  when requested. HR and Accounting publish one by one or **in a batch** (each file is assigned by its name and the
  amounts come in a CSV). Each person **sends HR** their doctor's notes, qualifications or bank details, and HR
  reviews them or returns them with a reason. **Their manager sees none of this.**

<p align="center"><img src="docs/images/approvals.en.jpg" alt="Approvals: the requests of the team, with overlaps, comments and the expense lines" width="760"></p>

## Architecture

```
 Browser ── https://<DX host> ──┬── /wps/...         HCL DX: pages with the 7 Script Applications (WCM)
                                └── /orbita-api/v1   Ingress ──► orbita-api (Open Liberty, :9080)
                                                                   │  who is it? ── LtpaToken2 cookie ──► DX profile API
                                                                   └─ PostgreSQL: database "orbita" (Flyway)
 DX IQ Integrator ── user's DX cookies ──► orbita-api :9081 /mcp (cluster only)
```

- **Who the user is, DX says.** The API forwards the user's DX session cookie (`LtpaToken2`) to the DX profile API.
  No shared LTPA keys, no LDAP settings and no DX administrator credentials in the API.
- **Database**: its own database and user, created by the chart; tables created and upgraded by **Flyway
  migrations**. Data are never dropped on upgrade.
- **MCP server**: `POST /mcp` and `GET /probe/ready` on port 9081 of the same pod, only for the IQ Integrator
  (NetworkPolicy). The tools act as the IQ chat user, identified by their DX session.

## Ask the AI about ÓRBITA

The «✨ Ask ÓRBITA» button of every app opens **ÓRBITA's own assistant**. It can answer and act **as the user
asking**, with **43 tools** ([you choose which](#choosing-which-mcp-tools-to-publish)): their day, time tracking (also clocking in and out),
time off (balance, requests, team calendar), expenses and travel (reports, adding expenses, sending them), approvals
(approve, reject, comment), HR communication (notices, questions to HR), surveys (pending, reports, action plan), the people directory (search, org chart,
recognition), their documents and payslips, and notifications. A few
examples:

<p align="center"><img src="docs/images/assistant.en.jpg" alt="The ÓRBITA assistant answering how many days of holiday are left and who is away in December" width="340"></p>

| Area | Ask, for example |
|---|---|
| My day | «What do I have today?» · «Do I have anything to approve?» |
| Time tracking | «Clock me in, working from home» · «Which days this month did I not clock out?» · «I forgot to clock out on Tuesday at 18:05: ask for the correction» |
| Time off | «How many days of holiday do I have left?» · «Book me holidays from 9 to 11 December» · «Who in the team is away in December?» |
| Expenses | «How much am I owed?» · «Create a report "Visit to Seville" and add a €42.80 lunch from yesterday» · «Send it to my manager» |
| Approvals | «What do I have to approve?» · «Approve macarena's holidays» · «Reject the Barcelona trip: tighter budget» |
| HR communication | «Do I have anything pending from HR?» · «How do I change my bank account for payroll?» · «Ask HR for a company certificate for the bank» · HR: «Summarise the comments of the October pulse» |
| Surveys | «Do I have a survey to answer?» · *HR:* «Which dimensions got worse in this year's engagement survey?» · «What is being done with the engagement survey?» |
| People | «Who knows about Kubernetes?» · «What is Marta's extension?» · «Who from Sales is in the office today?» · «Whose birthday is it this week?» · «Thank Javier for covering my customer visit» |
| My documents | «How much was I paid in October?» · «How much income tax have I paid this year?» · «Do I have any document to sign?» · «Has HR reviewed my doctor's note?» |

**Ask in English or in Spanish**: the assistant answers in the language of the question (the ÓRBITA data, such as
categories and statuses, are in Spanish and the AI translates them). **More than 60 example questions, by area:
[docs/ai-questions.md](docs/ai-questions.md)** (in Spanish: [docs/preguntas-ia.md](docs/preguntas-ia.md)). Anything that changes data
needs your confirmation first; paying, restoring the demo, deleting and exporting stay in the app.

### Three ways to put AI on ÓRBITA

1. **ÓRBITA's own assistant (default, recommended for employees).** `orbita-api` talks to the model through
   **LiteLLM** with **only the ÓRBITA tools**, as the user of the DX session. Its prompt is small: no HCL DX tools and
   no IQ system prompt, so **each question uses far fewer tokens**. The model is a LiteLLM alias, by default the same
   one HCL DX IQ uses (`iq-general-purpose`), so it works with any LiteLLM prepared for IQ. Register another alias to
   give ÓRBITA a different model (cheaper, private, your own…). It does not need HCL DX IQ.

   ```yaml
   assistant:
     backend: orbita            # orbita (own assistant, default) | iq (HCL DX IQ chat) | none (no button)
     litellm:
       url: http://litellm.dx-shared.svc.cluster.local:4000   # LiteLLM or any OpenAI-compatible API
       apiKeySecret: {name: litellm-env, key: PROXY_MASTER_KEY}
     model: iq-general-purpose  # LiteLLM alias: the same as HCL DX IQ by default; register another one for ÓRBITA only
   ```

2. **The HCL DX IQ chat (`assistant.backend: iq`).** IQ is designed for the **DX practitioners** who manage the
   portal. Its chat (the ✨ button of DX) uses the model configured in IQ and **all the MCP servers of the Integrator**
   at once: the 55 HCL DX tools (WCM, DAM, pages) plus the ÓRBITA ones. So one question can mix portal content and
   ÓRBITA data, at the cost of a much larger prompt. It needs the patch of the MCP list described below. With
   `backend: iq` the button of the ÓRBITA apps opens the IQ chat.

3. **Your own AI chat, apart from IQ.** The ÓRBITA MCP server is **standard MCP** (Streamable HTTP, JSON-RPC), and
   the REST API is documented in `api/rutas.json`, so any MCP client or your own chatbot can use them: a chat service of
   yours with any LLM (directly or through the same LiteLLM), Microsoft Copilot Studio, Claude, a Teams or WhatsApp
   bot… The only condition is **identity**: ÓRBITA acts as the user of the DX session it receives. A chat embedded in
   DX pages (for example, the ÓRBITA panel pointing to your own back end) can forward that session; a chat outside DX
   needs an identity exchange (OAuth / token), which EUROPESIP can build as part of the services below.

## Requirements

> The instructions and guides of ÓRBITA are written for **HCL DX Compose**, the cloud native edition, which is the one
> we recommend. To install it on the traditional HCL DX (WebSphere), [contact us](#contact-and-services) and we will help
> you. Why: [HCL DX traditional and DX Compose](docs/faq.md#hcl-dx-traditional-and-dx-compose).

| | |
|---|---|
| **HCL DX Compose** | CF239 on Kubernetes, with an Ingress (ingress-nginx) for its host name. A DX **administrator** user for DXClient (it pushes the Script Applications and creates the pages with XMLAccess) |
| **PostgreSQL** | **Required in version 2.x** (tested with PostgreSQL 18 / CloudNativePG), reachable from the cluster, and a **superuser** Secret (keys `username` and `password`) so that the chart creates its database and user. If you do not have one, the labs install it in about 3 minutes: [External dependencies](https://github.com/europesip/hcl-dx-compose-labs/blob/main/external-deps/GUIDE.md) (`external-deps/02-postgres.sh`). **Other databases will be supported in later releases** |
| **…or the PostgreSQL of HCL DX** | Instead of your own PostgreSQL, ÓRBITA can use the one HCL DX installs for DAM (its *persistence*, `persistence-node`): see [Database: your PostgreSQL or the persistence of DX](#database-your-postgresql-or-the-persistence-of-dx) |
| **Users** | The DX users of `demo.people` (in the labs, the OpenLDAP of Lab 2A) |
| **HCL DX IQ** (optional) | For the assistant: IQ installed (Lab 3 of the labs) |
| **Images and chart** | Public, on `ghcr.io/europesip`: no registry login needed |
| **Tools** | `kubectl` and Helm 3.8+ (OCI charts) |

## Installation with Helm

### On your HCL DX Compose

We recommend installing ÓRBITA in a namespace different from the one of Digital Experience, to keep both
environments apart, but it can perfectly well go in the same namespace. Just adapt the variables below to your
environment:

```bash
# Example A (recommended): ÓRBITA in its own namespace, apart from DX
NS_ORBITA=dx-shared                                  # namespace for ÓRBITA (in the labs, next to PostgreSQL)
NS_DX=dx-demo                                        # namespace of HCL DX Compose (and HCL DX IQ)

# Example B: ÓRBITA in the same namespace as DX
NS_ORBITA=dx-demo
NS_DX=dx-demo

# In both cases
DX_HOST=dx-demo.apps.promox.europesip-lab.com        # public host name of DX
PG_HOST=dx-pg-rw.dx-shared.svc.cluster.local         # PostgreSQL (prerequisite)
```

**1. Secrets** (once):

```bash
# DX administrator for DXClient (Script Applications and pages)
kubectl -n $NS_ORBITA create secret generic orbita-dx --from-literal=username=wpsadmin --from-literal=password='<password>'
# CA of the DX certificate (self-signed or private CA). In the labs: the certificate itself
kubectl -n $NS_DX get secret dx-tls-cert -o jsonpath='{.data.tls\.crt}' | base64 -d > dx-ca.crt
kubectl -n $NS_ORBITA create secret generic orbita-dx-ca --from-file=ca.crt=dx-ca.crt
```

**2. Values** (`orbita-values.yaml`; every value is explained in [values.yaml](chart/hcl-dx-orbita/values.yaml)):

```bash
cat > orbita-values.yaml <<VALUES
dx:
  host: $DX_HOST
  caSecret: orbita-dx-ca
database:
  host: $PG_HOST
  create:
    superuserSecret: dx-pg-superuser    # creates the "orbita" database and user (a Secret in $NS_ORBITA)
mcp:
  networkPolicy:
    integratorNamespace: $NS_DX         # namespace of HCL DX IQ
scriptapps:                             # subchart hcl-dx-scriptapp: repeat the DX settings
  dx:
    host: $DX_HOST
    credentialsSecret: orbita-dx
    caSecret: orbita-dx-ca
  dxclient:
    acceptLicense: true                 # you accept the HCL DXClient license
# demo.people: who plays each role (default: the labs users)
VALUES
```

**3. Install**:

```bash
helm upgrade --install orbita oci://ghcr.io/europesip/charts/hcl-dx-orbita --version 4.0.1 \
  -n $NS_ORBITA -f orbita-values.yaml --timeout 30m
```

What happens, in order:

1. A **Job** creates the PostgreSQL user and database (idempotent). The ÓRBITA password is generated by the chart
   and kept across upgrades (Secret `orbita-db`).
2. **`orbita-api`** starts: Flyway creates the tables and the demo data are loaded. Then the Service, the Ingress on
   `/orbita-api` of the DX host and the MCP NetworkPolicy.
3. The **scriptapps Job** pushes the eleven Script Applications to WCM with HCL DXClient, then deploys the ÓRBITA theme
   (a copy of Simple made from your DX), its WCM libraries (`ThemeDS`, `orbita`) and images, and creates ÓRBITA's own
   site `/wps/myportal/orbita/` with one page per app and a hidden **Setting** page (administrators only). Running
   `helm upgrade` again changes nothing that already exists, and never overwrites what you changed in Setting.

**4. Check**: `kubectl -n $NS_ORBITA logs job/orbita-scriptapps-push -c dxclient | tail -3`, and
`https://<DX host>/orbita-api/v1/salud` must answer `ok`. Then sign in to DX as a demo user and open
`https://<DX host>/wps/myportal/orbita/`. As a DX administrator, open the **Setting** page of the site to change
logos, colors and footer. One manual step DX does not allow by API: in the WCM Authoring UI, tick «Show digital asset
resource» in the four image fields of the site area template *Setting Site Area - ST* (only when DX has DAM).


**In the HCL DX Compose labs**, the same with one script (it reads the labs `env.sh` and creates the secrets):

```bash
DXCLIENT_ACCEPT_LICENSE=yes scripts/instalar-en-labs.sh
scripts/verificar.sh
```

### From Artifact Hub

The same chart is listed on **[Artifact Hub](https://artifacthub.io/packages/helm/orbita/hcl-dx-orbita)**, the CNCF
catalog of Kubernetes packages. Installing from there gives you the same `helm` command as above, plus:

- **Verified publisher** (EUROPESIP): the package comes from our repository.
- **Security report** of the images (`orbita-api`, `orbita-scriptapps`), updated by Artifact Hub.
- The **values reference**, screenshots and the changes of each version, before you install.
- **Release notifications**: press *Subscribe* (bell icon) and Artifact Hub e-mails you when a new version is out.

Open the page, press *Install* and use the command with your `orbita-values.yaml` (step 2 above).

### Usual and recommended values

The values you normally set (all of them, with comments: [values.yaml](chart/hcl-dx-orbita/values.yaml)):

| Value | Recommended | What it does |
|---|---|---|
| `dx.host` | **required** | Public host name of DX (the Ingress `/orbita-api` and the links of the apps use it) |
| `scriptapps.dx.host` | **required**, same as `dx.host` | DX host for the subchart that pushes the Script Applications |
| `scriptapps.dx.credentialsSecret` | **required** | Secret (keys `username`, `password`) of a DX **administrator**: pushes the apps, deploys the theme and WCM content, creates the site |
| `scriptapps.dxclient.acceptLicense` | **required** `true` | You accept the HCL DXClient licence |
| `dx.caSecret` / `scriptapps.dx.caSecret` | when DX has a self-signed or private CA | Secret with `ca.crt` to trust the DX certificate |
| `database.type` | `external` (your PostgreSQL) or `dxPersistence` (the PostgreSQL of DX) | Where ÓRBITA keeps its data; see below |
| `database.host` + `database.create.superuserSecret` | with `external` | Your PostgreSQL and a superuser Secret so the chart creates the `orbita` database and user |
| `database.dxPersistence.release` / `.namespace` | with `dxPersistence` | Release and namespace of `hcl-dx-deployment` |
| `pages.mode` | `site` (default) | `site`: own site `/wps/myportal/orbita/` with a hidden Setting page; `home`: pages under Home (3.x layout) |
| `pages.site.friendly` / `.title` | default `orbita` / «ÓRBITA» | URL and title of the site |
| `pages.site.anonymous` | `false` (default) | `false`: only signed-in users see the site, anonymous users go to the login; `true`: anonymous users see it too (the apps still need a user). Setting is always administrators only |
| `theme.enabled` | `true` | ÓRBITA theme (copy of Simple made from your DX) and its WCM content; `false`: use your own theme |
| `theme.hclLogo` / `theme.assistantButton` | `true` | «Powered by HCL Software» and the assistant button in the header |
| `assistant.backend` + `assistant.litellm.url` | `orbita` (default) with your LiteLLM URL, or `none` | `orbita`: ÓRBITA's own assistant (needs a LiteLLM), `iq` (HCL DX IQ chat) or `none` (no button) |
| `mcp.enabled` + `mcp.networkPolicy.integratorNamespace` | `true` with HCL DX IQ | MCP server for the IQ Integrator, only reachable from its namespace |
| `demo.people` | your DX users | Who plays each role of the demo (HR, approvers, employees) |
| `ingress.className` / `ingress.tlsSecret` | your Ingress class / TLS Secret | Ingress of `/orbita-api` on the DX host |

### Database: your PostgreSQL or the persistence of DX

`database.type` chooses where ÓRBITA keeps its data, like the `configuration.database` block of the HCL DX IQ chart:

| `database.type` | PostgreSQL | What the chart uses |
|---|---|---|
| `external` (default) | yours (the labs: CloudNativePG `dx-pg`, PostgreSQL 18, TLS) | `database.host`, `port`, `sslMode`, `create.superuserSecret` |
| `dxPersistence` | the one HCL DX installs for DAM (`persistence-node`) | host `<release>-persistence-headless-svc`, port 5432, no TLS, superuser `<release>-persistence-user` |

```yaml
database:
  type: dxPersistence
  dxPersistence:
    release: dx-deployment          # release of hcl-dx-deployment
    namespace: dx-demo              # its namespace (empty: the ÓRBITA namespace)
    superuserSecret: dx-persistence-superuser   # only when ÓRBITA is in another namespace (see below)
```

- **Nothing else to install**, and it comes with DX. But: **PostgreSQL 16**, **no TLS**, managed by DX (its version
  and image change with each DX update), and meant for **one replica** of `persistence-node`.
- ÓRBITA connects **straight to the database node** (headless service): the DX connection pool (pgpool) only accepts
  the DX users.
- The superuser Secret of DX is only in the DX namespace. **Recommended: install ÓRBITA in the DX namespace** (nothing
  to copy). With ÓRBITA in another namespace, copy the Secret, and copy it again if DX changes that password:

  ```bash
  kubectl -n $NS_DX get secret dx-deployment-persistence-user -o json | python3 -c 'import json,sys
  s=json.load(sys.stdin); print(json.dumps({"apiVersion":"v1","kind":"Secret","metadata":{"name":"dx-persistence-superuser"},"data":s["data"]}))' \
    | kubectl -n $NS_ORBITA apply -f -
  ```

### Sandbox · Set up my own DX Compose

No Kubernetes cluster with HCL DX Compose to try ÓRBITA yet? The **[HCL DX Compose Installer](https://github.com/europesip/hcl-dx-compose-installer)**, also by
EUROPESIP, sets one up for you in a sandbox: on your PC (WSL2 or Linux), on an existing Kubernetes cluster or in the
cloud (AWS). Choose **Everything** (or **Custom** with ÓRBITA) and it installs DX Compose and ÓRBITA together.

```bash
docker run --rm -p 8080:8080 ghcr.io/europesip/hcl-dx-compose-installer:2.0.0   # then open http://localhost:8080
```

> It is an **experimental** wizard, still in development. The recommended path is the `helm upgrade --install` above,
> on an HCL DX Compose you already have; for a PoC, a development environment or tests the wizard is perfectly valid.

### Options: pages and what the apps show

**Pages (optional).** Since 4.0.0 the chart builds ÓRBITA's **own site** `/wps/myportal/orbita/` by default
(`pages.mode: site`): one page per app and a hidden **Setting** page (administrators only) where logos, colors and
footer are changed. `pages.mode: home` keeps the 3.x layout (one page per app under *Home*). **Upgrading from 3.x:
set `pages.mode: home` to keep your pages under Home.** To place the eleven Script Applications yourself, install with
`pages.create: false`: the apps are still pushed to WCM (*Script Application Library › Script Applications*, titles
«ÓRBITA · …»); then set `pages.base` and keep the friendly names `portada`, `mi-intranet`, `fichaje`, `vacaciones`,
`gastos`, `aprobaciones`, `comunicacion`, `encuestas`, `personas`, `documentos`, `quiosco`, so that the apps link to each other. Details: [Site and theme](docs/site.md).

**Language.** Each user sees ÓRBITA in the language of their DX profile (`preferredLanguage`). Without one, ÓRBITA uses
the language DX chose for the page, and then the browser language. English is used for any language other than
Spanish or English. Messages, dates, amounts and notifications follow it. The demo data stays in Spanish.

**Settings of each application on its page.** Whoever edits the page in DX (**edit mode**, with the Editor role or
higher on the application) sees «⚙ Settings of this application». There they choose, for that instance only, the
header parts, the footer and the language (*Automatic*, Español, English). They are stored as preferences of the Script
Application in DX, survive chart upgrades, and anything not changed follows the `ui.*` values below.

**Theme and WCM settings.** By default the chart also deploys the ÓRBITA theme and its WCM content (based on the work
of Macarena, EUROPESIP):

- A copy of the HCL DX **Simple** theme, made at install time from **your own DX** (WebDAV only); its `theme.html` is
  generated from the Simple `theme.html` of your portal plus ÓRBITA's parts, so **no HCL file is part of ÓRBITA**.
  Header (with **"Powered by HCL Software"** and the **ÓRBITA assistant button**), logo, menu and footer come from
  **WCM** (libraries `ThemeDS` and `orbita`).
- The header also shows the **photo of the signed-in user** (from People, or their initials), linked to their
  profile; with a photo, it also replaces the generic icon of the profile menu in the DX toolbar (`theme.userPhoto`).
- **Setting page**: change logos, colors, footer and copyright in DX; the chart keeps what you change.
- Images in a **DAM collection** (`orbita`), or WCM image components when DX has no DAM. Assigned to the ÓRBITA pages
  only. A 3.x theme (copy of Portal 8.5) is migrated on upgrade.

```yaml
theme:
  enabled: true          # false: no theme and no WCM content
  hclLogo: true          # "Powered by HCL Software"
  assistantButton: true  # assistant button in the header (only on pages with an ÓRBITA app)
  userPhoto: true        # photo of the signed-in user in the header, linked to their profile in People
```

**Landing page news (WCM).** The scriptapps Job also prepares the news in WCM (`news.enabled`, idempotent: what
exists is kept): the library `news.library`, readable by everybody; the LDAP groups or users in `news.editors` get
Editor and are the ones who publish (they should be the people with the ÓRBITA role RRHH, who review the proposals);
four sections; five authoring templates with their presentation templates, without a WCM workflow (the review happens
in ÓRBITA: the WCM REST API of CF238 does not let users move content through a workflow); and six demo news with
images in a DAM collection when the library is empty.

```yaml
news:
  enabled: true
  editors: ["cn=communication,ou=groups,dc=example,dc=com"]   # who publish (WCM Editor)
  demo: true
```

**Header and footer.** The apps run inside DX pages, so your DX theme may already show some of their header, such as
the user's name. Hide in the apps whatever the theme already shows:

```yaml
ui:
  header:
    title: true          # ÓRBITA logo, app title and subtitle
    homeLink: auto       # "My intranet" link (auto: hidden with the example theme, whose page menu has it)
    assistant: auto      # AI assistant button (auto: hidden when the example theme shows it in the page header)
    notifications: true  # notification bell
    user: auto           # user's name, role and avatar (auto: hidden with the example theme, which already shows it)
  footer: true
```

## HCL DX IQ integration (the MCP server)

So that the IQ assistant can use ÓRBITA, the IQ Integrator must know the ÓRBITA MCP server: add its base URL,
`http://orbita-api.dx-shared.svc.cluster.local:9081` (`<release>-api.<namespace>`), to its **MCP server list**. IQ
adds `/mcp` and `/probe/ready` itself.

**Why a patch is needed (HCL DX IQ bug, case CS1479102).** HCL documents the variable `MCP_SERVER_LIST`
(`environment.pod.integrator` in the `hcl-dx-iq` chart) for that list, but it has no effect: the chart also generates
the ConfigMap `<IQ release>-integrator` with its own fixed list (key `dx.config.integrator.mcp_server_list`, only the
HCL MCP server), and that is the list the Integrator reads. Still present in CF239 (IQ 1.0.3). Until HCL fixes it, the
workaround is to **patch that ConfigMap key** and restart the Integrator:

```bash
# Current list (keep what is there: the HCL MCP server and any other)
LIST=$(kubectl -n dx-demo get configmap dx-iq-integrator -o jsonpath='{.data.dx\.config\.integrator\.mcp_server_list}')
# Add ÓRBITA and restart the Integrator (it reads the list and the tools at start-up)
kubectl -n dx-demo patch configmap dx-iq-integrator --type merge \
  -p "{\"data\":{\"dx.config.integrator.mcp_server_list\":\"$LIST,http://orbita-api.dx-shared.svc.cluster.local:9081\"}}"
kubectl -n dx-demo rollout restart deployment/dx-iq-integrator
# Check: the ÓRBITA tools must be there
kubectl -n dx-demo logs deploy/dx-iq-integrator | grep Fetched
#  Fetched 43 tools from http://orbita-api.dx-shared.svc.cluster.local:9081
```

In the labs, `scripts/registrar-mcp-en-iq.sh` does exactly this (and does not duplicate the entry).

- **After every `helm upgrade` of IQ, apply the patch again**: the chart regenerates the list. With Helm 4 that
  upgrade also needs `--force-conflicts`, because the key now belongs to `kubectl patch`.
- **Test** in the IQ chat, as a demo user: «How many days of holiday do I have left?» ([more questions](docs/ai-questions.md)). Each call is audited in the
  `orbita-api` log (`ORBITA MCP auditoria herramienta=… usuario=…`).
- Tools and security model: [docs/mcp.md](docs/mcp.md) (in Spanish).

### Choosing which MCP tools to publish

Every tool definition the Integrator receives goes into the prompt of **every** call to the model, so each tool costs
tokens (and money) even when it is not used. All 43 ÓRBITA tools are about **7,800 tokens** (the HCL tools are about
30,000). By default all of them are published; to publish fewer, use `mcp.tools` in your values:

```yaml
mcp:
  tools:
    enabled: [vacaciones, fichaje]   # only these areas or tools (empty: all)
    disabled: [fichar]               # minus these
    readOnly: false                  # true: only the 29 query tools
```

| Area | Tools | ≈ tokens |
|---|---|---|
| `general` | quien_soy, resumen_dia, avisos, avisos_marcar_leidos | 470 |
| `fichaje` | fichaje_hoy, fichaje_mes, equipo_ahora, fichar, fichaje_corregir | 960 |
| `vacaciones` | vacaciones_saldo, vacaciones_solicitudes, ausencias_equipo, vacaciones_solicitar, vacaciones_cancelar | 910 |
| `gastos` | gastos_resumen, nota_gasto, nota_gasto_crear, gasto_anadir, nota_gasto_enviar, viaje_solicitar, viaje_cancelar, pagos_pendientes | 1,550 |
| `aprobaciones` | aprobaciones_pendientes, solicitud_resolver, solicitud_comentarios, solicitud_comentar | 780 |
| `comunicacion` | comunicados_pendientes, comunicado_leer, rrhh_buscar_respuesta, consultas_mias, consulta_crear | 840 |
| `encuestas` | pulso_pendientes, pulso_resultados, encuestas_plan_accion | 580 |
| `personas` | persona_buscar, persona_ficha, organigrama, celebraciones, reconocimientos, reconocimiento_enviar | 1,120 |
| `documentos` | mis_documentos, mis_nominas, documentos_por_revisar | 610 |
| `readOnly: true` | the 29 query tools of all areas | 4,500 |

After a `helm upgrade` that changes the tools, restart the Integrator (`kubectl -n dx-demo rollout restart
deployment/dx-iq-integrator`) so that it reads the new list; the `orbita-api` log shows which tools are active.

## Upgrade and uninstall

- **Upgrade**: `helm upgrade orbita oci://ghcr.io/europesip/charts/hcl-dx-orbita --version <new> -n dx-shared -f
  orbita-values.yaml`. New migrations are applied at start-up; data are kept. The Script Applications are updated in
  place on their pages, and the existing pages keep their layout and the settings of each application.
- **From 3.x to 4.0**: the default is now ÓRBITA's own site (`pages.mode: site`) and the theme becomes a copy of
  Simple; the 3.x theme (copy of Portal 8.5, same name) is migrated in place. **To keep your pages under Home, set
  `pages.mode: home`** before upgrading. With `site`, the old pages under Home stay: remove them in DX once the site is
  in use. The values `theme.damCollection`, `theme.logoAlt`, `theme.headerBackground` and `pages.layoutTemplate` are
  gone. Details: [CHANGELOG](CHANGELOG.md).
- **From 2.x to 3.0**: the assistant button now opens ÓRBITA's own assistant, which needs a LiteLLM
  (`assistant.litellm.*`). Without LiteLLM, keep the IQ chat with `assistant.backend: iq`, or hide the button with
  `none`. The notifications created from 3.0 are shown in each user's language; the earlier ones stay in Spanish.
- **Uninstall**: `helm -n dx-shared uninstall orbita`. The database, its Secret `orbita-db`, the Script Applications
  and the pages stay (pages may be in use); remove the pages in DX and the database in PostgreSQL if you no longer need
  them. Remove ÓRBITA from the IQ list with the same patch, without its URL. The theme (`orbita.theme`, WebDAV `OrbitaTheme`), the WCM libraries `ThemeDS` and `orbita`, the site `orbita-site` and the DAM collection `orbita` (`ÓRBITA` in 3.x) stay too.

## Repository

```
api/                    back end (Maven, Java 21, Jakarta EE 10)
  rutas.json            REST API contract: method + route → operation (used by server and interface)
  core/                 logic (com.europesip.orbita.core): operations, permissions, Flyway, demo, DX session
  rest/                 orbita-api.war: REST API (/orbita-api/v1)
  mcp/                  orbita-mcp.war: MCP server
web/                    React interface (Vite); scripts/scriptapps.mjs builds the 7 Script Applications
images/                 Dockerfiles: orbita-api (Open Liberty) and orbita-scriptapps (the built apps)
chart/hcl-dx-orbita/    Helm chart
scripts/                helpers for the labs (install, verify, register the MCP in IQ)
docs/                   illustrated manual (PDF, EN/ES), AI questions (EN/ES), functional spec, MCP and REST Client tests
```

## Development

- **Back end**: `mvn -f api/pom.xml package` (Java 21). **Interface**: `cd web && npm ci && npm run build:scriptapps`.
- **Images**: CI builds and tests both images; a push to `main` publishes `:main`, a tag `v3.1.1` publishes `:3.1.1`
  and the chart.
- **A new operation**: method in `Api.java` (or `Gastos.java`, `Comunicacion.java`, `Directorio.java`, `Documentos.java`, `Encuestas.java`), its route in `api/rutas.json`, and the interface calls
  it with `api('op', {...})`. **A schema change**: a new file `V<n>__description.sql` in `db/migration` (never edit a
  published one).

## FAQ

Typical questions about installation, cost and licence, the theme and DAM, AI (including your own sovereign AI),
languages, security, technology and services: **[FAQ](docs/faq.md)**. It also explains the two editions of HCL DX
(traditional on WebSphere, and DX Compose, cloud native), why we recommend DX Compose and why ÓRBITA uses Script
Applications and not Java portlets.

## Licence

ÓRBITA is **free and open source software** under the **[MIT licence](LICENSE)**: you may use, copy, **modify**,
distribute and sell it, also for commercial purposes and in your own products, keeping the copyright and licence
notice. Third-party components keep their own licences: see [NOTICE](NOTICE).

**Attribution:** any copy or redistribution of this code, modified or not (also when it is reworked with AI tools), must keep the copyright notice (`Copyright (c) 2026 EUROPESIP`) and the MIT licence text.

## Contact and services

**Everything you need is here**: the complete source code, the Helm chart and the installation procedures. You can
install and run ÓRBITA on your own, with no obligation.

If you would like some help, EUROPESIP, the team behind ÓRBITA, offers **optional** services around it:

- **Getting started**: installation on your environment, a review of your prerequisites and values, and a first
  hand-over session for your team.
- **Customisation and branding**: your corporate identity, new features, your own rules (holiday policy, expense
  limits, approval flows) and integration with your DX theme.
- **Integrations** with your corporate systems: Microsoft Teams, CRM, HR and payroll, ERP, reporting and metrics, your
  own databases or AI models.
- **Upgrades and support**: new ÓRBITA, HCL DX and HCL DX IQ versions, and support with an agreed response time.
- **Packs of hours** for any of the above, used whenever you need them.

📧 [info@europesip.com](mailto:info@europesip.com) · 🌐 [www.europesip.com](https://www.europesip.com)

Copyright © 2026 EUROPESIP.
