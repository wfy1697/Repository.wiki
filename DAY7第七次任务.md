# 模块

python是面向对象的解释型语言，脚本是用解释器来编译的，python提供了一个方法，把定义都存放在文件中，为一些脚本或交互实例使用，这个文件被称为模块。

***

## 1.什么是模块

在介绍模块之前，先回顾以前之前学过的只是。列表、元组、字典、集合等都被称为容器，它们可以封装数据；函数可以把一些语句封装在一起；类的作用是封装方法和属性。那么模块则是封装程序文件。

## 2.命名空间

命名空间可以因对象的不同分为以下几种：
<br>
（1）内置命名空间（Built-in Namespaces）
python运行起来它就存在了，内置函数的命名空间都属于内置空间，这是python自带的，因此可以直接运行它们，如id()、type()、append()等。
<br>
（2）全局命名空间（Module：Global Namespaces）
<br>
每个模块都有自己的一个空间，不同的模块之间相互独立，就算命名相同，里面的东西也是互不干扰的。
<br>
（3）本地命名空间（Function & Class：Local Namespaces）
<br>
模块里面的东西定义的命名空间就是本地命名空间，如果返回了结果或者抛出异常，则本地命名空间也就结束了。
<br>
![](https://img-blog.csdnimg.cn/20181228200005502)
程序在查询上述三种命名空间的时候，就按照从里到外的顺序，即：Local Namespaces --> Global Namesspaces --> Built-in Namesspaces。

## 3.导入模块

首先创建一个模块


```python
#practice.py
def say(name):
    print('hello，%s'%name)

def eat():
    print('吃了吗？')
```

（1）import 模块名


```python
import practice

practice.say('小王') #hello，小王
practice.eat() #吃了吗？
```

（2）from 模块名 import 函数名


```python
from practice import say,eat

say('小王') #hello，小王
eat() #吃了吗？
```

这种形式可以使方法或或者函数直接在当前模块中调用。

（3）import模块名as新名字


```python
import practice as exercise

exercise.say('小王') #hello，小王
exercise.eat() #吃了吗？
```

这个功能可以理解为重命名，嗯。

## 4. `if __name__ == '__main__'`

python是脚本语言，动态逐行解释运行，从脚本的第一行开始运行，没有统一的入口。
<br>
我们把前面建立的模块稍微修改成如下的形式：


```python
#practice.py
def say(name):
    print('hello，%s'%name)

def eat():
    print('吃了吗？')

eat() #新增的内容
```

运行一下main.py看看结果


```python
#main.py
import practice

practice .say('小王')
practice .eat()
-------------------
吃了吗？
hello，小王
吃了吗？
```

可以发现上面多了一个“吃了吗”，是什么原因呢？问题在于practice.py中的eat()也被运行了，然而我们并不需要它运行，那么就可使用`if __name__ == "__main__":`来解决这个问题。


```python
#practice.py
def say(name):
    print('hello，%s'%name)

def eat():
    print('吃了吗？')
if __name__=="__main__":
    eat() #新增的内容
```

这样问题就解决了。

`__name__`：是内置变量，可用于表示当前模块的名字。


```python
#main.py
import practice

print(__name__)
#__main__
print(practice.__name__)
#practice
```

由上面的例子可以看出，一个模块被直接运行时，其`__name__`值为`__main__`，因此 `if __name__ == '__main__'`的含义就是只有在当前模块才会执行。

## 5. 搜索路径


```python
import sys

print(sys.path)

---------------------------------
'''
['E:\\pythonexercise\\10.29.1', 'E:\\pythonexercise\\10.29.1',
'D:\\software\\PyCharm 2020.2.3\\plugins\\python\\helpers\\pycharm_display',
'D:\\Python\\python38.zip', 'D:\\Python\\DLLs', 'D:\\Python\\lib', 'D:\\Python',
'E:\\pythonexercise\\10.29.1\\venv', 'E:\\pythonexercise\\10.29.1\\venv\\lib\\site-packages',
'D:\\Python\\lib\\site-packages', 'D:\\Python\\lib\\site-packages\\win32', 'D:\\Python\\lib\\site-packages\\win32\\lib',
'D:\\Python\\lib\\site-packages\\Pythonwin', 'D:\\software\\PyCharm 2020.2.3\\plugins\\python\\helpers\\pycharm_matplotlib_backend']
'''
```

Python就是通过上面这些目录名来搜索路径的，搜索路径是在 Python 编译或安装的时候确定的，安装新的库应该也会修改。搜索路径被存储在 `sys` 模块中的 `path` 变量中。搜索路径是在 Python 编译或安装的时候确定的，安装新的库应该也会修改。搜索路径被存储在 `sys` 模块中的 `path` 变量中。

## 6. 包（package）

包是一种管理 Python 模块命名空间的形式，采用"点模块名称"。
<br>
创建包分为三个步骤：
<br>&nbsp;	&nbsp;
（1）创建一个文件夹，用于存放相关的模块，文件夹的名字即包的名字。
<br>&nbsp;	&nbsp;
（2）在文件夹中创建一个 `__init__.py` 的模块文件，内容可以为空。
<br>&nbsp;	&nbsp;
（3）将相关的模块放入文件夹中。
<br><br>
不妨假设你想设计一套统一处理声音文件和数据的模块（或者称之为一个"包"）。
现存很多种不同的音频文件格式（基本上都是通过后缀名区分的，例如： .wav，.aiff，.au），所以你需要有一组不断增加的模块，用来在不同的格式之间转换。
并且针对这些音频数据，还有很多不同的操作（比如混音，添加回声，增加均衡器功能，创建人造立体声效果），所以你还需要一组怎么也写不完的模块来处理这些操作。
<br>这里给出了一种可能的包结构（在分层的文件系统中）:


```python
sound/                          顶层包
      __init__.py               初始化 sound 包
      formats/                  文件格式转换子包
              __init__.py
              wavread.py
              wavwrite.py
              aiffread.py
              aiffwrite.py
              auread.py
              auwrite.py
              ...
      effects/                  声音效果子包
              __init__.py
              echo.py
              surround.py
              reverse.py
              ...
      filters/                  filters 子包
              __init__.py
              equalizer.py
              vocoder.py
              karaoke.py
              ...
```

在导入一个包的时候，Python 会根据 `sys.path` 中的目录来寻找这个包中包含的子目录。

目录只有包含一个叫做 `__init__.py` 的文件才会被认作是一个包，最简单的情况，放一个空的 `__init__.py` 就可以了。


```python
import sound.effects.echo
```

这将会导入子模块 `sound.effects.echo`。 他必须使用全名去访问:


```python
sound.effects.echo.echofilter(input, output, delay=0.7, atten=4)
```

还有一种导入子模块的方法是：


```python
from sound.effects import echo
```

这同样会导入子模块: echo，并且他不需要那些冗长的前缀，所以他可以这样使用：


```python
echo.echofilter(input, output, delay=0.7, atten=4)
```

还有一种变化就是直接导入一个函数或者变量：


```python
from sound.effects.echo import echofilter
```

同样的，这种方法会导入子模块: echo，并且可以直接使用他的 echofilter() 函数：


```python
echofilter(input, output, delay=0.7, atten=4)
```

注意当使用 `from package import item` 这种形式的时候，对应的 `item` 既可以是包里面的子模块（子包），或者包里面定义的其他名称，比如函数，类或者变量。

如果使用`from sound.effects import *`会找到这个包中所有的子模块，一个个导入进来，但是我们并不主张这种方法，因为会这种方法经常会导致代码的可读性降低。


```python

```


```python

```


```python

```


```python

```


```python

```


```python

```


```python

```