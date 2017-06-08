
## 目前測試使用 adb shell am instrument

先以 adb push apk (主程式、測試腳本) 方式將檔案至我們所要測試的裝置中

範例指令：
```
adb push /Users/kuo/AndroidStudioProjects/android-testing-checkpoints/final/app/build/outputs/apk/app-mock-debug.apk /data/local/tmp/com.example.android.testing.notes.mock
```

再用 adb shell pm install -r packagename 的指令進行 apk 的安裝

範例指令：
```
adb shell pm install -r "/data/local/tmp/com.example.android.testing.notes.mock.test"
```

接下來就是進行測試 adb shell am instrument -w test_package/runner_class

範例指令：
```
adb shell am instrument -w com.example.android.testing.notes.mock.test/android.support.test.runner.AndroidJUnitRunner
```

目前侷限在 Google Testing Sample Code 所產生出來的 apk/test apk 放置在指定的目錄下執行程式
及
目前code無法支援Server連接多隻裝置時進行測試 及 使用者將上傳自己的 test / apk 檔案

目前Server連接單支手機的結果：
[[images/result5.png]]


## 0608目前進度

我們使用ftp方式來做上傳.apk檔案

### example
```
$ curl 'http://127.0.0.1:5000/uploads?test_project_name=test1
&apk_file=/Users/kuo/Documents/GitHub/google%20sample/android-testing-checkpoints/final/app/build/outputs/apk/app-mock-debug.apk
&apk_test_file=/Users/kuo/Documents/GitHub/google%20sample/android-testing-checkpoints/final/app/build/outputs/apk/app-mock-debug-androidTest.apk'
```
[[images/result6.png]]

[[images/result7.png]]