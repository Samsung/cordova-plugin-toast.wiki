## Associated Project
* [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv)

## About build
* using `sectv-build` grunt task
    * Creates application project for each platforms from your cordova project. The target must be one of sectv-orsay and sectv-tizen, or both all.

## Configuration
* In the cordova project's root:

    ```sh
    $ npm install grunt-cordova-sectv
    ```

## Supported platform
* sectv-orsay, sectv-tizen

## How to build
* In the cordova project's root:

    ```sh
    $ grunt sectv-build:<platform>
    ```
* `<platform>` can be one of supported platforms. If you want to build all platforms:

    ```sh
    $ grunt sectv-build
    ```
* For more details, please refer the [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv)