Welcome to the leakScan wiki!

issue1:
UnicodeDecodeError: ‘ascii’ codec can’t decode byte 0xd7 in position 9: ordinal not in range(128)

修改mimetypes.py文件，路径位于python的安装路径下的Lib\mimetypes.py文件。在import下添加如下几行：<br>
```python
if sys.getdefaultencoding() != 'GBK':
    readload(sys)
    sys.setdefaultencoding('GBK')
```