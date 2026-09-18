# FireServiceRota / BrandweerRooster Extended for Home Assistant

**Current release candidate: `1.1.0-rc.2`**

**Extended maintainer:** Bernd Edelijn

FireServiceRota Extended is an extended Home Assistant integration for
FireServiceRota / BrandweerRooster.

This repository is a fork of the original
`cyberjunky/home-assistant-fireservicerota` integration by
Ron Klinkien / Cyberjunky and contributors.

The original integration and its core design remain credited to the upstream
project. The `extended` branch is maintained independently and adds broader
BrandweerRooster API support while keeping existing functionality compatible
where practical.

> **Safety notice**
>
> Home Assistant is an additional information and automation layer.
> Do not use this integration, a dashboard, TTS or push notification as the
> only emergency alerting method.
>
> Official pager, app, P2000 and/or other approved alerting channels remain
> leading.

---

## What Extended adds

FireServiceRota Extended adds or expands support for:

- real-time incidents through the existing WebSocket connection;
- REST enrichment of incidents;
- live `new` and `update` triggers;
- restart/reload protection;
- multiple simultaneous incidents;
- unique incident history;
- operational incident duration;
- multi-station memberships;
- per-station duty / availability;
- global Do Not Disturb state;
- dynamic task and alert-group resolution;
- per-membership incident responses;
- own acknowledged / rejected response information;
- dynamic crew requirements and skill coverage;
- individual crew assignments when exposed by the API;
- fast staffing refresh shortly after dispatch;
- assignment-finalized events;
- pager discovery and pager-message support;
- task-change tracking through `previous_task_ids` and `new_task_ids`.

No specific station, user, membership, vehicle or local task mapping is
hardcoded in the integration.

---

# Installation

The current release candidate is available from the `extended` branch.

Copy:

```text
custom_components/fireservicerota
