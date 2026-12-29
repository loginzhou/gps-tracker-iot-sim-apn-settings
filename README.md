# IoT SIM APN & SMS Setup Guide for GPS Trackers

APN setup by SMS command for common cellular GPS trackers, vehicle telematics units and dash cams using a [Quanqiu IoT](https://www.globallotsim.com) Global IoT SIM.

> **APN:** most Quanqiu IoT SIMs use the APN `mobile` with no username or password. Some plans use a different APN. Always use the APN printed on the delivery sheet that came with your SIMs. Command formats also vary by firmware version, so check your tracker's manual if a command is not accepted.

## Quick links
- Website: [globallotsim.com](https://www.globallotsim.com)
- Guide: [IoT SIM for GPS trackers and fleet dash cams](https://www.globallotsim.com/iot-sim-for-gps-trackers-and-fleet-dash-cams/)

---

## Before you start

1. Insert the SIM with the tracker powered off.
2. Make sure the SIM can receive SMS if you configure by SMS. Ask your account manager whether SMS is enabled on your plan.
3. Send the commands from a phone to the SIM's number (MSISDN).

## 1. Concox / Jimi (GT06N and similar)

```text
APN,mobile#        set the APN
SERVER,0,<your-server-domain-or-ip>,<port>,0#   point the tracker to your platform
PARAM#             read back the current settings
```

## 2. Teltonika (FMB / FMC series)

Teltonika SMS commands start with the SMS login and password, separated by spaces. With no login or password set, start the message with **two spaces**:

```text
  setparam 2001:mobile
  setparam 2002:
  setparam 2003:
  getparam 2001
```

`2001` is the APN, `2002` the APN username and `2003` the APN password.

## 3. Coban (TK103 and similar)

The default password is usually `123456`:

```text
apn123456 mobile
```

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Tracker replies to SMS but never shows online | APN spelling; server address and port; data roaming enabled |
| No SMS reply | SMS enabled on the SIM; correct number; tracker powered and registered |
| Online, then offline after days | Data limit or SIM suspension; check usage in the connectivity management platform |

## Related tools and guides

- [IoT data usage calculator](https://www.globallotsim.com/iot-data-usage-calculator/) — estimate monthly data per device and per fleet ([source](https://github.com/loginzhou/iot-data-usage-calculator))
- [IoT SIM for GPS trackers: 30 MB plans, pooled data and APN setup](https://www.globallotsim.com/gps-tracker-sim/)
- [Do GPS trackers need a SIM card?](https://www.globallotsim.com/what-sim-card-does-a-gps-tracker-need-network-size-and-plan-checks/) — which trackers need one, matching the module's network and slot size, and preparing the SIM (PIN, APN, ICCID record)
- [GPS tracker reporting intervals and keep-alive timers](https://www.globallotsim.com/iot-sim-for-gps-tracker-reporting-intervals-and-keep-alive-timers/) — firmware settings that drive monthly data
- [GPS tracker not connecting to the network](https://www.globallotsim.com/iot-sim-for-gps-trackers-not-connecting-to-network-sim-and-apn-causes/) — SIM activation, APN, 2G/3G support, roaming permission and used-up data, with AT command checks and two swap tests
- [LTE-M GPS trackers: battery life, PSM and eDRX](https://www.globallotsim.com/iot-sim-for-lte-m-gps-trackers-battery-life-and-network-settings/) — why reporting less often barely helps, and which network timers to check per country
- [2G and 3G shutdowns for GPS trackers](https://www.globallotsim.com/iot-sim-for-gps-trackers-after-2g-3g-shutdown-migration-and-sms-continuity/) — finding 2G-only units, LTE Cat-1/LTE-M replacements, SMS on LTE
- [4G GPS trackers for seniors and personal safety](https://www.globallotsim.com/iot-sim-for-4g-gps-trackers-for-elderly-and-personal-safety/) — what an SOS button needs from the SIM (data, VoLTE voice, SMS), fallback tests with 2G/3G disabled and monthly data
- [OBD GPS trackers for vehicles](https://www.globallotsim.com/iot-sim-for-obd-gps-trackers-plug-in-vehicle-tracking-and-data-use/) — ignition detection, parked battery drain and a monthly data budget for plug-in trackers
- [4G GPS trackers for motorcycles and e-bikes](https://www.globallotsim.com/iot-sim-for-motorcycle-and-bike-gps-trackers-theft-alerts-and-wired-power/) — theft alert timing, wired power with a backup cell, SMS on LTE and data for alarm bursts

## License

MIT
