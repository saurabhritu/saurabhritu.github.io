---
title: "NanoVib: What I Learned Building an End-to-End Vibration Monitor"
subtitle: "A shaking breadboard, two radios, three codebases, and the unglamorous bugs that turned a prototype into a working system."
date: 2026-12-30
draft: false
description: "From a Zephyr edge node to BLE Mesh, MQTT, and a Flutter app: lessons from building NanoVib, an industrial vibration monitor."
image: "images/nanovib-overview.jpg"
categories: ["Embedded Systems", "IoT"]
tags: ["nanovib", "zephyr", "esp-idf", "ble-mesh", "flutter", "mqtt"]
readingTime: 10
---

Somewhere between the first valid accelerometer reading and the first MQTT ping that made it all the way back, NanoVib stopped being a firmware exercise and became a systems problem.

NanoVib is an end-to-end industrial vibration monitor. An nRF52840 edge node measures vibration, computes useful health metrics on-device, and exposes them over BLE and Bluetooth Mesh. An ESP32-S3 gateway bridges that Mesh fleet to Wi-Fi and MQTT. A Flutter app connects directly to a node for live diagnostics or to the cloud for fleet-wide monitoring.

The premise is simple. A motor, pump, or fan rarely fails without warning; it usually gets louder, rougher, or starts vibrating at a telling frequency first. If a small node can measure that locally, an operator gets a useful signal without shipping raw high-rate waveforms to a server.

Over the last stretch of December, I took NanoVib from board bring-up to a live, cross-stack demo. Here is what I built, what broke, and what I would carry into the next revision.

## What NanoVib actually does

| Piece | What runs there | What it does |
| --- | --- | --- |
| Edge node | Arduino Nano 33 BLE Sense Rev 2 (nRF52840), Zephyr v4.5.0 | Samples the BMI270, computes velocity metrics and an FFT spectrum on-device, serves BLE GATT, publishes Mesh health |
| Gateway | Seeed XIAO ESP32-S3, ESP-IDF v6.0 | BLE Mesh node and relay, RAM fleet cache, GATT Fleet Bridge, Wi-Fi station, MQTT bridge |
| Companion app | Flutter (Android/iOS) | Direct BLE live charts, spectrum, sensors, and configuration; BLE and MQTT fleet views |

The processing chain on the node is deliberately compact. At the defaults, the BMI270 is sampled at 400 Hz, a 128-point Hann-windowed FFT runs on-device, and the bins are converted to velocity in mm/s following the ISO 10816 approach. From that, the firmware derives RMS velocity, peak frequency and amplitude, crest factor, band energies, and a 63-bin spectrum for the diagnostic screen. The default warning and critical thresholds are 2.8 mm/s and 7.1 mm/s. A simulated bearing-wear mode injects a synthetic fault through the same DSP path, which let me exercise alerts without a failing machine on my desk.

From there, data can travel two ways:

- **Direct BLE GATT.** The phone connects to `NanoVib` for live telemetry, on-demand spectrum and sensor data, and encrypted configuration reads and writes. A first encrypted access triggers implicit SMP pairing.
- **Mesh to gateway to MQTT.** The node publishes compact health to group `0xC001`. The gateway caches the fleet in RAM, publishes health JSON over MQTT, and exposes a GATT Fleet Bridge called `NanoVib-GW`. A ping can travel from MQTT to the gateway, across Mesh to a node, and back again.

Of course, that is the clean diagram. The real work was making each arrow survive contact with silicon.

<figure style="margin: 1.75rem 0;">
  <img src="/blog/nanovib-experience/images/nanovib-node.jpg" alt="Arduino Nano 33 BLE Sense Rev 2 on a breadboard">
  <figcaption style="margin-top: 0.6rem; text-align: center; font-family: var(--font-mono); font-size: 0.75rem; color: var(--clr-text-muted);">The edge node: an Arduino Nano 33 BLE Sense Rev 2 on the bench.</figcaption>
</figure>

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1.25rem; margin: 1.75rem 0;">
  <figure style="flex: 0 1 250px; margin: 0;">
    <img src="/blog/nanovib-experience/images/nanovib-app-live.jpg" alt="NanoVib Flutter app live monitoring screen showing RMS velocity and a critical alert during simulated bearing wear">
    <figcaption style="margin-top: 0.6rem; text-align: center; font-family: var(--font-mono); font-size: 0.75rem; color: var(--clr-text-muted);">Live monitoring during a simulated bearing-wear run.</figcaption>
  </figure>
  <figure style="flex: 0 1 250px; margin: 0;">
    <img src="/blog/nanovib-experience/images/nanovib-app-fleet.jpg" alt="NanoVib Flutter app cloud fleet screen showing a gateway heartbeat and a remote node over MQTT">
    <figcaption style="margin-top: 0.6rem; text-align: center; font-family: var(--font-mono); font-size: 0.75rem; color: var(--clr-text-muted);">Cloud fleet view: a gateway heartbeat and a remote node over MQTT.</figcaption>
  </figure>
