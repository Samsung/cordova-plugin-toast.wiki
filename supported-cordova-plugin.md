# Supported platforms
* browser
* sectv-orsay (sectv-orsay)
* sectv-tizen (sectv-tizen)
* tv-webos (tv-webos)

# Supported cordova plugins
There are 3 cordova plugins which are supported on TOAST
* cordova-plugin-device
* cordova-plugin-network-information
* cordova-plugin-globalization

## cordova-plugin-device
Please note that device plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-device](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-device/index.html)

### device
This plugin defines a global `device` object, which describes the device's hardware and software. Although the object is in the global scope, it is not available until after the `deviceready` event.

```js
document.addEventListener("deviceready", onDeviceReady, false);
function onDeviceReady() {
    console.log(JSON.stringify(device));
}
```

#### Properties
- device.cordova
  * Cordova version
- device.platform
  * 'sectv-tizen', 'sectv-orsay', 'tv-webos'
- device.model
  * Device modelCode
- device.version
  * Firmware version
- device.uuid
  * device unique id
- device.manufacturer
  * 'Samsung Tizen TV', 'Samsung Orsay TV', 'LG Webos TV'

## cordova-plugin-network-information
Please note that network-information plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-network-information](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-network-information/index.html)

## cordova-plugin-globalization
Please note that globalization plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-globalization](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-globalization/index.html)

## See others
None
