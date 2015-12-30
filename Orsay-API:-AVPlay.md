For converting AVPlay API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.Media](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.Media.md) and [toast.MediaPlugin](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.MediaPlugin.md)


####play
* Before

    ```js
    /* plugin */
    var pluginVideoElem = document.getElementById("pluginPlayer");
    pluginVideoElem.Play(url);
    ```
    ```js
    /* SEF */
    var sefVideoElem = document.getElementById("sefPlayer");
    sefVideoElem.Open(“Player”, “1.0”, “Player”);
    sefVideoElem.Execute('InitPlayer', url);
    sefVideoElem.Execute("SetDisplayArea", x, y, width, height);
    sefVideoElem.Execute(StartPlayback, start time);
    ```
    ```js
    /* webapis */
    webapis.avplay.getAVPlay(successCB, errorCB);

    function successCB(webapisAvplayObj) {
        webapisAvplayObj.init();
        webapisAvplayObj.open(url);
        webapisAvplayObj.play(successCallback, errorCallback, Seconds at which playback has to be started);
    }
    ```

* After
    
    ```js
    var media = toast.Media.getInstance();
    media.open(url);

    var elContainer = media.getContainerElement();
    elContainer.style.position = 'fixed';
    elContainer.style.left = 0;
    elContainer.style.top = 0;
    elContainer.style.width = window.innerWidth;
    elContainer.style.height = window.innerHeight;
    document.body.appendChild(elContainer);

    media.play();
    ```

####stop
* Before

    ```js
    /* plugin */
    pluginVideoElem.Stop();
    ```
    ```js
    /* SEF */
    sefVideoElem.Execute("Stop");
    ```
    ```js
    /* webapis */
    webapisAvplayObj.stop();
    ```

* After
    
    ```js
    media.stop();
    ```

####pause
* Before

    ```js
    /* plugin */
    pluginVideoElem.Pause();
    ```
    ```js
    /* SEF */
    sefVideoElem.Execute("Pause");
    ```
    ```js
    /* webapis */
    webapisAvplayObj.pause();
    ```

* After
    
    ```js
    media.pause();
    ```

####jumpForward
* Before

    ```js
    /* plugin */
    pluginVideoElem.JumpForward(number of seconds to be forwarded);
    ```
    ```js
    /* SEF */
    sefVideoElem.Execute("JumpForward", number of seconds to be forwarded);
    ```
    ```js
    /* webapis */
    webapisAvplayObj.jumpForward(number of seconds to be forwarded);
    ```

* After
    
    ```js
    var curPos = media.getCurrentPosition();
    media.seekTo(curPos + 10000);   // The position to seek in milliseconds
    ```

####jumpBackward
* Before

    ```js
    /* plugin */
    pluginVideoElem.JumpBackward(number of seconds to be forwarded);
    ```
    ```js
    /* SEF */
    sefVideoElem.Execute("JumpBackward", number of seconds to be forwarded);
    ```
    ```js
    /* webapis */
    webapisAvplayObj.jumpBackward(number of seconds to be forwarded);
    ```

* After
    
    ```js
    var curPos = media.getCurrentPosition();
    media.seekTo(curPos - 10000);   // The position to seek in milliseconds
    ```

####listener
* Before

    ```js
    /* plugin */
    pluginVideoElem.OnCurrentPlayTime = Player.OnCurrentPlayTime;
    pluginVideoElem.OnBufferingStart = Player.OnBufferingStart;
    pluginVideoElem.OnBufferingComplete = Player.OnBufferingComplete;
    pluginVideoElem.OnRenderingComplete = Player.OnRenderingComplete;     
    pluginVideoElem.OnConnectionFailed = Player.OnConnectionFailed;
    ...

    /* SEF */
    VideoElem.OnEvent = function (evet1,data1,data2) {
        switch (evet1) {
            webapis.avplay.CURRENT_PLAYBACK_TIME :
                break;
            webapis.avplay.BUFFERING_START :
                break;
            webapis.avplay.BUFFERING_COMPLETE :
                break;            
            webapis.avplay.RENDERING_COMPLETE :
                break;
            webapis.avplay.CONNECTION_FAILED :
                break;
        }
    }       
    ```

