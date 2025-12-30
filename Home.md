# Enphase EV Charger 2 (Cloud) - Home Assistant Custom Integration

[![Release](https://img.shields.io/github/v/release/barneyonline/ha-enphase-ev-charger?display_name=tag&sort=semver)](https://github.com/barneyonline/ha-enphase-ev-charger/releases)
[![Stars](https://img.shields.io/github/stars/barneyonline/ha-enphase-ev-charger)](https://github.com/barneyonline/ha-enphase-ev-charger/stargazers)
[![License](https://img.shields.io/github/license/barneyonline/ha-enphase-ev-charger)](https://github.com/barneyonline/ha-enphase-ev-charger/blob/main/LICENSE)

[![Tests](https://img.shields.io/github/actions/workflow/status/barneyonline/ha-enphase-ev-charger/tests.yml?branch=main&label=tests)](https://github.com/barneyonline/ha-enphase-ev-charger/actions/workflows/tests.yml)
[![codecov](https://codecov.io/gh/barneyonline/ha-enphase-ev-charger/graph/badge.svg?token=ichJ6LKzFK)](https://codecov.io/gh/barneyonline/ha-enphase-ev-charger)
[![Hassfest](https://img.shields.io/github/actions/workflow/status/barneyonline/ha-enphase-ev-charger/hassfest.yml?branch=main&label=hassfest)](https://github.com/barneyonline/ha-enphase-ev-charger/actions/workflows/hassfest.yml)

[![Quality Scale](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbarneyonline%2Fha-enphase-ev-charger%2Fmain%2Fcustom_components%2Fenphase_ev%2Fmanifest.json&query=%24.quality_scale&label=quality%20scale&cacheSeconds=3600)](https://developers.home-assistant.io/docs/integration_quality_scale_index)
[![HACS](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz)

[![Open Issues](https://img.shields.io/github/issues/barneyonline/ha-enphase-ev-charger)](https://github.com/barneyonline/ha-enphase-ev-charger/issues)
![Development Status](https://img.shields.io/badge/development-active-success?style=flat-square)

This custom integration surfaces the Enphase IQ EV Charger 2 in Home Assistant using the same Enlighten cloud endpoints used by the Enphase mobile app and adds:

- Start/stop charging directly from Home Assistant while respecting your Manual/Scheduled/Green charge mode preferences
- Set and persist the charger's current limit, auto-clamped to the charger's supported amp range
- View plugged-in and charging state in real time, plus a charger-problem flag exposed as a status attribute
- Track live power plus last-session energy and duration without daily resets
- Inspect connection diagnostics (active interface, IP address) plus last-reported timing and reporting interval attributes

All strings (config flow, entities, diagnostics, and options) are localized in English, French, German, Spanish, and Brazilian Portuguese.

## Quick start

1. Install via HACS. See [Installation](Installation).
2. Restart Home Assistant.
3. Add the integration and sign in. See [Authentication](Authentication).
4. Select your site and chargers and finish the flow.

## Screenshots

See [Screenshots](Screenshots).

## Wiki navigation

- [Installation](Installation)
- [Authentication](Authentication)
- [Entities and Services](Entities-and-Services)
- [Options](Options)
- [Energy Dashboard](Energy-Dashboard)
- [System Health and Diagnostics](System-Health-and-Diagnostics)
- [Behaviours](Behaviours)
- [Troubleshooting](Troubleshooting)
- [Privacy and Rate Limits](Privacy-and-Rate-Limits)
- [Future Local Path](Future-Local-Path)
- [Reconfigure](Reconfigure)
- [Supported Devices](Supported-Devices)
- [Removing the Integration](Removing-the-Integration)
- [Development](Development)
- [Documentation References](Documentation-References)
- [Technical Reference](Technical-Reference)
