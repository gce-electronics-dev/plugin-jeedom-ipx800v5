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

- Fixed daemon start

# 12/22/2023

- Fixed an error in the message centre caused by a typo (slef → self)

# 12/12/2023

- Optimised command value refresh (avoids a wait of about 2 minutes on each refresh)
- Added the State field

# 04/19/2022 – First stable release

- Fixed analog value polling

# 12/22/2021 – Beta

- Support for IPX800 V4 connected to the IPX800 V5

# 12/17/2021 – Beta

- Added On/Off commands on inputs/outputs
- Added X-Dimmer On/Off state
- Separate state and action commands

# 11/26/2021 – First beta release

- IO control
- Analog value control
- Preset creation
