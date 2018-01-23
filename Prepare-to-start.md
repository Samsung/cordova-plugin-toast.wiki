For using all of TOAST, please refer to the followings.

## Precondition
First, TOAST needs the followings. Please install these.

* [nodejs](https://nodejs.org/) **(Optimized Version v7.10.0)**
* [git](https://git-scm.com/)
* [Chrome Browser](https://www.google.co.kr/chrome/browser/desktop/)
* [Samsung Tizen SDK](http://developer.samsung.com/tv) (It is only for Tizen packaging, please refer to [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md), [Prepare and Build](https://github.com/Samsung/cordova-plugin-toast/wiki/Prepare-and-Build)
* [LG Webos SDK](http://developer.lge.com/webOSTV/) (It is only for Webos packaging, please refer to [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md), [Prepare and Build](https://github.com/Samsung/cordova-plugin-toast/wiki/Prepare-and-Build)
* npm modules: cordova, grunt

    ```sh
    $ npm install -g cordova
    $ npm install -g grunt-cli
    ```
* We provide script files which can do automatic setting from 'git clone' to 'build and package' for TOAST. There will be more help with getting started with TOAST.
    - [batch file](https://github.com/Samsung/cordova-plugin-toast/tree/master/script/batch)
    - [shell file](https://github.com/Samsung/cordova-plugin-toast/tree/master/script/shell)

## git clone
* For copying repositories, please `mkdir` a root directory.
 
    ```sh
    $ mkdir <root directory>
    ```

* In the root directory, please `git clone` the following repositories.
    
    ```sh
    $ git clone https://github.com/apache/cordova-js.git
    $ git clone https://github.com/Samsung/cordova-plugin-toast.git
    $ git clone https://github.com/Samsung/cordova-sectv-orsay.git
    $ git clone https://github.com/Samsung/cordova-sectv-tizen.git
    $ git clone https://github.com/Samsung/cordova-tv-webos.git
    $ git clone https://github.com/Samsung/grunt-cordova-sectv.git
    ```

## Configuration
* Please `npm install` to install dependencies in `cordova-js`, `cordova-plugin-toast`, `cordova-sectv-orsay`, `cordova-sectv-tizen`, `cordova-tv-webos`, `grunt-cordova-sectv`.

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
            "sectv-tizen": {},
            "tv-webos": {}
        },
    ```

* In `cordova-js/package.json`, please add the platforms to `cordova-platforms` like below.

  ```js
  "cordova-platforms" : {
        ...
    "cordova-sectv-orsay"   : "../cordova-sectv-orsay",
    "cordova-sectv-tizen"   : "../cordova-sectv-tizen",
    "cordova-tv-webos"      : "../cordova-tv-webos"
  }
  ```

## Compile

* In `cordova-js`, please `grunt compile` for packaging.

    ```sh
    $ grunt compile:sectv-orsay compile:sectv-tizen compile:tv-webos
    ```

* In `cordova-plugin-toast`, please `grunt compile` for packaging.

    ```sh
    $ grunt compile:sectv-orsay compile:sectv-tizen compile:tv-webos
    ```