# 1.datetime模块

datetime 是 Python 中处理日期的标准模块，它提供了 4 种对日期和时间进行处理的类：**datetime**、**date**、**time** 和 **timedelta**。使用import引入后可以直接使用。

## 1.1 datetime类


```python
class datetime(date):
    def __init__(self, year, month, day, hour, minute, second, microsecond, tzinfo)
        pass
    def now(cls, tz=None):
        pass
    def timestamp(self):
        pass
    def fromtimestamp(cls, t, tz=None):
        pass
    def date(self):
        pass
    def time(self):
        pass
    def year(self):
        pass
    def month(self):
        pass
    def day(self):
        pass
    def hour(self):
        pass
    def minute(self):
        pass
    def second(self):
        pass
    def isoweekday(self):
        pass
    def strftime(self, fmt):
        pass
    def combine(cls, date, time, tzinfo=True):
        pass
```

(1) `datetime.now(tz=None)` 获取当前的日期时间，输出顺序为：年、月、日、时、分、秒、微秒。
<br>
(2)`datetime.timestamp()` 获取以 1970年1月1日为起点记录的秒数。
<br>
(3)`datetime.fromtimestamp(tz=None)` 使用 unixtimestamp 创建一个 datetime。

创建一个新的datetime对象


```python
import datetime

dt = datetime.datetime(year=2020, month=10, day=30, hour=20, minute=56, second=59)
print(dt)  # 2020-10-30 20:56:59
print(dt.timestamp())  # 1604062619.0

dt = datetime.datetime.fromtimestamp(1604062619.0)
print(dt)  # 2020-10-30 20:56:59
print(type(dt)) # <class 'datetime.datetime'>

dt = datetime.datetime.now()
print(dt)  # 2020-10-30 21:00:21.474420
print(type(dt))  # <class 'datetime.datetime'>
```

    2020-10-30 20:56:59
    1604062619.0
    2020-10-30 20:56:59
    <class 'datetime.datetime'>
    2020-10-30 21:00:21.474420
    <class 'datetime.datetime'>


|符号|说明|
|---|:--|
|`%a`|本地简化星期名称（如星期一，返回 Mon）&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                               &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                          
|`%A`|本地完整星期名称（如星期一，返回 Monday）
|`%b`|本地简化的月份名称（如一月，返回 Jan）
|`%B`|本地完整的月份名称（如一月，返回 January）
|`%c`|本地相应的日期表示和时间表示
|`%d`|月内中的一天（0-31）
|`%H`|24小时制小时数（0-23）
|`%I`|12小时制小时数（01-12）
|`%j`|年内的一天（001-366）
|`%m`|月份（01-12）
|`%M`|分钟数（00-59）
|`%p`|本地A.M.或P.M.的等价符
|`%S`|秒（00-59）
|`%U`|一年中的星期数（00-53）星期天为星期的开始
|`%w`|星期（0-6），星期天为星期的开始
|`%W`|一年中的星期数（00-53）星期一为星期的开始
|`%x`|本地相应的日期表示
|`%X`|本地相应的时间表示
|`%y`|两位数的年份表示（00-99）
|`%Y`|四位数的年份表示（0000-9999）
|`%Z`|当前时区的名称（如果是本地时间，返回空字符串）
|`%%`|%号本身

如何将 datetime 对象转换为任何格式的日期？


```python
import datetime

dt = datetime.datetime(year=2020, month=10, day=30, hour=21, minute=16, second=49)
s = dt.strftime("'%Y-%m-%d %H:%M:%S")
print(s)  # '2020-10-30 21:16:49

s = dt.strftime('%d %B, %Y, %A')
print(s)  # 25 June, 2020, Thursday
```

    '2020-10-30 21:16:49
    30 October, 2020, Friday


- `datetime.date(year,month,day)` 返回日期部分,参数分别是yeara,month，day，最多三个。
- `datetime.time()` 返回时间部分，参数分别是hour,minute,second,millisecond，最多四个，另外不带有tzinfo属性。
- `datetime.year` 年
- `datetime.month` 月
- `datetime.day` 日
- `datetime.hour` 小时
- `datetime.minute` 分钟
- `datetime.second` 秒
- `datetime.isoweekday` 星期几

