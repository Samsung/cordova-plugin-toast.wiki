###[Application](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.application.md)
For converting Application API of tizen to TOAST API, please refer to the followings.

####getCurrentApplication
* Before

    ```js
    tizen.application.getCurrentApplication().exit();
    ```

* After
    
    ```js
    toast.application.exit();
    ```