# 第2章 索引

## 一、单级索引

### 1. loc方法、iloc方法、[]操作符

#### 最常用的索引方法可能就是这三类，其中iloc表示位置索引，loc表示标签索引，[]也具有很大的便利性，各有特点

#### （a）loc方法

① 单行索引：


```python
df.loc[1103]
```

 ② 多行索引：


```python
df.loc[[1102,2304]]
```

##### loc中的切片全部包含右端点


```python
df.loc[1304:2103].head()
```


```python
df.loc[2402::-1].head()
```

③ 单列索引：


```python
df.loc[:,'Height'].head()
```

④ 多列索引：


```python
df.loc[:,['Height','Math']].head()
```


```python
df.loc[:,'Height':'Math'].head()
```

⑤ 联合索引：


```python
df.loc[1102:2401:3,'Height':'Math'].head()
```

⑥ 函数式索引


```python
df.loc[lambda x:x['Gender']=='M'].head()
#loc中使用的函数，传入参数就是前面的df
```


```python
#这里的例子表示，loc中能够传入函数，并且函数的输入值是整张表，输出为标量、切片、合法列表（元素出现在索引中）、合法索引
def f(x):
    return [1101,1103]
df.loc[f]
```

⑦ 布尔索引（将重点在第2节介绍）


```python
df.loc[df['Address'].isin(['street_7','street_4'])].head()
```


```python
df.loc[[True if i[-1]=='4' or i[-1]=='7' else False for i in df['Address'].values]].head()
```

#### （b）iloc方法

① 单行索引：


```python
df.iloc[3]
```

② 多行索引：


```python
df.iloc[3:5]
```

③ 单列索引：


```python
df.iloc[:,3].head()
```

④ 多列索引：


```python
df.iloc[:,7::-2].head()
```

⑤ 混合索引：


```python
df.iloc[3::4,7::-2].head()
```

⑥ 函数式索引：


```python
df.iloc[lambda x:[3]].head()
```

#### （c） []操作符

#### （c.1）Series的[]操作

① 单元素索引


```python
s = pd.Series(df['Math'],index=df.index)
s[1101]
#使用的是索引标签
```

② 多行索引：


```python
s[0:4]
#使用的是绝对位置的整数切片，与元素无关，这里容易混淆
```

③ 函数式索引:


```python
s[lambda x: x.index[16::-6]]
#注意使用lambda函数时，直接切片(如：s[lambda x: 16::-6])就报错，此时使用的不是绝对位置切片，而是元素切片，非常易错
```

④ 布尔索引：


```python
s[s>80]
```

#### （c.2）DataFrame的[]操作

① 单行索引：


```python
df[1:2]
#这里非常容易写成df['label']，会报错
#同Series使用了绝对位置切片
#如果想要获得某一个元素，可用如下get_loc方法：
```


```python
row = df.index.get_loc(1102)
df[row:row+1]
```

② 多行索引：


```python
#用切片，如果是选取指定的某几行，推荐使用loc，否则很可能报错
df[3:5]
```

③ 单列索引：


```python
df['School'].head()
```

④ 多列索引：


```python
df[['School','Math']].head()
```

⑤函数式索引：


```python
df[lambda x:['Math','Physics']].head()
```

⑥ 布尔索引：


```python
df[df['Gender']=='F'].head()
```

### 2. 布尔索引

#### （a）布尔符号：'&','|','~'：分别代表和and，或or，取反not


```python
df[(df['Gender']=='F')&(df['Address']=='street_2')].head()
```


```python
df[(df['Math']>85)|(df['Address']=='street_7')].head()
```


```python
df[~((df['Math']>75)|(df['Address']=='street_1'))].head()
```


```python
loc和[]中相应位置都能使用布尔列表选择：
```

#### （b） isin方法


```python
df[df['Address'].isin(['street_1','street_4'])&df['Physics'].isin(['A','A+'])]
```


```python
#上面也可以用字典方式写：
df[df[['Address','Physics']].isin({'Address':['street_1','street_4'],'Physics':['A','A+']}).all(1)]
#all与&的思路是类似的，其中的1代表按照跨列方向判断是否全为True
```

