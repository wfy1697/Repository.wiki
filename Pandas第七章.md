# 第7章 文本数据


```python
import pandas as pd
import numpy as np
```

## 一、string类型的性质

### 1. string与object的区别<br>

#### ① 字符存取方法（string accessor methods，如str.count）会返回相应数据的Nullable类型，而object会随缺失值的存在而改变返回类型<br>

#### ② 某些Series方法不能在string上使用，例如： Series.str.decode()，因为存储的是字符串而不是字节<br>

#### ③ string类型在缺失值存储或运算时，类型会广播为pd.NA，而不是浮点型np.nan<br>

#### 其余全部内容在当前版本下完全一致，但迎合Pandas的发展模式，我们仍然全部用string来操作字符串<br>

### 2. string类型的转换

#### 从Pandas的1.1.x版本开始，所有的类型都能够通过astype('string')转为字符串类型


```python
pd.Series([1,'1.']).astype('string')
```




    0     1
    1    1.
    dtype: string




```python
pd.Series([1,2]).astype('string')
```




    0    1
    1    2
    dtype: string




```python
pd.Series([True,False]).astype('string')
```




    0     True
    1    False
    dtype: string



## 二、拆分与拼接

### 1. str.split方法

#### （a）分割符与str的位置元素选取


```python
s = pd.Series(['a_b_c', 'c_d_e', np.nan, 'f_g_h'], dtype="string")
s
```




    0    a_b_c
    1    c_d_e
    2     <NA>
    3    f_g_h
    dtype: string



#### 根据某一个元素分割，默认为空格


```python
s.str.split('_')
```




    0    [a, b, c]
    1    [c, d, e]
    2         <NA>
    3    [f, g, h]
    dtype: object



这里s的类型变成了**object**，因为里面产生了列表，string类型只能含有字符串。

##### 对于str方法可以进行元素的选择，如果该单元格元素是列表，那么str[i]表示取出第i个元素，如果是单个元素，则先把元素转为列表在取出


```python
s.str.split('_').str[1]
```




    0       b
    1       d
    2    <NA>
    3       g
    dtype: object




```python
pd.Series(['a_b_c', ['a','b','c']], dtype="object").str[1]
#第一个元素先转为['a','_','b','_','c']
```




    0    _
    1    b
    dtype: object



#### （b）其他参数

#### expand参数控制了是否将列拆开，拆开后就成了表格的形式，n参数代表最多分割多少次


```python
s.str.split('_',expand=True)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>a</td>
      <td>b</td>
      <td>c</td>
    </tr>
    <tr>
      <th>1</th>
      <td>c</td>
      <td>d</td>
      <td>e</td>
    </tr>
    <tr>
      <th>2</th>
      <td>&lt;NA&gt;</td>
      <td>&lt;NA&gt;</td>
      <td>&lt;NA&gt;</td>
    </tr>
    <tr>
      <th>3</th>
      <td>f</td>
      <td>g</td>
      <td>h</td>
    </tr>
  </tbody>
</table>

</div>



##### 不使用参数expand就不会拆成表格。


```python
s.str.split('_',n=1)
```




    0    [a, b_c]
    1    [c, d_e]
    2        <NA>
    3    [f, g_h]
    dtype: object




```python
s.str.split('_',expand=True,n=1)
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>a</td>
      <td>b_c</td>
    </tr>
    <tr>
      <th>1</th>
      <td>c</td>
      <td>d_e</td>
    </tr>
    <tr>
      <th>2</th>
      <td>&lt;NA&gt;</td>
      <td>&lt;NA&gt;</td>
    </tr>
    <tr>
      <th>3</th>
      <td>f</td>
      <td>g_h</td>
    </tr>
  </tbody>
</table>

</div>



### 2. str.cat方法<br>

#### （a）不同对象的拼接模式<br>

#### cat方法对于不同对象的作用结果并不相同，其中的对象包括：单列、双列、多列<br>