</div>

## Six lessons from the bring-up

Most of what I learned came from the parts that did not work the first time. Six of them stood out.

### 1. Bring up one layer at a time

Before touching interrupts or BLE, I wanted one trustworthy accelerometer reading. That first step still caught two board-specific details: the Rev 2 uses the BMI270 rather than the older LSM9DS1, so the Zephyr target has to include `@rev2/nrf52840/sense`, and the stock driver rejected `sensor_sample_fetch_chan(..., SENSOR_CHAN_ACCEL_XYZ)` with `-ENOTSUP`. Switching to `sensor_sample_fetch()` did what I needed.

The data-ready interrupt was less cooperative. It produced one sample and then went quiet. Rather than patch a vendor driver during bring-up, I moved acquisition to a 400 Hz `k_timer` ISR that wakes a dedicated thread to do the I2C read. That kept blocking bus traffic out of the ISR and produced a steady stream: 399–400 Hz, zero drops, and 64 of 128 ring slots in use. I could revisit the interrupt path later without holding up the rest of the project.

The lesson: when a low-level piece misbehaves, isolate it, choose a boring workaround, and keep moving. A clean abstraction you can replace later beats a heroic fix that stalls the whole build.

### 2. Measure with the right clock

At one point every DSP measurement was exactly 305 µs. Suspiciously exact. Zephyr's default timing was ticking at 32,768 Hz, about 30.5 µs per tick, so the timer could only report the DSP work in coarse steps; 305 µs was 10 ticks, not ten independent measurements.

Switching to the Cortex-M4F's DWT cycle counter gave the real picture: roughly 287–290 µs per 128-point frame at 400 Hz. That is about 0.09% of the 320 ms frame period, with plenty of room left for acquisition and radio work. The point was not that the DSP was fast; it was that my measurement tool was too blunt to tell me anything useful. Use a stopwatch that can resolve the thing you are timing.

### 3. On a shared radio, bytes are a budget

Mesh health started as an 11-byte struct. Add the 3-byte vendor opcode and the Access PDU became 14 bytes, too large to go out unsegmented. The gateway rejected it with `No multi-segment message` and `mesh tx err -16`. I packed the same information into 8 bytes by bit-packing state flags and keeping a rolling `uint8_t` sequence counter with wrap-safe gap accounting. Now the whole Access PDU is 11 bytes and goes out in one shot. `mesh_protocol.h` is byte-for-byte identical in the Zephyr and ESP-IDF trees.

That was only half the radio story. The ESP32-S3 has one 2.4 GHz radio shared between Wi-Fi and BLE Mesh. The gateway connects Wi-Fi first, uses modem sleep and balanced coexistence, and pauses Mesh GATT Proxy while its own GATT Fleet Bridge is advertising. A button press toggles that bridge. None of this was an afterthought; it shaped both the protocol and the gateway's behavior.

<figure style="max-width: 300px; margin: 1.75rem auto;">
  <img src="/blog/nanovib-experience/images/nanovib-gateway.jpg" alt="Seeed XIAO ESP32-S3 gateway with an external BLE antenna on a breadboard">
  <figcaption style="margin-top: 0.6rem; text-align: center; font-family: var(--font-mono); font-size: 0.75rem; color: var(--clr-text-muted);">The gateway: a Seeed XIAO ESP32-S3 with an external BLE antenna.</figcaption>
</figure>

One item is still a prototype shortcut: the vendor model uses the Bluetooth SIG test Company ID `0xFFFF`. ESP-IDF v6.0 treats that value specially in its vendor-model lookup, which forced a workaround that writes the group address directly into the model's group array. It works on the bench, but it has to become an assigned Company ID before anything real ships.

### 4. Integration bugs live between the components

The first full cross-stack run was a good day. A node's health made it through Mesh, into the gateway, out over MQTT, and into the app. A ping sent from MQTT reached the node and came back in 76 ms. Then I looked at the fleet list and saw duplicate gateway heartbeats and an `rx` counter that incremented twice for every message. The gateway was receiving its own Mesh broadcast and treating it as a remote node. One guard, `if (src == g_primary_addr) return;`, fixed the duplication.

