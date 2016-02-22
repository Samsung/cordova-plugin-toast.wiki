## How to create Toast project

* recommended workspace

   ```
  ./
     |-cordova-js/ ............
     |-cordova-browser/ .......
     |-cordova-plugin-toast/ ..
     |-cordova-sectv-orsay/ ...
     |-cordova-sectv-tizen/ ...
     |-grunt-cordova-sectv/ ...
     '-TestApp/ ...........
   ```

* create empty project

    ```sh
    # Create cordova project
    $ cordova create TestApp
    $ cd TestApp

    # Beware of hidden file
    $ cp -rf ../grunt-cordova-sectv/sample/. ./
    $ npm install ../grunt-cordova-sectv
    # Grunt task for build and package

    # Install dependency modules
    $ npm install

    # For toast browser simulator
    $ cordova platform add browser

    # Mandatory plugins for using browser simulator (not for other platforms)
    $ cordova plugin add cordova-plugin-device
    $ cordova plugin add cordova-plugin-network-information
    $ cordova plugin add cordova-plugin-globalization

    # Add toast plugin
    $ cordova plugin add ../cordova-plugin-toast
    ```

* create project with template (ex. [media sample](https://github.com/Samsung/cordova-plugin-toast/tree/master/sample) in cordova-plugin-toast)

    ```sh
    # Create cordova project
    $ cordova create tmplApp --src=cordova-plugin-toast/sample/media
    $ cd tmplApp

    # Beware of hidden file
    $ cp -rf ../grunt-cordova-sectv/sample/. ./
    $ npm install ../grunt-cordova-sectv
    # Grunt task for build and package

    # Install dependency modules
    $ npm install

    # For toast browser simulator
    $ cordova platform add browser

    # Mandatory plugins for using browser simulator (not for other platforms)
    $ cordova plugin add cordova-plugin-device
    $ cordova plugin add cordova-plugin-network-information
    $ cordova plugin add cordova-plugin-globalization

    # Add toast plugin
    $ cordova plugin add ../cordova-plugin-toast
    ```

* www/index.html

    ```HTML
<!-- REMOVE meta tag for setting CSP(Content-Security-Policy)
    <meta http-equiv="Content-Security-Policy" content="default-src 'self' data: gap: https://ssl.gstatic.com 'unsafe-eval'; style-src 'self' 'unsafe-inline'; media-src *">
-->

<!-- Please add below script tags to body tag (not head tag) -->
    <body>
        ...
        <script type="text/javascript" src="cordova.js"></script>
        
        <!-- Add toast.js to use toast api -->
        <script type="text/javascript" src="toast.js"></script>
        ...
    </body>
    ```