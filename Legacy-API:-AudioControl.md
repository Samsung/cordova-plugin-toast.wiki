For converting TVAudioControl API of Legacy to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvaudiocontrol](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvaudiocontrol.md)

#### setMute
* Before
    
    ```js 
    /* plugin */
    var PLR_TRUE = 1;
    var PLR_FALSE = 0;

    var audioPlugin = document.getElementById('audioPlugin');
    audioPlugin.SetMute(PLR_TRUE);
    ```
    ```js 
    /* SEF */
    var PLR_TRUE = 1;
    var PLR_FALSE = 0;

    var sef = document.getElementById('sef');
    sef.Open('Audio', '1.0', 'Audio');
    sef.Execute('SetUserMute', PLR_TRUE);
    ```
    ```js
    /* webapis */
    var userMute = true;
    webapis.audiocontrol.setMute(userMute);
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

---

#### isMute
* Before

    ```js 
    /* plugin */
    audioPlugin.GetMute();
    ```
    ```js
    /* SEF */
    sef.Execute('GetUserMute');
    ```
    ```js
    /* webapis */
    webapis.audiocontrol.getMute();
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

---

#### setVolume
* Before

    ```js 
    /* plugin */
    var volume = 5;
    audioPlugin.SetVolume(volume);
    ```
    ```js
    /* SEF */
    var volume = 5;
    sef.Execute('SetVolume', volume);
    ```
    ```js
    /* webapis */
    var volume = 5;
    webapis.audiocontrol.setVolume(volume);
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

---

#### setVolumeUp
* Before

    ```js
    var PL_AUDIO_VOLUME_KEY_UP = 0;
    var PL_AUDIO_VOLUME_KEY_DOWN = 1;
    ```
    ```js
    /* plugin */
    audioPlugin.SetVolumeWithKey(PL_AUDIO_VOLUME_KEY_UP); 
    // PL_AUDIO_VOLUME_KEY_UP : increment volume level
    ```
    ```js  
    /* SEF */
    sef.Execute('SetVolumeWithKey', PL_AUDIO_VOLUME_KEY_UP); 
    // PL_AUDIO_VOLUME_KEY_UP : increment volume level
    ```
    ```js
    /* webapis */
    webapis.audiocontrol.setVolumeUp();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.setVolumeUp(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

---

#### setVolumeDown
* Before

    ```js
    var PL_AUDIO_VOLUME_KEY_UP = 0;
    var PL_AUDIO_VOLUME_KEY_DOWN = 1;
    ```
    ```js
    /* plugin */
    audioPlugin.SetVolumeWithKey(PL_AUDIO_VOLUME_KEY_DOWN); 
    // PL_AUDIO_VOLUME_KEY_DOWN : decrement volume level
    ```
    ```js
    /* SEF */
    sef.Execute('SetVolumeWithKey', PL_AUDIO_VOLUME_KEY_DOWN); 
    // PL_AUDIO_VOLUME_KEY_DOWN : decrement volume level
    ```
    ```js
    /* webapis */
    webapis.audiocontrol.setVolumeDown();
    ```

* After
    
    ```js
    toast.tvaudiocontrol.setVolumeDown(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

---

#### getVolume
* Before

    ```js
    /* plugin */
    audioPlugin.GetVolume();
    ```
    ```js
    /* SEF */
    sef.Execute('GetVolume');
    ```
    ```js
    /* webapis */
    webapis.audiocontorl.getVolume();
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

---

#### setVolumeChangeListener
* Before

    ```js
    /* Not supported */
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

---

#### unsetVolumeChangeListener
* Before

    ```js
    /* Not supported */
    ```

* After
    
    ```js
    toast.tvaudiocontrol.unsetVolumeChangeListener(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```