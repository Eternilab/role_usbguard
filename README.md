# Copyright (C) 2025 Eternilab <support@eternilab.com>
#
# SPDX-License-Identifier: MIT

# Role USBGUARD

Ce role installe usbguard et le configure


# Variables

Fill this structure with values from "usbguard list-devices" command

```
 usbguard_config:
   - policy: allow
     id:
     serial:
     name:
     hash:
     parent_hash:
     with_interface:
     connect_type:
```

## Conformité

Test Lynis USB-200

## GNOME settings

Turn GNOME USB Protection on

If the USBGuard service is present and this setting is enabled, USB devices will be protected as configured in the usb-protection-level setting. Enable it by running the command below:

``` $ gsettings set org.gnome.desktop.privacy usb-protection true ```

Block all USB devices by default

If set to lockscreen, only when the lock screen is present new USB devices will be rejected; if set to always, all new USB devices will always be rejected. Reject all new USB devices by running the command below:

``` $ gsettings set org.gnome.desktop.privacy usb-protection-level always  ```