datetime 对象包含很多与日期时间相关的实用功能。


```python
import datetime

dt = datetime.datetime(year=2020, month=10, day=30, hour=21, minute=41, second=49)
print(dt.date())  # 2020-10-30
print(type(dt.date()))  # <class 'datetime.date'>
print(dt.time())  # 21:41:49
print(type(dt.time()))  # <class 'datetime.time'>
print(dt.year)  # 2020
print(dt.month)  # 10
print(dt.day)  # 30
print(dt.hour)  # 21
print(dt.minute)  # 41
print(dt.second)  # 49
print(dt.isoweekday())  # 5

```

    2020-10-30
    <class 'datetime.date'>
    21:41:49
    <class 'datetime.time'>
    2020
    10
    30
    21
    41
    49
    5


dateutil 中的 parser 模块可以将含有字符串日期的数据集或表格转换成datetime对象。

`parser.parse(timestr, parserinfo=None, **kwargs)` 

在 python 中将字符串解析为 datetime对象


```python
from dateutil import parser

s = '2020-10-30'
dt = parser.parse(s)
print(dt)  # 2020-10-30 00:00:00
print(type(dt))  # <class 'datetime.datetime'>

s = 'October 30, 2020, 09:47pm'
dt = parser.parse(s)
print(dt)  # 2020-10-30 21:47:00
print(type(dt))  # <class 'datetime.datetime'>
```

    2020-10-30 00:00:00
    <class 'datetime.datetime'>
    2020-10-30 21:47:00
    <class 'datetime.datetime'>


## 1.2 date类


```python
class date:
    def __init__(self, year, month, day):
        pass
    def today(cls):
        pass
```

`date.today()` 获取当前日期信息。

在 Python 中获取当前日期和时间


```python
import datetime

d = datetime.date(2020, 10, 30)
print(d)  # 2020-10-30
print(type(d))  # <class 'datetime.date'>

d = datetime.date.today()
print(d)  # 2020-10-30
print(type(d))  # <class 'datetime.date'>
```

    2020-10-30
    <class 'datetime.date'>
    2020-10-30
    <class 'datetime.date'>


## 1.3 time类


```python
class time:
    def __init__(self, hour, minute, second, microsecond, tzinfo):
        pass
```

如何使用 datetime.time() 类


```python
import datetime

t = datetime.time(22, 9, 23, 12980)
print(t)  # 12:09:23.012980
print(type(t))  # <class 'datetime.time'>
```

    22:09:23.012980
    <class 'datetime.time'>


在前面datetime()章节里也有提到datetime.time()的用法。
它的作用是返回时间部分，参数分别是hour,minute,second,millisecond，最多四个，另外不带有tzinfo属性

- 1秒 = 1000 毫秒（milliseconds）
- 1毫秒 = 1000 微妙（microseconds）

## 1.4 timedelta类

`timedelta` 表示具体时间实例中的一段时间。你可以把它们简单想象成两个日期或时间之间的间隔。

它常常被用来从 `datetime` 对象中添加或移除一段特定的时间。


```python
class timedelta(SupportsAbs[timedelta]):
    def __init__(self, days, seconds, microseconds, milliseconds, minutes, hours, weeks,):
        pass
    def days(self):
        pass
    def total_seconds(self):
        pass
```

如何使用 datetime.timedelta() 类


```python
import datetime

td = datetime.timedelta(days=30)
print(td)  # 30 days, 0:00:00
print(type(td))  # <class 'datetime.timedelta'>
print(datetime.date.today())  # 2020-10-30
print(datetime.date.today() + td)  # 2020-11-29

dt1 = datetime.datetime(2020, 10, 30, 10, 10, 0)
dt2 = datetime.datetime(2019, 10, 30, 10, 10, 0)
td = dt1 - dt2
print(td)  # 366 days, 0:00:00 今年是闰年
print(type(td))  # <class 'datetime.timedelta'>

td1 = datetime.timedelta(days=30)  # 30 days
td2 = datetime.timedelta(weeks=1)  # 1 week
td = td1 - td2
print(td)  # 23 days, 0:00:00
print(type(td))  # <class 'datetime.timedelta'>
```

    30 days, 0:00:00
    <class 'datetime.timedelta'>
    2020-10-30
    2020-11-29
    366 days, 0:00:00
    <class 'datetime.timedelta'>
    23 days, 0:00:00
    <class 'datetime.timedelta'>


