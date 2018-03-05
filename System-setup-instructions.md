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
uwsgi -p 4 --socket 0.0.0.0:5000 --protocol=http -w __init__:app --logto2 scaleout-test-prog.log
```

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

## 其他資訊

* [How to use scaleout-ctl.py](https://github.com/testcorner/scaleout-test-prog/wiki/CLI)
