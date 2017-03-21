For converting Network API of tizen to TOAST API, please refer to the followings.

## Cordova spec (cordova-plugin-network-information)
Please note that network-information plugin is based on cordova spec.
If you want get more details for usage, refer [cordova-plugin-network-information](http://cordova.apache.org/docs/en/6.x/reference/cordova-plugin-network-information/index.html)

### privilege
Please add following privilege in the config.xml
```xml
<tizen:privilege name="http://developer.samsung.com/privilege/network.public"/>
```

---

### getActiveConnectionType
* Before

    ```js
    var activeType = webapis.network.getActiveConnectionType();
    ```

* After
    
    ```js
    var activeType = navigator.connection.type;
    ```