### 3. 快速标量索引

#### 当只需要取一个元素时，at和iat方法能够提供更快的实现：


```python
display(df.at[1101,'School'])
display(df.loc[1101,'School'])
display(df.iat[0,0])
display(df.iloc[0,0])
```

### 4. 区间索引

#### （a）利用interval_range方法


```python
pd.interval_range(start=0,end=5)
#closed参数可选'left''right''both''neither'，默认左开右闭
```


```python
pd.interval_range(start=0,periods=8,freq=5)
#periods参数控制区间个数，freq控制步长
```

#### （b）利用cut将数值列转为区间为元素的分类变量，例如统计数学成绩的区间情况：



```python
math_interval = pd.cut(df['Math'],bins=[0,40,60,80,100])
#注意，如果没有类型转换，此时并不是区间类型，而是category类型
math_interval.head()
```

#### （c）区间索引的选取


```python
df_i = df.join(math_interval,rsuffix='_interval')[['Math','Math_interval']]\
            .reset_index().set_index('Math_interval')
df_i.head()
```


```python
df_i.loc[65].head()
#包含该值就会被选中
```


```python
df_i.loc[[65,90]].head()
```

如果想要选取某个区间，先要把分类变量转为区间变量，再使用overlap方法：


```python
#df_i.loc[pd.Interval(70,75)].head() 报错
df_i[df_i.index.astype('interval').overlaps(pd.Interval(70, 85))].head()
#只要索引与(70,85]这个区间有交集就会被选中，注意pd.Interval默认构造区间都是左开右闭，可选closed参数right,left,both,neither
```

## 二、多级索引

### 1. 创建多级索引

#### （a）通过from_tuple或from_arrays

① 直接创建元组


```python
tuples = [('A','a'),('A','b'),('B','a'),('B','b')]
mul_index = pd.MultiIndex.from_tuples(tuples, names=('Upper', 'Lower'))
mul_index
```


```python
pd.DataFrame({'Score':['perfect','good','fair','bad']},index=mul_index)
```

② 利用zip创建元组


```python
L1 = list('AABB')
L2 = list('abab')
tuples = list(zip(L1,L2))
mul_index = pd.MultiIndex.from_tuples(tuples, names=('Upper', 'Lower'))
pd.DataFrame({'Score':['perfect','good','fair','bad']},index=mul_index)
```

③ 通过Array创建


```python
arrays = [['A','a'],['A','b'],['B','a'],['B','b']]
mul_index = pd.MultiIndex.from_tuples(arrays, names=('Upper', 'Lower'))
pd.DataFrame({'Score':['perfect','good','fair','bad']},index=mul_index)
```


```python
mul_index
#由此看出内部自动转成元组
```

#### （b）通过from_product


```python
L1 = ['A','B']
L2 = ['a','b']
pd.MultiIndex.from_product([L1,L2],names=('Upper', 'Lower'))
#两两相乘
```

#### （c）指定df中的列创建（set_index方法）


```python
df_using_mul = df.set_index(['Class','Address'])
df_using_mul.head()
```

### 2. 多层索引切片


```python
df_using_mul.head()
```

#### （a）一般切片


```python
#df_using_mul.loc['C_2','street_5']
#当索引不排序时，单个索引会报出性能警告
#df_using_mul.index.is_lexsorted()
#该函数检查是否排序
df_using_mul.sort_index().loc['C_2','street_5']
#df_using_mul.sort_index().index.is_lexsorted()
```


```python
#df_using_mul.loc[('C_2','street_5'):] 报错
#当不排序时，不能使用多层切片
df_using_mul.sort_index().loc[('C_2','street_6'):('C_3','street_4')]
#注意此处由于使用了loc，因此仍然包含右端点
```


```python
df_using_mul.sort_index().loc[('C_2','street_7'):'C_3'].head()
#非元组也是合法的，表示选中该层所有元素
```

#### （b）第一类特殊情况：由元组构成列表


