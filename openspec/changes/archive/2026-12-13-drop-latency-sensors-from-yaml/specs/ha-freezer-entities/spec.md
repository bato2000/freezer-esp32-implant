## MODIFIED Requirements

### Requirement: Transmit control and diagnostics
The device SHALL expose:
- a configuration switch **Bus transmit**: on after every boot; turned off by the operator or automatically on an echo
  mismatch;
- diagnostic entities for the start-up state (`waiting`, `handshake`, `startup`, `running`) and the counters for CRC
  errors, echo mismatches and missed slots.

The shipped YAMLs (`freezer-implant.yaml`, `freezer-implant-wroom.yaml`) SHALL NOT list the reply-latency sensors: both
values flip between neighbouring numbers (e.g. 477/478) and made about 15,500 recorder rows a day, roughly 60 % of all
rows in the home setup, with no day-to-day use.

#### Scenario: Auto-disable visible
- **WHEN** the board detects an echo mismatch
- **THEN** the Bus transmit switch turns off in Home Assistant, and the echo-mismatch counter goes up

#### Scenario: Boot
- **WHEN** the board boots
- **THEN** Bus transmit is on, without any action in Home Assistant

#### Scenario: No latency entities from the shipped YAMLs
- **WHEN** the device is flashed with `freezer-implant.yaml` or `freezer-implant-wroom.yaml` and connects to Home Assistant
- **THEN** no `Reply latency median` or `Reply latency max` entity is created

## ADDED Requirements

### Requirement: Reply latency opt-in for bring-up
The `freezer_bus` sensor platform SHALL keep the `latency_median` and `latency_max` options (median and maximum answer
latency in µs over the last 64 answers), so a developer can re-enable them in a test YAML to check the 250-600 µs reply
window.

#### Scenario: Test YAML with latency sensors
- **WHEN** a YAML lists `latency_median` and `latency_max` under `sensor: - platform: freezer_bus` and is flashed
- **THEN** both sensors are published as before