#### ① 对于单个Series而言，就是指所有的元素进行字符合并为一个字符串<br>


```python
s = pd.Series(['ab',None,'d'],dtype='string')
s
```




    0      ab
    1    <NA>
    2       d
    dtype: string




```python
s.str.cat()
```




    'abd'



#### 其中可选sep分隔符参数，和缺失值替代字符na_rep参数


```python
s.str.cat(sep=',')
```




    'ab,d'




```python
s.str.cat(sep=',',na_rep='*')
```




    'ab,*,d'



#### ② 对于两个Series合并而言，是对应索引的元素进行合并


```python
s2 = pd.Series(['24',None,None],dtype='string')
s2
```




    0      24
    1    <NA>
    2    <NA>
    dtype: string




```python
s.str.cat(s2)
```




    0    ab24
    1    <NA>
    2    <NA>
    dtype: string



#### 同样也有相应参数，需要注意的是两个缺失值会被同时替换


```python
s.str.cat(s2,sep=',',na_rep='*')
```




    0    ab,24
    1      *,*
    2      d,*
    dtype: string



#### ③ 多列拼接可以分为表的拼接和多Series拼接

#### 表的拼接


```python
s.str.cat(pd.DataFrame({0:['1','3','5'],1:['5','b',None]},dtype='string'),na_rep='*')
```




    0    ab15
    1     *3b
    2     d5*
    dtype: string



#### 多个Series拼接


```python
s.str.cat([s+'0',s*2])
```




    0    abab0abab
    1         <NA>
    2        dd0dd
    dtype: string



#### （b）cat中的索引对齐<br>

#### 当前版本中，如果两边合并的索引不相同且未指定join参数，默认为左连接，设置join='left'


```python
s2 = pd.Series(list('abc'),index=[1,2,3],dtype='string')
s2
```




    1    a
    2    b
    3    c
    dtype: string




```python
s.str.cat(s2,na_rep='*')
```




    0    ab*
    1     *a
    2     db
    dtype: string



## 三、替换

#### 广义上的替换，就是指str.replace函数的应用，fillna是针对缺失值的替换，上一章已经提及

#### 提到替换，就不可避免地接触到正则表达式，这里默认读者已掌握常见正则表达式知识点，若对其还不了解的，可以通过[这份资料](https://regexone.com/)来熟悉

### 1. str.replace的常见用法


```python
s = pd.Series(['A', 'B', 'C', 'Aaba', 'Baca','', np.nan, 'CABA', 'dog', 'cat'],dtype="string")
s
```




    0       A
    1       B
    2       C
    3    Aaba
    4    Baca
    5        
    6    <NA>
    7    CABA
    8     dog
    9     cat
    dtype: string



#### 第一个值写r开头的正则表达式，后一个写替换的字符串

#### 只对第一个字符串起作用


```python
s.str.replace(r'^[AB]','***')
```




    0       ***
    1       ***
    2         C
    3    ***aba
    4    ***aca
    5          
    6      <NA>
    7      CABA
    8       dog
    9       cat
    dtype: string



### 2. 子组与函数替换

#### 通过正整数调用子组（0返回字符本身，从1开始才是子组）


```python
s.str.replace(r'([ABC])(\w+)',lambda x:x.group(2)[1:]+'*')
```




    0       A
    1       B
    2       C
    3     ba*
    4     ca*
    5        
    6    <NA>
    7     BA*
    8     dog
    9     cat
    dtype: string



#### 利用?P<....>表达式可以对子组命名调用


```python
s.str.replace(r'(?P<one>[ABC])(?P<two>\w+)',lambda x:x.group('two')[1:]+'*')
```




    0       A
    1       B
    2       C
    3     ba*
    4     ca*
    5        
    6    <NA>
    7     BA*
    8     dog
    9     cat
    dtype: string



### 3. 关于str.replace的注意事项<br>