如果将两个 datetime 对象相减，就会得到表示该时间间隔的 timedelta 对象。

同样地，将两个时间间隔相减，可以得到另一个 timedelta 对象。

## 1.5 习题

1、假设你获取了用户输入的日期和时间如`2020-1-21 9:01:30`，以及一个时区信息如`UTC+5:00`，均是`str`，请编写一个函数将其转换为timestamp：

题目说明:


```python
"""
   
Input file
example1: dt_str='2020-6-1 08:10:30', tz_str='UTC+7:00'
example2: dt_str='2020-5-31 16:10:30', tz_str='UTC-09:00'
   
Output file
result1: 1590973830.0
result2: 1590973830.0
"""
   
   
def to_timestamp(dt_str, tz_str):
    # your code here
        pass
```


```python
import re
from datetime import datetime, timezone, timedelta


def to_timestamp(dt_str, tz_str):
    # 首先，获取用户输入的时间的datetime
    input_dt = datetime.strptime(dt_str, '%Y-%m-%d %H:%M:%S')

    # 上面得到的datetime是没有时区的，因此设置用户输入的对应时区
    # 那么此时需要利用正则获取用户输入的时区
    time_zone_num = re.match(r'UTC([+|-][\d]{1,2}):00', tz_str).group(1)
    time_zone = timezone(timedelta(hours=int(time_zone_num)))  # 创建时区UTC-？？

    # 将上面得到的datetime强制设置为UTC-？？
    input_dt_tz = input_dt.replace(tzinfo=time_zone)

    return input_dt_tz.timestamp()

t1 = to_timestamp('2015-6-1 08:10:30', 'UTC+7:00')
print(t1)
t2 = to_timestamp('2015-5-31 16:10:30', 'UTC-09:00')
print(t2)

###网上找的代码
```

    1433121030.0
    1433121030.0



```python
import datetime

year = int(input('请输入年份：'))
def all_sundays(year):

    date1 = datetime.date(year, 1, 1)
    date2 = datetime.date(year, 12, 31)
    alldays = (date2-date1).days+1

    for i in range(alldays):
        day=date1+datetime.timedelta(days=i)
        b=day.isoweekday()
        if b==7:
            print(day)
        else:
            continue

all_sundays(year)
```

# 2.文件与文件系统

## 2.1打开文件

`open(file, mode='r', buffering=None, encoding=None, errors=None, newline=None, closefd=True)` Open file and return a stream.  Raise OSError upon failure.

- `file`: 必需，文件路径（相对或者绝对路径）。
- `mode`: 可选，文件打开模式
- `buffering`: 设置缓冲
- `encoding`: 一般使用utf8
- `errors`: 报错级别
- `newline`: 区分换行符

| 打开模式 | 执行操作                                                     |
| :------: | :----------------------------------------------------------- |
|   'r'    | 以只读方式打开文件。文件的指针将会放在文件的开头。这是默认模式。&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|   'w'    | 打开一个文件只用于写入。<br>如果该文件已存在则打开文件，并从开头开始编辑。<br>即原有内容会被删除。<br>如果该文件不存在，创建新文件。 |
|   'x'    | 写模式，新建一个文件，如果该文件已存在则会报错。             |
|   'a'    | 追加模式，打开一个文件用于追加。<br>如果该文件已存在，文件指针将会放在文件的结尾。<br>也就是说，新的内容将会被写入到已有内容之后。<br>如果该文件不存在，创建新文件进行写入。 |
|   'b'    | 以二进制模式打开文件。一般用于非文本文件，如：图片。         |
|   't'    | 以文本模式打开（默认）。一般用于文本文件，如：txt。          |
|   '+'    | 可读写模式（可添加到其它模式中使用）                         |

