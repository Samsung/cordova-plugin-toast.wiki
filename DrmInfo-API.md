For converting DrmInfo API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.drminfo](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.application.md)

####getEsn
* Before

    ```js
    webapis.drminfo.getEsn(name of component);
    ```

* After
    
    ```js
    toast.drminfo.getEsn(name of component, function(value) {
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####getSdiId
* Before

    ```js
    webapis.drminfo.getSdiId();
    ```

* After
    
    ```js
    toast.drminfo.getSdi(function(value) {
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```