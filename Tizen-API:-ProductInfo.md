For converting ProductInfo API of tizen to TOAST API, please refer to the followings.

## cordova spec (cordova-plugin-device)
Please note that device plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-device](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-device/index.html)

### privilege
Please add following privilege in the config.xml
```xml
<tizen:privilege name="http://developer.samsung.com/privilege/productinfo"/>
```

---

### get ModelCode
* Before
    ```js
    var model = webapis.productinfo.getModelCode();
    ```

* After
   
    ```js
    var model = device.model;
    ```

---

### get Firmware Version
* Before
    ```js
    var version = webapis.productinfo.getFirmware();
    ```

* After
    ```js
    var version = device.version;
    ```

---

### get Duid (Device unique id)
* Before
    ```js
    var duid = webapis.productinfo.getDuid();
    ```

* After
    ```js
    var duid = device.uuid;
    ```

---

## cordova spec (cordova-plugin-globalization)
Please note that globalization plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-globalization](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-globalization/index.html)

---

### get countryCode
* Before
    ```js
    var countryCode = webapis.productinfo.getDuid();
    ```

* After
    ```js
    navigator.globalization.getLocaleName(function(value) {
        // value : countryCode
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    })
    ```