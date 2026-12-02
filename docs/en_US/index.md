# GCE IPX800 V5 plugin

This plugin controls a GCE Electronics **IPX800 V5** and its extensions from Jeedom: output control and status feedback for inputs, outputs and analog values.

# Requirements

- An IPX800 V5 reachable from Jeedom on the local network
- An API key created in the IPX800 V5 web interface
- Jeedom V4 on Debian 11 or Debian 12 (plugin version 1.2.0 or later)

# Plugin configuration

After installing the plugin from the Market, enable it.

- **Polling frequency in seconds**: interval between two polls of the IPX800 V5 by the daemon (1 second by default). Increase it to reduce the load on the IPX800 V5.

> **Important**
>
> After changing the frequency, restart the daemon for the change to take effect.

The configuration page also shows the status of the daemon that regularly polls the IPX800 V5 units.

# Adding a device

Devices are available from **Plugins > Automation protocol > GCE IPX800V5**. Click **Add**, then fill in:

- **IPX800 device name**: device name in Jeedom
- **Parent object**: object the device belongs to
- **Enable**: makes the device active
- **Visible**: shows the device on the dashboard
- **Category**: device categories
- **IP**: IP address of the IPX800 V5. If the IPX800 V5 does not use port 80, append the port (example: `192.168.1.1:3552`)
- **API key**: "API Key" created in the IPX800 V5 web interface

Create one device per IPX800 V5.

# Automatic command creation

The **Equipment** tab offers four groups of checkboxes:

- **Default IPX commands**: relays, digital inputs, analog inputs, open collectors of the IPX800 V5
- **Default IPX800 V4 commands**: IPX800 V4 connected to the IPX800 V5
- **Default object commands**: Ping Watchdog, Thermostat, Counter
- **Default extension commands**: X-8R, X-8D, X-24D, X-4VR, X-4FP, X-Dimmer, X-PWM, X-THL, X-010V, X-200, X-400. For each extension, tick the instance and then the channels you need (or **Canal All**).

When the device is saved, the plugin queries the IPX800 V5 and creates the matching commands, named as in the IPX800 V5. Output action commands are created in **Toggle** mode.

> **Note**
>
> Automatic creation only works if the IPX800 V5 responds, the IP and API key are valid, and the item exists on the IPX800 V5. Example: if you tick X4VR, X4VR 0 and channel 1, the commands are only created if X-4VR extension no. 0 is declared on the IPX800 V5.

> **Important**
>
> Since version 1.2.1, existing commands are no longer modified when the device is saved or the plugin is updated: you can rename them and change their action type (Toggle, Set On, Set Off) without losing your settings.

> **Important**
>
> Unticking a checkbox deletes the matching commands. Scenarios and virtual devices using them will need to be updated.

# Manual commands

In the **Commands** tab, you can also create commands manually.

## Info

- **IO**: state of a digital input/output, with its **IO id**
- **Analog**: value of an analog input, with its **Analog ID**

## Action

- **IO**: output control, with its **IO id** and action type:
  - **Toggle**: inverts the output state
  - **Set On**: sets the output to 1
  - **Set Off**: sets the output to 0
- **Analog**: assigns a **Value** to an analog variable, with its **Analog id**

IO and analog identifiers (`_id`) are those of the IPX800 V5 API (`/api/core/io` and `/api/core/ana`).

# Support

For any question, visit the [GCE Electronics forum](https://forum.gce-electronics.com), IPX800 Ethernet boards category.