打开一个文件，并返回文件对象，如果该文件无法被打开，会抛出`OSError`。


```python
f = open('wfy.txt',encoding='utf8')
print(f)
# <_io.TextIOWrapper name='将进酒.txt' mode='r' encoding='utf8'>
#由于输出乱码了，我就把原来例子的编码集改成了utf8
for each in f:
    print(each)
```

    <_io.TextIOWrapper name='wfy.txt' mode='r' encoding='utf8'>
    小王你好
    
    最近学什么了


## 2.2文件对象方法

`fileObject.close()` 用于关闭一个已打开的文件。关闭后的文件不能再进行读写操作， 否则会触发`ValueError`错误。


```python
f = open("wfy.txt")
print('文件名:', f.name)  # 文件名: wfy.txt
f.close()
```

    文件名: wfy.txt


- `fileObject.read([size])` 用于从文件读取指定的<u>字符数</u>，如果未给定或为负则读取所有。


```python
f = open('wfy.txt', 'r',encoding='utf8')
line = f.read(2)
print("读取的字符串: %s" % line)
# 读取的字符串: 小王
#读了两个字符
f.close()
```

    读取的字符串: 小王


`fileObject.readline()`读取整行，包括 "\n" 字符。


```python
f = open('wfy.txt', 'r' ,encoding='utf8')
line = f.readline()
print("读取的字符串: %s" % line)
# 小王你好
f.close()
```

    读取的字符串: 小王你好


​    

`fileObject.readlines()`用于读取所有行(直到结束符 EOF)并返回列表，该列表可以由 Python 的 `for... in ...` 结构进行处理。


```python
f = open('wfy.txt', 'r' ,encoding='utf8')
lines = f.readlines()
print(lines) #['小王你好\n', '最近学什么了'] 原例子上没输出啊

for each in lines:
    each.strip()
    print(each)

f.close()
```

    ['小王你好\n', '最近学什么了']
    小王你好
    
    最近学什么了


`fileObject.tell()`返回文件的当前位置，即文件指针当前位置。


```python
f = open('wfy.txt','r',encoding='utf8')
line = f.readline()
print(line)
# 小王你好
pos = f.tell()
print(pos)  # 14
f.close()
```

    小王你好
    
    14


`fileObject.seek(offset[, whence])`用于移动文件读取指针到指定位置。

- `offset`：开始的偏移量，也就是代表需要移动偏移的字节数，如果是负数表示从倒数第几位开始。
- `whence`：可选，默认值为 0。给 `offset` 定义一个参数，表示要从哪个位置开始偏移；0 代表从文件开头开始算起，1 代表从当前位置开始算起，2 代表从文件末尾算起。


```python
f = open('wfy.txt','r',encoding='utf8')
line = f.readline()
print(line)
# 小王你好
line = f.readline()
print(line)
# 最近学什么了
f.seek(0, 0)
line = f.readline()
print(line)
# 小王你好
f.close()
```

    小王你好
    
    最近学什么了
    小王你好


​    


```python
f = open('wfy.txt','wb+')
print(f.write(b'0123456789abcdef'))  # 16,转换成16进制
print(f.seek(5))  # 5
print(f.read(1))  # b'5'
print(f.seek(3, 0))  # 3
print(f.read(1))  # b'3'
```

    16
    5
    b'5'
    3
    b'3'


在文件关闭前或缓冲区刷新前，字符串内容存储在缓冲区中，这时你在文件中是看不到写入的内容的。

如果文件打开模式带`b`，那写入文件内容时，`str`（参数）要用`encode`方法转为`bytes`形式，否则报错：`TypeError: a bytes-like object is required, not 'str'`。


```python
str = '...'
# 文本 = Unicode字符序列
# 相当于 string 类型

str = b'...'
# 文本 = 八位序列(0到255之间的整数)
# 字节文字总是以‘b’或‘B’作为前缀；它们产生一个字节类型的实例，而不是str类型。
# 相当于 byte[]
```

