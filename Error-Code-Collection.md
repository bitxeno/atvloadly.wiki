1. Can connect usbmuxd

```
 cli_frontend ERROR 2024-06-25T04:05:16.552 imobiledevice.iMobileDeviceException!(imobiledevice.lockdown.lockdownd_error_t).iMobileDeviceException at source/imobiledevice/package.d:34: error LOCKDOWN_E_MUX_ERROR
```

2. Can't connect lockdown service

```
 cli_frontend ERROR 2024-06-23T07:26:15.117 imobiledevice.iMobileDeviceException!(imobiledevice.afc.afc_error_t).iMobileDeviceException at source/imobiledevice/package.d:34: error AFC_E_MUX_ERROR
```

3. AppleTV system upgrade, need to pair again.
```
  cli_frontend ERROR 2024-06-27T01:47:38.116 imobiledevice.iMobileDeviceException!(imobiledevice.lockdown.lockdownd_error_t).iMobileDeviceException at source/imobiledevice/package.d:34: error LOCKDOWN_E_INVALID_HOST_ID
            cli_frontend DEBUG 2024-06-27T01:47:38.162 Full exception: imobiledevice.iMobileDeviceException!(imobiledevice.lockdown.lockdownd_error_t).iMobileDeviceException@source/imobiledevice/package.d(34): error LOCKDOWN_E_INVALID_HOST_ID
```