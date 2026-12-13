## 1. Implement the Change

- [x] 1.1 Delete the `latency_median` and `latency_max` entries (name lines included) from `src/esp32-c3-supermini--esphome/freezer-implant.yaml`.
- [x] 1.2 Delete the same two entries from `src/esp32-c3-supermini--esphome/freezer-implant-wroom.yaml`.
- [x] 1.3 Update `src/esp32-c3-supermini--esphome/README.md` (entity table, ~line 110): mark the two sensors as opt-in, not in the shipped YAMLs. Leave the component and `sensor.py` unchanged.
- [x] 1.4 Update the bring-up checklist in `docs/dev-boards/esp32-wroom-32/README.md` (~line 60): say to add the two sensors to a test YAML first.

## 2. Verify and Wrap Up

- [x] 2.1 Run `esphome config` on both YAMLs; both validate.
- [x] 2.2 Flash over the air; confirm in HA that the two entities are gone and the other diagnostics still update.
- [x] 2.3 In HA, delete the two orphaned entities (they show as unavailable) under the Freezer-implant device.