`fileObject.writelines(sequence)`向文件写入一个序列字符串列表，如果需要换行则要自己加入每行的换行符`\n`。


```python
f = open('wfy.txt', 'w+')
seq = ['小王的程序人生\n', '老王的程序人生']
f.writelines(seq)
f.seek(0, 0)
for each in f:
    print(each)
    
# 小王的程序人生
# 老王的程序人生
f.close()
```

    小王的程序人生
    
    老王的程序人生


## 2.3简洁的 with 语句


```python
一些对象定义了标准的清理行为，无论系统是否成功的使用了它，一旦不需要它了，那么这个标准的清理行为就会执行。

关键词 with 语句就可以保证诸如文件之类的对象在使用完之后一定会正确的执行它的清理方法。
```


```python
try:
    f = open('wfy.txt', 'w')
    for line in f:
        print(line)
except OSError as error:
    print('出错啦!%s' % str(error))
finally:
    f.close()

# 出错啦!not readable
```

这段代码执行完毕后，就算在处理过程中出问题了，文件 f 总是会关闭。


```python
try:
    with open('wfy.txt', 'w') as f:
        for line in f:
            print(line)
except OSError as error:
    print('出错啦!%s' % str(error))

# 出错啦!not readable 
```

#  ༺༺以下内容都是复制粘贴༻༻

## 2.4 OS 模块中关于文件/目录常用的函数

不同的操作系统对于文件系统的访问工作原理是不同的，OS（Operation System）模块会自动选择正确的模块并调用。

- `os.getcwd()`用于返回当前工作目录。
- `os.chdir(path)`用于改变当前工作目录到指定的路径。


```python
import os

path = 'C:\\'
print("当前工作目录 : %s" % os.getcwd())
# 当前工作目录 : C:\Users\Administrator\PycharmProjects\untitled1
os.chdir(path)
print("目录修改成功 : %s" % os.getcwd())
# 目录修改成功 : C:\
```

    当前工作目录 : C:\
    目录修改成功 : C:\


`listdir (path='.')`返回`path`指定的文件夹包含的文件或文件夹的名字的列表。


```python
import os

dirs = os.listdir()
for item in dirs:
    print(item)
```

    $Recycle.Bin
    data
    Documents and Settings
    hiberfil.sys
    HP_LaserJet_Pro_MFP_M426-M427
    Intel
    kingsoft
    pagefile.sys
    PerfLogs
    Program Files
    Program Files (x86)
    ProgramData
    Recovery
    swapfile.sys
    System Volume Information
    Users
    Windows


`os.mkdir(path)`创建单层目录，如果该目录已存在抛出异常。


```python
import os

if os.path.isdir(r'.\b') is False:
    os.mkdir(r'.\B')
    os.mkdir(r'.\B\A')

os.mkdir(r'.\C\A') # FileNotFoundError
```

`os.makedirs(path)`用于递归创建多层目录，如果该目录已存在抛出异常。


```python
import os
os.makedirs(r'.\E\A')
```

`os.remove(path)`用于删除指定路径的文件。如果指定的路径是一个目录，将抛出 `OSError`。

首先创建`.\E\A\text.txt`文件，然后进行删除。


```python
import os

print("目录为: %s" % os.listdir(r'.\E\A'))
os.remove(r'.\E\A\test.txt')
print("目录为: %s" % os.listdir(r'.\E\A'))
```

`os.removedirs(path)`递归删除目录，从子目录到父目录逐层尝试删除，遇到目录非空则抛出异常。


```python
import os

print("目录为: %s" % os.listdir(os.getcwd()))
os.removedirs(r'.\E\A')  # 先删除A 然后删除E
print("目录为: %s" % os.listdir(os.getcwd()))
```

    目录为: ['$Recycle.Bin', 'B', 'data', 'Documents and Settings', 'E', 'hiberfil.sys', 'HP_LaserJet_Pro_MFP_M426-M427', 'Intel', 'kingsoft', 'pagefile.sys', 'PerfLogs', 'Program Files', 'Program Files (x86)', 'ProgramData', 'Recovery', 'swapfile.sys', 'System Volume Information', 'Users', 'Windows']
    目录为: ['$Recycle.Bin', 'B', 'data', 'Documents and Settings', 'hiberfil.sys', 'HP_LaserJet_Pro_MFP_M426-M427', 'Intel', 'kingsoft', 'pagefile.sys', 'PerfLogs', 'Program Files', 'Program Files (x86)', 'ProgramData', 'Recovery', 'swapfile.sys', 'System Volume Information', 'Users', 'Windows']


