Zeker. Ik heb de huidige **1.3.0 stable docs** erbij gepakt en op basis daarvan een nieuwe `Home.md` gemaakt die beter aansluit op wat nu daadwerkelijk in de integratie zit.

Je kunt onderstaande inhoud rechtstreeks als **Wiki Home** gebruiken:

```markdown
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
```

Multi-station installations can additionally expose station-specific duty entities and incident-response switches.

Exact entity IDs depend on Home Assistant naming, language and the stations/groups returned by BrandweerRooster.

---

# Station availability / paraat

FireServiceRota Extended 1.3.0 can create temporary station availability exceptions through:

```yaml
fireservicerota.set_station_availability
```

Availability is written to the dynamically discovered **station membership**.

No station or membership IDs are hard-coded in the integration.

## Supported periods

```text
next_schedule_change
1h
2h
4h
8h
custom
```

Example:

```yaml
action: fireservicerota.set_station_availability
data:
  station_id: 123
  available: false
  mode: next_schedule_change
response_variable: result
```

`next_schedule_change` means the end of the current effective roster interval for that station membership.

The end time is based on the roster and does not depend on whether the requested state is paraat or niet paraat.

## Verified write

After writing the schedule exception, the integration refreshes the membership duty state.

The action response includes fields such as:

```text
previous_available
actual_available
confirmed
status_changed
start_time
end_time
```

`confirmed` is only true when the refreshed BrandweerRooster duty state matches the requested value.

This makes it possible to give reliable feedback from:

- dashboards;
- scripts;
- Home Assistant Assist;
- Siri;
- Apple CarPlay.

---

# Multi-station support

The integration dynamically discovers the authenticated user's memberships.

This can include:

```text
own_stations
own_affiliations
own_incident_affiliations
```

A user can therefore belong to more than one station or other organizational group without requiring fixed IDs in the integration.

Station availability writes remain intentionally limited to actual station memberships.

---

# Incident responses

Where supported by BrandweerRooster, Extended exposes per-membership incident response information.

This includes whether the authenticated user has responded to an incident and whether the response counts as responding.

Incident response switches can submit acknowledged/rejected responses.

Newly created response switches are disabled by default in the Home Assistant entity registry.

Public dashboard examples intentionally avoid exposing response-write buttons by default.

---

# Staffing and crew information

Incident snapshots can contain normalized staffing data.

Useful fields include:

```text
crew_requirements
crew_summary
own_responses
own_response
own_responding
own_assignment
```

A compact `crew_summary` can include:

```text
sufficient
responding_count
assigned_member_count
reserve_responding_count
individual_assignments_available
staffing_source
```

## Responding count

`crew_summary.responding_count` is the normalized number of unique responding memberships.

This can be useful for dashboards and spoken incident summaries.

Example:

```text
7 mensen hebben opkomen aangegeven.
```

## Own assignment

Typical assignment fields include:

```text
assigned
skill_codes
task_names
assignments
```

Do not assume that:

```text
assigned == false
```

means that someone is reserve.

Always check:

```text
crew_summary.individual_assignments_available
```

first.

If individual assignments were not supplied by the API, the integration deliberately leaves exact assigned/reserve counts unknown.

---

# Active incidents and history

Typical sensors:

```text
sensor.actieve_incidenten
sensor.incidenthistorie
```

Both can expose an `incidents` attribute containing normalized incident snapshots.

Historic snapshots preserve useful fields such as:

```text
crew_summary
own_response
own_responding
own_assignment
p2000_enrichment
resolved_tasks
responses_by_station
```

The integration preserves normalized staffing and response data across Home Assistant restarts where it was already known.

---

# Staffing refresh

Shortly after a new or updated incident, Extended performs faster REST refreshes to capture later responses and assignments.

Approximately:

```text
every 10 seconds for about 100 seconds
```

After that, active incident REST refreshes are throttled to approximately:

```text
120 seconds
```

When the short observation period finishes, the integration can fire:

```text
fireservicerota_assignment_finalized
```

This event is useful for automations that need a more settled staffing snapshot.

---

# Historical staffing backfill

Older retained incidents may not yet contain normalized staffing fields.

A manual opt-in service is available:

```yaml
action: fireservicerota.backfill_history_staffing
data:
  incident_id: "1234567"
```

The service only enriches historic snapshots when the source API still exposes the required data.

It is intentionally not run automatically for all history.

---

# P2000 enrichment

For Dutch BrandweerRooster installations, Extended can optionally enrich incidents with P2000 data.

P2000 enrichment is disabled by default.

It does not affect FireServiceRota UK installations.

## P2000 online

The online provider can continuously collect recent P2000 messages and correlate them with BrandweerRooster incidents.

Confirmed P2000 information can include:

```text
units
unit_details
station_hints
sources
source_timing
highest_fire_scale
highest_hv_scale
highest_ibgs_scale
highest_grip
escalation_timeline
```

Six-digit appliance numbers are treated conservatively.

For dashboards and automations prefer:

```text
p2000_enrichment.units
```

rather than arbitrary six-digit numbers from raw incident text.

---

# P2000 via ether / RTL-SDR

Version 1.3.0 also supports an optional local P2000 source via RTL-SDR / MQTT.

Source choices can be:

```text
P2000 online
P2000 via ether
P2000 online + ether
```

