![RUBISE Home Alarm: the crest, a penguin in red holding a ruby inside a gold-edged shield, beside the name](images/banner.webp)

# RUBISE ESPHome Components

The ESPHome components used by [RUBISE Home Alarm](https://rubise.eu/), an alarm
that runs inside Home Assistant. RUBISE can write the ESPHome configuration for
you, and the components also work in **any ESPHome configuration** of your own.

[![Current release: fingerprint-grow-v4.0.0](https://img.shields.io/badge/Release-fingerprint--grow--v4.0.0-650E28)](RELEASES.md)
[![Tested with ESPHome 2026.12.3](https://img.shields.io/badge/Tested%20with-ESPHome%202026.12.3-650E28)](https://esphome.io/)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-650E28)](LICENSE)
[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-Support-650E28?logo=buymeacoffee&logoColor=white)](https://buymeacoffee.com/durindragoo)

[Fingerprint readers](#fingerprint-readers) ·
[Add it to a device](#add-it-to-a-device) ·
[Upgrading](#upgrading) ·
[Security](#security) ·
[Support](#support) ·
[License](#license) ·
[Releases](RELEASES.md) ·
[Website and documentation](https://rubise.eu/)

There is one component so far:

| Component | What it is for | Current release |
| --- | --- | --- |
| [`fingerprint_grow`](#fingerprint-readers) | Grow fingerprint readers, with protection against a swapped module | `fingerprint-grow-v4.0.0` |

## Fingerprint readers

Most fingerprint modules store fingerprints in numbered slots inside the module
itself. If someone replaces the module with a similar one, the fingerprints saved
in the new one can be accepted as valid.

This is an extended version of ESPHome's own
[`fingerprint_grow`](https://esphome.io/components/fingerprint_grow/) component,
made to prevent that. It supports the same Grow readers, and everything the
original does still works: enrolling, matching and deleting fingerprints, the LED,
the sensing pin and power saving.

### Protecting the module

During setup the module gets its own **random password and address**. A module that
was swapped, reset or moved from another device doesn't answer to them, so the
device can tell that it's not the same one.

Setup runs in small steps. If the power goes out or the address change is
interrupted, it can **recover** and continue.

The password and address are **never written in the YAML**. They are sent to the
device over ESPHome's encrypted native API when they're needed.

### Checking each match

When a finger matches, the device can check the module's password and address before
the match counts. Each match can be confirmed **only once**, and only within
five seconds.

### Enrolling and slots

The enroll action accepts an `enrollment_id`, so Home Assistant knows which request
a result belongs to. If enrollment fails, you get the **specific reason**.

The device also reports the module's capacity, its security level and which slots
are in use. Malformed or unexpected replies from the module are rejected.

## Add it to a device

### With RUBISE

The easiest way is the **YAML Builder** in RUBISE's ESPHome Manager. It writes the
whole configuration for the device, including this component. After you flash the
device, you set up the module's protection from Home Assistant.

![The YAML Builder in RUBISE's ESPHome Manager, with an entrance keypad, an RF receiver and a garage status display](images/esphome-builder.webp)

### By hand

Add this to the device's YAML:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/Durin-Dragonspire/rubise-esphome-components.git
      ref: fingerprint-grow-v4.0.0
    components:
      - fingerprint_grow
    refresh: never
```

Then configure `fingerprint_grow` as described in
[ESPHome's documentation](https://esphome.io/components/fingerprint_grow/).

This alone **doesn't turn the protection on**. Your configuration has to call the
component's `rubise_*` methods to set up the module and check each match, for
example `rubise_verify_pending_match`. They are listed in
[RELEASES.md](RELEASES.md#control-methods).

Always use a **release tag** in `ref`, never a branch. A published tag doesn't
change, so the device is always built from the same code.

### Without internet access

The first build downloads the component from GitHub. If your ESPHome can't reach
the internet, copy the `components/fingerprint_grow` folder of a release to
`components/fingerprint_grow` in your ESPHome configuration folder, and use this
instead:

```yaml
external_components:
  - source:
      type: local
      path: components
    components:
      - fingerprint_grow
```

## Upgrading

Read the [release notes](RELEASES.md) first. They say what changed, which protocol
versions the release uses and whether readers need to be flashed again.

Then generate the YAML again in RUBISE, or change `ref` to the new tag, and flash
the device.

Each release includes a `manifest.json` with the **SHA-256 checksum** of every
component file, so you can check that your copy is the one that was published.

## Security

The protection detects a different module. It can't stop someone who already has the
password and address, or who controls the device itself. [SECURITY.md](SECURITY.md)
explains the limits and how to report a vulnerability privately.

## Support

[SUPPORT.md](SUPPORT.md) lists what to check before you open an issue and what to
include in it.

## License

The components are free software under the [GPL-3.0](LICENSE). `fingerprint_grow` is
a modified version of ESPHome's component. [NOTICE](NOTICE) gives the attribution
and keeps ESPHome's MIT notice for the Python files that come from ESPHome.
