# Vendored HDMI-CEC component

Repository: https://github.com/Palakis/esphome-native-hdmi-cec

Commit: `c86e4714b4ad34c49ca82f42db476f5e26d0ab80` (main, fetched 2026-09-05).

Local changes include the following patches and removal of trailing whitespace.

- `hdmi_cec.cpp`: INPUT_MODE_FLAGS uses FLAG_INPUT without FLAG_PULLUP because the PCB supplies an external CEC pull-up. Original open-drain output-low behavior remains.
- `hdmi_cec.h`: `get_setup_priority()` is `const override` to match ESPHome 2026.8.2 and retain the intended hardware setup priority.
- `cec_decoder.cpp`: explicitly cast vendor ID to unsigned int for its `%x` format, removing a type-format mismatch on Xtensa.
- `__init__.py`: explicitly declare `synchronous=False` for `hdmi_cec.send`, preserving ESPHome's conservative default and removing its missing-declaration warning.

Retain LICENSE when redistributing. The upstream license identifies runtime C++ as GPLv3 and Python/other files as MIT.
