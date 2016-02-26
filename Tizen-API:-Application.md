For converting Application API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.application](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.application.md)

####exit
* Before

    ```js
    tizen.application.getCurrentApplication().exit();
    ```

* After
    
    ```js
    toast.application.exit();
    ```

####launchApp
* Before

    ```js
      var appControl = new tizen.ApplicationControl(
            'http://tizen.org/appcontrol/operation/pick',
            null,
            'image/jpeg',
            null);

      tizen.application.launchAppControl(
            appControl,
            null,
            function() {console.log('launch application control succeed'); },
            function(e) {console.log('launch application control failed. reason: ' + e.message); },
            null);
    ```

* After
    
    ```js
    toast.application.launchApp({appId: 'xxxxxxx', data: {url: 'http://...', info: 'This is video url.'}}, function() {
        console.log('success');
    }, function(err) {
        console.log('fail' + err.message);
    });
    ```

####getRequestedAppInfo
* Before

    ```js
    var reqAppControl = tizen.application.getCurrentApplication().getRequestedAppControl();
    if (reqAppControl) {
      console.log('Requester AppID : ' + reqAppControl.callerAppId);

      var appControl = reqAppControl.appControl;
      if (appControl.operation == 'http://tizen.org/appcontrol/operation/pick') {
          var data = new tizen.ApplicationControlData('http://tizen.org/appcontrol/data/selected', ['Image1.jpg']);
          reqAppControl.replyResult([data]);
      }
    }
    ```

* After
    
    ```js
    toast.application.getRequestedAppInfo(function(reqAppInfo) {
        console.log('success' + reqAppInfo.callerAppId + ' ' + JSON.stringify(reqAppInfo.data));
    }, function(err) {
        console.log('fail' + err.message);
    });
    ```