* After
    
    ```js
     media.setListener({
        onevent: function (evt) {
            switch(evt.type) {
                case "STATE":
                    console.log("Media State changed: " + evt.data.oldState + " -> " + evt.data.state);
                    break;
                case "DURATION":
                    console.log("Media duration updated: " + evt.data.duration + "ms");
                    break;
                case "POSITION":
                    console.log("Media position updated: " + evt.data.position + "ms");
                    break;
                case "BUFFERINGPROGRESS":
                    console.log("Media buffering in progress: " + evt.data.bufferingPercentage + "%");
                    if(evt.data.bufferingPercentage >= 100) {
                        console.log("Buffering completed");
                    }
                    break;
                 case "ENDED":
                    console.log("Media ended");
                    break;
            }
        },
        onerror: function (err) {
            console.error("MediaError occured: " + JSON.stringify(err));
        }
    });
    ```

####Playback special content(setStreaming / setDRM)
toast MediaPlugin constructor bind to toast.media with option data to be able to playback special content.
    
```js
    var media = toast.Media.getInstance();
    var mediaPlugin = new toast.MediaPluginHLS();
    media.resetPlugin();
    media.attachPlugin(mediaPlugin);
    mediaIns.open('http://mydomain.com/video.m3u8');
```

##### setStreamingProperty
##### MediaPluginHLS
* Before

    ```js
    /* plugin */
    var pluginVideoElem = document.getElementById("pluginPlayer");
    pluginVideoElem.Play('url|BITRATES=yourBitRates|STARTBITRATE=yourStartBitRate|SKIPBITRATE=yourSkipBitRate|COMPONENT=HLS');
    ```
    ```js
    /* SEF */
    var sefVideoElem = document.getElementById("sefPlayer");
    sefVideoElem.Open(“Player”, “1.0”, “Player”);
    sefVideoElem.Execute("InitPlayer", url|BITRATES=yourBitRates|STARTBITRATE=yourStartBitRate|SKIPBITRATE=yourSkipBitRate|COMPONENT=HLS);
    ```
    ```js
    /* webapis */    
    webapis.avplay.getAVPlay(successCB, errorCB);

    function successCB(webapisAvplayObj) {
        webapisAvplayObj.init();
        webapisAvplayObj.open(url,{
            adaptive : {
                type : 'HLS',
            }
        });
        webapisAvplayObj.play(successCallback, errorCallback, Seconds at which playback has to be started);
    }
    ```

* After

    ```js
    var HLSData = {
        BITRATES : 'yourBitRates',
        STARTBITRATE : "yourStartBitRate",
        SKIPBITRATE : "yourSkipBitRate"
    };
    var mediaPlugin = new toast.MediaPluginHLS(HLSData); 
    ```

##### MediaPluginUHD
* Before

    ```js
    /* SEF */
    var sefVideoElem = document.getElementById("sefPlayer");
    sefVideoElem.Open(“Player”, “1.0”, “Player”);
    sefVideoElem.Execute('InitPlayer', url);
    sefVideoElem.Execute('SetUHDResolution', true);
    sefVideoElem.Execute(StartPlayback, start time);
    ```

    ```js
    /* webapis */
    webapis.avplay.getAVPlay(successCB, errorCB);

    function successCB(webapisAvplayObj) {
        webapisAvplayObj.init();
        webapisAvplayObj.open(url);
        webapisAvplayObj.setUHDResolution(true);
        webapisAvplayObj.play(successCallback, errorCallback, Seconds at which playback has to be started);
    }
    ```

* After

    ```js
    var mediaPlugin = new toast.MediaPluginUHD();
    ```

