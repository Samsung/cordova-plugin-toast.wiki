## Associated Project
* [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv)

## About build
* using `sectv-build` grunt task
    * Creates application project for each platforms from your cordova project. The target must be one of supported platforms, or all.

## Supported platform
* sectv-orsay, sectv-tizen

## Configuration
* In the cordova project's root:

    ```sh
    $ npm install grunt-cordova-sectv
    ```

## How to build
* In the cordova project's root:

    ```sh
    $ grunt sectv-build:<platform>
    ```
* `<platform>` can be one of supported platforms. If you want to build all platforms:

    ```sh
    $ grunt sectv-build
    ```
* For more details, please refer the [README.md](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md)