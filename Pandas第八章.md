# 第8章 分类数据


```python
import pandas as pd
import numpy as np
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/table.csv')
df.head()
```







<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>School</th>
      <th>Class</th>
      <th>ID</th>
      <th>Gender</th>
      <th>Address</th>
      <th>Height</th>
      <th>Weight</th>
      <th>Math</th>
      <th>Physics</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1101</td>
      <td>M</td>
      <td>street_1</td>
      <td>173</td>
      <td>63</td>
      <td>34.0</td>
      <td>A+</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1102</td>
      <td>NaN</td>
      <td>street_2</td>
      <td>192</td>
      <td>73</td>
      <td>32.5</td>
      <td>B+</td>
    </tr>
    <tr>
      <th>2</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1103</td>
      <td>M</td>
      <td>street_2</td>
      <td>186</td>
      <td>82</td>
      <td>87.2</td>
      <td>B+</td>
    </tr>
    <tr>
      <th>3</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1104</td>
      <td>F</td>
      <td>street_2</td>
      <td>167</td>
      <td>81</td>
      <td>80.4</td>
      <td>B-</td>
    </tr>
    <tr>
      <th>4</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1105</td>
      <td>F</td>
      <td>street_4</td>
      <td>159</td>
      <td>64</td>
      <td>84.8</td>
      <td>B+</td>
    </tr>
  </tbody>
</table>

</div>



## 一、category的创建及其性质<br>

### 1. 分类变量的创建<br>

#### （a）用Series创建


```python
pd.Series(["a", "b", "c", "a"], dtype="category")
```




    0    a
    1    b
    2    c
    3    a
    dtype: category
    Categories (3, object): [a, b, c]



#### （b）对DataFrame指定类型创建


```python
temp_df = pd.DataFrame({'A':pd.Series(["a", "b", "c", "a"], dtype="category"),'B':list('abcd')})
temp_df.dtypes
```




    A    category
    B      object
    dtype: object



#### （c）利用内置Categorical类型创建


```python
cat = pd.Categorical(["a", "b", "c", "a"], categories=['a','b','c'])
pd.Series(cat)
```




    0    a
    1    b
    2    c
    3    a
    dtype: category
    Categories (3, object): [a, b, c]



#### （d）利用cut函数创建


```python
pd.cut(np.random.randint(0,60,5), [0,10,30,60])
```




    [(10, 30], (30, 60], (10, 30], (10, 30], (30, 60]]
    Categories (3, interval[int64]): [(0, 10] < (10, 30] < (30, 60]]




```python
pd.cut(np.random.randint(0,60,5), [0,10,30,60], right=False, labels=['0-10','10-30','30-60'])
```




    [10-30, 10-30, 10-30, 30-60, 10-30]
    Categories (3, object): [0-10 < 10-30 < 30-60]



### 2. 分类变量的结构<br>

#### 一个分类变量包括三个部分，元素值（values）、分类类别（categories）、是否有序（order）<br>

#### 从上面可以看出，使用cut函数创建的分类变量默认为有序分类变量<br>

#### 下面介绍如何获取或修改这些属性<br>

#### （a）describe方法<br>

#### 该方法描述了一个分类序列的情况，包括非缺失值个数、元素值类别数（不是分类类别数）、最多次出现的元素及其频数


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.describe()
```




    count     4
    unique    3
    top       a
    freq      2
    dtype: object



#### （b）categories和ordered属性<br>

#### 查看分类类别和是否排序


```python
s.cat.categories
```




    Index(['a', 'b', 'c', 'd'], dtype='object')




```python
s.cat.ordered
```




    False



### 3. 类别的修改

#### （a）利用set_categories修改<br>

#### 修改分类，但本身值不会变化


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.cat.set_categories(['new_a','c'])
```




    0    NaN
    1    NaN
    2      c
    3    NaN
    4    NaN
    dtype: category
    Categories (2, object): [new_a, c]



#### （b）利用rename_categories修改

#### 需要注意的是该方法会把值和分类同时修改


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.cat.rename_categories(['new_%s'%i for i in s.cat.categories])
```




    0    new_a
    1    new_b
    2    new_c
    3    new_a
    4      NaN
    dtype: category
    Categories (4, object): [new_a, new_b, new_c, new_d]



#### 利用字典修改值


```python
s.cat.rename_categories({'a':'new_a','b':'new_b'})
```




    0    new_a
    1    new_b
    2        c
    3    new_a
    4      NaN
    dtype: category
    Categories (4, object): [new_a, new_b, c, d]



#### （c）利用add_categories添加


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.cat.add_categories(['e'])
```




    0      a
    1      b
    2      c
    3      a
    4    NaN
    dtype: category
    Categories (5, object): [a, b, c, d, e]



#### （d）利用remove_categories移除


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.cat.remove_categories(['d'])
```




    0      a
    1      b
    2      c
    3      a
    4    NaN
    dtype: category
    Categories (3, object): [a, b, c]



#### （e）删除元素值未出现的分类类型


```python
s = pd.Series(pd.Categorical(["a", "b", "c", "a",np.nan], categories=['a','b','c','d']))
s.cat.remove_unused_categories()
```




    0      a
    1      b
    2      c
    3      a
    4    NaN
    dtype: category
    Categories (3, object): [a, b, c]



## 二、分类变量的排序<br>

#### 前面提到，分类数据类型被分为有序和无序，这非常好理解，例如分数区间的高低是有序变量，考试科目的类别一般看做无序变量

### 1. 序的建立

#### （a）一般来说会将一个序列转为有序变量，可以利用as_ordered方法


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category').cat.as_ordered()
s
```




    0    a
    1    d
    2    c
    3    a
    dtype: category
    Categories (3, object): [a < c < d]



