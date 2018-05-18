
我們將在`ubuntu 14.04` 系統中安裝 `Nginx、uWSGI`

## 安裝Nginx流程

### Step 1.

我們將在系統中安裝 **`Nxgin`**

```
$ sudo apt-get update

$ sudo apt-get upgrade

$ sudo apt-get install nginx
```

我們可以使用一下指令來做服務的 **執行/停止/重啟**
```
$ sudo service nginx start     // 執行

$ sudo service nginx stop      // 停止

$ sudo service nginx restart   // 重啟
```

## 安裝uWSGI流程

### Step1.

我們將在系統中先安裝 **`python-pip`**

* Install Easy Install
  ```
  $ sudo apt-get install python-setuptools python-dev build-essential 
  ```
* Install pip
  ```
  $ sudo easy_install pip
  ```
* Install virtualenv （創建隔離的虛擬環境）
  ```
  $ sudo pip install --upgrade virtualenv 
  ```

### Step 2.

安裝 **uWSGI**

```
$ sudo pip install uwsgi
```

## 第一支Test程式專案

### Step 1.

在`/home/`**`username`**下創立一個**my_app**資料夾，並移動到my_app目錄下
```
$ mkdir my_app
$ cd my_app
```
### Step 2.

創建一個**app**資料夾來包含你的Python應用程序模塊
```
$ mkdir app
```
### Step 3.

運行以下命令使用文本編輯器nano創建一個wsgi.py：
```
$ nano wsgi.py
```

將第一支的WSGI應用程序代碼貼上到wsgi.py文件裡

```python
def application(env, start_response):
    start_response('200 OK', [('Content-Type', 'text/html')])
    return ["Hello!"]
```

### Step 4.

運行服務器

* 簡單使用示例：
  ```
  uwsgi --processesp [option 1] --threads [option 2] --socket [option 3] --protocol=http .. -w [wsgi file with app. callable]
  ```

* 要簡單地運行uWSGI從wsgi.py開始提供應用程序，請運行以下命令：
  ```
  uwsgi --processes 4 --threads 4 --socket :5000 --protocol=http -w __init__:app
  ```

##執行結果

### command 執行結果

[[images/result2.png]]

### 瀏覽器 瀏覽結果

[[images/result1.png]]

## 參考文獻

  * [How to Deploy Python WSGI Applications Using uWSGI Web Server with Nginx](https://www.digitalocean.com/community/tutorials/how-to-deploy-python-wsgi-applications-using-uwsgi-web-server-with-nginx)
