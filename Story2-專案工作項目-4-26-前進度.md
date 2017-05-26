
## 目前測試使用 adb devices

* wsgi.py 程式碼

```python

import subprocess
import sys
import os
import re

from subprocess import check_output, CalledProcessError

def application(env, start_response):
    start_response('200 OK', [('Content-Type', 'text/html')])
    out = split_lines(subprocess.check_output(['adb', 'devices']))
    devices = []
    for line in out[1:]:
        if not line.strip():
            continue
        if 'offline' in line:
            continue
        devices.append(line)
    ret = ''.join(devices)
    return[ret]

def split_lines(s):
    """Splits lines in a way that works even on Windows and old devices.
    Windows will see \r\n instead of \n, old devices do the same, old devices
    on Windows will see \r\r\n.
    """
    # rstrip is used here to workaround a difference between splineslines and
    # re.split:
    # >>> 'foo\n'.splitlines()
    # ['foo']
    # >>> re.split(r'\n', 'foo\n')
    # ['foo', '']
    return re.split(r'[\r\n]+', s.rstrip())
  
```

## command 目前執行結果

[[images/result3.png]]

### 瀏覽器 瀏覽結果

[[images/result4.png]]

## 參考文獻

  * [Google Git - android/platform/development/master/./python-packages/adb/device.py](https://android.googlesource.com/platform/development/+/master/python-packages/adb/device.py)