<p align="center">
  <img src="docs/images/hero.png" alt="CubeSat LoRa: IMU telemetry over a 433 MHz LoRa link, shown live in 3D" width="100%">
</p>

<p align="center">
  <img alt="LoRa 433 MHz" src="https://img.shields.io/badge/LoRa-433%20MHz-222222?style=flat-square">
  <img alt="Raspberry Pi Pico 2 W" src="https://img.shields.io/badge/tx-Pico%202%20W-222222?style=flat-square">
  <img alt="Arduino UNO R4" src="https://img.shields.io/badge/rx-Arduino%20R4-222222?style=flat-square">
  <img alt="Processing" src="https://img.shields.io/badge/ui-Processing-222222?style=flat-square">
</p>

<p align="center">
  <b>A bench telemetry chain for a CubeSat: attitude and environment data sent over LoRa and drawn as a live 3D model.</b><br>
  Pico 2 W transmitter, Arduino R4 receiver, Processing ground screen.
</p>

---

## Why this exists

Before a CubeSat flies, the team has to trust the path from sensor to ground screen: the IMU reads correctly, the packet survives the radio, and the people watching can tell at a glance whether the satellite is stable. This project builds that path end to end on the bench, with parts a student team can buy.

## How it works

![NGIMU and BMP280 into a Pico 2 W, over LoRa to an Arduino R4, then to a Processing UI. Diagram by the author.](docs/images/architecture.png)

1. **Sense.** An x-io NGIMU streams Euler angles and quaternions over UART at 115200 baud. A BMP280 adds temperature and pressure over I²C.
2. **Pack.** A Raspberry Pi Pico 2 W fills one `TelemetryPacket` struct and sends it as raw bytes.
3. **Transmit.** LoRa at 433 MHz, spreading factor 7, 500 kHz bandwidth, coding rate 4/5, 20 dBm. 20 packets per second while the IMU is healthy, 5 per second if it goes quiet for more than a second.
4. **Receive.** An Arduino R4 with a LoRa module unpacks the struct and prints a CSV line with RSSI and SNR appended.
5. **Show.** A Processing sketch reads the serial port and rotates a 3D CubeSat model, with live graphs for attitude, temperature and pressure.

## Features

**One small packet.** Nine floats and a status byte, sent as a raw C struct.

![Packet layout: nine 4 byte floats, one status byte, three bytes of padding. Diagram by the author.](docs/images/packet.png)

Sending the struct directly keeps the code short, and it works here because both ends are 32 bit little endian ARM chips with the same alignment. Moving the receiver to a different architecture would need an explicit, packed format.

**Radio settings that fit the rate.** At 20 Hz each packet has 50 ms of air. Time on air for this 40 byte payload, from the Semtech formula:

![Time on air by spreading factor against the 50 ms budget. Diagram by the author.](docs/images/airtime.png)

SF7 uses about 21 ms, so the link has room to spare. Higher spreading factors would add range but cannot keep up with 20 Hz: SF9 already needs about 67 ms per packet. Longer range would mean a lower packet rate.

**Status you can see.** Green LED: heartbeat at 2 Hz. Yellow LED: short blink on each transmission. Status bits in every packet: b0 means the NGIMU is healthy, b1 means the BMP280 is.

**Ground UI controls.** Mouse to rotate, scroll to zoom, and keys to toggle panels: `q` quaternion or Euler mode, `e` Euler graph, `u` quaternion graph, `t` temperature, `p` pressure, `a` attitude indicator, `g` grid, `d` debug, `r` reset camera, `s` screenshot.

## Quickstart

1. **Transmitter.** Open `NGIMU-Pico2W-LoRa-Sender/` in Arduino IDE 2 with the Raspberry Pi Pico board package. Install the `LoRa` (Sandeep Mistry) and `Adafruit BMP280` libraries. Wire LoRa to SPI (MISO 16, MOSI 19, SCK 18, CS 17, RST 21, DIO0 20), the NGIMU to UART1 (GP8, GP9), and upload.
2. **Receiver.** Open `R4-LoRa-Receiver/` for the Arduino R4 (SS 10, RST 9, DIO0 2) and upload. The serial monitor at 115200 shows:
   ```
   Roll,Pitch,Yaw,QuatW,QuatX,QuatY,QuatZ,TempC,Pressure(Pa),TimeDiff(ms),RSSI,SNR
   ```
3. **Ground UI.** Open `IMU_UI/IMU_UI.pde` in Processing 4, pick the receiver's serial port from the printed list, and run.

## Repository layout

```
NGIMU-Pico2W-LoRa-Sender/   Pico 2 W firmware, NGIMU OSC/SLIP decoder (x-io)
R4-LoRa-Receiver/           Arduino R4 receiver, CSV output with RSSI and SNR
IMU_UI/                     Processing 3D visualiser, CubeSat .obj model
```

## Limitations and next steps

- No checksum or sequence number in the packet, and the LoRa payload CRC is not enabled (`LoRa.enableCrc()` is a one line fix). Corrupted packets can reach the UI, and lost ones only show up in `TimeDiff`.
- Raw struct transfer ties both ends to the same architecture.
- Bench and short range tests only. A link budget for orbit distances would need a different radio setup and a much lower data rate.

## Credits

Built by Teerathap Yaisungnoen. NGIMU decoding uses x-io Technologies' OSC99 library.

## License

MIT, as originally stated for this project. A `LICENSE` file still needs to be added.
