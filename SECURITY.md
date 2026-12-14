# Security

## What module protection does

The component gives the fingerprint module its own password and address and
checks them before it trusts the module. This detects a module that was
replaced, moved from another device, or reset, because such a module can't
authenticate.

It is not cryptographic hardware attestation. Someone who gets the password
and address from a trusted device, or who controls the device itself, can get
past it. Keep your devices physically secure and your ESPHome API encryption
key private.

The password and address reach the device over ESPHome's encrypted native API
when they're needed. They are never part of the YAML, the build output or this
repository.

## Reporting a vulnerability

Please report security problems privately, through **Report a vulnerability**
on this repository's Security tab, not in a public issue. Describe the problem
and how to reproduce it, and include the release tag you used.

Never include API encryption keys, Wi-Fi credentials, module passwords,
fingerprint data or full Home Assistant diagnostics in a report.
