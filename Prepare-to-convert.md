Describes how to convert applications from Tizen app to TOAST app.

## Precondition
First, Include `toast.js` `cordova.js`.

* Include `toast.js` right after the including `cordova.js` in index.html.

    ```js
    <script src="cordova.js"></script>
    <script src="toast.js"></script>
    ```

## deviceready event

* The toast object is not available until after the `deviceready` event which is provided by Cordova.

    ```js
    document.addEventListener("deviceready", onDeviceReady, false);
    function onDeviceReady() {
        console.log("start the app");
    }
    ```