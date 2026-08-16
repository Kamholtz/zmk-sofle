# Upstream ZMK / Miryoku compatibility

This branch is intended for use as an external ZMK module by
Kamholtz/miryoku_zmk.

It retains the Eyelash Sofle HWMv2 shield but removes dependencies
introduced for the Cormoran/DYA firmware stack.

Target stack:

- upstream ZMK
- Zephyr 4.1+
- nice_nano//zmk
- eyelash_sofle_left / eyelash_sofle_right shields
- Nice!View
- Miryoku
- official ZMK Studio

DYA-specific battery history and runtime configuration modules are
intentionally not required.

Changes relative to `main`:

- `eyelash_sofle_left.overlay` / `eyelash_sofle_right.overlay`: removed
  `behaviors/battery_history_request.dtsi` and
  `input/processors/runtime-input-processor.dtsi` includes.
- `eyelash_sofle_left.conf` / `eyelash_sofle_right.conf`: removed
  Kconfig symbols provided only by the Cormoran/DYA modules
  (`ZMK_BLE_MANAGEMENT*`, `ZMK_RUNTIME_INPUT_PROCESSOR*`,
  `ZMK_SETTINGS_RPC*`, `ZMK_RUNTIME_SENSOR_ROTATE*`,
  `ZMK_BATTERY_HISTORY*`, `ZMK_SPLIT_RELAY_EVENT`); undefined symbols
  abort the upstream Zephyr Kconfig stage. Standard upstream symbols
  (normal battery reporting, Studio, pointing, displays, encoders) are
  untouched.

`config/west.yml` (the standalone DYA build manifest) is deliberately
left unchanged; it is not consumed when this repository is used as an
external module.