```python
df_using_mul.sort_index().loc[[('C_2','street_7'),('C_3','street_2')]]
#表示选出某几个元素，精确到最内层索引
```

#### （c）第二类特殊情况：由列表构成元组


```python
df_using_mul.sort_index().loc[(['C_2','C_3'],['street_4','street_7']),:]
#选出第一层在‘C_2’和'C_3'中且第二层在'street_4'和'street_7'中的行
```

### 3. 多层索引中的slice对象


```python
L1,L2 = ['A','B'],['a','b','c']
mul_index1 = pd.MultiIndex.from_product([L1,L2],names=('Upper', 'Lower'))
L3,L4 = ['D','E','F'],['d','e','f']
mul_index2 = pd.MultiIndex.from_product([L3,L4],names=('Big', 'Small'))
df_s = pd.DataFrame(np.random.rand(6,9),index=mul_index1,columns=mul_index2)
df_s
```


```python
idx=pd.IndexSlice
```

#### IndexSlice本质上是对多个Slice对象的包装


```python
idx[1:9:2,'A':'C','start':'end':2]
```

#### 索引Slice可以与loc一起完成切片操作，主要有两种用法

#### （a）loc[idx[\*,\*]]型

#### 第一个星号表示行，第二个表示列，且使用布尔索引时，需要索引对齐


```python
#例子1
df_s.loc[idx['B':,df_s.iloc[0]>0.6]]
#df_s.loc[idx['B':,df_s.iloc[:,0]>0.6]] #索引没有对齐报错
```


```python
#例子2
df_s.loc[idx[df_s.iloc[:,0]>0.6,:('E','f')]]
```

#### （b）loc[idx[\*,\*],idx[\*,\*]]型

#### 这里与上面的区别在于（a）中的loc是没有逗号隔开的，但（b）是用逗号隔开，前面一个idx表示行索引，后面一个idx为列索引

#### 这种用法非常灵活，因此多举几个例子方便理解


```python
#例子1
df_s.loc[idx['A'],idx['D':]]
#后面的层出现，则前面的层必须出现
#df_s.loc[idx['a'],idx['D':]] #报错
```


```python
#例子2
df_s.loc[idx[:'B','b':],:] #举这个例子是为了说明①可以在相应level使用切片②某一个idx可以用:代替表示全选
```


```python
#例子3
df_s.iloc[:,0]>0.6
```


```python
df_s.loc[idx[:'B',df_s.iloc[:,0]>0.6],:] #这个例子表示相应位置还可以使用布尔索引
```


```python
#例子4
#特别要注意，（b）中的布尔索引是可以索引不对齐的，只需要长度一样，比如下面这个例子
df_s.loc[idx[:'B',(df_s.iloc[0]>0.6)[:6]],:]
```


```python
#例子5
df_s.loc[idx[:'B','c':,(df_s.iloc[:,0]>0.6)],:]
#idx中层数k1大于df层数k2时，idx前k2个参数若相应位置是元素或者元素切片，则表示相应df层的元素筛选，同时也可以选择用同长度bool序列
#idx后面多出来的参数只能选择同bool序列，这样设计的目的是可以将元素筛选和条件筛选同时运用
```


```python
#例子6
df_s.loc[idx[:'B',(df_s.iloc[:,0]>0.6),(df_s.iloc[:,0]>0.6)],:] #这个就不是元素筛选而是条件筛选
#df_s.loc[idx[:'B',(df_s.iloc[:,0]>0.6),'c',:]] #报错
#df_s.loc[idx[:'c','B',(df_s.iloc[:,0]>0.6),:]] #报错
```

### 4. 索引层的交换

#### （a）swaplevel方法（两层交换）


```python
df_using_mul.head()
```


```python
df_using_mul.swaplevel(i=1,j=0,axis=0).sort_index().head()
```

#### （b）reorder_levels方法（多层交换）


```python
df_muls = df.set_index(['School','Class','Address'])
df_muls.head()
```


```python
df_muls.reorder_levels([2,0,1],axis=0).sort_index().head()
```


