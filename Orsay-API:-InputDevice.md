For converting TVInputDevice API of tizen to TOAST API, please refer to the followings.

If you want more information, plese refer to [toast.inputdevice](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.inputdevice.md)

####registerKey
* Before

    ```js
    /* plugin */
    var TVMWPlugin= document.getElementById("TVMWPlugin");
    TVMWPlugin.RegisterKey(keycode);
    ```
    ```js   
    /* SEF */
    var sef= document.getElementById("sef");
    sef.Open(“TVMW”, “1.0”, “TVMW”);
    sef.Execute('RegisterKey',keycode);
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
    /* plugin */
    TVMWPlugin.UnregisterKey(keycode);
    ```
    ```js 
    /* SEF */
    sef.Execute('UnregisterKey',keycode);
    ```

* After
    
    ```js
    toast.inputdevice.unregisterKey(keyName, function()  {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```