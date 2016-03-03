For converting TVInputDevice API of tizen to TOAST API, please refer to the followings.

If you want more information, plese refer to [toast.inputdevice](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.inputdevice.md)

####privilege
`<tizen:privilege name="http://tizen.org/privilege/tv.inputdevice"/>`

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

####getSupportedKeys
* Before

    ```js
    var supportedKeys = tizen.tvinputdevice.getSupportedKeys();
    ```

* After
    
    ```js
    var i, keyCode = {};
    toast.inputdevice.getSupportedKeys(function (supportedKeys) {
        console.log('Success');
        for(i = 0; i < supportedKeys.length; i++) {
            console.log(supportedKeys[i].name + ' ' + supportedKeys[i].code);
        }
    }, function(err){
        console.log('Error : ' + err.message);
    });
    ```

####getKey
* Before

    ```js
    var key =tizen.tvinputdevice.getKey();
    ```

* After
    
    ```js
    toast.inputdevice.getKey('ColorF0Red', function (key) {
        console.log('RED button code: ' + key.code);
    }, function(err){
        console.log('Error : ' + err.message);
    });
    ```