```python
#如果索引有name，可以直接使用name
df_muls.reorder_levels(['Address','School','Class'],axis=0).sort_index().head()
```

## 三、索引设定

### 1. index_col参数

#### index_col是read_csv中的一个参数，而不是某一个方法：


```python
pd.read_csv('data/table.csv',index_col=['Address','School']).head()
```

### 2. reindex和reindex_like

#### reindex是指重新索引，它的重要特性在于索引对齐，很多时候用于重新排序


```python
df.head()
```


```python
df.reindex(index=[1101,1203,1206,2402])
```


```python
df.reindex(columns=['Height','Gender','Average']).head()
```

#### 可以选择缺失值的填充方法：fill_value和method（bfill/ffill/nearest），其中method参数必须索引单调


```python
df.reindex(index=[1101,1203,1206,2402],method='bfill')
#这里的单调是指df必须索引经过排序，否则报错
#bfill表示用所在索引1206的后一个有效行填充，ffill为前一个有效行，nearest是指最近的
```


```python
df.reindex(index=[1101,1203,1206,2402],method='nearest')
#数值上1205比1301更接近1206，因此用前者填充
```

#### reindex_like的作用为生成一个横纵索引完全与参数列表一致的DataFrame，数据使用被调用的表


```python
df_temp = pd.DataFrame({'Weight':np.zeros(5),
                        'Height':np.zeros(5),
                        'ID':[1101,1104,1103,1106,1102]}).set_index('ID')
df_temp.reindex_like(df[0:5][['Weight','Height']])
```

如果df_temp单调还可以使用method参数


```python
df_temp = pd.DataFrame({'Weight':range(5),
                        'Height':range(5),
                        'ID':[1101,1104,1103,1106,1102]}).set_index('ID').sort_index()
df_temp.reindex_like(df[0:5][['Weight','Height']],method='bfill')
#可以自行检验这里的1105的值是否是由bfill规则填充
```

### 3. set_index和reset_index

#### 先介绍set_index：从字面意思看，就是将某些列作为索引

#### 使用表内列作为索引：


```python
df.head()
```


```python
df.set_index('Class').head()
```

#### 利用append参数可以将当前索引维持不变


```python
df.set_index('Class',append=True).head()
```


```python
df.set_index(pd.Series(range(df.shape[0]))).head()
```

#### 可以直接添加多级索引：


```python
df.set_index([pd.Series(range(df.shape[0])),pd.Series(np.ones(df.shape[0]))]).head()
```

#### 下面介绍reset_index方法，它的主要功能是将索引重置

#### 默认状态直接恢复到自然数索引：


```python
df.reset_index().head()
```

#### 用level参数指定哪一层被reset，用col_level参数指定set到哪一层：


```python
L1,L2 = ['A','B','C'],['a','b','c']
mul_index1 = pd.MultiIndex.from_product([L1,L2],names=('Upper', 'Lower'))
L3,L4 = ['D','E','F'],['d','e','f']
mul_index2 = pd.MultiIndex.from_product([L3,L4],names=('Big', 'Small'))
df_temp = pd.DataFrame(np.random.rand(9,9),index=mul_index1,columns=mul_index2)
df_temp.head()
```


```python
df_temp1 = df_temp.reset_index(level=1,col_level=1)
df_temp1.head()
```


```python
df_temp1.columns
#看到的确插入了level2
```


```python
df_temp1.index
#最内层索引被移出
```

### 4. rename_axis和rename

#### rename_axis是针对多级索引的方法，作用是修改某一层的索引名，而不是索引标签


```python
df_temp.rename_axis(index={'Lower':'LowerLower'},columns={'Big':'BigBig'})
```

#### rename方法用于修改列或者行索引标签，而不是索引名：


```python
df_temp.rename(index={'A':'T'},columns={'e':'changed_e'}).head()
```

## 四、常用索引型函数

### 1. where函数

#### 当对条件为False的单元进行填充：


```python
df.head()
```


```python
df.where(df['Gender']=='M').head()
#不满足条件的行全部被设置为NaN
```

