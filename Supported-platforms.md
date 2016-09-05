## Supported platforms

<table>
  <tr align="center">
    <td rowspan="2" style="">Module Name</td>
    <td rowspan="2" style="">Method Name</td>
    <td rowspan="2" style="">Browser</td>
    <td colspan="2" style="">Legacy Samsung Smart TV</td>
    <td colspan="2" style="">Tizen Samsung Smart TV</td>
    <td colspan="2" style="">WebOS LG Smart TV</td>
    <td rowspan="2" style="">MEMO</td>
  </tr>
  <tr align="center"><td>Emulator (ver 5.1)</td><td>Device ('12 - '14)</td><td>Emulator (ver 2.3.1)</td><td>Device ('15 - '16)</td><td>Emulator (ver 3.0.0)</td><td>Device ('14 - '16)</td></tr>
  <tr align="center"><td>IME</td><td></td><td>X</td><td>X</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>Cancel event is not supported on webos platform.<br>It has restrictions not to occur blur event when closing IME using return key.</td></tr>
  <tr align="center"><td rowspan="3">toast.application</td><td>exit</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>launchApp</td><td>X</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getRequestedAppInfo</td><td>X</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td rowspan="4">toast.inputdevice</td><td>getSupportedKeys</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getKey</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>registerKey</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td rowspan="2">This API is not supported on webos platform. It might not work as real operation. It is supported to avoid error on webos platform.
  <tr align="center"><td>unregisterKey</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td></td><td></td></tr>
  <tr align="center"><td rowspan="8">toast.tvaudiocontrol</td><td>setMute</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>isMute</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>setVolume</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>setVolumeUp</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>setVolumeDown</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getVolume</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>setVolumeChangeListener</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>unsetVulumeChangeListener</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td rowspan="5">toast.tvwindow</td><td>setSource</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getSource</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>show</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>hide</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getRect</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td rowspan="10">toast.tvchannel</td><td>tune</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>tuneUp</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>tuneDown</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>findChannel</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getChannelList</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getCurrentChannel</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getProgramList</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getCurrentProgram</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>addChannelChangeListener</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>removeChannelChangeListener</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td rowspan="14">toast.Media</td><td>getInstance</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>open</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>play</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>stop</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>pause</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>seekTo</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getDuration</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getCurrentPosition</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>setListener</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>unsetListener</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>getContainerElement</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>syncVideoRect</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>resetPlugin</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td>attachPlugin</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td>O</td><td></td></tr>
  <tr align="center"><td rowspan="2">toast.MediaPlugin</td><td>setOption</td><td>X</td><td>X</td><td>O</td><td>X</td><td>O</td><td>X</td><td>O</td><td>MPEG-DASH is not recommended on webOS.<br>Smooth Streaming is not recommended on webOS.<br>Please refer to the following URL for detail.<br>[Orsay / Tizen](https://www.samsungdforum.com/Tizen/Spec#2016TVSpec)<br>[WebOS](http://developer.lge.com/webOSTV/discover/specifications/webos-tv-platform/supported-media-formats/)
</td></tr>
  <tr align="center"><td>unsetOption</td><td>X</td><td>X</td><td>O</td><td>X</td><td>O</td><td>X</td><td>O</td><td></td></tr>
  <tr align="center"><td rowspan="2">toast.drminfo</td><td>getEsn</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
  <tr align="center"><td>getSdi</td><td>O</td><td>X</td><td>O</td><td>O</td><td>O</td><td>X</td><td>X</td><td></td></tr>
 </table>
