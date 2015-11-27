For converting TVWindow API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvwindow](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvwindow.md)

####setSource
* Before

    ```js
    connectedVideoSources = videoSource.connected;
    for (var i = 0; i < connectedVideoSources.length; i++) {
      if (connectedVideoSources[i].type === "HDMI") {
            tizen.tvwindow.setSource(connectedVideoSources[i], successCB, errorCB);
            break;
      }
    }
    ```

* After
    
    ```js
    toast.tvwindow.setSource({
        type: 'TV',
        number: 1
    }, function(sourceInfo) {
        console.log('Success: ' + JSON.stringify(sourceInfo));
    }, function(err) {
        console.log('Error: ' + JSON.stringify(err));
    });
    ```

####getSource
* Before

    ```js
    try {
        var source = tizen.tvwindow.getSource();
        console.log("type = " + source.type);
        console.log("number = " + source.number);
    } catch (error) {
        console.log("Error name = "+ error.name + ", Error message = " + error.message);
    } 
    ```

* After
    
    ```js
    toast.tvwindow.getSource(function(sourceInfo) {
        console.log('Success: ' + JSON.stringify(sourceInfo));
    }, function(err) {
        console.log('Error: ' + JSON.stringify(err));
    });  
    ```

####show

* Before

    ```js
    function successCB(windowRect, type) {
        // You will get exactly what you put as rectangle argument of show() through windowRect.
        console.log("Rectangle : [" + windowRect[0] + ", " + windowRect[1] + ", " + windowRect[2] + ", " + windowRect[3] + "]");
    }
    try {
        // rectangle type :  ["10.5%", "10%", "900", "500px"] / ["0", "0", "50%", "50%"] /  ["0", "0px", "50%", "540px"]
        tizen.tvwindow.show(successCB, errorCB, rectangle, WindowType);
    } catch(error) {
        console.log("error: " + error.name);
    }
    ```

* After
    
    ```js
    // rectangle type :  ["100px", "100px", "320px", "180px"]
    toast.tvwindow.show(rectangle, function(rectInfo) {
        console.log('Success: ' + JSON.stringify(rectInfo));
    }, function(err) {
        console.log('Error: ' + JSON.stringify(err));
    });   
    ```

####hide
* Before

    ```js
    tizen.tvwindow.hide(successCB, errorCB, windowType);
    ```

* After
    
    ```js
    toast.tvwindow.hide(function() {
        console.log('Success');
    }, function(err) {
        console.log('Error: ' + JSON.stringify(err));
    });
    ```

####getRect
* Before

    ```js
    function rectangleCB(windowRect, type) {
          // You call getRect() without specifying a unit, it expresses the area information with pixel unit.
          console.log("Rectangle : [" + windowRect[0] + ", " + windowRect[1] + ", " + windowRect[2] + ", " + windowRect[3] + "]");
    }
    tizen.tvwindow.getRect(rectangleCB);    
    ```

* After
    
    ```js
    toast.tvwindow.getRect(function(rectInfo) {
        console.log('Success: ' + JSON.stringify(rectInfo));
    }, function(err) {
        console.log('Error: ' + JSON.stringify(err));
    });    
    ```