#### 通过这种方法筛选结果和[]操作符的结果完全一致：


```python
df.where(df['Gender']=='M').dropna().head()
```

#### 第一个参数为布尔条件，第二个参数为填充值：


```python
df.where(df['Gender']=='M',np.random.rand(df.shape[0],df.shape[1])).head()
```

### 2. mask函数

#### mask函数与where功能上相反，其余完全一致，即对条件为True的单元进行填充


```python
df.mask(df['Gender']=='M').dropna().head()
```


```python
df.mask(df['Gender']=='M',np.random.rand(df.shape[0],df.shape[1])).head()
```

### 3. query函数


```python
df.head()
```

#### query函数中的布尔表达式中，下面的符号都是合法的：行列索引名、字符串、and/not/or/&/|/~/not in/in/==/!=、四则运算符


```python
df.query('(Address in ["street_6","street_7"])&(Weight>(70+10))&(ID in [1303,2304,2402])')
```

## 五、重复元素处理

### 1. duplicated方法

#### 该方法返回了是否重复的布尔列表


```python
df.duplicated('Class').head()
```

#### 可选参数keep默认为first，即首次出现设为不重复，若为last，则最后一次设为不重复，若为False，则所有重复项为True


```python
df.duplicated('Class',keep='last').tail()
```


```python
df.duplicated('Class',keep=False).head()
```

### 2. drop_duplicates方法

#### 从名字上看出为剔除重复项，这在后面章节中的分组操作中可能是有用的，例如需要保留每组的第一个值：


```python
df.drop_duplicates('Class')
```

#### 参数与duplicate函数类似：


```python
df.drop_duplicates('Class',keep='last')
```

#### 在传入多列时等价于将多列共同视作一个多级索引，比较重复项：


```python
df.drop_duplicates(['School','Class'])
```

## 六、抽样函数

#### 这里的抽样函数指的就是sample函数

#### （a）n为样本量


```python
df.sample(n=5)
```

#### （b）frac为抽样比


```python
df.sample(frac=0.05)
```

#### （c）replace为是否放回


```python
df.sample(n=df.shape[0],replace=True).head()
```


```python
df.sample(n=35,replace=True).index.is_unique
```

#### （d）axis为抽样维度，默认为0，即抽行


```python
df.sample(n=3,axis=1).head()
```

#### （e）weights为样本权重，自动归一化


```python
df.sample(n=3,weights=np.random.rand(df.shape[0])).head()
```


```python
#以某一列为权重，这在抽样理论中很常见
#抽到的概率与Math数值成正比
df.sample(n=3,weights=df['Math']).head()
```

## 七、问题与练习

### 1. 问题

#### 【问题一】 如何更改列或行的顺序？如何交换奇偶行（列）的顺序？


```python
更改行或列顺序：df.loc[[索引值排序列表]，[列名排序列表]]
交换奇偶行顺序：df.iloc[1::2,:].rename(index=['行１',...])
```

#### 【问题二】 如果要选出DataFrame的某个子集，请给出尽可能多的方法实现。


```python
df、df.loc、df.iloc
```

#### 【问题三】 query函数比其他索引方法的速度更慢吗？在什么场合使用什么索引最高效？


```python
速度更慢。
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
      <th>School</th>
      <th>Class</th>
      <th>Gender</th>
      <th>Address</th>
      <th>Height</th>
      <th>Weight</th>
      <th>Math</th>
      <th>Physics</th>
    </tr>
    <tr>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1101</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>M</td>
      <td>street_1</td>
      <td>173</td>
      <td>63</td>
      <td>34.0</td>
      <td>A+</td>
    </tr>
  </tbody>
</table>

</div>



#### 【问题四】 单级索引能使用Slice对象吗？能的话怎么使用，请给出一个例子。


```python
import numpy as np
import pandas as pd
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/table.csv',index_col='ID')
df.head()
idx=pd.IndexSlice
df.loc[idx[:1101,:]]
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
      <th>School</th>
      <th>Class</th>
      <th>Gender</th>
      <th>Address</th>
      <th>Height</th>
      <th>Weight</th>
      <th>Math</th>
      <th>Physics</th>
    </tr>
    <tr>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1101</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>M</td>
      <td>street_1</td>
      <td>173</td>
      <td>63</td>
      <td>34.0</td>
      <td>A+</td>
    </tr>
  </tbody>
