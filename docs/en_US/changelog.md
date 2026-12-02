# IPX 800 V5 changelog

>**IMPORTANT**
>
>As a reminder if there is no information on the update, it means that it only concerns the updating of documentation, translation or text

# Version 1.2.1 – December 2026

- Existing commands are no longer modified when the plugin is updated or a device is saved: your customised name, type and action type (Toggle, Set On, Set Off) are kept
- Only new commands get the name defined in the IPX800 V5 and the Toggle action type by default

# Version 1.2.0 – 09/19/2025

- Debian 12 / PHP 8 compatibility: fix for the daemon crash (error "Non-static method GCE_IPX800V5::get() cannot be called statically")
- Removed an invalid HTTP header from the commands sent to the IPX800 V5

# 12/27/2023

- Fixed daemon start and manual refresh of a device

# 01/26/2023

- Optimised value refresh
- Action type selection on inputs/outputs: Toggle, Set On, Set Off

# 04/19/2022

- Fixed analog value polling

# 12/22/2021

- Support for IPX800 V4 connected to the IPX800 V5

# 12/17/2021

- Added On/Off commands on inputs/outputs
- Added X-Dimmer On/Off state
- Separate state and action commands

# 11/26/2021

- First release