`os.rename(src, dst)`方法用于命名文件或目录，从 `src` 到 `dst`，如果 `dst` 是一个存在的目录, 将抛出 `OSError`。

把test.txt文件重命名为test2.txt。


```python
import os

print("目录为: %s" % os.listdir(os.getcwd()))
os.rename("test.txt", "test2.txt")
print("重命名成功。")
print("目录为: %s" % os.listdir(os.getcwd()))
```

`os.system(command)`运行系统的shell命令（将字符串转化成命令）

先自行创建一个a.py的文件，然后由shell命令打开。


```python
import os

path = os.getcwd() + '\\a.py'
a = os.system(r'python %s' % path)

os.system('calc')  # 打开计算器
```

- `os.curdir`指代当前目录（`.`）
- `os.pardir`指代上一级目录（`..`）
- `os.sep`输出操作系统特定的路径分隔符（win下为`\\`，Linux下为`/`）
- `os.linesep`当前平台使用的行终止符（win下为`\r\n`，Linux下为`\n`）
- `os.name`指代当前使用的操作系统（包括：'mac'，'nt'）


```python
import os

print(os.curdir)  # .
print(os.pardir)  # ..
print(os.sep)  # \
print(os.linesep)
print(os.name)  # nt
```

- `os.path.basename(path)`去掉目录路径，单独返回文件名
- `os.path.dirname(path)`去掉文件名，单独返回目录路径
- `os.path.join(path1[, path2[, ...]])`将 `path1`，`path2` 各部分组合成一个路径名
- `os.path.split(path)`分割文件名与路径，返回`(f_path,f_name)`元组。如果完全使用目录，它会将最后一个目录作为文件名分离，且不会判断文件或者目录是否存在。
- `os.path.splitext(path)`分离文件名与扩展名，返回`(f_path,f_name)`元组。


```python
import os

# 返回文件名
print(os.path.basename(r'C:\test\lsgo.txt'))  # lsgo.txt
# 返回目录路径
print(os.path.dirname(r'C:\test\lsgo.txt'))  # C:\test
# 将目录和文件名合成一个路径
print(os.path.join('C:\\', 'test', 'lsgo.txt'))  # C:\test\lsgo.txt
# 分割文件名与路径
print(os.path.split(r'C:\test\lsgo.txt'))  # ('C:\\test', 'lsgo.txt')
# 分离文件名与扩展名
print(os.path.splitext(r'C:\test\lsgo.txt'))  # ('C:\\test\\lsgo', '.txt')
```

- `os.path.getsize(file)`返回指定文件大小，单位是字节。
- `os.path.getatime(file)`返回指定文件最近的访问时间
- `os.path.getctime(file)`返回指定文件的创建时间
- `os.path.getmtime(file)`返回指定文件的最新的修改时间
- 浮点型秒数，可用time模块的`gmtime()`或`localtime()`函数换算


```python
import os
import time

file = r'.\lsgo.txt'
print(os.path.getsize(file))  # 30
print(os.path.getatime(file))  # 1565593737.347196
print(os.path.getctime(file))  # 1565593737.347196
print(os.path.getmtime(file))  # 1565593797.9298275
print(time.gmtime(os.path.getctime(file)))
# time.struct_time(tm_year=2019, tm_mon=8, tm_mday=12, tm_hour=7, tm_min=8, tm_sec=57, tm_wday=0, tm_yday=224, tm_isdst=0)
print(time.localtime(os.path.getctime(file)))
# time.struct_time(tm_year=2019, tm_mon=8, tm_mday=12, tm_hour=15, tm_min=8, tm_sec=57, tm_wday=0, tm_yday=224, tm_isdst=0)
```

