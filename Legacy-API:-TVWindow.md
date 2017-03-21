For converting TVWindow API of Legacy to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvwindow](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvwindow.md)

### setSource
* Before

    ```js
    /* webapis */
    webapis.tv.window.setSource({
        type: 'TV',
        number: 1
    }, function() {}, function() {}, 0);
    ```
    ```js
    /* SEF */
    var sef= document.getElementById("sef");
    sef.open('Window', '1.0', 'Window');
    sef.Execute('SetSource', 0);
    ```

* After
    
    ```js
    toast.tvwindow.setSource({
        type: 'TV',
        number: 1
    }, function() {}, function() {});
    ```

---

### getSource
* Before

    ```js
    /* webapis */
    var sourceInfo = webapis.tv.window.getSource(0);
    ```
    ```js
    /* SEF */
    sef.Execute('GetSource', 0);
    ```

* After
    
    ```js
    toast.tvwindow.getSource(function() {}, function() {});  
    ```

---

### show

* Before

    ```js
    /* webapis */
    webapis.tv.window.setRect({
            left: 0,
            top: 0,
            width: 960,
            height: 540
        }, 0);
    webapis.tv.window.show(0);
    ```
    ```js
    /* SEF */
    sef.style.left = '0px';
    sef.style.top = '0px';
    sef.style.width = '960px';
    sef.style.height = '540px';
    sef.style.visibility = "visible";
    ```

* After
    
    ```js
    toast.tvwindow.show([0, 0, 960, 540], function() {}, function() {});   
    ```

---

### hide
* Before

    ```js
    /* webapis */
    webapis.tv.window.setSource({
        type: 'MEDIA',
        number: 1
    }, function() {}, function() {}, 0);
    webapis.tv.window.hide(0);
    ```
    ```js
    /* SEF */
    sef.Execute('SetSource', 43);
    sef.style.visibility = 'hidden';
    ```

* After
    
    ```js
    toast.tvwindow.hide(function() {}, function() {});
    ```

---

### getRect
* Before

    ```js
    Not supported
    ```

* After

    ```js
    toast.tvwindow.getRect(function() {}, function() {});
    ```