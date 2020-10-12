### This API has been deprecated. Do not use it.

For converting DrmInfo API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.drminfo](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.drminfo.md)

#### privilege
`<tizen:privilege name="http://developer.samsung.com/privilege/drminfo"/>`

---

#### getEsn
[Deprecated]
* Before
    ```js
    webapis.drminfo.getEsn(name of component);
    ```

* After
    ```js
    toast.drminfo.getEsn(name of component, function(value) {
        // value : Esn data of given component name
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```

---

#### getSdi
[Deprecated]
* Before
    ```js
    webapis.drminfo.getSdiId();
    ```

* After
    ```js
    toast.drminfo.getSdi(function(value) {
        // value : SDI (Samsung Device Identifier)
        console.log('Success: ' + value);
    }, function(err) {
        console.log('Error: ' + err.message);
    });
    ```