#### 首先，要明确str.replace和replace并不是一个东西：<br>

#### str.replace针对的是object类型或string类型，默认是以正则表达式为操作，目前暂时不支持DataFrame上使用<br>

#### replace针对的是任意类型的序列或数据框，如果要以正则表达式替换，需要设置regex=True，该方法通过字典可支持多列替换<br>

#### 但现在由于string类型的初步引入，用法上出现了一些问题，这些issue有望在以后的版本中修复<br>

#### （a）str.replace赋值参数不得为pd.NA<br>

#### 这听上去非常不合理，例如对满足某些正则条件的字符串替换为缺失值，直接更改为缺失值在当下版本就会报错<br>


```python
#pd.Series(['A','B'],dtype='string').str.replace(r'[A]',pd.NA) #报错
#pd.Series(['A','B'],dtype='O').str.replace(r'[A]',pd.NA) #报错
```

#### 此时，可以先转为object类型再转换回来，曲线救国：


```python
pd.Series(['A','B'],dtype='string').astype('O').replace(r'[A]',pd.NA,regex=True).astype('string')
```




    0    <NA>
    1       B
    dtype: string



#### 至于为什么不用replace函数的regex替换（但string类型replace的非正则替换是可以的），原因在下面一条

#### （b）对于string类型Series，在使用replace函数时不能使用正则表达式替换

#### 该bug现在还未修复


```python
pd.Series(['A','B'],dtype='string').replace(r'[A]','C',regex=True)
```




    0    A
    1    B
    dtype: string




```python
pd.Series(['A','B'],dtype='O').replace(r'[A]','C',regex=True)
```




    0    C
    1    B
    dtype: object



#### 综上，概况的说，除非需要赋值元素为缺失值（转为object再转回来），否则请使用str.replace方法

## 四、子串匹配与提取

### 1. str.extract方法

#### （a）常见用法

`\d`匹配一个数字字符。等价于 [0-9]。


```python
pd.Series(['10-87', '10-88', '10-89'],dtype="string").str.extract(r'([\d]{2})-([\d]{2})')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10</td>
      <td>87</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10</td>
      <td>88</td>
    </tr>
    <tr>
      <th>2</th>
      <td>10</td>
      <td>89</td>
    </tr>
  </tbody>
</table>

</div>



#### 使用子组名作为列名


```python
pd.Series(['10-87', '10-88', '-89'],dtype="string").str.extract(r'(?P<name_1>[\d]{2})-(?P<name_2>[\d]{2})')
```

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name_1</th>
      <th>name_2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10</td>
      <td>87</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10</td>
      <td>88</td>
    </tr>
    <tr>
      <th>2</th>
      <td>&lt;NA&gt;</td>
      <td>&lt;NA&gt;</td>
    </tr>
  </tbody>
</table>

</div>



#### 利用?正则标记选择部分提取


`?`当该字符紧跟在任何一个其他限制符 (*, +, ?, {n}, {n,}, {n,m}) 后面时，匹配模式是非贪婪的。非贪婪模式尽可能少的匹配所搜索的字符串，而默认的贪婪模式则尽可能多的匹配所搜索的字符串。例如，对于字符串 "oooo"，'o+?' 将匹配单个 "o"，而 'o+' 将匹配所有 'o'。


```python
pd.Series(['10-87', '10-88', '-89'],dtype="string").str.extract(r'(?P<name_1>[\d]{2})?-(?P<name_2>[\d]{2})')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name_1</th>
      <th>name_2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10</td>
      <td>87</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10</td>
      <td>88</td>
    </tr>
    <tr>
      <th>2</th>
      <td>&lt;NA&gt;</td>
      <td>89</td>
    </tr>
  </tbody>
</table>

</div>




