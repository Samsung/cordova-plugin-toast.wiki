For converting TVAudioControl API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvaoudiocontrol](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvaoudiocontrol.md)

####privilege
`<tizen:privilege name="http://tizen.org/privilege/tv.audio"/>`

####setMute
* Before

    ```js
    // true : turn on the silent mode
    // false : trun off the silent mode
    var mute = true;
    tizen.tvaudiocontrol.setMute(mute); 
    ```

* After
    
    ```js
    // true : turn on the silent mode
    // false : trun off the silent mode
    var mute = true;
    toast.tvaudiocontrol.setMute(mute, function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```    

####isMute
* Before

    ```js
    tizen.tvaudiocontrol.isMute();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.isMute(function(value) {
        // value : state of mute
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####setVolume
* Before

    ```js
    var volume = 5;
    tizen.tvaudiocontrol.setVolume(volume);
    ```

* After
    
    ```js
    var volume = 5;
    toast.tvaudiocontrol.setVolume(volume, function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####setVolumeUp
* Before

    ```js
    tizen.tvaudiocontrol.setVolumeUp();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.setVolumeUp(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####setVolumeDown
* Before

    ```js
    tizen.tvaudiocontrol.setVolumeDown();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.setVolumeDown(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####getVolume
* Before

    ```js
    tizen.tvaudiocontrol.getVolume();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.getVolume(function(value) {
        // value : current volume
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####setVolumeChangeListener
* Before

    ```js
    function onVolumeChanged(volume) {
        console.log('volume changes to ' + value);
    }
    tizen.tvaudiocontrol.setVolumeChangeListener(onVolumeChanged);
    ```

* After
    
    ```js
    function onVolumeChanged(volume){
        console.log('volume changes to ' + value);
    }
    toast.tvaudiocontrol.setVolumeChangeListener(onVolumeChanged, function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

####unsetVolumeChangeListener
* Before

    ```js
    tizen.tvaudiocontrol.unsetVolumeChangeListener();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.unsetVolumeChangeListener(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```