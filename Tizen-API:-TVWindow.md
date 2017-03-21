For converting TVWindow API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvwindow](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvwindow.md)

#### setSource
* Before

    ```javascript
    tizen.systeminfo.getPropertyValue('VIDEOSOURCE', function(videoSource) {
        connectedVideoSources = videoSource.connected;
        for(var i = 0; i < connectedVideoSources.length; i++) {
            if (connectedVideoSources[i].type === 'TV') {
                tizen.tvwindow.setSource(connectedVideoSources[i], function() {}, function() {}, 'MAIN');
                break;
            }
        }
      }, function() {});
    ```

* After
    
    ```js
    toast.tvwindow.setSource({
        type: 'TV',
        number: 1
    }, function() {}, function() {});
    ```

---

#### getSource
* Before

    ```js
    var source = tizen.tvwindow.getSource('MAIN');
    ```

* After
    
    ```js
    toast.tvwindow.getSource(function() {}, function() {});  
    ```

---

#### show
* Before

    ```js
    tizen.tvwindow.show(function() {}, function() {}, ['0px', '0px', '960px', '540px'], 'MAIN');
    ```

* After
    
    ```js
    toast.tvwindow.show([0, 0, 960, 540], function() {}, function() {});   
    ```

---

#### hide
* Before

    ```js
    tizen.tvwindow.hide(function() {}, function() {}, 'MAIN');
    ```

* After
    
    ```js
    toast.tvwindow.hide(function() {}, function() {});
    ```

---

#### getRect
* Before

    ```js
    tizen.tvwindow.getRect(function() {}, function() {}, 'px','MAIN');
    ```

* After

    ```js
    toast.tvwindow.getRect(function() {}, function() {});
    ```