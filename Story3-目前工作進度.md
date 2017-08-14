
## 目前測試使用 adb shell am instrument

先以 adb push apk (主程式、測試腳本) 方式將檔案至我們所要測試的裝置中

範例指令：
```
adb push /Users/kuo/AndroidStudioProjects/android-testing-checkpoints/final/app/build/outputs/apk/app-mock-debug.apk /data/local/tmp/com.example.android.testing.notes.mock
```

再用 adb shell pm install -r packagename 的指令進行 apk 的安裝

範例指令：
```
adb shell pm install -r "/data/local/tmp/com.example.android.testing.notes.mock"
```

接下來就是進行測試 adb shell am instrument -w <test_package>/<runner_class>

範例指令：
```
adb shell am instrument -w com.example.android.testing.notes.mock.test/android.support.test.runner.AndroidJUnitRunner
```

目前侷限在 Google Testing Sample Code 所產生出來的 apk/test apk 放置在指定的目錄下執行程式
及
目前code無法支援Server連接多隻裝置時進行測試 及 使用者將上傳自己的 test / apk 檔案

## 0713 work progress

假設已經上傳 apk 到 testing project 的資料夾下面

將可以下測試專案的指令

```
curl -d "test_project_name=<test_project_name>" -X POST http://127.0.0.1:5000/testing_project
```

### 執行結果

[[images/result8.png]]

## 0727 work progress

增加多裝置測試，並可以設定幾隻裝置測試。

```
curl -d "test_project_name=<test_project_name>&&test_device_amount=<number>" -X POST http://127.0.0.1:5000/testing_project
```

### 執行結果

[[images/result9.png]]

###結果存放位置

[[images/result10.png]]