# FireServiceRota / BrandweerRooster Extended for Home Assistant

**Current stable release: `1.3.0`**

FireServiceRota Extended is a Home Assistant integration for FireServiceRota / BrandweerRooster with additional support for richer incident data, multi-station memberships, staffing information, optional P2000 enrichment and station availability control.

This repository is a fork of the original `cyberjunky/home-assistant-fireservicerota` integration by Ron Klinkien / Cyberjunky and contributors.

The original integration and its core design remain credited to the original project. The `extended` branch is an independent extension.

> Home Assistant is an additional information and automation layer. Do not use it as your only emergency alerting method. Official pager, app, P2000 and/or other approved alerting channels remain leading.

---

## What's new in 1.3.0

Version `1.3.0` promotes the field-tested beta / release-candidate line to stable.

Main additions compared with 1.2.0:

- station availability / paraat-niet-paraat control;
- verified read-back after availability changes;
- improved multi-station and membership handling;
- richer incident response and staffing information;
- optional P2000 via ether using RTL-SDR / MQTT;
- P2000 online + ether timing comparison;
- stricter P2000 correlation and stale-match cleanup;
- Home Assistant Assist and CarPlay examples;
- spoken active-incident and historical-incident summaries.

See the full [1.3.0 release](https://github.com/bjedelijn/home-assistant-fireservicerota/releases/tag/v1.3.0).

---

# Main entities

Typical Dutch installations can expose:

```text
sensor.incidents
sensor.actieve_incidenten
sensor.incidenthistorie
sensor.pager
sensor.mobiele_apparaten
sensor.p2000_status