The same class of bug showed up around GATT. When the phone negotiated a small MTU, fleet notifications that did not fit were skipped, not fragmented. The app now falls back to reading the snapshot every three seconds when notifications stop. Threshold validation was another split: GATT, Mesh, MQTT, and the app's sliders each accepted slightly different ranges. Sharing a struct header guarantees layout, not behavior. The edges between components are where the real contract lives.

### 5. The bench is physical, and so is the network

Two incidents from the same week are worth remembering. The first: while handling the board, I covered the APDS9960 proximity sensor for five seconds. That was the factory-reset gesture. It wiped the node's NVS and Mesh provisioning, which meant re-provisioning it as `0x0007` instead of `0x0006`. I disabled proximity reset by default and documented it. A feature that sounds convenient on paper is a hazard when the sensor is easy to cover.

The second was RF and infrastructure. Raising the node's BLE TX power to +8 dBm moved the observed RSSI from roughly -78 to -84 dBm up to -69 to -70 dBm. Then the public MQTT broker I had been using began hanging on CONNECT. The firmware was fine; the service was not. I switched the defaults, bumped the app's preference key so existing installs would pick up the new host, and added a 12-second connect timeout, a cancel action, and a real status line.

By that point the gateway had run through a 4.5-hour soak and logged more than 26 hours of continuous uptime before the broker switch. That number mattered more to me than a successful demo. A demo works while you are watching; a system works when you are not.

### 6. Document the sharp edges

The code is only half of what makes a prototype useful to the next person, and the next person is usually me in a month. The wiki is my attempt to make the current state legible: architecture, GATT characteristic map, Mesh opcodes, MQTT topics, provisioning steps, and a troubleshooting page with dated bench notes. More importantly, it separates what is implemented, what is dormant, and what is planned.

That distinction kept me honest. The local HTTP dashboard file is not compiled or called. Zero calibration is saved to NVS but not yet applied in the DSP path. Mesh health omits the frequency-out-of-band flag. The fleet caches are RAM-only. There is no OTA, no account system, and `nano-ctrl` is still a placeholder. The default MQTT broker is public and unencrypted, and telemetry and command characteristics are not authenticated.

None of that makes the prototype a failure. It makes it a prototype. Writing down the sharp edges is how you keep them from surprising someone, including yourself.

## What works today, and what is next

At the last recorded bench run, the live path worked: node `0x0007` health reached the gateway and MQTT, the app's cloud fleet view showed gateway and node status, and the Flutter checks were clean with zero analyzer issues and 13 passing tests. Firmware verification is still manual—builds, serial logs, and soak runs—which is another thing to change.

The next steps are ordered by risk, not novelty:

1. **Security baseline.** Move off the test Company ID, make TLS and authenticated MQTT the default deployment, protect command and configuration writes on GATT, and decide who is allowed to change thresholds.
2. **One set of rules.** Apply zero offsets in the DSP path, propagate the out-of-band flag into Mesh health, replace substring MQTT parsing with a real JSON parser, and validate thresholds the same way everywhere.
3. **Build the control plane.** Turn `nano-ctrl` into the user-account and fleet-dashboard web app, with broker ingestion and persistence. Keep it out of the real-time safety path.
4. **Operations.** Add signed OTA updates, persistent fleet history, battery and power telemetry, and proper push or local notifications.

## What I am taking away

Building NanoVib reinforced a lesson I keep relearning: embedded systems are rarely hard because one function is hard. They are hard because each layer is locally reasonable and slightly wrong about the layer next to it. The fixes are usually small—a shorter payload, a source-address filter, a better clock—but finding them requires being able to see across the whole stack.

The most satisfying moment was not a green build. It was shaking the breadboard, watching RMS velocity jump in the app, and knowing that the number had crossed a static ring buffer, a CMSIS-DSP FFT, BLE GATT, Bluetooth Mesh, an ESP32-S3, Wi-Fi, MQTT, and Flutter without losing its meaning. That is the part of edge engineering I enjoy: the feedback loop is physical.

NanoVib is still a prototype, but it is a real one—running on real boards, with real failure modes and, thanks to the wiki, a map of both.

The code and documentation live at [saurabhritu/nanovib](https://github.com/saurabhritu/nanovib) and the [NanoVib wiki](https://github.com/saurabhritu/nanovib/wiki).
