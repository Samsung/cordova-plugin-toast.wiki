For converting Application API of Legacy to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.application](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.application.md)

####exit
* Before

    ```js
    var widgetAPI = new Common.API.Widget();
    widgetAPI.sendReturnEvent(); // or widgetAPI.sendExitEvent();
    ```

    ```js
    curWidget.setPreference('return', 'true'); // or curWidget.setPreference('exit', 'true');
    ```

* After
    
    ```js
    toast.application.exit();
    ```