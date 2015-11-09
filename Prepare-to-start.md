For using all of TOAST, please refer to the followings.

## Precondition
First, please install the followings.

* [nodejs](https://nodejs.org/)
* [git](https://git-scm.com/)
* [Samsung Tizen SDK](http://www.samsungdforum.com/) (It is only for Tizen packaging, please refer to [How to package](https://github.com/Samsung/cordova-plugin-toast/wiki/How-to-package))
* npm modules: cordova, grunt

    ```sh
    $ npm install -g cordova
    $ npm install -g grunt-cli
    ```

## git clone
* For copying repositories, please create a root directory.
 
    ```sh
    $ mkdir <root directory>
    ```

* In root directory, please git clone the repositories.
    
    ```sh
    $ git clone https://github.com/apache/cordova-js.git
    $ git clone https://github.com/apache/cordova-browser.git
    $ git clone https://github.com/Samsung/cordova-plugin-toast.git
    $ git clone https://github.com/Samsung/cordova-sectv-orsay.git
    $ git clone https://github.com/Samsung/cordova-sectv-tizen.git
    $ git clone https://github.com/Samsung/grunt-cordova-sectv.git
    ```

## Configuration
* Please install dependency modules in `cordova-js`, `cordova-plugin-toast`, `cordova-sectv-orsay`, `cordova-sectv-tizen`, `grunt-cordova-sectv`.

    ```sh
    $ npm install
    ```

* In `cordova-js/Gruntfile.js`, please add compile tasks.

    ```js
    module.exports = function(grunt) {
    grunt.initConfig({
        pkg: grunt.file.readJSON('package.json'),
        compile: {
            ...
            "sectv-orsay": {},
            "sectv-tizen": {}
        },
    ```

* In `cordova-js/package.json`, please add cordova platforms.

    ```js
    "cordova-platforms" : {
        ...
        "cordova-sectv-orsay"         : "../cordova-sectv-orsay",
        "cordova-sectv-tizen"         : "../cordova-sectv-tizen"
    }
    ```

## Compile

* In cordova-js, please compile for packaging and copy to cordova-sectv-orsay/tizen.

    ```sh
    $ grunt compile:sectv-orsay compile:sectv-tizen

    $ cp ./pkg/cordova.sectv-orsay.js ../cordova-sectv-orsay/www/cordova.js
    $ cp ./pkg/cordova.sectv-tizen.js ../cordova-sectv-tizen/www/cordova.js
    ```

* In cordova-plugin-toast, please compile for packaging.

    ```sh
    $ grunt compile:sectv-orsay compile:sectv-tizen
    ```
    