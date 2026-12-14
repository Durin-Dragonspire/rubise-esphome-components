# RUBISE ESPHome Components

ESPHome components used by [RUBISE Home Alarm](https://rubise.eu/), an alarm
system for Home Assistant. They work in any ESPHome configuration, and RUBISE
Home Alarm can generate that configuration for you.

| Component | What it is | Current release |
|---|---|---|
| [`fingerprint_grow`](#fingerprint_grow) | Grow fingerprint readers with a protected module | `fingerprint-grow-v4.0.0` |

## fingerprint_grow

An extended version of ESPHome's
[`fingerprint_grow`](https://esphome.io/components/fingerprint_grow/) component
for the Grow fingerprint readers that ESPHome supports. Everything the original
does still works: enrolling, matching, deleting, LED control, the sensing pin
and power saving. On top of that, it adds what an alarm system needs.

### What it adds

- **Module protection.** The fingerprint module gets its own random password
  and address. The device then notices a module that was swapped or tampered
  with and can't authenticate. Provisioning runs in recoverable steps and
  survives a power cut or an interrupted address change.
- **Secrets stay out of the YAML.** The password and address are sent to the
  device over ESPHome's encrypted native API when they're needed. They are
  never written into the configuration.
- **Verified matches.** A match is confirmed only after the device has checked
  the module's password and address, and each match can be confirmed once,
  within a few seconds.
- **Enrollment tracking.** The enroll action takes an `enrollment_id`, so Home
  Assistant knows which request a result belongs to, and failures come with a
  specific reason.
- **Inventory.** The device reports the module's capacity, security level and
  occupied slots.
- **Stricter communication.** Malformed or unexpected replies from the module
  are rejected instead of misread.

### Add it to a device

The easiest way is RUBISE Home Alarm's ESPHome YAML Builder: it generates the
whole device configuration, including this component, and handles provisioning
from Home Assistant.

To add it by hand, put this in the device's YAML:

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
The protection features are controlled through the component's `rubise_*`
methods, for example `rubise_verify`; [RELEASES.md](RELEASES.md) lists them.

Always pin a release tag, never a branch. A published tag never changes, so a
device builds exactly the same code every time.

The first build downloads the component from GitHub. For a device without
internet access, copy the `components/fingerprint_grow` folder of a release
into your ESPHome configuration folder and use a `local` source instead:

```yaml
external_components:
  - source:
      type: local
      path: components
    components:
      - fingerprint_grow
```

### Releases and upgrading

[RELEASES.md](RELEASES.md) describes each release: what changed, its protocol
versions, and whether readers need a new flash. Each release includes a
`manifest.json` with the SHA-256 checksum of every file, so you can check that
what you build is what was published.

To upgrade, let RUBISE Home Alarm generate the YAML again, or change `ref` to
the new tag. Read the release notes first.

## Security

[SECURITY.md](SECURITY.md) explains what module protection does and doesn't
protect against, and how to report a vulnerability.

## Support

See [SUPPORT.md](SUPPORT.md).

## License

[GPL-3.0](LICENSE). The `fingerprint_grow` component is a modified version of
ESPHome's `fingerprint_grow` component. [NOTICE](NOTICE) gives the attribution
and keeps ESPHome's MIT notice for the Python files that come from ESPHome.
