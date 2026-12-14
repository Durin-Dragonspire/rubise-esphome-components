# Releases

## fingerprint-grow-v4.0.0

| | |
|---|---|
| Component version | `4.0.0` |
| Runtime-control ABI | `2` |
| Firmware/Home Assistant status handshake | `2` |
| Generated contract revision | `4` |
| Tag commit | `a7ad773bf05f98fd2df351218f5245216316e88e` |
| Tested with | ESPHome 2026.11.3, ESP32 |

The first release in this repository: ESPHome's `fingerprint_grow` component
with module protection, verified matches, enrollment tracking, inventory
reporting and stricter communication with the module. The
[README](README.md#what-it-adds) explains each one.

### Control methods

RUBISE Home Alarm calls these from the YAML it generates. Use them in your own
lambdas only if you build the provisioning flow yourself.

| Method | What it does |
|---|---|
| `rubise_provision(password, address, replacement, recovery)` | Starts protecting a module with a new password and address. |
| `rubise_advance(password, address, replacement, recovery, stage)` | Runs the next step of provisioning. |
| `rubise_verify(password, address)` | Checks that the module answers to the expected password and address. |
| `rubise_verify_pending_match(password, address, finger_id)` | Confirms a match from the last few seconds, once, after verifying the module. |
| `rubise_reset_security(password, address)` | Returns the module to its factory password and address. |
| `rubise_refresh_inventory()` | Reads the module's capacity, security level and occupied slots. |
| `rubise_last_result()`, `rubise_security_state()` | The result of the last operation and the protection state. |
| `rubise_capacity()`, `rubise_security_level()`, `rubise_occupied_slots()`, `rubise_module_address()` | The module's inventory and current address. |

### License

GPL-3.0, with a `NOTICE` that credits ESPHome and keeps its MIT notice for the
Python files that come from ESPHome.
