For converting TVInfo API of orsay to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.drminfo](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.drminfo.md)

####getEsn
* Before

    ```js
    /* SEF */
    var result = sef.Execute('GetESN', args[0]);
    ```

    ```js
    /* webapis */
    var ESNCode = webapis.tv.info.getESN("Samsung");
    ```

* After

    ```js
    toast.drminfo.getEsn(name of component, function(value) {
        // value : Esn data of given component name
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####getSdi
* Before

    ```js
    /* SEF */
    ** da_y.kim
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