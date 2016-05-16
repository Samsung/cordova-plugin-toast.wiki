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
    - Packaging for `sectv-tizen`
        - Set the path of environment variables

            ```./
            C:\tizen-sdk\tools\ide\bin
            ```
        - In the cordova project's root/Gruntfile.js:

            ```js
            // Fill out your 'filePath' and 'profileName'
            'sectv-tizen': {
                filePath: '/home/TizenSDK/.metadata/.plugins/org.tizen.common.sign/profiles.xml',
                profileName: 'myprofile',
                www: 'platforms/sectv-tizen/www',
                dest: 'platforms/sectv-tizen/build'
            }
            ```
        - filePath
            - In the SDK workspace:

            ```./
            <yourWorkspace>/.metadata/.plugins/org.tizen.common.sign/profiles.xml
            ```
        - profileName
            - In the SDK:  
                - window > Preferences > Tizen SDK > Security Profiles
                - `profileName`: Activated Profile name
            - If you couldn't find `profiles.xml`, please refer [How to share Author Certificate](http://www.samsungdforum.com/TizenGuide/?FolderName=tizen3531&FileName=index.html)

    ```sh
    # Test on sectv-tizen platform
    $ grunt sectv-build:sectv-tizen
    # Run the application on target by using SDK
    ```

* For more details, please refer the [tizen package](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md#how-to-package-the-application-by-platforms)
* For more details, please refer the [README.md](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md)