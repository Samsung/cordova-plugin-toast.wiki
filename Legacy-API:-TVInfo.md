For converting TVInfo API of Legacy to TOAST API, please refer to the followings.

## toast.drminfo
If you want more information, please refer to [toast.drminfo](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.drminfo.md)

### getEsn
* Before

    ```js
    /* SEF */
    var result = sef.Execute('GetESN', 'YourServiceName');
    ```

    ```js
    /* webapis */
    var result = webapis.tv.info.getESN('YourServiceName');
    ```

* After

    ```js
    toast.drminfo.getEsn('YourServiceName', function(value) {
        // YourComponentName : Name of component what you want to get Esn data.
        // value : Esn data of given component name
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

---

### getSdi
* Before

    ```js
    /* SEF */
    var result = sef.Execute('GetSDI_ID');
    ```

    ```js
    /* webapis */
    /* Not supported */
    ```

* After

    ```js
    toast.drminfo.getSdi(function(value) {
        // value : SDI (Samsung Device Identifier)
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

---

## cordova spec (cordova-plugin-device)
For converting tv.info API of Legacy platform to TOAST API, please refer to the followings.
Please note that device plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-device](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-device/index.html)

### get ModelCode
* Before

    ```js
    var model = webapis.tv.info.getModel();
    ```

* After
    
    ```js
    var model = device.model;
    ```

---

### get Firmware Version
* Before

    ```js
    var version = webapis.tv.info.getFirmware();
    ```

* After
    
    ```js
    var version = device.version;
    ```

---

### get Duid
* Before

    ```js
    var duid = webapis.tv.info.getDeviceID();
    ```

* After
    
    ```js
    var duid = device.uuid;
    ```