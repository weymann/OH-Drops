# EEBus Binding

This binding connects openHAB with devices that speak **EEBus**, an open and vendor independent interface for energy management in buildings. openHAB can be the energy manager itself, or a device controlled by one.

EEBus comes from Germany and is mainly used there, e.g. to limit the power of wallboxes and heat pumps on request of the grid operator. Parts of it are European (EN 50631) and international standards (IEC 63380 for charging stations), but outside of Europe other protocols like OpenADR or ECHONET Lite are more common. Check whether your device and your grid operator support EEBus.

## Why EEBus

Wallboxes, heat pumps and the control box behind a smart meter gateway (SMGW) offer EEBus as a common, local interface without a cloud. With this binding openHAB can take part directly, without a vendor specific binding for each device.

**Example:** the grid operator limits your house to 4200 W.

```text
Control box at the SMGW  --- limit 4200 W --->  openHAB (HEMS)  --- limit 3000 W --->  Wallbox
                                                                --- limit 1200 W --->  Heat pump
```

1. The control box sends the limit over EEBus. openHAB shows it on the Channels `lpc#limit-active` and `lpc#limit-value`.
1. Your rule decides who gets how much power, e.g. depending on the battery or the temperature in the house.
1. The binding sends the limits to the wallbox and the heat pump over EEBus. They report their power back.

