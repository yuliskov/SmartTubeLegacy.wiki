NOTE: changing the language without Root permission (android 4/5 only). Your device must support connection via adb.

1. Install adb on the PC (https://developer.android.com/studio/command-line/adb.html)
2. Install [moreLocale2](https://github.com/yuliskov/SmartYouTubeTV/releases/download/6.8.20/MoreLocale2-v2.3.1.apk) on your TV
3. Connect to the TV via adb.
4. Issue next command from PC:  
`adb shell pm grant jp.co.c_lis.ccl.morelocale android.permission.CHANGE_CONFIGURATION`
5. Now, you can use moreLocale2 without Root.