# StickC Plus SE Sentry firmware

This build combines the T-Lite-Lite Sentry branch with changes for StickC Plus SE. The SE has no accelerometer: internal IMU initialization and automatic orientation are disabled, and the display stays in landscape. Sentry starts off and can be enabled in the settings.

Build with `pio run -e release` using PlatformIO and Python 3.10–3.13. The tested build used Espressif32 6.12.0, Arduino-ESP32 2.0.17, M5Unified 0.3.1, M5GFX 0.3.1 and ArduinoJson 7.4.3. The 2026-12-01 application image had SHA-256 `b5acc77031bb4fcfefdc34d54befab330ff2ba2792e3fda600ac8e75fcbbbb8a`.

That build was flashed to an ESP32-PICO-D4 and its written hashes verified. Physical display and Sentry functionality have not yet been verified; the serial device disconnected during the post-flash check.
