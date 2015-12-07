Package the application by platforms.

* For making the `toast.js` `cordova.js`, Please refer the [Prepare to start](https://github.com/Samsung/cordova-plugin-toast/wiki/Prepare-to-start)
* For package the app, Please refer the [Build and Package](https://github.com/Samsung/cordova-plugin-toast/wiki/Build-and-Package)

    ```sh
    # Create TOASTApp cordova application using your project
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