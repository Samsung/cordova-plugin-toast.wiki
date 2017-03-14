## cordova spec (cordova-plugin-device)
For converting ProductInfo API of tizen to TOAST API, please refer to the followings.
Please note that device plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-device](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-device/index.html)

####privilege
Please add following privilege in the config.xml

    ```xml
    <tizen:privilege name="http://developer.samsung.com/privilege/productinfo"/>
    ```

####get ModelCode
* Before

    ```js
    var model = webapis.productinfo.getModelCode();
    ```

* After
    
    ```js
    var model = device.model;
    ```

####get Firmware Version
* Before

    ```js
    var version = webapis.productinfo.getFirmware();
    ```

* After
    
    ```js
    var version = device.version;
    ```

####getDuid
* Before

    ```js
    var duid = webapis.productinfo.getDuid();
    ```

* After
    
    ```js
    var duid = device.uuid;
    ```