</table>

</div>



#### 【问题五】 如何快速找出某一列的缺失值所在索引？


```python
import numpy as np
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/table.csv',index_col='ID')
np.where(df['Gender'].isnull())
```




    (array([1], dtype=int64),)



#### 【问题六】 索引设定中的所有方法分别适用于哪些场合？怎么直接把某个DataFrame的索引换成任意给定同长度的索引？

（1）index_col;rindex和reindex_like多用于重新排序;set_index和reset_index适用于需要设定或重设索引；rename_axis和rename前者修改索引名，后者修改索引标签。
（2）不会。。。

#### 【问题七】 对于多层索引，怎么对内层进行条件筛选？


```python
大致应该是通过loc和iloc操作，具体怎么弄我也不知道o((⊙﹏⊙))o
```

#### 【问题八】 swaplevel中的axis参数为1时，代表什么意思？i和j只能是数值型吗？


```python
axis为交换级别的轴，0代表行，1代表列；i和j还可以是字符串类型。
```

### 2. 练习

#### 【练习一】 现有一份关于UFO的数据集，请解决下列问题：


```python
UFO=pd.read_csv('D:\Python小组\joyful-pandas-master\data/UFO.csv').head()
UFO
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
      <th>datetime</th>
      <th>shape</th>
      <th>duration (seconds)</th>
      <th>latitude</th>
      <th>longitude</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10/10/1949 20:30</td>
      <td>cylinder</td>
      <td>2700.0</td>
      <td>29.883056</td>
      <td>-97.941111</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10/10/1949 21:00</td>
      <td>light</td>
      <td>7200.0</td>
      <td>29.384210</td>
      <td>-98.581082</td>
    </tr>
    <tr>
      <th>2</th>
      <td>10/10/1955 17:00</td>
      <td>circle</td>
      <td>20.0</td>
      <td>53.200000</td>
      <td>-2.916667</td>
    </tr>
    <tr>
      <th>3</th>
      <td>10/10/1956 21:00</td>
      <td>circle</td>
      <td>20.0</td>
      <td>28.978333</td>
      <td>-96.645833</td>
    </tr>
    <tr>
      <th>4</th>
      <td>10/10/1960 20:00</td>
      <td>light</td>
      <td>900.0</td>
      <td>21.418056</td>
      <td>-157.803611</td>
    </tr>
  </tbody>
</table>

</div>



#### （a）在所有被观测时间超过60s的时间中，哪个形状最多？<br>

答：使用query索引，value_counts()的作用是计数，并由大到小排列，因此排在第一位的就是最多的形状。


```python
UFO.query('duration > 60')['shape'].value_counts().index[0]
```




    'light'



#### （b）对经纬度进行划分：-180°至180°以30°为一个经度划分，-90°至90°以18°为一个维度划分，请问哪个区域中报告的UFO事件数量最多？


```python
bins_long = np.linspace(-180,180,13).tolist()  #以30为间隔，分成12份分
bins_la = np.linspace(-90,90,11).tolist() #以18为间隔，分成10份
cuts_long = pd.cut(UFO['longitude'],bins=bins_long)
UFO['cuts_long'] = cuts_long
cuts_la = pd.cut(UFO['latitude'],bins=bins_la)
UFO['cuts_la'] = cuts_la
UFO.head()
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
      <th>datetime</th>
      <th>shape</th>
      <th>duration</th>
      <th>latitude</th>
      <th>longitude</th>
      <th>cuts_long</th>
      <th>cuts_la</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>10/10/1949 20:30</td>
      <td>cylinder</td>
      <td>2700.0</td>
      <td>29.883056</td>
      <td>-97.941111</td>
      <td>(-120.0, -90.0]</td>
      <td>(18.0, 36.0]</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10/10/1949 21:00</td>
      <td>light</td>
      <td>7200.0</td>
      <td>29.384210</td>
      <td>-98.581082</td>
      <td>(-120.0, -90.0]</td>
      <td>(18.0, 36.0]</td>
    </tr>
    <tr>
      <th>2</th>
      <td>10/10/1955 17:00</td>
      <td>circle</td>
      <td>20.0</td>
      <td>53.200000</td>
      <td>-2.916667</td>
      <td>(-30.0, 0.0]</td>
      <td>(36.0, 54.0]</td>
    </tr>
    <tr>
      <th>3</th>
      <td>10/10/1956 21:00</td>
      <td>circle</td>
      <td>20.0</td>
      <td>28.978333</td>
      <td>-96.645833</td>
      <td>(-120.0, -90.0]</td>
      <td>(18.0, 36.0]</td>
    </tr>
    <tr>
      <th>4</th>
      <td>10/10/1960 20:00</td>
      <td>light</td>
      <td>900.0</td>
      <td>21.418056</td>
      <td>-157.803611</td>
      <td>(-180.0, -150.0]</td>
      <td>(18.0, 36.0]</td>
    </tr>
  </tbody>
