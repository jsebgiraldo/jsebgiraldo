<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Eye diagram of a real NRZ signal with jitter, under the title Embedded systems that keep working in the field." src="assets/banner-light.svg" width="100%">
</picture>

# Juan Sebastian Giraldo Duque

Senior embedded systems engineer based in Colombia. I build connected devices end to end: C/C++ firmware on microcontrollers, Yocto-based embedded Linux, wireless stacks, and the test and production tooling around them. I also build tooling that lets AI agents take part in that work without an unrestricted shell: command allowlists, audit logs and verified firmware updates.

### How the pieces fit

```mermaid
flowchart TB
    AI(["AI agents over MCP"])
    subgraph STACK["Device to cloud"]
        direction LR
        MCU["MCU<br/>STM32 · ESP32 · nRF"] --> FW["Firmware<br/>Zephyr · FreeRTOS"]
        FW --> RF["Radio<br/>BLE · Thread · LTE-M"]
        RF --> EDGE["Edge<br/>Yocto · OpenWrt"]
        EDGE --> CLOUD["Cloud<br/>LwM2M · MQTT"]
    end
    AI -. "build · flash · test · manage routers" .-> STACK
```

### What I work with

- **Microcontrollers:** STM32, ESP32 (ESP-IDF), Nordic nRF52/nRF91, Silicon Labs EFR32, TI CC1352, Microchip PIC
- **Firmware & RTOS:** C, C++, Zephyr, FreeRTOS, bare-metal, MCUboot and OTA updates, low-power design
- **Embedded Linux:** Yocto (custom BSPs, kernel drivers, U-Boot, wic images), Debian images, OpenWrt, NVIDIA Jetson
- **Connectivity:** BLE, Thread / OpenThread, Matter, Wi-Fi HaLow, Wi-SUN, LTE-M / NB-IoT, MQTT, CoAP / LwM2M, DLMS/COSEM
- **Imaging & tools:** USB UVC thermal cameras, GStreamer, Qt, Python, Docker, CI/CD

### Selected projects

**AI agents on real hardware**

- **[openwrt_ssh_mcp](https://github.com/jsebgiraldo/openwrt_ssh_mcp)**: MCP server that lets an AI assistant inspect and manage OpenWrt routers and an OpenThread border router over SSH, behind a command allowlist and an audit log. Firmware uploads are checked with SHA-256 and `sysupgrade -T` before flashing.
- **[embedded-IA](https://github.com/jsebgiraldo/embedded-IA)**: prototype of a multi-agent pipeline that runs ESP-IDF build, flash, QEMU tests and diagnostics through an MCP server, with an LLM that proposes fixes for compiler errors.

**Smart metering (M.Sc. research)**

- **[ami-lwm2m-node](https://github.com/jsebgiraldo/ami-lwm2m-node)**: Zephyr firmware and fleet tooling for ESP32-C6 smart-metering nodes: DLMS/COSEM over RS-485, LwM2M over OpenThread, reporting to ThingsBoard Edge.
- **[Tesis-app](https://github.com/jsebgiraldo/Tesis-app)**: thesis workspace with ESP32-C6 LwM2M firmware (Anjay), a Python DLMS/COSEM reader and bridge, and Docker stacks for ThingsBoard, ThingsBoard Edge and Leshan.
- **[dlms-multi-meter-bridge](https://github.com/jsebgiraldo/dlms-multi-meter-bridge)**: concurrent DLMS/COSEM meter acquisition published to ThingsBoard over MQTT.
- **[OpenThread-LwM2M](https://github.com/jsebgiraldo/OpenThread-LwM2M)**: LwM2M client for ESP32-C6 over OpenThread, built on Anjay.

### Research

M.Sc. in Industrial Automation, Universidad Nacional de Colombia. Thesis: *Design and Experimental Evaluation of a Multiprotocol Edge-Centric IoT Architecture for Advanced Metering Infrastructure (AMI)*.

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/jsebgiraldo)