```python
pd.Series(['10-87', '10-88', '10-'],dtype="string").str.extract(r'(?P<name_1>[\d]{2})-(?P<name_2>[\d]{2})?')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name_1</th>
      <th>name_2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10</td>
      <td>87</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10</td>
      <td>88</td>
    </tr>
    <tr>
      <th>2</th>
      <td>10</td>
      <td>&lt;NA&gt;</td>
    </tr>
  </tbody>
</table>

</div>



#### （b）expand参数（默认为True）

#### 对于一个子组的Series，如果expand设置为False，则返回Series，若大于一个子组，则expand参数无效，全部返回DataFrame

#### 对于一个子组的Index，如果expand设置为False，则返回提取后的Index，若大于一个子组且expand为False，报错


```python
s = pd.Series(["a1", "b2", "c3"], ["A11", "B22", "C33"], dtype="string")
s.index
```




    Index(['A11', 'B22', 'C33'], dtype='object')



`\w`匹配字母、数字、下划线。等价于'[A-Za-z0-9_]'。


```python
s.str.extract(r'([\w])')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>A11</th>
      <td>a</td>
    </tr>
    <tr>
      <th>B22</th>
      <td>b</td>
    </tr>
    <tr>
      <th>C33</th>
      <td>c</td>
    </tr>
  </tbody>
</table>

</div>




```python
s.str.extract(r'([\w])',expand=False)
```




    A11    a
    B22    b
    C33    c
    dtype: string




```python
s.index.str.extract(r'([\w])')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>A</td>
    </tr>
    <tr>
      <th>1</th>
      <td>B</td>
    </tr>
    <tr>
      <th>2</th>
      <td>C</td>
    </tr>
  </tbody>
</table>

</div>




```python
s.index.str.extract(r'([\w])',expand=False)
```




    Index(['A', 'B', 'C'], dtype='object')




```python
s.index.str.extract(r'([\w])([\d])')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>A</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>B</td>
      <td>2</td>
    </tr>
    <tr>
      <th>2</th>
      <td>C</td>
      <td>3</td>
    </tr>
  </tbody>
</table>

</div>




```python
#s.index.str.extract(r'([\w])([\d])',expand=False) #报错
```

### 2. str.extractall方法

#### 与extract只匹配第一个符合条件的表达式不同，extractall会找出所有符合条件的字符串，并建立多级索引（即使只找到一个）


```python
s = pd.Series(["a1a2", "b1", "c1"], index=["A", "B", "C"],dtype="string")
two_groups = '(?P<letter>[a-z])(?P<digit>[0-9])'
s.str.extract(two_groups, expand=True)
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>letter</th>
      <th>digit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>A</th>
      <td>a</td>
      <td>1</td>
    </tr>
    <tr>
      <th>B</th>
      <td>b</td>
      <td>1</td>
    </tr>
    <tr>
      <th>C</th>
      <td>c</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

</div>




```python
s.str.extractall(two_groups)
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>letter</th>
      <th>digit</th>
    </tr>
    <tr>
      <th></th>
      <th>match</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="2" valign="top">A</th>
      <th>0</th>
      <td>a</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>a</td>
      <td>2</td>
    </tr>
    <tr>
      <th>B</th>
      <th>0</th>
      <td>b</td>
      <td>1</td>
    </tr>
    <tr>
      <th>C</th>
      <th>0</th>
      <td>c</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

</div>




