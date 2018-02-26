# 事前準備

* 系統版本：ubuntu 14.04
* 安裝 Git 套件
    ```
    sudo apt-get install git
    ```
* 安裝 pip 套件
   ```
   sudo apt-get -y install python-pip
   ```
* 安裝 Flask 套件
   ```
   sudo pip install Flask
   ```
* 安裝 uwsgi 套件
   ```
   sudo pip install uwsgi
   ```
* 安裝 Android Sdk (並設定ANDROID_HOME環境變數)

## 如何執行專案

### git clone github 上的專案

```
git clone https://github.com/testcorner/scaleout-test-prog.git
cd scaleout-test-prog
git checkout story3
git pull origin story3
```

### uwsgi 執行 __init__.py

```
uwsgi -p 4 --socket 0.0.0.0:5000 --protocol=http -w __init__:app
```

### Server 連接 ip 位置 

[[images/result11.png]]

### Server 連接 ip 位置修改

在 __init__.py 文件中有一個 host='127.0.0.1' 這邊直接修改就可以執行了


[[images/result12.png]]

### 問題排除 

如果執行 __init__.py 出現以下問題

```
socket.error: [Errno 48] Address already in use
``` 

請使用

```
sudo lsof -i:5000
```

[[images/result13.png]]

刪除這個佔用的 PID

```
kill <PID>
```

### 使用 curl 

使用 curl 時，會因為 <Folder> 的不同而有不同給定 POST 參數值

```
curl -d "param1=value1&param2=value2" -X POST http://127.0.0.1:5000/<Folder>
```

#### Story2

程式設計是在根目錄下，所以是不需要給定 Folder 與 POST 的參數值

[[images/result14.png]]

#### The action before the testing

* 我們將所連結的裝置運用手動方式作更新，系統接收到指令時，會在系統中產生出一個 `devices.json` 檔案，並會影響到接下來判斷符合需要的測試裝置喔！！

EX :

```
curl http://127.0.0.1:5000/get_devices_info
```

#### Story3

在 Story3 開始我們加入 Folder 與 POST 參數值

[[images/result15.png]]

需要針對不同的 Folder 加入不同的 POST 參數值

* 上傳 apk_file (主程式) 與 apk_test_file (測試腳本)，並給予 test_project_name (測試專案名稱)

| Folder          | POST type          | param                                              |
| --------------- |:------------------:| --------------------------------------------------:|
| uploads         | -F <br> -F <br> -F | test_project_name <br> apk_file <br> apk_test_file |

EX : 

```
curl -F "test_project_name=story5" -F "apk_file=@app-mock-debug.apk" -F "apk_test_file=@app-mock-debug-androidTest.apk" -X POST http://127.0.0.1:5000/uploads
```

* 執行測試 test_project_name (測試專案名稱) 與 test_device_amount (測試裝置數量)

| Folder          | POST type          | param                                              |
| -------------   |:------------------:| --------------------------------------------------:|
| testing_project | -d <br> -d         | test_project_name <br> test_device_amount          |

EX : 

```
curl -d "test_project_name=story5&&test_device_amount=2" -X POST http://127.0.0.1:5000/testing_project
```

#### 8/11 Update uploads JSON <project> <devices> conditions for performing tests

| Folder                  | POST type          | param                |
| ----------------------- |:------------------:| --------------------:|
| uploads_testing_project | -F                 | testing_project_json |

EX : 

```
curl -F "testing_project_json=@example_upload_testing_project.json" -X POST http://127.0.0.1:5000/uploads_testing_project
```
* JSON <project> <devices> 條件文件說明

```
example_upload_testing_project.json   
│
└─── project
│    │
│    │  project_name : <string>
│   
└─── devices
     │
     │  os           : <array>
     │  API Level    : <array>
     │  deviceType   : <array>
     │  display      : <array>
     │  arch         : <array>
```

* JSON文件檔案內容

```
{
    "project": 
        {
            "project_name": "story3"
        }
    ,
    "devices": 
        {
            "os"        : [ "7.0", "6.0", "7.1.1" ],
            "API Level" : [ "24", "23", "25" ],
            "deviceType": [ "Smartphone", "Tablet" ],
            "display"   : [ "420", "480" ],
            "arch"      : [ "x86", "x86_64", "armeabi-v7a", "arm64-v8a" ]
        }
}
```

#### Story4

| Folder             |
| ------------------ |
| get_devices_status |

EX : 

```
curl http://127.0.0.1:5000/get_devices_status
```

[[images/result16.png]]

[[images/result17.png]]

[[images/result18.png]]
