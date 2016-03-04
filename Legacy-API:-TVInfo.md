For converting TVInfo API of Legacy to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.drminfo](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.drminfo.md)

####getEsn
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

####getSdi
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