</table>

</div>




```python
UFO.set_index(['cuts_long','cuts_la']).index.value_counts().head()
```




    ((-120.0, -90.0], (18.0, 36.0])     3
    ((-30.0, 0.0], (36.0, 54.0])        1
    ((-180.0, -150.0], (18.0, 36.0])    1
    dtype: int64



#### 【练习二】 现有一份关于口袋妖怪的数据集，请解决下列问题：


```python
df=pd.read_csv('D:\Python小组\joyful-pandas-master\data/Pokemon.csv')
df.head()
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
      <th>#</th>
      <th>Name</th>
      <th>Type 1</th>
      <th>Type 2</th>
      <th>Total</th>
      <th>HP</th>
      <th>Attack</th>
      <th>Defense</th>
      <th>Sp. Atk</th>
      <th>Sp. Def</th>
      <th>Speed</th>
      <th>Generation</th>
      <th>Legendary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>Bulbasaur</td>
      <td>Grass</td>
      <td>Poison</td>
      <td>318</td>
      <td>45</td>
      <td>49</td>
      <td>49</td>
      <td>65</td>
      <td>65</td>
      <td>45</td>
      <td>1</td>
      <td>False</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>Ivysaur</td>
      <td>Grass</td>
      <td>Poison</td>
      <td>405</td>
      <td>60</td>
      <td>62</td>
      <td>63</td>
      <td>80</td>
      <td>80</td>
      <td>60</td>
      <td>1</td>
      <td>False</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>Venusaur</td>
      <td>Grass</td>
      <td>Poison</td>
      <td>525</td>
      <td>80</td>
      <td>82</td>
      <td>83</td>
      <td>100</td>
      <td>100</td>
      <td>80</td>
      <td>1</td>
      <td>False</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>VenusaurMega Venusaur</td>
      <td>Grass</td>
      <td>Poison</td>
      <td>625</td>
      <td>80</td>
      <td>100</td>
      <td>123</td>
      <td>122</td>
      <td>120</td>
      <td>80</td>
      <td>1</td>
      <td>False</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>Charmander</td>
      <td>Fire</td>
      <td>NaN</td>
      <td>309</td>
      <td>39</td>
      <td>52</td>
      <td>43</td>
      <td>60</td>
      <td>50</td>
      <td>65</td>
      <td>1</td>
      <td>False</td>
    </tr>
  </tbody>
</table>

</div>



#### （a）双属性的Pokemon占总体比例的多少？

使用shape()[0]读取出第一维的长度，然后用count()计出Type2的数量，求出比值。


```python
df['Type 2'].count()/df.shape[0]
```




    0.5175



#### （b）在所有种族值（Total）不小于580的Pokemon中，非神兽（Legendary=False）的比例为多少？

与练习一的（a）类似，使用query按条件检索出数量，然后输出。


```python
df.query('Total >= 580')['Legendary'].value_counts(normalize=True)
```




    True     0.575221
    False    0.424779
    Name: Legendary, dtype: float64



#### （c）在第一属性为格斗系（Fighting）的Pokemon中，物攻排名前三高的是哪些？

sort_values()在这里根据指定的列'Attack'来进行排序，ascending=False的含义是降序排列，在输出的数据中取前三个，即.iloc[:3]，注意这里3取不到。


```python
df[df['Type 1']=='Fighting'].sort_values(by='Attack',ascending=False).iloc[:3]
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
      <th>#</th>
      <th>Name</th>
      <th>Type 1</th>
      <th>Type 2</th>
      <th>Total</th>
      <th>HP</th>
      <th>Attack</th>
      <th>Defense</th>
      <th>Sp. Atk</th>
      <th>Sp. Def</th>
      <th>Speed</th>
      <th>Generation</th>
      <th>Legendary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>498</th>
      <td>448</td>
      <td>LucarioMega Lucario</td>
      <td>Fighting</td>
      <td>Steel</td>
      <td>625</td>
      <td>70</td>
      <td>145</td>
      <td>88</td>
      <td>140</td>
      <td>70</td>
      <td>112</td>
      <td>4</td>
      <td>False</td>
    </tr>
    <tr>
      <th>594</th>
      <td>534</td>
      <td>Conkeldurr</td>
      <td>Fighting</td>
      <td>NaN</td>
      <td>505</td>
      <td>105</td>
      <td>140</td>
      <td>95</td>
      <td>55</td>
      <td>65</td>
      <td>45</td>
      <td>5</td>
      <td>False</td>
    </tr>
    <tr>
      <th>74</th>
      <td>68</td>
      <td>Machamp</td>
      <td>Fighting</td>
      <td>NaN</td>
      <td>505</td>
      <td>90</td>
      <td>130</td>
      <td>80</td>
      <td>65</td>
      <td>85</td>
      <td>55</td>
      <td>1</td>
      <td>False</td>
    </tr>
  </tbody>