#### 退化为无序变量，只需要使用as_unordered


```python
s.cat.as_unordered()
```




    0    a
    1    d
    2    c
    3    a
    dtype: category
    Categories (3, object): [a, c, d]



#### （b）利用set_categories方法中的order参数


```python
pd.Series(["a", "d", "c", "a"]).astype('category').cat.set_categories(['a','c','d'],ordered=True)
```




    0    a
    1    d
    2    c
    3    a
    dtype: category
    Categories (3, object): [a < c < d]



#### （c）利用reorder_categories方法<br>

#### 这个方法的特点在于，新设置的分类必须与原分类为同一集合


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category')
s.cat.reorder_categories(['a','c','d'],ordered=True)
```




    0    a
    1    d
    2    c
    3    a
    dtype: category
    Categories (3, object): [a < c < d]




```python
#s.cat.reorder_categories(['a','c'],ordered=True) #报错
#s.cat.reorder_categories(['a','c','d','e'],ordered=True) #报错
```

### 2. 排序

#### 先前在第1章介绍的值排序和索引排序都是适用的


```python
s = pd.Series(np.random.choice(['perfect','good','fair','bad','awful'],50)).astype('category')
s.cat.set_categories(['perfect','good','fair','bad','awful'][::-1],ordered=True).head()
```




    0     fair
    1    awful
    2     good
    3     fair
    4    awful
    dtype: category
    Categories (5, object): [awful < bad < fair < good < perfect]




```python
s.sort_values(ascending=False).head()
```




    8     perfect
    23    perfect
    46    perfect
    18    perfect
    7     perfect
    dtype: category
    Categories (5, object): [awful, bad, fair, good, perfect]




```python
df_sort = pd.DataFrame({'cat':s.values,'value':np.random.randn(50)}).set_index('cat')
df_sort.head()
```





<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>value</th>
    </tr>
    <tr>
      <th>cat</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>fair</th>
      <td>-1.852404</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>1.933259</td>
    </tr>
    <tr>
      <th>good</th>
      <td>-1.230478</td>
    </tr>
    <tr>
      <th>fair</th>
      <td>-0.385498</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>0.658347</td>
    </tr>
  </tbody>
</table>

</div>




```python
df_sort.sort_index().head()
```



<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>value</th>
    </tr>
    <tr>
      <th>cat</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>awful</th>
      <td>-1.164465</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>0.621798</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>-0.699992</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>0.451713</td>
    </tr>
    <tr>
      <th>awful</th>
      <td>-1.432246</td>
    </tr>
  </tbody>
</table>

</div>



## 三、分类变量的比较操作

### 1. 与标量或等长序列的比较

#### （a）标量比较


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category')
s == 'a'
```




    0     True
    1    False
    2    False
    3     True
    dtype: bool



#### （b）等长序列比较


```python
s == list('abcd')
```




    0     True
    1    False
    2     True
    3    False
    dtype: bool



### 2. 与另一分类变量的比较

#### （a）等式判别（包含等号和不等号）

#### 两个分类变量的等式判别需要满足分类完全相同


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category')
s == s
```


    0    True
    1    True
    2    True
    3    True
    dtype: bool




```python
s != s
```




    0    False
    1    False
    2    False
    3    False
    dtype: bool




```python
s_new = s.cat.set_categories(['a','d','e'])
#s == s_new #报错
```

#### （b）不等式判别（包含>=,<=,<,>）<br>

#### 两个分类变量的不等式判别需要满足两个条件：① 分类完全相同 ② 排序完全相同


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category')
#s >= s #报错
```


```python
s = pd.Series(["a", "d", "c", "a"]).astype('category').cat.reorder_categories(['a','c','d'],ordered=True)
s >= s
```




    0    True
    1    True
    2    True
    3    True
    dtype: bool



## 四、问题与练习

#### 【问题一】 如何使用union_categoricals方法？它的作用是什么？

分类数据经过 `pd.concat` 合并后类型转为了 `object` 类型，如果想要保持分类类型的话，可以借助 `union_categoricals` 来完成。  


```python
from pandas.api.types import union_categoricals

union_categoricals([blood_type1, blood_type2])
```

#### 【问题二】 利用concat方法将两个序列纵向拼接，它的结果一定是分类变量吗？什么情况下不是？

 不一定，只有分类的数量和类别一样，才是分类变量

#### 【问题三】当使用groupby方法或者value_counts方法时，分类变量的统计结果和普通变量有什么区别？

分类变量会返回所有分类变量的统计结果, 而无论该分类变量是否有值, 而普通变量不会

#### 【问题四】 下面的代码说明了Series创建分类变量的什么“缺陷”？如何避免？（提示：使用Series中的copy参数）

修改Series变量的时，原分类会跟着变；设置参数`copy=True`，这样原分类就不会变了


```python
cat = pd.Categorical([1, 2, 3, 10], categories=[1, 2, 3, 4, 10])
s = pd.Series(cat, name="cat")
cat
```




    [1, 2, 3, 10]
    Categories (5, int64): [1, 2, 3, 4, 10]




```python
s.iloc[0:2] = 10
cat
```




    [10, 10, 3, 10]
    Categories (5, int64): [1, 2, 3, 4, 10]

