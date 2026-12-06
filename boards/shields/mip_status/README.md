# mip_status

Own copy of Keebart's `sharp_mip` shield (160x68 Sharp memory display), for the central half only,
so the status screen can change without touching Keebart's files. Differences to `sharp_mip`:

- one circle per BT profile the firmware has (`ZMK_BLE_PROFILE_COUNT`, at most 5), not always 5
- the peripheral's (left half's) battery under the profiles, marked `L`
  (needs `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y`)
- no peripheral screen (no art); Kconfig symbols are `MIP_STATUS_*` instead of `SHARP_MIP_*`

Layout, top to bottom of the portrait screen: own battery and connection (USB, BT connected,
BT not connected, BT unpaired) with the typing speed graph; BT profiles and left battery; layer name.