##### MediaPluginWideVine
* Before

    ```js
    /* plugin */
    var pluginVideoElem = document.getElementById("pluginPlayer");
    pluginVideoElem.Play("url|DEVICE_ID=myDeviceId|DEVICET_TYPE_ID=myDeviceTypeId|STREAM_ID=myStreamId|DRM_URL=http://yourDrmUrl.com|I_SEEK=yourI\_SEEK|CUR_TIME=yourCurTime|PORTAL=yourPortal|USER_DATA=yourUserData|COMPONENT=WideVine");
    ```
    ```js
    /* SEF */
    var sefVideoElem = document.getElementById("sefPlayer");
    sefVideoElem.Open(“Player”, “1.0”, “Player”);
    sefVideoElem.Execute("InitPlayer", "url|DEVICE_ID=myDeviceId|DEVICET_TYPE_ID=myDeviceTypeId|STREAM_ID=myStreamId|DRM_URL=http://yourDrmUrl.com|I_SEEK=yourI\_SEEK|CUR_TIME=yourCurTime|PORTAL=yourPortal|USER_DATA=yourUserData|COMPONENT=WideVine");
    ```
    ```js
    /* webapis */    
    webapis.avplay.getAVPlay(successCB, errorCB);

    function successCB(webapisAvplayObj) {
        webapisAvplayObj.init();
        webapisAvplayObj.open(url,{
            adaptive : {
                type : 'WideVine',
            }
        });
        webapisAvplayObj.play(successCallback, errorCallback, Seconds at which playback has to be started);
    }
    ```

* After

    ```js
    var wideVineData = {
        DEVICE_ID : 'yourDeviceId', 
        DEVICET_TYPE_ID : 'yourDeviceTypeId', // ex) '60'
        STREAM_ID : 'yourStreamId',
        DRM_URL : 'http://yourDrmUrl.com',
        I_SEEK : 'yourI\_SEEK', // ex) 'TIME'
        CUR_TIME : 'yourCurTime', // ex) 'PTS'
        PORTAL : 'yourPortal',
        USER_DATA : 'yourUserData',
    };
    var mediaPlugin = new toast.MediaPluginWideVine(wideVineData);
    ```

##### setDrm
##### MediaPluginPlayReady
* Before

    ```js
    /* plugin */
    var pluginVideoElem = document.getElementById("pluginPlayer");
    var PROPERTY_TYPE_PLAY_READY_CUSTOM_DATA = 3;

    pluginVideoElem.SetPlayerProperty(PROPERTY_TYPE_PLAY_READY_CUSTOM_DATA,myCustomData,myCustomData.length);
    pluginVideoElem.SetPlayerProperty(4,myCustomData,myCustomData.length);
    ```
    ```js
    /* SEF */
    var sefVideoElem = document.getElementById("sefPlayer");
    sefVideoElem.Execute('InitPlayer', url);
    sefVideoElem.Execute('SetPlayerProperty',webapis.avplay.PROPERTY_TYPE_PLAY_READY_CUSTOM_DATA,myCustomData,myCustomData.length);
    sefVideoElem.Execute('SetPlayerProperty',webapis.avplay.PROPERTY_TYPE_PLAY_READY_LICENSE_SERVER,myLicenseServer,myLicenseServer.length);
    sefVideoElem.Execute('playbackstart');
    ```
    ```js
    /* webapis */
    webapis.avplay.getAVPlay(successCB, errorCB);

    function successCB(webapisAvplayObj) {
        webapisAvplayObj.init();
        webapisAvplayObj.open(url,{
            HEVC : {
                'customData' : myCustomData, 
                'licenseURL' : myLicenseServer
            }
        });
        webapisAvplayObj.play(successCallback, errorCallback, Seconds at which playback has to be started);
    }
    ```

* After

    ```js
    var playReadyData = {
        LicenseServer  : 'myLicenseServer',
        CustomData  : 'myCustomData'
    };
    var mediaPlugin = new toast.MediaPluginPlayReady(playReadyData); 
    ```