</table>

</div>



#### （d）请问六项种族指标（HP、物攻、特攻、物防、特防、速度）极差的均值最大的是哪个属性（只考虑第一属性，且均值是对属性而言）？


```python
df['range'] = df.iloc[:,5:11].max(axis=1)-df.iloc[:,5:11].min(axis=1) #取出六项种族指标(5:11列)的数据的最大值减去最小值（）
attribute = df[['Type 1','range']].set_index('Type 1') #将Type 1设置为索引
max_range = 0
result = ''
for i in attribute.index.unique():  #以数组的形式，返回列的所有唯一值
    temp = attribute.loc[i,:].mean() # #求出平均值
    if temp.values[0] > max_range: #简单的冒泡算法，作比较，输出最大的哪一个
        max_range = temp.values[0]
        result = i
result
```




    'Steel'



#### （e）哪个属性（只考虑第一属性）神兽占总Pokemon的比例最高？该属性神兽的种族值均值也是最高的吗？

'Psychic'占比最高，与练习一的（a）和本练习的（b）类似，索引，计数，输出第一位。


```python
df.query('Legendary == True')['Type 1'].value_counts(normalize=True).index[0]
```




    'Psychic'



该属性的均值不是最高的，'Normal'才是。


```python
attribute = df.query('Legendary == True')[['Type 1','Total']].set_index('Type 1') #索引出在'Legendary == True'条件下的'Type 1'和'Total'
max_value = 0
result = ''
for i in attribute.index.unique(): #与上道题类似，冒泡输出最大值
    temp = float(attribute.loc[i,:].mean())
    if temp > max_value:
        max_value = temp
        result = i
result
```




    'Normal'



## 八、总结

pandas内容好多啊o(╥﹏╥)o，但是好多操作都是类似的，有参考答案妈妈再也不用担心我写不出来习题了23333333，有的知识百度不到，在Google就找到了，以后要多学习学习科学上网，利用Google和Github的资源，毕竟编程这个东西现在还是老外更厉害一些。