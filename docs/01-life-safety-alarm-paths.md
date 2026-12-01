# 01 Life-safety alarms: two paths to the phone (1 Dec 2026)

**Principle: a life-safety device sounds locally regardless of anything else, and the head-end's only job is to tell someone. That notification must not depend on a single cloud. Each reporting path is monitored, and each path is proven end to end with the device's own test button.**

![Gas/CO detector in the plant room](images/control-room-gas-co-alarm-2026-12-01.jpg)

## The plant-room gas/CO detector
| | Cloud path | Local path |
|---|---|---|
| How it reaches Home Assistant | the vendor's cloud integration | direct LAN protocol (device key obtained once from the vendor's developer portal; kept in secrets, never published) |
| Alarm states | CO, gas | CO, gas, alarm state, CO and gas levels (ppm) |
| Self-test visible? | no: the app's "test" never reaches the integration | yes: the physical test button sets a dedicated self-test flag |
| Offline alert | no data for 30 min | no data for 30 min |

**One automation covers both paths.** It alerts on CO or gas from **either** path, and says which path reported and the levels. It also gives:
- an "all clear" when the alarm ends;
- a separate "path offline" and "path back" per path;
- a "test button seen" message from the local self-test flag.

It runs queued, so simultaneous events aren't dropped.

**Proven 1 Dec 2026:** the physical test button → device → local path → Home Assistant → phone notification.

**Lessons:**
- **The phone app's test proves only the vendor's own push.** It never reached the Home Assistant integration. Only the physical button exercises the whole chain.
- **The two paths expose different data.** Map the data points before relying on either one.
- **Level scaling:** read the units on the first non-zero reading against the device's own display before alerting on ppm thresholds.

## Smoke/CO alarms off the network
One mains smoke/CO alarm dropped off Wi-Fi after the mesh was rebuilt. It still worked as an alarm, but nothing reported it.
- **What didn't work:** the setup app copied Wi-Fi details from a working alarm, and the add failed repeatedly.
- **What did:** releasing the alarm's DHCP reservation, a full power cycle (off its base, backup batteries out), then adding it again with the Wi-Fi details entered by hand.
- **Afterwards:** the integration matched it back to its existing entities by serial number. Its battery voltage stayed "not provided" until its next self-check.

**Principles:**
- **Alert on connectivity loss** for life-safety devices, not only on alarms.
- **Treat a reservation or binding change as a change.** Test the device's network path afterwards.
- **Track device end-of-life dates.** These alarms are due for replacement in July 2027, and the product line is discontinued, so the replacements need planning.