The default MQTT attributes topic used by the Cyberjunky RTL-SDR add-on is:

```text
homeassistant/sensor/p2000_rtlsdr/2005/attributes
```

If another sensor ID or MQTT topic is used, configure the corresponding topic in the integration options.

RTL-SDR reception remains supplementary and does not replace official alerting.

---

# Online versus ether timing

When both providers observe the same practical alert, Extended can retain both source events and group them into one practical event.

Useful diagnostics are exposed through:

```text
sensor.p2000_status
```

This can include:

```text
last_event
recent_events
last_practical_event
recent_practical_events
source_labels
```

Arrival deltas can include:

```text
ether_to_online
ether_to_bwr
online_to_bwr
```

Use locally observed arrival timestamps when comparing latency.

Do not infer real latency solely from provider timestamps with limited timestamp precision.

---

# P2000 matching safeguards

1.3.0 uses stricter correlation rules.

Strong evidence such as:

- appliance/callsign;
- postcode;
- city;
- street;
- location reference;
- coordinates;

takes precedence over generic incident wording.

A known P2000 city that conflicts with the BrandweerRooster incident can cause a match to be rejected.

Previously attached enrichment can also be revalidated so stale false-positive matches are automatically removed.

---

# Home Assistant Assist

Home Assistant Assist can be used as a front end for FireServiceRota automation logic.

A useful pattern is:

```text
Assist prompt
    ↓
conversation automation
    ↓
central Home Assistant script
    ↓
FireServiceRota action
    ↓
BrandweerRooster read-back
    ↓
set_conversation_response
```

This means spoken feedback can depend on the refreshed BrandweerRooster state rather than only on whether an API POST returned successfully.

Example spoken response:

```text
Gramsbergen is nu niet paraat tot 14:45.
```

---

# Apple CarPlay

The Home Assistant Companion app supports Assist prompts in CarPlay Quick Access.

Useful examples include:

```text
Brandweer Gramsbergen paraat
Brandweer Gramsbergen niet paraat
Brandweer Hardenberg paraat
Brandweer Hardenberg niet paraat
Brandweer actieve melding
Brandweer laatste melding
```

A CarPlay Assist prompt can call the same central logic used by dashboards and normal Home Assistant Assist.

This avoids maintaining separate logic for CarPlay.

## Example architecture

```text
Dashboard
     \
Assist ----> central FireServiceRota script
     /
CarPlay
```

For availability changes, use the action response and read-back confirmation before announcing success.

---

# Spoken incident information

Incident attributes can also be used to build concise Assist responses.

An active incident response can include:

```text
Prio 1.
Woningbrand Stationsstraat.
Opkomst: TS 04-2333.
7 mensen hebben opkomen aangegeven.
Je hebt opkomen aangegeven.
Je bent ingedeeld als manschap.
```

A historical response can include:

```text
De laatste melding was 29-09 om 17:08.
Prio 2.
OMS brandmelding ...
Opkomst: TS 042333.
10 mensen hebben opkomen aangegeven.
Jij hebt opkomen aangegeven.
```

Only announce assignment information when:

```text
crew_summary.individual_assignments_available
```

shows that individual assignment data is actually available.

---

# Mobile-device diagnostics

For BrandweerRooster Netherlands, Extended exposes a selected privacy-safe subset of mobile-device information.

This can include:

```text
platform
model
OS version
app version
enabled
alert_notifications_enabled
network
battery level
last_heartbeat_at
```

Sensitive identifiers such as push tokens, UUIDs, IMEI and serial numbers are deliberately not exposed through the Home Assistant sensor.

---

# Pager support

Extended retains pager discovery and status support.

Pager-related information depends on what the FireServiceRota / BrandweerRooster API exposes for the authenticated account.

Pager messaging is write-capable and should be used carefully.

---

# Local incident lifecycle overrides

The integration provides local-only incident lifecycle actions:

```text
fireservicerota.mark_incident_closed
fireservicerota.reopen_incident
```

These only affect Extended's local operational interpretation.

They do **not** close or reopen the incident in BrandweerRooster.

---

# Privacy

Incident data can contain operational and location-sensitive information.

Before sharing logs, screenshots or issue reports, remove:

- private addresses;
- personal names;
- account IDs;
- membership IDs unless required;
- device identifiers;
- tokens/passwords;
- exact coordinates unless required;
- historic incident exports;
- unrelated Home Assistant household information.

---

# Installation / updating

The integration currently targets:

```text
pyfireservicerota==0.0.49
```

Stable development is maintained on:

```text
extended
```

Current stable release:

```text
1.3.0
```

After updating the integration, restart Home Assistant so the manifest, services and entities are reloaded.

---

# Documentation

Repository documentation:

- Getting started
- Incident automations
- Incident lifecycle and history
- Crew staffing and assignments
- Dashboard examples
- Station availability / paraat
- CarPlay / Siri availability
- iPhone critical alerts
- Privacy and safety
- Complete automation examples

Repository:

https://github.com/bjedelijn/home-assistant-fireservicerota

Stable release:

https://github.com/bjedelijn/home-assistant-fireservicerota/releases/tag/v1.3.0

---

# Credits

FireServiceRota Extended is based on the original Home Assistant FireServiceRota integration by Ron Klinkien / Cyberjunky and contributors.

Extended development and maintenance:

**Bernd Edelijn**
```