```python
s['A']='a1'
s.str.extractall(two_groups)
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>letter</th>
      <th>digit</th>
    </tr>
    <tr>
      <th></th>
      <th>match</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>A</th>
      <th>0</th>
      <td>a</td>
      <td>1</td>
    </tr>
    <tr>
      <th>B</th>
      <th>0</th>
      <td>b</td>
      <td>1</td>
    </tr>
    <tr>
      <th>C</th>
      <th>0</th>
      <td>c</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

</div>



#### 如果想查看第i层匹配，可使用xs方法


```python
s = pd.Series(["a1a2", "b1b2", "c1c2"], index=["A", "B", "C"],dtype="string")
s.str.extractall(two_groups).xs(1,level='match')
```







</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>letter</th>
      <th>digit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>A</th>
      <td>a</td>
      <td>2</td>
    </tr>
    <tr>
      <th>B</th>
      <td>b</td>
      <td>2</td>
    </tr>
    <tr>
      <th>C</th>
      <td>c</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

</div>



### 3. str.contains和str.match

#### 前者的作用为检测是否包含某种正则模式


```python
pd.Series(['1', None, '3a', '3b', '03c'], dtype="string").str.contains(r'[0-9][a-z]')
```




    0    False
    1     <NA>
    2     True
    3     True
    4     True
    dtype: boolean



#### 可选参数为na


```python
pd.Series(['1', None, '3a', '3b', '03c'], dtype="string").str.contains('a', na=False)
```




    0    False
    1    False
    2     True
    3    False
    4    False
    dtype: boolean



#### str.match与其区别在于，match依赖于python的re.match，检测内容为是否从头开始包含该正则模式


```python
pd.Series(['1', None, '3a_', '3b', '03c'], dtype="string").str.match(r'[0-9][a-z]',na=False)
```




    0    False
    1    False
    2     True
    3     True
    4    False
    dtype: boolean




```python
pd.Series(['1', None, '_3a', '3b', '03c'], dtype="string").str.match(r'[0-9][a-z]',na=False)
```




    0    False
    1    False
    2    False
    3     True
    4    False
    dtype: boolean



## 五、常用字符串方法

### 1. 过滤型方法

#### （a）str.strip

#### 常用于过滤空格


```python
pd.Series(list('abc'),index=[' space1  ','space2  ','  space3'],dtype="string").index.str.strip()
```




    Index(['space1', 'space2', 'space3'], dtype='object')



#### （b）str.lower和str.upper


```python
pd.Series('A',dtype="string").str.lower()
```




    0    a
    dtype: string




```python
pd.Series('a',dtype="string").str.upper()
```




    0    A
    dtype: string



#### （c）str.swapcase和str.capitalize

#### 分别表示交换字母大小写和大写首字母


```python
pd.Series('abCD',dtype="string").str.swapcase()
```




    0    ABcd
    dtype: string




```python
pd.Series('abCD',dtype="string").str.capitalize()
```




    0    Abcd
    dtype: string



### 2. isnumeric方法

#### 检查每一位是否都是数字，请问如何判断是否是数值？（问题二）


```python
pd.Series(['1.2','1','-0.3','a',np.nan],dtype="string").str.isnumeric()
```




    0    False
    1     True
    2    False
    3    False
    4     <NA>
    dtype: boolean



## 六、问题与练习

### 1. 问题

#### 【问题一】 str对象方法和df/Series对象方法有什么区别？

str对象方法：可以更方便的对字符串进行操作，字符串一旦创建，不可修改，一旦修改或者拼接，都会造成重新生成字符串<br>

df/Seies对象方法：若df/Series对象方法若要使用str方法，则需要使用astype()方法转换为字符串才能使用str方法

#### 【问题二】 给出一列string类型，如何判断单元格是否是数值型数据？ 

str.isnumeric()

#### 【问题三】 rsplit方法的作用是什么？它在什么场合下适用？

通过指定分隔符对字符串进行分割并返回一个列表，默认分隔符为所有空字符，包括空格、换行(\n)、制表符(\t)等,类似于 split() 方法<br>
需要从字符串最后面开始分割的场合下使用。


#### 【问题四】 在本章的第二到第四节分别介绍了字符串类型的5类操作，请思考它们各自应用于什么场景？


```python
拆分：把整块的数据拆零散，按需取数据。<br>
拼接：可以和拆分搭配使用，拼接成自己需要的样子。<br>
替换：顾名思义。<br>
匹配：正则表达式，以前接触的时候是验证密码格式，在这里也是按照固定的格式去匹配。<br>
提取：
```

## 七、总结

### 快结束啦