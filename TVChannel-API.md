For converting TVChannel API of tizen to TOAST API, please refer to the followings.

If you want more information, please refer to [toast.tvchannel](https://github.com/Samsung/cordova-plugin-toast/blob/master/docs/toast.tvchannel.md)

####turn
* Before

    ```js
    tizen.tvchannel.getChannelList(function(channels) {
        tizen.tvchannel.tune({
            major: channels[0].major
        },{
            onsuccess: function() {},
            onnosignal: function() {},
            onprograminforeceived: function () {}
        });
    }, function() {}, 'ALL', 0, 10);
    ```

* After
    
    ```js
    toast.tvchannel.tune({
        major: 7,
        minor: 1
    },{
        onsuccess: function() {},
        onnosignal: function() {},
        onprograminforeceived: function() {}
    }, function() {});
    ```

####tuneUp
* Before

    ```js
    tizen.tvchannel.tuneUp({
        onsuccess: function() {},
        onnosignal: function() {},
        onprograminforeceived: function() {}
    }, function() {}, 'ALL');
    ```

* After
    
    ```js
    toast.tvchannel.tuneUp({
        onsuccess: function() {},
        onnosignal: function() {},
        onprograminforeceived: function() {}
    }, function() {});
    ```

####tuneDown

* Before

    ```js
    tizen.tvchannel.tuneDown({
        onsuccess: function() {},
        onnosignal: function() {},
        onprograminforeceived: function() {}
    }, function() {}, 'ALL');
    ```

* After
    
    ```js
    toast.tvchannel.tuneDown({
        onsuccess: function() {},
        onnosignal: function() {},
        onprograminforeceived: function() {}
    }, function() {});
    });   
    ```

####findChannel
* Before

    ```js
    tizen.tvchannel.findChannel(7, 1, function() {}, function() {});
    ```

* After
    
    ```js
    toast.tvchannel.findChannel(7, 1, function() {}, function() {});
    ```

####getChannelList
* Before

    ```js
    tizen.tvchannel.getChannelList(function() {}, function() {}, 'ALL', 0, 10);    
    ```

* After
    
    ```js
    toast.tvchannel.getChannelList(function() {}, function() {}, 'ALL', 0, 10
    ```js);   
    ```

####getCurrentChannel
* Before

    ```js
    var channelInfo = tizen.tvchannel.getCurrentChannel();
    ```

* After
    
    ```js
    toast.tvchannel.getCurrentChannel(function() {}, function() {});
    ```

####getProgramList
* Before
    ```js
    var channelInfo = tizen.tvchannel.getCurrentChannel();
    tizen.tvchannel.getProgramList(channelInfo, tizen.time.getCurrentDateTime(), function() {}, function() {}, 3); 
    ```

* After
    
    ```js
    toast.tvchannel.getCurrentChannel(function(channelInfo) {
        toast.tvchannel.getProgramList(channelInfo, new Date(), function() {}, function() {}, 3);   
    }, function() {});
    ```

####getCurrentProgram
* Before

    ```js
    var programInfo = tizen.tvchannel.getCurrentProgram();  
    ```

* After
    
    ```js
    toast.tvchannel.getCurrentProgram(function() {}, function() {});   
    ```

####addChannelChangeListener
* Before

    ```js
    var channelListenerID = tizen.tvchannel.addChannelChangeListener(function() {});
    ```

* After
    
    ```js
    var testFunc = function() {};
    toast.tvchannel.addChannelChangeListener(testFunc);   
    ```

####removeChannelChangeListener
* Before

    ```js
    var channelListenerID = tizen.tvchannel.addChannelChangeListener(function() {});
    tizen.tvchannel.removeChannelChangeListener(channelListenerID);
    ```

* After
    
    ```js
    var testFunc = function() {};
    toast.tvchannel.addChannelChangeListener(testFunc);
    toast.tvchannel.removeChannelChangeListener(testFunc);   
    ```
