Describes how to convert applications from Tizen app to TOAST app.

## Package
Package the application by platforms.

* For making the `toast.js` `cordova.js`, Please refer the [Prepare to start](https://github.com/Samsung/cordova-plugin-toast/wiki/Prepare-to-start)
* For package the app, Please refer the [Build and Package](https://github.com/Samsung/cordova-plugin-toast/wiki/Build-and-Package)
* First, you need to delete 'config.xml' in your tizen project.
  And you can get Toast app by platform as the following.

    ```sh
    # Create TOASTApp cordova application using your tizen project
    cordova create MyTOASTApp --src=../../MyTizenApp
    cd MyTOASTApp 
    npm install ../grunt-cordova-sectv
    cp -rf ../grunt-cordova-sectv/sample/* ./
    npm install
    cordova platform add browser
    cordova plugin add ../cordova-plugin-toast

    # Run on browser platform
    cordova build browser
    cordova emulate browser

    # Build for sectv-orsay platform
    grunt sectv-build:sectv-orsay

    # Build for sectv-tizen platform
    grunt sectv-build:sectv-tizen
    ```

## Precondition
First, Include `toast.js` `cordova.js`.

* Include `toast.js` right after the including `cordova.js` in index.html.

    ```js
    <script src="cordova.js"></script>
    <script src="toast.js"></script>
    ```

* `webapi.js` will be added by Cordova in index.html. So remove the below code.

    ```js
    <script type="text/javascript" src="$WEBAPIS/webapis/webapis.js"></script>
    ```

## deviceready event

* The toast object is not available until after the `deviceready` event which is provided by Cordova.

    ```js
    document.addEventListener("deviceready", onDeviceReady, false);
    function onDeviceReady() {
        console.log("start the app");
    }
    ```