- `os.path.exists(path)`判断指定路径（目录或文件）是否存在
- `os.path.isabs(path)`判断指定路径是否为绝对路径
- `os.path.isdir(path)`判断指定路径是否存在且是一个目录
- `os.path.isfile(path)`判断指定路径是否存在且是一个文件
- `os.path.islink(path)`判断指定路径是否存在且是一个符号链接
- `os.path.ismount(path)`判断指定路径是否存在且是一个悬挂点
- `os.path.samefile(path1,path2)`判断path1和path2两个路径是否指向同一个文件


```python
import os

print(os.path.ismount('D:\\'))  # True
print(os.path.ismount('D:\\Test'))  # False
```

## 2.5序列化与反序列化

Python 的 pickle 模块实现了基本的数据序列和反序列化。

- 通过 pickle 模块的序列化操作我们能够将程序中运行的对象信息保存到文件中去，永久存储。
- 通过 pickle 模块的反序列化操作，我们能够从文件中创建上一次程序保存的对象。

pickle模块中最常用的函数为：

`pickle.dump(obj, file, [,protocol])` 将`obj`对象序列化存入已经打开的`file`中。

- `obj`：想要序列化的`obj`对象。
- `file`:文件名称。
- `protocol`：序列化使用的协议。如果该项省略，则默认为0。如果为负值或`HIGHEST_PROTOCOL`，则使用最高的协议版本。


`pickle.load(file)` 将`file`中的对象序列化读出。

- `file`：文件名称。


```python
import pickle

dataList = [[1, 1, 'yes'],
            [1, 1, 'yes'],
            [1, 0, 'no'],
            [0, 1, 'no'],
            [0, 1, 'no']]
dataDic = {0: [1, 2, 3, 4],
           1: ('a', 'b'),
           2: {'c': 'yes', 'd': 'no'}}

# 使用dump()将数据序列化到文件中
fw = open(r'.\dataFile.pkl', 'wb')

# Pickle the list using the highest protocol available.
pickle.dump(dataList, fw, -1)

# Pickle dictionary using protocol 0.
pickle.dump(dataDic, fw)
fw.close()

# 使用load()将数据从文件中序列化读出
fr = open('dataFile.pkl', 'rb')
data1 = pickle.load(fr)
print(data1)
data2 = pickle.load(fr)
print(data2)
fr.close()

# [[1, 1, 'yes'], [1, 1, 'yes'], [1, 0, 'no'], [0, 1, 'no'], [0, 1, 'no']]
# {0: [1, 2, 3, 4], 1: ('a', 'b'), 2: {'c': 'yes', 'd': 'no'}}
```

## 2.6 习题

1、打开中文字符的文档时，会出现乱码，Python自带的打开文件是否可以指定文字编码？还是只能用相关函数？

可以指定编码集，一般使用‘utf8’

2、编写程序查找最长的单词

输入文档: res/test.txt

题目说明:


```python
"""
   
Input file
   test.txt
   
Output file
   ['general-purpose,', 'object-oriented,']
   
"""
def longest_word(filename):
    # your code here
        pass
```


```python
import os, collections

path = r'./hello.txt'


def longest_word(filename):
    # your code here
    f = open(filename, mode='r')
    wordlist = []
    maxlength = 0
    ret = []
    lines = f.readlines()
    # 对每行利用split空格分割单词，strip去除标点符号，获得一个wordlist
    for each in lines:
        line = each.strip().strip('\n')
        line = line.split(' ')
        for index, item in enumerate(line):
            item = item.strip('.').strip('?').strip('\'').strip(',').strip('(').strip(')')
            line[index] = item
        # print(line)
        wordlist.extend(line)
    # 在wordlist中找最长的单词
    for item in wordlist:
        if len(item) < maxlength:
            continue
        elif len(item) == maxlength:
            ret.append(item)
        else:
            maxlength = len(item)
            ret = []
            ret.append(item)
    return ret


print(longest_word(path))
# ['XiaoWang']

```
## 3.总结
终于学完了，完结撒花(*^▽^*)
<br>
从一个坑跳入另一个坑，pandas我来啦