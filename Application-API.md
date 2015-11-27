For converting Application API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.application](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.application.md)

####getCurrentApplication
* Before

    ```js
    tizen.application.getCurrentApplication().exit();
    ```

* After
    
    ```js
    toast.application.exit();
    ```