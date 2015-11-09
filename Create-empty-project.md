## How to create Toast project
* 

    ```sh
    # create project
    $ cordova create TestApp
    $ cd TestApp
    $ npm install ../grunt-cordova-sectv
    $ cp -rf ../grunt-cordova-sectv/sample/* ./
    $ npm install
    $ cordova platform add browser
    $ cordova plugin add ../cordova-plugin-toast

    # Test on browser platform
    $ cordova build browser
    $ cordova emulate browser

    # Test on sectv-orsay platform
    $ grunt sectv-build:sectv-orsay sectv-package:sectv-orsay
    # Run the application on target by using SDK

    # Test on sectv-tizen platform
    $ grunt sectv-build:sectv-tizen sectv-package:sectv-tizen
    # Run the application on target by using SDK
    ```