The same way openHAB can limit the charging current of a vehicle, start the heat pump with surplus power, or move the start of a washer, a dryer and a dishwasher. See [HEMS](#hems-hems) for all functions.

## Read This First

- **Deleting a Thing can lose the pairing.** Create it again with the identical Thing UID, otherwise it gets a new certificate and all devices have to be paired again. See [Keep the Certificate](#keep-the-certificate).
- **The EEBus library is not fully stable yet.** The binding uses jeebus.ship and jeebus.spine, which have open issues with visible effects. See [Known Issues of jeebus](#known-issues-of-jeebus).
- **Only partly tested with real devices.** So far only the Hager Energy S10 was used, other functions were tested with simulated devices. See [Tested With](#tested-with).
- **The binding does not switch anything.** It transports limits and values. A rule has to distribute and apply a received limit. Do not rely on it as the only protection against overload, and check yourself whether your installation meets the requirements of the grid operator.
- **Set the failsafe limit.** If the connection to the grid operator or the energy manager is lost, the failsafe limit applies. Its default is 0 W. See [Thing Configuration](#thing-configuration).
- **Both sides have to trust each other.** openHAB needs the SKI of the device and the device needs the SKI of the Thing. See [Trust](#trust).
- **Prepare for debugging.** Switch on the debug log before you connect a new device. The log and the discovery result help with every problem report. See [Debugging](#debugging).

## Getting Started

**Without a device:** the [Demo](#demo) runs completely inside one openHAB, from the grid operator to the washer.

**With a device:**

1. Accept the device from the Inbox. It has to be in the same network, because devices are found with mDNS.
1. Create a `hems` Thing with a Thing ID you choose yourself, e.g. `eebus:hems:home`, and select the device, e.g. as wallbox.
1. Enter the SKI of the Thing (Thing property `localSki`) in the app or web interface of the device.

## Debugging

### Debug Log

Two loggers are important. Set them in the openHAB console:

```shell
log:set DEBUG org.openhab.binding.eebus
log:set DEBUG org.openmuc.jeebus
```

| Logger | Shows |
|--------|-------|
| `org.openhab.binding.eebus` | what the binding does: devices found, partners, received and sent limits and values |
| `org.openmuc.jeebus` | what the EEBus library does: connection, trust, and direction and type of each message, but not its content |

To see the complete content of the messages openHAB sends, use this in addition. The content of received messages is not logged by the library.

```shell
log:set TRACE org.openmuc.jeebus.spine.impl.parser.MessageParser
```

To log everything from the beginning, disable the Thing, set the levels and enable the Thing again. The messages are in `openhab.log`. The log grows quickly, so switch back afterwards with `log:set DEFAULT` and the same logger name.

For a problem report, note the time and what you did, and add the log from the start of the Thing and the [discovery result](#discovery-result) of the device. The log contains IP addresses, SKIs and device names. Check this before you publish it.

### Discovery Result

The binding stores what each connected device offers: its entities, features and use cases. The result is updated after connecting and when the device changes its structure, e.g. when a vehicle is plugged in. It is kept when the device is disconnected and after a restart of openHAB.

Use the [openHAB console](https://www.openhab.org/docs/administration/console.html) to print it as JSON:

```shell
Usage: openhab:eebus discovery - List the devices with a stored discovery result
Usage: openhab:eebus discovery [<deviceId> | <ski> | all] - Print the discovery result of one or all devices as JSON
```

`all` prints a JSON array. If `useCaseDiscovery` is missing, the device did not report its use cases.

```shell
openhab> openhab:eebus discovery
d:_n:OPHAB-DemoWallbox-0003 (SKI dd8ba427c0a449180513fbb51bf6f0bbdbf0c821, updated 2026-12-31T13:05:12Z)
openhab> openhab:eebus discovery d:_n:OPHAB-DemoWallbox-0003
{"deviceId":"d:_n:OPHAB-DemoWallbox-0003","detailedDiscovery":{"specificationVersionList": ...}
```

The JSON contains the device address, which can include a serial number. Check this before you publish it.

### Discovery Files

The EEBus library can write the same result into a file. This is switched off by default. To get the files in the log directory of openHAB, add this JVM parameter and restart openHAB:

```text
-Djeebus.logDiscoveryDirectory=<log directory>
```

| Installation | Where | Example |
|--------------|-------|---------|
| Linux package, openHABian | `/etc/default/openhab` | `EXTRA_JAVA_OPTS="-Djeebus.logDiscoveryDirectory=/var/log/openhab"` |
| Docker | environment variable of the container | `EXTRA_JAVA_OPTS=-Djeebus.logDiscoveryDirectory=/openhab/userdata/logs` |
| Windows, manual installation | before `start.bat` in the same command window | `set EXTRA_JAVA_OPTS=-Djeebus.logDiscoveryDirectory=C:\openHAB\userdata\logs` |

If `EXTRA_JAVA_OPTS` already has a value, add the parameter to it, separated by a space.

Each device gets its own file, e.g. `discovery-d__n_OPHAB-DemoWallbox-0003.json`. It is written after the device is connected and overwritten at the next connection. The file name and the content contain the device address, which can include a serial number. Check this before you publish a file.

## Keep the Certificate

Every Thing that represents openHAB has its own certificate. Its SKI is what other devices trust. The certificate belongs to the **Thing UID**, i.e. the Thing type together with the Thing ID:

| Action | Certificate | Pairing |
|--------|-------------|---------|
| Restart openHAB, disable the Thing or change its parameters | kept | kept |
| Delete the Thing and create it again with the **identical** Thing UID | kept | kept |
| Delete the Thing and create it with **another** Thing UID | new | **lost**, pair all devices again |

The UI suggests a random Thing ID. Choose an own one that you can remember, or note it before you delete the Thing. If you already created a Thing with another ID, delete it and use the old ID again: the old certificate still exists.

The certificates are stored in `$OPENHAB_USERDATA/eebus`. Include this folder in your backup and keep it secret, it contains the private keys.

## Known Issues of jeebus

The binding embeds jeebus.ship 3.4.0 and jeebus.spine 4.3.0. If you do the following in openHAB, you can notice their open issues. The times were measured with the [Demo](#demo) and a simulated device.

| If you ... | ... this happens | What helps | Issue |
|------------|------------------|------------|-------|
| disable and enable a Thing, or change its parameters | The devices are disconnected for 1 to 2 minutes, limits are not transferred meanwhile. The Thing stops slowly, because it waits up to 60 s per Heartbeat | Wait. Change all parameters before you save | [jeebus.spine #16](https://github.com/openmuc/jeebus.spine/issues/16) |
| stop openHAB | openHAB can take 30 s or longer to stop | Wait | [jeebus.spine #16](https://github.com/openmuc/jeebus.spine/issues/16) |
| switch off a device for a while | Its values become `UNDEF`. The connection comes back by itself, usually within 1 minute after the device is back. The library alone would double the waiting time up to one day, the binding limits it to 1 minute | Wait | none, the missing reconnect of [jeebus.ship #25](https://github.com/openmuc/jeebus.ship/issues/25) is solved since version 3.3.0 |

As soon as the connection to a device is lost, its values become `UNDEF` and `connected` becomes `OFF`. Limits you commanded are kept and sent again after the reconnect. Your rules have to handle `UNDEF`. See also [Known Limitations](#known-limitations).

The complete list for developers is in `docs/jeebus-todo.md`. All open issues: [jeebus.spine](https://github.com/openmuc/jeebus.spine/issues), [jeebus.ship](https://github.com/openmuc/jeebus.ship/issues).

## Tested With

| Function | Real device | Independent simulation | Between Things of this binding |
|----------|-------------|------------------------|--------------------------------|
| LPC (consumption limit) | Hager Energy S10, openHAB as Energy Guard | yes, both directions | yes |
| LPP (production limit) | no | yes, gateway to HEMS and to inverter | yes |
| MPC (power of wallbox, heat pump and inverter) | no | yes | yes, power only |
| MOI (values of an inverter), MOB (values of a battery), COB (control of a battery) | no | yes, openHAB as inverter | yes |
| MGCP (grid connection point) | no | yes | no |
| EVSECC, EVCC, EVCEM (charging) | no | yes, openHAB as wallbox, without EVSECC | yes |
| OPEV (charging current limit) | no | yes, both directions | yes |
| OSCEV (surplus charging), EVSOC (state of charge) | no | yes, both directions | yes |
| FSWG (white goods) | no | no | yes |
| OHPCF (heat pump flexibility) | no | yes, openHAB as heat pump | yes |

"Independent simulation" is a simulated device that uses another EEBus library than this binding.

Further documentation lives next to the code:

- `docs/TEST_PAIRING.md` - manual tests with a real Hager Energy S10.
- `docs/eebus-todo.md` - open work on the binding.
- `docs/SKI.md` - identity and trust, e.g. what happens if a Thing is created again.

## Supported Things

Every Thing below, except `hw-device`, is one device in the EEBus network with its own certificate and port.

### openHAB Is the Energy Manager

| Thing Type | Description |
|------------|-------------|
| `hems` | Complete energy manager (HEMS). It receives the limits and measurements of the grid operator and controls a wallbox with its vehicle, a heat pump, an inverter and up to three white goods. |

### Shadow Things: openHAB Presents Another Device

A shadow Thing presents a device **without** EEBus as an EEBus device: it sends the values of your Items to an energy manager and shows the limits it receives. A real EEBus wallbox does not need a shadow Thing, select it in the `hems` Thing instead.

| Thing Type | Description |
|------------|-------------|
| `shadow-wallbox` | Wallbox with vehicle: receives a power limit and a charging current limit per phase, reports its power and the charging data. |
| `shadow-heatpump` | Heat pump: receives a power limit, reports its power and can offer flexible power that the energy manager schedules, pauses and stops. |
| `shadow-inverter` | Inverter with PV or battery: receives a limit for its production and one for its consumption, reports its power. With a battery it also reports its values and receives a charging or discharging power. |
| `shadow-whitegoods` | Washer, dryer or dishwasher whose start the energy manager can move. |

You only have to link the Channels your device supports. The power limit and the power are sufficient for a simple device.

### Real Devices

| Thing Type | Description |
|------------|-------------|
| `hw-device` | A real EEBus device found in the network. It has no Channels and does not establish trust, it only makes the device selectable in the other Things. |

### Only for Testing

| Thing Type | Description |
|------------|-------------|
| `energy-guard` | **Only for testing purposes.** You can test sending and cancelling limits. In a real installation this is the hardware of your grid operator. |

## Thing Configuration

### Connected Devices

A selected device is trusted and connected. Enter its SKI (40 hex characters), or the Thing UID if it is another Thing of this openHAB. The list offers all known devices.

| Thing Type | Parameters | Description |
|------------|------------|-------------|
| `hems` | `gatewaySki`, `wallboxSki`, `heatPumpSki`, `inverterSki`, `washerSki`, `dryerSki`, `dishwasherSki` | The device at each place, all are optional. |
| `shadow-wallbox`, `shadow-heatpump`, `shadow-inverter`, `shadow-whitegoods` | `ski` | The energy manager. |
| `shadow-inverter` | `gatewaySki` | Meter at the grid connection point (MGCP). Only needed with a battery, and if it is not the energy manager. |
| `energy-guard` | `trustedSkis` | All devices that get the limits. |
| all others | `trustedSkis` (advanced) | Devices that may connect in addition. Their measured values are not shown, but a limit they send is applied. |

A Thing without a selected device is `ONLINE` with a hint. It already has its SKI, so you can enter it in the device first.

### Identity

| Name                  | Type | Description | Default | Required | Advanced |
|-----------------------|------|-------------|---------|----------|----------|
| `vendorCode`          | text | 5-character vendor code. Part of the SHIP ID, fixed at the first start. | - | yes | no |
| `deviceModel`         | text | Model. Part of the SHIP ID, fixed at the first start. | depends on the Thing type | yes | no |
| `serialNumber`        | text | Serial number. Part of the SHIP ID, fixed at the first start. Use another one for each Thing. | - | yes | no |
| `mdnsServiceInstance` | text | Name other devices see. | - | yes | no |
| `deviceType`          | text | SPINE device type. Not available for `shadow-whitegoods`, there it follows from `entityType`. | depends on the Thing type | no | yes |
| `entityType`          | text | SPINE Entity type. For `shadow-whitegoods` it is `Washer`, `Dryer` or `Dishwasher` and not advanced. Not available for `shadow-wallbox` and `shadow-inverter`, there it follows from the Thing. | depends on the Thing type | no | yes |
| `egEntityType`        | text | Only `hems`: Entity type presented to the wallbox and the heat pump. For the inverter it is always `CEM`, the control of a battery requires it. | `GridGuard` | no | yes |
| `deviceName`, `vendorName`, `brandName` | text | Only `shadow-wallbox` and `shadow-inverter`: manufacturer data presented to the energy manager. | `openHAB` | no | yes |
| `softwareRevision`, `hardwareRevision` | text | Only `shadow-inverter`: versions presented to the energy manager. | `1.0` | no | yes |

**The SHIP ID is fixed after the first start.** It consists of `<vendorCode>-<deviceModel>-<serialNumber>` and is stored in the Thing properties `identityVendorCode`, `identityDeviceModel` and `identitySerialNumber`. Later changes are ignored with a warning, because a real device such as the Hager Energy S10 closes the connection if the identity of a paired device changes. To change it, delete the Thing, create it again and pair the devices again.

### Failsafe

For `hems`, `shadow-wallbox`, `shadow-heatpump` and `shadow-inverter`. The values are used after every start, afterwards only the other side can change them over EEBus.

| Name                                 | Type    | Description | Default |
|--------------------------------------|---------|-------------|---------|
| `failsafeConsumptionLimitSeedWatts`  | decimal | Consumption limit in W if the connection is lost. | `0` |
| `failsafeProductionLimitSeedWatts`   | decimal | Only `hems` and `shadow-inverter`: production limit in W if the connection is lost. | `0` |
| `failsafeDurationMinimumSeedSeconds` | integer | Minimum duration of the failsafe limit in seconds. | `7200` |

**The failsafe limit also applies after every start.** The state is then 0 (Init) until the energy manager sends a limit, at most for 2 minutes. It is also 0 while the Thing is stopped or disabled. This is required by rules LPC-901/1 and LPC-906 of the specification below. `limit-active` is `OFF` in the states 0 (Init) and 3 (Failsafe), so your rules have to check `state`:

| `state` | Limit that applies |
|---------|--------------------|
| 0 Init, 3 Failsafe | `failsafe-limit-value` |
| 2 Limited | `limit-value` |
| 1 Unlimited (Controlled), 4 Unlimited (Autonomous) | none |

**Failsafe of an inverter:** both limits are 0 W by default. If the connection to the energy manager is lost, the inverter then must not produce anything and must not charge a battery from the grid. Set `failsafeProductionLimitSeedWatts` to a value your installation permits, otherwise you lose the energy of the sun.

**Failsafe duration:** the specification requires a value between 2 and 24 hours (7200 to 86400 s), see rules LPC-022/1 and LPC-022/3 in [EEBus UC TS Limitation of Power Consumption V1.0.0](https://www.eebus.org/wp-content/uploads/2023/04/EEBus_UC_TS_LimitationOfPowerConsumption_V1.0.0_public.pdf). The binding does not check this. Use a shorter `failsafeDurationMinimumSeedSeconds` only for tests, other devices may reject it or behave differently.

### Vehicle

Only for `shadow-wallbox`.

| Name                            | Type    | Description | Default |
|---------------------------------|---------|-------------|---------|
| `evMacAddress`                  | text    | MAC address of the vehicle. | `02-00-00-00-00-01` |
| `evCommunicationStandard`       | text    | `iec61851`, `iso15118-2ed1` or `iso15118-2ed2`. | `iec61851` |
| `evAsymmetricChargingSupported` | boolean | Whether the phases can be limited separately. | `true` |
| `evMinPowerWatts`               | decimal | Minimum charging power in W. | `1380` |
| `evMaxPowerWatts`               | decimal | Maximum charging power in W. | `11040` |

### Inverter and Battery

Only for `shadow-inverter`.

| Name                            | Type    | Description | Default |
|---------------------------------|---------|-------------|---------|
| `inverterType`                  | text    | `Photovoltaic` (no battery), `Battery` (no PV) or `Hybrid` (PV and battery). Without a battery the inverter offers neither MOB nor COB. | `Photovoltaic` |
| `maxProductionPowerWatts`       | decimal | Highest active power in W according to the data sheet. | `10000` |
| `maxApparentPowerVoltAmperes`   | decimal | Highest apparent power in VA according to the data sheet (advanced). | `10000` |
| `gridCode`                      | text    | Connection rule the inverter is set to, as `country;rule;year;details`. Only the rule is required, e.g. `VDE-AR-N4105` or `AT;TORD4;2016;LV` (advanced). | `VDE-AR-N4105` |
| `batteryCapacityWattHours`      | decimal | Nominal capacity in Wh. | `10000` |
| `batteryMaxChargePowerWatts`    | decimal | Highest charging power in W. A higher setpoint is rejected. | `5000` |
| `batteryMaxDischargePowerWatts` | decimal | Highest discharging power in W, as positive value. | `5000` |
| `batteryType`                   | text    | `liIon`, `leadAcid`, `redoxFlow` or `sodiumIon` (advanced). | `liIon` |

**Changing `inverterType` changes the structure of the device.** The inverter is an Entity below `PV`, `ElectricalStorage` or `PVESHybrid`, as required by the specification. Set it before you pair the Thing with an energy manager.

### Connection

All parameters are advanced.

| Name             | Type    | Description | Default |
|------------------|---------|-------------|---------|
| `port`           | integer | Port of the local server. Empty: a free port from 4713 to 4810 is assigned. | - |
| `connectToPeers` | boolean | Connect to the selected devices actively, in addition to accepting their connections. | `true` |
| `preferIpv4`     | boolean | Use IPv4 for the local server. | `true` |

Every change of a parameter restarts the connection of this Thing, see [Known Issues of jeebus](#known-issues-of-jeebus).

## Discovery

Real devices are discovered via mDNS (`_ship._tcp.local.`, SHIP 7.3.2) as soon as the binding is installed.
They appear in the Inbox without any prerequisite Thing, unless their SKI already belongs to an existing `hw-device` Thing.

Inside a running Thing the binding resolves a SPINE partner address to the SKI of the partner.
Since jeebus.ship 3.2.1 the partner address is the **SHIP ID** of the partner (for example `OPHAB-Energy Guard-0001` or `S10-492011009322`), not `ip:port` any more; the binding therefore also indexes the mDNS TXT field `id`.

## Trust

Trust is based on the SKI and necessary on both sides.

1. Select the device in the Thing, e.g. as `wallboxSki` of the `hems` Thing. The binding trusts every selected device.
1. **The device has to trust openHAB too.** Enter the SKI of your Thing (Thing property `localSki`) on the device, usually in its app or web interface. As long as one side does not trust the other, the connection stays pending and no data flows.
1. To revoke the trust, remove the device from the Thing.

Two Things in the same openHAB have to select each other as well. Use the Thing UID instead of the SKI, for example `ski="eebus:hems:home"`.
A Thing that refers to an unknown or disabled Thing is `OFFLINE` / `CONFIGURATION ERROR` and starts as soon as that Thing is available.

## Channels

### Linking Items

All values flow through Channels. There are two kinds, and they are linked differently:

- **Read-only Channels** deliver values that the EEBus device provides (measurements, limit status, state, heartbeat).
  Link them to **new Items**, which then show what the device reports.
- **Write-only (input) Channels** send values to EEBus (e.g. the Energy Guard's `limit-active`, `limit-value`, `limit-duration`).
  Link them to **existing Items** and use the **`follow` profile**. The Channel then follows every state change of that Item and sends it to EEBus.
  The intended use is forwarding values from non-EEBus openHAB Things (e.g. an inverter measurement) to EEBus without a rule.

**Currently the only write-only Channels are those of the Energy Guard (`energy-guard`), and the Energy Guard is only a simulation** (see below).
Sending measurements of a non-EEBus device to EEBus (e.g. MGCP from an inverter) is not implemented yet; MGCP and MPC are read-only (Client role).

```java
// Read-only Channel: new Item that receives what the device reports
Number:Power CS_Lpc_Limit { channel="eebus:hems:ems:lpc#limit-value" }
```

### Energy Guard: `energy-guard` - Only for Testing

**The Energy Guard is a simulation.** In a real household the Energy Guard is hardware that the grid operator controls (e.g. a control box), so openHAB would only ever act as Controllable System there.
This Thing exists to test the Controllable System side while no such hardware is available.
Do not use it as a production control path.

| Channel Group | Channel          | Type           | Description |
|---------------|------------------|----------------|-------------|
| `lpc`, `lpp`  | `limit-active`   | `Switch`       | Activates or deactivates the limit. |
| `lpc`, `lpp`  | `limit-value`    | `Number:Power` | Power limit. Offers 1234 W, 2345 W, 4200 W and 9876 W as selectable states, any other number is accepted as Watt. |
| `lpc`, `lpp`  | `limit-duration` | `Number:Time`  | Duration of validity. Never commanded: unbounded limit. |

A command on one of these channels remembers the value, echoes it as channel state and sends **one combined** LoadControl write (`isLimitActive`, `value`, `timePeriod`, using the last commanded values of the other two) to **every** bound partner.
Each partner gets its own resolved `limitId`.
A failing partner is logged and does not stop the write to the other partners.
A rejected limit is sent again after 5 s and after 65 s, because a partner rejects a limit until it has received a Heartbeat.

The Energy Guard also sends its own **Heartbeat** (every 60 s, timeout 60 s) to every partner.
The binding binds the partner's LoadControl and DeviceConfiguration features from its own entity before writing.

### Controllable System: `hems` (value consumer, read-only)

| Channel Group | Channel                     | Type           | Description |
|---------------|-----------------------------|----------------|-------------|
| `lpc`, `lpp`  | `state`                     | `Number`       | State machine: 0 Init, 1 Unlimited (Controlled), 2 Limited, 3 Failsafe, 4 Unlimited (Autonomous). |
| `lpc`, `lpp`  | `limit-active`              | `Switch`       | A limit of the paired Energy Guard is in effect. |
| `lpc`, `lpp`  | `limit-value`               | `Number:Power` | Limit value of the most recent write. Positive for consumption and production. |
| `lpc`, `lpp`  | `limit-duration`            | `Number:Time`  | Remaining duration of validity, `UNDEF` if unbounded. |
| `lpc`, `lpp`  | `failsafe-limit-value`      | `Number:Power` | Failsafe limit configured by the Energy Guard. |
| `lpc`, `lpp`  | `failsafe-duration-minimum` | `Number:Time`  | Minimum duration of the failsafe limit. |
| `lpc`, `lpp`  | `heartbeat`                 | trigger        | Fires for every Heartbeat of the Energy Guard; the event carries the heartbeat counter. |

To only receive a limit from the grid operator, create a `hems` Thing and select nothing but the Energy Guard as `gatewaySki`. `shadow-wallbox`, `shadow-heatpump` and `shadow-inverter` have the same `lpc` channels for the limit of a HEMS, `shadow-inverter` also the `lpp` channels.
The Energy Guard side (`energy-guard`) never shows the status of its partners.

A limit that was not preceded by a Heartbeat within the last 60 s is rejected in the states 0 (Init), 3 (Failsafe) and 4 (Unlimited, Autonomous). In these states the failsafe values can only be changed after a limit was accepted. Both are required by the EEBus implementation guide for LPC V1.1.0, sections 2.11 and 2.14. An energy manager has to send its Heartbeat first, then the limit.

Value processing in short: a received write changes the state machine (limit active: `LIMITED`; limit deactivated: `UNLIMITED_CONTROLLED`; no Heartbeat within the timeout: `FAILSAFE`; no limit within 2 minutes after the start: `UNLIMITED_AUTONOMOUS`); the Controllable System republishes the effective values to its SPINE feature and mirrors them into the channels.

### Monitoring: MPC and MGCP

`hems` creates these channels once the partner offers the use case. `shadow-inverter` with a battery also has the group `mgcp`. The MPC groups are `wallbox-mpc`, `heatpump-mpc` and `inverter-mpc`.
All channels are read-only.

| Channel Group | Channel                                            | Type                     | Description |
|---------------|----------------------------------------------------|--------------------------|-------------|
| `mpc`         | `power`                                            | `Number:Power`           | Total active power (positive: consumption, negative: feed-in). |
| `mpc`         | `power-phase-a`, `power-phase-b`, `power-phase-c`  | `Number:Power`           | Active power per phase. |
| `mpc`         | `energy-consumed`, `energy-produced`               | `Number:Energy`          | Total consumed / produced energy. |
| `mpc`         | `current-phase-a`, `-b`, `-c`                      | `Number:ElectricCurrent` | Current per phase. |
| `mpc`         | `voltage-phase-a`, `-b`, `-c`                      | `Number:ElectricPotential` | Phase-to-neutral voltage. |
| `mpc`         | `frequency`                                        | `Number:Frequency`       | Grid frequency. |
| `mgcp`        | `total-active-power`                               | `Number:Power`           | Total active power at the grid connection point, MGCP Scenario 2. |
| `mgcp`        | `total-feed-in-energy`, `total-consumed-energy`    | `Number:Energy`          | Total energy fed into / consumed from the grid, MGCP Scenarios 3 and 4. |
| `mgcp`        | `frequency`                                        | `Number:Frequency`       | AC frequency at the grid connection point, MGCP Scenario 7. |
| `mgcp`        | `current-phase-a`, `-b`, `-c`                      | `Number:ElectricCurrent` | Current per phase at the grid connection point, MGCP Scenario 5. |
| `mgcp`        | `voltage-phase-a`, `-b`, `-c`                      | `Number:ElectricPotential` | Phase-to-neutral voltage, MGCP Scenario 6. |
| `mgcp`        | `pv-curtailment-factor`                            | `Number:Dimensionless`   | Limit of the PV feed-in, MGCP Scenario 1. |

### HEMS: `hems`

One Thing that builds several local SPINE Entities: Monitoring (MGCP Client), Controllable System (LPC/LPP Server) and one Energy Guard each for a wallbox, a heat pump (LPC Client) and an inverter (LPC and LPP Client). Select the devices with `gatewaySki`, `wallboxSki`, `heatPumpSki` and `inverterSki`, all are optional. The Energy Guard Entities always exist, so that a device sees them before it is selected.

| Group | Direction | Meaning |
| ----- | --------- | ------- |
| `lpc`, `lpp` | read-only | Limit received from the CLS gateway (Controllable System), failsafe, state, heartbeat. |
| `wallbox-lpc` ("Wallbox - LPC") | writable | Limit sent **only** to the wallbox (`limit-active`, `limit-value`, `limit-duration`). |
| `heatpump-lpc` ("Heat Pump - LPC") | writable | Limit sent **only** to the heat pump. |
| `inverter-lpp` ("Inverter - LPP") | writable | Production limit sent **only** to the inverter. |
| `inverter-lpc` ("Inverter - LPC") | writable | Consumption limit sent **only** to the inverter, e.g. to limit the charging of a battery. |
| `inverter-moi` ("Inverter - Monitoring") | read-only | MOI: data, state and yield of the inverter, see [Inverter](#inverter-of-the-hems). |
| `inverter-mob` ("Inverter - Battery") | read-only | MOB: values of the battery at the inverter, see [Battery](#battery-at-the-inverter-of-the-hems). |
| `inverter-cob` ("Inverter - Battery Control") | writable | COB: charges or discharges the battery at the inverter, see [Battery](#battery-at-the-inverter-of-the-hems). |
| `mgcp` | read-only | Grid connection point measurements of the gateway device. |
| `wallbox-evse` ("Wallbox - EVSE") | read-only | Charging station data, EVSECC: manufacturer data, operating state, last error. |
| `wallbox-ev` ("Wallbox - EV") | read-only | Connected vehicle, EVCC: connected, communication standard, identification, manufacturer data, range of the charging power. A vehicle that is plugged in later appears after a few seconds. After it was unplugged, `connected` is `OFF` and the other values are `UNDEF`. |
| `wallbox-evcem` ("Wallbox - EV charging measurement") | read-only | EVCEM: charging power and current per phase, charged energy. |
| `wallbox-opev` ("Wallbox - Charging Current Limit") | writable | OPEV: `current-limit-phase-a/b/c` (A) and `limit-active`. A limit below `current-min` pauses charging. |
| `wallbox-oscev` ("Wallbox - Surplus Charging") | writable | OSCEV: recommended current, usually the photovoltaic surplus. Same Channels as `wallbox-opev`. |
| `wallbox-evsoc` ("Wallbox - State of Charge") | read-only | EVSOC: `state-of-charge` (%). Only if vehicle and wallbox exchange data, e.g. with ISO 15118. |
| `heatpump-ohpcf` ("Heat Pump - Flexibility") | writable | OHPCF: `power`, `state`, `pausable` and `stoppable` show the optional consumption. A command to `start-time` schedules it, `command` accepts `STOP`, `PAUSE` and `RESUME`. |

The Thing goes `ONLINE` even without any SKI; the status description then reads `Energy Guard not configured` (no gateway SKI) and/or `Neither wallbox, heat pump nor inverter configured`.

For charging with surplus, command the currents of `wallbox-oscev`, then `limit-active` ON. It is a recommendation: a vehicle does not have to follow it, and not every vehicle supports it. If nothing is detected, use `wallbox-opev`, which the vehicle has to respect. Both can be active at the same time.

The binding does not split the gateway limit. A rule reads `lpc#limit-value` and commands the Energy Guard groups, e.g. 4200 W from the gateway as 3000 W for the wallbox and 1200 W for the heat pump. In the same way it passes `lpp#limit-value` to `inverter-lpp`.

Item states in the openHAB UI are not live: press REFRESH to see the current value.

### Inverter of the HEMS

Group `inverter-moi`, all read-only. A Channel appears as soon as the inverter reports the value. The active power is in `inverter-mpc`.

| Channel | Meaning |
| ------- | ------- |
| `operating-state`, `vendor-state-code` | `normalOperation`, `standby`, `temporarilyNotReady`, `off` or `failure`, and the code of the manufacturer |
| `state-information` | Active detailed states separated by comma, e.g. `mppt,throttled` or `gridFault`. `none` if there is none. |
| `pv-availability`, `battery-availability` | `unknown`, `disconnected`, `connected`, `available` or `inOperation` |
| `grid-connection` | `unknown`, `disconnected` or `connected` |
| `yield-total`, `yield-day`, `yield-month`, `yield-year` | Energy the PV strings produced, as positive value |
| `apparent-power`, `reactive-power`, both also with `-phase-a`, `-b`, `-c` | In VA and var. Consumption of inductive power is positive. |
| `power-factor` | -1 to 1, negative for production |
| `temperature` | Temperature inside the inverter |
| `nominal-production-power`, `nominal-consumption-power`, `nominal-apparent-production-power`, `nominal-apparent-consumption-power` | Data sheet values of the inverter |
| `battery-nominal-charge-power`, `battery-nominal-discharge-power`, both also with `-min` | Data sheet values of the battery on the AC side |
| `battery-charge-power-max`, `battery-discharge-power-max` | Highest AC power the battery can use |
| `battery-time-to-charge-power-max`, `battery-time-to-discharge-power-max` | Time until this power is reached |
| `grid-code`, `device-name`, `device-code`, `serial-number`, `software-revision`, `hardware-revision`, `vendor-name`, `brand-name`, `manufacturer-label` | Identification |

The yields of previous days, months and years are not shown, use the persistence of openHAB. If a device reports several inverters, only the first one is shown.

### Battery at the Inverter of the HEMS

An inverter with a battery can offer two use cases: MOB reports the values of the battery, COB controls its power. The setpoints go to the inverter, which controls all its batteries together.

**Values**, group `inverter-mob`, all read-only. A Channel appears as soon as the inverter reports the value: `state-of-charge` and `state-of-health` (%), `state-of-energy`, `usable-capacity` and `nominal-capacity`, `power`, `current` and `voltage` (DC, positive while charging), `charged-energy`, `discharged-energy`, `nominal-charge-power`, `nominal-discharge-power`, `operating-state`, `battery-type`, `cycle-count`, `temperature` and the manufacturer data. If an inverter reports several batteries, only the first one is shown.

**Control**, group `inverter-cob`:

| Channel | Direction | Meaning |
| ------- | --------- | ------- |
| `control-mode` | writable | `power`: you set the power of the battery. `pcc`: you set the power at the grid connection point and the inverter regulates it. Nothing is sent before the first command. |
| `battery-power` | writable | Setpoint for `power`. **Positive charges, negative discharges.** |
| `grid-power` | writable | Setpoint for `pcc`. Positive is consumption from the grid, negative feed-in, 0 W is self-consumption. |
| `setpoint-active` | writable | ON activates the setpoint. While it is OFF the inverter uses its default, usually 0 W. |
| `max-charge-power`, `max-discharge-power` | writable | Limits of the battery for `pcc`, optional, both positive. |
| `active-control-mode` | read-only | Mode reported by the inverter. With `auto` it decides itself, e.g. to protect the battery. |
| `battery-power-min`, `battery-power-max` | read-only | Range the inverter permits. Values outside are reduced to it. |

```java
rule "Charge the battery with cheap energy"
when
    Time cron "0 0 2 * * ?"
then
    HEMS_Battery_Power.sendCommand(3000|W)
    HEMS_Battery_Setpoint_Active.sendCommand(ON)
    HEMS_Battery_Mode.sendCommand("power")
end
```

The last command stays valid until you change it, and it is sent again after a reconnect. To give the control back, e.g. at 5 o'clock in this example, command `grid-power` 0 W and the mode `pcc`. An energy manager is not permitted to select `auto`. If the connection is lost, the inverter uses its failsafe setpoint after 2 minutes. Limits of LPC and LPP have priority over COB.

### Wallbox and Heat Pump: `shadow-wallbox` / `shadow-heatpump`

The other side of `hems`: a wallbox or heat pump that has to obey the limit the HEMS writes and reports its consumption. Create one Thing per device and select the HEMS as `ski`. If the HEMS is also in this openHAB, select the new Thing there as `wallboxSki` or `heatPumpSki`.

| Group | Direction | Meaning |
| ----- | --------- | ------- |
| `lpc` | read-only | Limit received from the HEMS: `limit-active`, `limit-value`, `limit-duration`, failsafe values, `state`, `heartbeat`. No LPP. |
| `mpc` | writable | `power`: link an Item with the power the device currently consumes. Each command is published as measurement (MPC Scenario 1). |
| `opev` (wallbox) | read-only | Charging current limit per phase received from the HEMS: `limit-active`, `current-limit-phase-a`, `-b`, `-c`. |
| `oscev` (wallbox) | read-only | Recommended charging current per phase received from the HEMS, same Channels as `opev`. |
| `evsoc` (wallbox) | writable | `state-of-charge` of the vehicle, 0 to 100 %. |
| `evcem` (wallbox) | writable | Charging data: `current-l1` to `current-l3` (A), `power-l1` to `power-l3` (W) and `energy` (Wh). |
| `evsecc`, `evcc` (wallbox) | writable | `operating-state` of the wallbox (`normalOperation`, `failure`) and of the vehicle (`normalOperation`, `standby`). |
| `ohpcf` (heat pump) | writable | `offer-power` (W) above 0 offers flexible power, 0 withdraws it. `start-time` (read-only) is the start received from the HEMS. `state` is set by the HEMS or the binding, command `running` and `completed` when the consumption starts and ends. |

The binding does not throttle or start anything: a rule has to react to the limits and to `ohpcf#start-time`, and to feed `mpc#power`. Values are missing until they are commanded for the first time.

Limitations: phase values and MPC Scenarios 2 to 5 are not offered. The vehicle always counts as connected and does not monitor the Heartbeat of the energy manager. CEV and EVCS are not offered. The structure follows what a Hager Energy S10 expects, but it is not yet verified with a real one.

### Inverter: `shadow-inverter`

An inverter that has to obey the limits of the HEMS and reports its power. Select the HEMS as `ski`, and this Thing as `inverterSki` if the HEMS is also in this openHAB.

| Group | Direction | Meaning |
| ----- | --------- | ------- |
| `lpp` | read-only | Limit for the production received from the HEMS, with failsafe values, `state` and `heartbeat`. |
| `lpc` | read-only | Limit for the consumption, e.g. while a battery is charged from the grid. Not relevant for an inverter that only has PV. |
| `mpc` | writable | `power`: link an Item with the current power. **Production is negative**, consumption is positive. |
| `moi` | writable | State and values of the inverter for the energy manager: `operating-state`, `vendor-state-code`, `state-information`, `pv-availability`, `battery-availability`, `grid-connection`, `apparent-power`, `reactive-power`, `power-factor`, `yield-total`, `yield-day`, `yield-month`, `yield-year` (all yields positive) and `temperature`. The texts are the same as in [Inverter](#inverter-of-the-hems), others are ignored. Required is `yield-total`, except for the type `Battery`. |

The limit values are positive in both groups. `lpp` and `lpc` have their own `state`, one can be limited while the other is not. The binding does not control the inverter: a rule has to read the limits and to set them on the real device, e.g. over Modbus. A limit is an upper bound, it cannot start the charging or discharging of a battery.

**With a battery**, i.e. `inverterType` is `Battery` or `Hybrid`, three more groups are used:

| Group | Direction | Meaning |
| ----- | --------- | ------- |
| `mob` | writable | Values of the battery for the energy manager: `state-of-charge`, `state-of-health` (%), `state-of-energy`, `usable-capacity` (Wh), `power`, `current`, `voltage` (DC, positive while charging), `charged-energy`, `discharged-energy` (both positive) and `operating-state` (`normalOperation`, `standby`, `temporarilyNotReady`, `off`, `failure`). Required are the state of charge, power, current and voltage. |
| `cob` | read-only, except `control-mode` | What the inverter has to do with its battery now, see below. |
| `mgcp` | read-only | Measurements at the grid connection point, needed to regulate `grid-power`. They come from the energy manager or from the meter selected as `gatewaySki`, if one of them offers MGCP. |

The binding already applies the rules of the specification, including default and failsafe values. Your rule only has to read two Channels, at most one of them has a value:

| Channel of `cob` | Your rule has to ... |
| ---------------- | -------------------- |
| `battery-power` has a value | charge (positive) or discharge (negative) with this power |
| `grid-power` has a value | regulate the battery so that the grid connection point has this power, and respect `max-charge-power` and `max-discharge-power` if they have a value |
| both are `UNDEF` | leave the decision to the real inverter |

`state` shows the reason: 0 Init, 1 battery power, 2 grid power, 3 automatic with energy manager, 4 automatic without energy manager, 5 Failsafe. After a start and in the failsafe state the setpoint is 0 W until the energy manager sets another failsafe value. Command `auto` to `control-mode` while the inverter has to decide itself, e.g. to protect the battery, and `power` or `pcc` to return. This is only possible while an energy manager controls the battery.

**Priority of the limits:** LPC and LPP have a higher priority. For the type `Battery` the binding already reduces `battery-power` to these limits. For `Hybrid` and for `grid-power` your rule has to check `lpc` and `lpp`, because only the real inverter knows the power of its PV strings.

Not offered, all optional or recommended in MOI: yields of previous periods, apparent and reactive power of each phase, value ranges, the highest consumption and the time the battery needs to reach its highest power. MPS (Monitoring of PV String) is recommended for an inverter with PV and is not offered either.

### HEMS receives the power of the devices

`hems` has the read-only groups `wallbox-mpc`, `heatpump-mpc` and `inverter-mpc`. Once the selected device offers MPC (e.g. a `shadow-wallbox`, fed by its `mpc#power`), its measurements (power, plus phase values, energy, current, voltage and frequency if offered) appear there.

### White goods: `shadow-whitegoods`

A washer, dryer or dishwasher that offers a program with a flexible start (FSWG scenarios 1 and 2). `entityType` is `Washer` (default), `Dryer` or `Dishwasher`, `ski` is the HEMS or the Hager S10.

| Channel in group `fswg` | Direction | Meaning |
| ----------------------- | --------- | ------- |
| `power`, `duration` | writable | Maximum power and running time of the program |
| `earliest-start`, `latest-end` | writable | Time frame of the program |
| `program-ready` | writable | ON offers the program, OFF withdraws it. Set the values above first |
| `state` | writable | `inactive` and `scheduled` are set by the binding. Command `running` and `completed` when the appliance starts and ends |
| `start-time` | read-only | Start time received from the HEMS |

The binding does not start the appliance: a rule has to react to `start-time`.

On the other side `hems` has three places for white goods: the programs of the appliances at `washerSki`, `dryerSki` and `dishwasherSki` are shown in the groups `washer-fswg`, `dryer-fswg` and `dishwasher-fswg`. The type of the appliance is not checked, a second washer can use a free place. A command to the `start-time` Channel schedules or moves the start. If the appliance rejects it, the previous start time is shown again. Not yet verified against a real Hager S10 or a real appliance.

## Demo

The folder `docs/demo` contains a complete test environment that runs inside one openHAB, without any EEBUS device: a grid operator sends a limit to a HEMS, which distributes it to a wallbox and a heat pump. For a feed-in limit the HEMS reduces the inverter. The HEMS also decides when a washer, a dryer and a dishwasher start, and it can charge the car with the surplus of the inverter.

1. Install the binding.
1. Copy `eebus.things`, `eebus.items` and `eebus.rules` to the `things`, `items` and `rules` folders of your openHAB configuration. No changes are needed.
1. Copy `eebus-demo.yaml` to the `yaml` folder. It adds the page **EEBus Demo** to the sidebar of the Main UI.
1. Wait about two minutes until `Demo_Hems_State`, `Demo_Wallbox_State` and `Demo_Heatpump_State` are no longer 0 (Init). Until then the failsafe limits apply.

The page shows the producers and the consumers with their total power, which is always the same: the grid supplies what is missing or takes what is left. Below is one button per scenario. The limits of the grid operator apply to the grid connection: the HEMS adds its own solar power to a consumption limit and reduces the inverter only by the power that nobody in the house uses.

| Scenario | Expected result |
|----------|-----------------|
| Normal day | No limits. The wallbox takes 11000 W, the heat pump 3000 W, the inverter produces 8000 W. Programs of the white goods are canceled |
| Grid limit 4.2 kW | An evening without sun. The wallbox drops to 3000 W, the heat pump goes to 1200 W in steps of 500 W. Move the slider **Sun** to 5000 W: both get more, but the house still takes at most 4200 W from the grid |
| Feed-in limit 5 kW | A sunny noon, no car is charging. The heat pump needs 2000 W, so the inverter drops from 10000 W to 7000 W and 5000 W go to the grid. Press **New car, 20 %**: the car uses the sun and the inverter returns to 10000 W |
| Surplus charging | The HEMS recommends 7.2 A per phase, the car charges with 4968 W and almost nothing goes to the grid |
| Laundry day | The HEMS starts washer, dryer and dishwasher one after the other. Together with surplus charging the car waits while one of them runs, because less than 6 A per phase are left |
| New car, 20 % | The car charges with 11000 W and its state of charge starts at 20 % again. It charges 60 times faster than in reality and stops at 100 % |

The sliders change the sun, the charging of the car and the heating demand. Without the page, send the command `NORMAL`, `GRID_LIMIT`, `FEED_IN_LIMIT`, `SURPLUS`, `LAUNDRY` or `NEW_CAR` to the Item `Demo_Scenario`.

The single Items allow more:

| Try this | Expected result |
|----------|-----------------|
| Set `Demo_Inverter_Sun` to 0 W and `Demo_Grid_Limit_Value` to 4200 W, then switch `Demo_Grid_Limit_Active` on | The wallbox drops from 11000 W to 3000 W, the heat pump goes to 1200 W in steps of 500 W |
| Change `Demo_Grid_Limit_Value` to 2100 W | The wallbox goes to 1500 W, the heat pump to 600 W |
| Switch `Demo_Grid_Limit_Active` off | Both return to their demand |
| Set `Demo_Wallbox_Demand` to 0 W, `Demo_Heatpump_Demand` to 2000 W, `Demo_Inverter_Sun` to 10000 W and `Demo_Grid_Production_Value` to 5000 W, then switch `Demo_Grid_Production_Active` on | The inverter drops from -10000 W to -7000 W, `Demo_Grid_Power` is -5000 W |
| Set `Demo_Grid_Limit_Duration` to 30 s and switch the limit on | The limit ends by itself after 30 s |
| Switch `Demo_Washer_Button` on | The washer offers a program of 2000 W, the HEMS schedules it 30 seconds later. The washer runs for one minute and ends with `completed` |
| Switch `Demo_Dryer_Button` and `Demo_Dishwasher_Button` on as well | The HEMS starts the three programs one after the other |
| Command another time to `Demo_Hems_Washer_Start` before the washer runs | The start moves. A time that is too late is rejected |
| Change `Demo_Wallbox_Demand`, `Demo_Heatpump_Demand` or `Demo_Inverter_Sun` | The power follows, but never exceeds an active limit |

The demo uses the ports 4751 to 4758. The rules only simulate the devices; they do not control real hardware.
After a change of the Things it takes about 2 to 3 minutes until all Things are connected again.

## Full Example

Two Things in one openHAB: an Energy Guard that commands a Controllable System and a real device. The local Things refer to each other by Thing UID, the real device by its SKI.

### Things

```java
Thing eebus:energy-guard:simulation "EEBus Energy Guard" [
        vendorCode="OPHAB", deviceModel="Energy Guard", serialNumber="0001",
        mdnsServiceInstance="openHAB Energy Guard", port=4713, entityType="GridGuard",
        trustedSkis="eebus:hems:ems", "dd8ba427c0a449180513fbb51bf6f0bbdbf0c821" ]

Thing eebus:hems:ems "EEBus Controllable System" [
        vendorCode="OPHAB", deviceModel="CEM", serialNumber="0002",
        mdnsServiceInstance="EMS", port=4714,
        gatewaySki="eebus:energy-guard:simulation",
        failsafeConsumptionLimitSeedWatts=4200, failsafeDurationMinimumSeedSeconds=7200 ]
```

### Items

```java
// Simulated Energy Guard (test only): write-only Channels linked to existing Items with the follow profile
Switch EG_Lpc_Active  { channel="eebus:energy-guard:simulation:lpc#limit-active" [profile="follow"] }
Number:Power EG_Lpc_Limit { channel="eebus:energy-guard:simulation:lpc#limit-value" [profile="follow"] }

// Read-only Channels: new Items showing what the device provides

Number CS_Lpc_State   { channel="eebus:hems:ems:lpc#state" }
Switch CS_Lpc_Active  { channel="eebus:hems:ems:lpc#limit-active" }
Number:Power CS_Lpc_Limit { channel="eebus:hems:ems:lpc#limit-value" }
```

### Rule

```java
rule "Heartbeat of the Energy Guard"
when
    Channel "eebus:hems:ems:lpc#heartbeat" triggered
then
    logInfo("eebus", "Heartbeat {}", receivedEvent)
end
```

## Troubleshooting

- **Connection stays pending:** both sides have to trust each other's SKI (see "Trust").
- **A real device disconnects after you changed the Thing:** the SHIP identity of a paired Thing must not change. The binding keeps the pinned identity; check the warning in the log and the `identity*` Thing properties.
- **Channels of the Controllable System stay `NULL`:** check that a `hems` Thing with the Energy Guard as `gatewaySki` exists and is `ONLINE`. Look for `Energy Guard partner at … resolved to …` in the DEBUG log of the `EEBusLpcServerUseCase`/`EEBusLppServerUseCase`.
- **A real Energy Guard peer rejects LPC writes with `COMMAND_REJECTED` (Error 7):** the peer decides whether it accepts the change; seen with a Hager Energy S10 for several LPC value/active combinations.
- **A Thing stops slowly:** see [Known Issues of jeebus](#known-issues-of-jeebus). It reconnects by itself afterwards.

## Known Limitations

- **A lost network can stay unnoticed.** If a device disappears without closing the connection, e.g. because of a broken cable or Wi-Fi, this can take several minutes to be noticed. The Channels keep their values until then.
- Only the first detected Energy Guard of a Controllable System is tracked.
- Scenario 4 (constraints) of LPC/LPP is not exposed.
