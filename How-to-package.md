## Associated Project
* [grunt-cordova-sectv](https://github.com/Samsung/grunt-cordova-sectv)

## About package
* using `sectv-package` grunt task
    * Packages the application project into each platforms package file format like `.zip` or `.wgt`. The target must be one of supported platforms, or all.

## Supported platform
* sectv-orsay, sectv-tizen

## Configuration
* In the cordova project's root:

    ```sh
    $ npm install grunt-cordova-sectv
    ```

* Packaging for `sectv-tizen`
    - [install Tizen SDK 2.0 or higher](http://www.samsungdforum.com/TizenDevtools/SdkDownload)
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
            build: 'platforms/sectv-tizen/www',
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
            - profileName: Activated Profile name
    - If you couldn't file `profiles.xml`, please refer [How to share Author Certificate](http://www.samsungdforum.com/TizenGuide/?FolderName=tizen3531&FileName=index.html)

## How to package
* In the cordova project's root:

    ```sh
    $ grunt sectv-package:<platform>
    ```
* `<platform>` can be one of supported platforms. If you want to package all platforms:

    ```sh
    $ grunt sectv-package
    ```
* For more details, please refer the [README.md](https://github.com/Samsung/grunt-cordova-sectv/blob/master/README.md)