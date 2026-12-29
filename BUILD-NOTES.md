# Build notes

Unofficial build of [lrehmann/atoto-adb-via-wifi](https://github.com/lrehmann/atoto-adb-via-wifi)
(MIT) for **Allwinner T3L / Android 8.1 FYT-based car head units**.

It binds the FYT vendor service `com.syu.ms/app.ToolkitService` and asks it to start
`adbd` on TCP 5555 — no root, no boot-image patching. Install the APK, open
**"ATOTO Wi-Fi ADB"**, and the top line says **FYT ToolkitService: FOUND / NOT FOUND**.
FOUND → enable, then `adb connect <head-unit-ip>:5555`. NOT FOUND → this firmware
does not expose the service.

Only the build toolchain was changed from upstream (no code changes):
Gradle 8.14.4, Android Gradle Plugin 8.13.2, `compileSdk 36`, `minSdk 23`.

**Caveat:** the FYT IPC is reverse-engineered and verified by upstream only on an
ATOTO S8 (Android 10). On other firmware it either works or the bind cleanly fails
and does nothing. Use only on a trusted network; disable ADB when done.
