## How to create Toast project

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

    # For toast simulator
    $ cordova platform add browser
    $ cordova plugin add cordova-plugin-console

    # Add toast plugin
    $ cordova plugin add ../cordova-plugin-toast
    ```

* www/index.html

    ```HTML
    <script type="text/javascript" src="toast.js"></script>
    ```