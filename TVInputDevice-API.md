###[inputdevice](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.inputdevice.md)
For converting TVInputDevice API of tizen to TOAST API, please refer to the followings.

####registerKey
* Before

    ```js
    tizen.tvinputdevice.registerKey(keyName);
    ```

* After

    ```js
    toast.inputdevice.registerKey(keyName,function(value) {
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####unregisterKey
* Before

    ```js
    tizen.tvinputdevice.unregisterKey(keyName);
    ```

* After
    
    ```js
    toast.inputdevice.unregisterKey(keyName, function()  {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```