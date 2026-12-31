# Mobile CRM

![Odoo 20.0](https://img.shields.io/badge/Odoo-20.0-714B67) ![License LGPL-3](https://img.shields.io/badge/license-LGPL--3-blue) ![Version 20.0.1.0.0](https://img.shields.io/badge/version-20.0.1.0.0-informational)

> Opportunities of salespeople in the MobileDoo app: pipeline by stage, notes after a meeting, next step.

Odoo 20 addon of [MobileDoo](https://github.com/MobileDoo) (`mobile_crm`).

## Overview

Sales opportunities in the MobileDoo app: a salesperson works their pipeline by stage, logs a note after a meeting and schedules the
next step in a few taps; team leaders follow their team's pipeline.

## Features

- **My opportunities**, **Follow up** (mine with no next activity or an overdue one) and **Team pipeline** (the teams the user
  leads; every team for sales managers).
- **Stage chips** above the list with counts per stage (won stages last), filtering by stage or by `won`. Only open opportunities
  are listed by default; lost ones are archived by Odoo.
- The real `crm.lead` form with its statusbar, **Won** and **Lost** buttons (including Odoo's lost-reason wizard) and quotation creation.
- Create an opportunity.
- **Log a note and schedule the next activity** from any record (`/form/note`): an internal log note plus an Odoo activity
  (call, meeting, e-mail, to-do) assigned to the caller, idempotent through `client_id`.
- Card fields: expected revenue, probability, stage, priority and the state of the next activity (`overdue`, `today`, `planned`).

## Requirements

| | |
|---|---|
| Odoo | 20.0 (Community or Enterprise) |
| Odoo modules | `crm` |
| MobileDoo addons | [`mobile_connector`](https://github.com/MobileDoo/mobile_connector/tree/20.0) (same branch) |
| Client | the [MobileDoo](https://github.com/MobileDoo) app for Android and iPhone |

This branch targets **Odoo 20** only; use the branch of your Odoo version.

## Installation

```bash
git clone --branch 20.0 https://github.com/MobileDoo/mobile_crm.git
git clone --branch 20.0 https://github.com/MobileDoo/mobile_connector.git
# add the cloned folders to addons_path in odoo.conf, then:
odoo -d <database> -i mobile_crm --stop-after-init
```

The addon is the `mobile_crm/` folder at the root of the repository, so the repository folder itself can go on `addons_path`.

`auto_install` is set: Odoo installs `mobile_crm` by itself as soon as all its dependencies are installed, so putting the folders on `addons_path` and updating the Apps list is enough.

To upgrade after pulling a newer version: `odoo -d <database> -u mobile_crm --stop-after-init`.

### Full installation guide

Step by step, from the modules to the phones: server configuration, rights, home screens per role, push notifications and an acceptance checklist. [Installation guide](https://mobiledoo.pages.dev/install/) ([PDF](https://mobiledoo.pages.dev/install/MobileDoo-00-Installation-Guide.pdf)), also in Vietnamese: [Hướng dẫn cài đặt](https://mobiledoo.pages.dev/install/vi/).

### User guide

How each person uses the app day to day, one chapter per role (employees, managers, salespeople, warehouse, drivers, field service, factory). For `mobile_crm`, read chapter **3.4 Salespeople**: [User guide](https://mobiledoo.pages.dev/guide/#s3-4) ([PDF](https://mobiledoo.pages.dev/guide/MobileDoo-User-Guide.pdf)), also in Vietnamese: [Hướng dẫn sử dụng](https://mobiledoo.pages.dev/guide/vi/) ([PDF](https://mobiledoo.pages.dev/guide/MobileDoo-Huong-dan-su-dung.pdf)).

### Video guides

Short videos of the web and the mobile app, with English and Vietnamese subtitles, in the YouTube playlist [MobileDoo User guide](https://www.youtube.com/watch?v=KxSjWSjO9VM&list=PLKy9BYKGzR5w).

## Get the app and the guides

| Android | iPhone | Video guides | User guide |
|---|---|---|---|
| ![QR code of MobileDoo on Google Play](mobile_crm/static/description/google-play-qr.png) | ![QR code of MobileDoo on the App Store](mobile_crm/static/description/app-store-qr.png) | ![QR code of the video guides on YouTube](mobile_crm/static/description/youtube-qr.png) | ![QR code of the MobileDoo user guide](mobile_crm/static/description/user-guide-qr.png) |
| [MobileDoo on Google Play](https://play.google.com/store/apps/details?id=com.mobiledoo&hl=en) | [MobileDoo on the App Store](https://apps.apple.com/app/id6825443302) | [Playlist on YouTube](https://www.youtube.com/watch?v=KxSjWSjO9VM&list=PLKy9BYKGzR5w) | [User guide](https://mobiledoo.pages.dev/guide/) |

Scan a code with the camera of the phone, or open its link.

Open the app, scan the QR code of *Settings › Mobile* in Odoo (or type the server address) and sign in with your Odoo account.

## How it works

| Endpoint | Request | Response |
|---|---|---|
| `/records/crm/list` | `{"scope": "mine" \| "followup" \| "team", "stage_id"?: id \| "won", "query"?, "offset"?, "limit"?}` | Cards with `expected_revenue`, `company_currency`, `probability`, `stage_id`, `priority`, `activity_state`, next activity summary |
| `/crm/stages` | `{"scope"}` | `{"stages": [{id, name, count, is_won}], "open", "won"}` for the chips |
| `/form/note` (core) | `{"model", "id", "body"?, "activity"?: {type, date, summary?}, "client_id"?}` | `{message_id, activity_id}` |

### Capabilities

| Capability | Granted when |
|---|---|
| `view` | member of `sales_team.group_sale_salesman` and may read `crm.lead` |
| `create` | as `view`, and may create `crm.lead` |
| `team` | team leader, sales manager, or member of the *see all leads* group |

The home tiles `crm_mine`, `crm_followup` and `crm_team` and the tab *Opportunities* follow these capabilities.

## Security

No groups, ACLs or data are added. The signed-in user's CRM access rights and record rules decide what is listed or changed; note
and activity creation requires write access to the record, as on the web.

## Extending

Change scopes with `_mobile_domain(scope, params)` or the base domain `_base_domain`, the stage chips with `_mobile_stages`, and defaults
of a new opportunity with `_mobile_new_context()` on `mobile.crm.service`. Extra fields come from *Mobile App > Extra Fields*.

## Contributing

Issues and pull requests are welcome. Open pull requests against the branch of the Odoo version you are fixing (this one is `20.0`) and
keep the change inside the `mobile_crm/` folder.

These repositories are published from MobileDoo's development repository, which remains the source of truth. A merged pull request is
taken back there, and the branches of the other Odoo versions are updated by the maintainers, so a fix is usually welcome even if you can
only test it on one version. `README.md` and `LICENSE` are generated at each release; changes to them are not carried back.

## License

LGPL-3: see [LICENSE](LICENSE).
