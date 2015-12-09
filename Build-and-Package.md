## Supported platform
* browser
* sectv-orsay
* sectv-tizen

## How to prepare
* browser

    ```sh
    $ cordova build browser
    ```
* sectv-orsay

    ```sh
    $ grunt sectv-prepare:sectv-orsay
    ```
* sectv-tizen

    ```sh
    $ grunt sectv-prepare:sectv-tizen
    ```

## How to build and package
* browser

    ```sh
    # Test on browser platform
    $ cordova emulate browser
    ```
* sectv-orsay
    
    ```sh
    # Test on sectv-orsay platform
    $ grunt sectv-build:sectv-orsay
    # Run the application on target by using SDK
    ```
* sectv-tizen

    ```sh
    # Test on sectv-tizen platform
    $ grunt sectv-build:sectv-tizen
    # Run the application on target by using SDK
    ```

* For more details, please refer the [tizen package](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md#how-to-package-the-application-by-platforms)
* For more details, please refer the [README.md](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md)