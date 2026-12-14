# ohos-power-bridge

跨平台 x86 电源桥接层：上层对接 OpenHarmony powermgr，下层对接 Linux 内核 PM core 与 ACPI，中间做能力探测与分派。

当前状态：骨架阶段，官方仓基准锁定 `OpenHarmony-6.0-Release`（commit `73f3eefd4fd233057e0090581bd75ec7d33ffafc`）。

本仓库不含硬件特定配置，机型差异见 `platforms/` 与 quirk 表。
