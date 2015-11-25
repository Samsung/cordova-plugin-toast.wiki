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

    # Grunt task for build and package
    $ npm install ../grunt-cordova-sectv
    $ cp -rf ../grunt-cordova-sectv/sample/* ./
    # Beware of hidden file

    # Install dependency modules
    $ npm install

    # For toast browser simulator
    $ cordova platform add browser
    $ cordova plugin add cordova-plugin-console

    # Add toast plugin
    $ cordova plugin add ../cordova-plugin-toast
    ```

* create project with template

* www/index.html

    ```HTML
    ...
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript" src="toast.js"></script>
    ...
    ```