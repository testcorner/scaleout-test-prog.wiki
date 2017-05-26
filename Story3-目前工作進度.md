```sh
Testing started at 5:31 AM ...

05/15 05:31:44: Launching Tests in 'com.google.android.perftesting.RepeatSample'
$ adb push /Users/kuo/GitHub/KKbox/android-perf-testing/app/build/outputs/apk/app-debug.apk /data/local/tmp/com.google.android.perftesting
$ adb shell pm install -r "/data/local/tmp/com.google.android.perftesting"
	pkg: /data/local/tmp/com.google.android.perftesting
Success


$ adb push /Users/kuo/GitHub/KKbox/android-perf-testing/app/build/outputs/apk/app-debug-androidTest-unaligned.apk /data/local/tmp/com.google.android.perftesting.test
$ adb shell pm install -r "/data/local/tmp/com.google.android.perftesting.test"
	pkg: /data/local/tmp/com.google.android.perftesting.test
Success


Running tests

$ adb shell am instrument -w -r   -e annotation com.google.android.perftesting.common.PerfTest -e package com.google.android.perftesting.RepeatSample -e debug false -e listener com.google.android.perftesting.TestListener -e disableAnalytics true com.google.android.perftesting.test/android.support.test.runner.AndroidJUnitRunner
Client not ready yet..
Started running tests
Tests ran to completion.
```

執行測試指令後的command line的結果

```sh
kuo@Macintosh:~/D/a/final
➤ adb shell am instrument -w -r   -e annotation com.google.android.perftesting.common.PerfTest -e package com.google.android.perftesting.RepeatSample -e debug false -e listener com.google.android.perftesting.TestListener -e disableAnalytics true com.google.android.perftesting.test/android.support.test.runner.AndroidJUnitRunner
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
com.google.android.perftesting.RepeatSample.Launch:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=Test
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Launch
INSTRUMENTATION_STATUS: current=1
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=Test
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Launch
INSTRUMENTATION_STATUS: current=1
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
com.google.android.perftesting.RepeatSample.MainMenu:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=radioStation
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.MainMenu
INSTRUMENTATION_STATUS: current=2
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=radioStation
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.MainMenu
INSTRUMENTATION_STATUS: current=2
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=letsMusic
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.MainMenu
INSTRUMENTATION_STATUS: current=3
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=letsMusic
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.MainMenu
INSTRUMENTATION_STATUS: current=3
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
com.google.android.perftesting.RepeatSample.RadioStation:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=radioStation
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.RadioStation
INSTRUMENTATION_STATUS: current=4
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=radioStation
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.RadioStation
INSTRUMENTATION_STATUS: current=4
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
com.google.android.perftesting.RepeatSample.Settings:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=turnPage
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Settings
INSTRUMENTATION_STATUS: current=5
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=turnPage
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Settings
INSTRUMENTATION_STATUS: current=5
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=
com.google.android.perftesting.RepeatSample.Together:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=turnPage
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Together
INSTRUMENTATION_STATUS: current=6
INSTRUMENTATION_STATUS_CODE: 1
INSTRUMENTATION_STATUS: numtests=6
INSTRUMENTATION_STATUS: stream=.
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=turnPage
INSTRUMENTATION_STATUS: class=com.google.android.perftesting.RepeatSample.Together
INSTRUMENTATION_STATUS: current=6
INSTRUMENTATION_STATUS_CODE: 0
INSTRUMENTATION_RESULT: stream=

Time: 27.672

OK (6 tests)


INSTRUMENTATION_CODE: -1

```