# 第一章 预备知识

## 一、Python基础

### 1.列表推导式与条件赋值


```python
L=[]

def my_func(x):
    return 2*x

for i in range(5):
    L.append(my_func(i))

L
#[0, 2, 4, 6, 8]
```




    [0, 2, 4, 6, 8]



上述的这段程序可以改写为：


```python
L=[]

def my_func(x):
    return 2*x

[my_func(i) for i in range(5)]

```




    [0, 2, 4, 6, 8]



列表表达式还支持多层嵌套，但是看起来非常的不清晰。


```python
[m+'_'+n for m in ['a', 'b'] for n in ['c', 'd']]
```




    ['a_c', 'a_d', 'b_c', 'b_d']



`value = a if condition else b`这个判断语句写起来还是比较方便的，比普通的`if-else`形式简单了不少


```python
age=18
person='aldut' if age>=18 else 'child' 
person
```




    'aldut'



举一个例子，阶段列表超过5的元素，感觉很是简便，但是理解起来还是有一点点费劲，可能是我还太菜了。


```python
L = [1, 2, 3, 4, 5, 6, 7] 
[i if i <= 5 else '大于5' for i in L]
```




    [1, 2, 3, 4, 5, '大于5', '大于5']



### 2.匿名函数与map方法

在学习python基础知识的时候有接触过匿名函数，现在再来温习一下。

下面这种方法看着就像变量赋值一样简单。


```python
my_func = lambda x: 2*x
my_func(3)
```




    6




```python
multi_para_func = lambda a, b: a + b 
multi_para_func(1, 2)
```




    3



上面这两个例子并不是真正意义上的“匿名”，我们一般不关心函数名，只关心映射关系，因此可以直接写映射关系。


```python
[(lambda x: 2*x)(i) for i in range(5)] 
[0, 2, 4, 6, 8]
```




    [0, 2, 4, 6, 8]



### 3. zip对象与enumerate方法

zip可以把多个**可迭代对象**打包成一个元祖组成的可迭代对象，它返回一个zip对象，可以通过tuple和list解压打包，不过顺序都乱了。


```python
L1, L2, L3 = list('abc'), list('def'), list('hij') 
list(zip(L1, L2, L3))
```




    [('a', 'd', 'h'), ('b', 'e', 'i'), ('c', 'f', 'j')]




```python
L1, L2, L3 = list('abc'), list('def'), list('hij') 
tuple(zip(L1, L2, L3))
```




    (('a', 'd', 'h'), ('b', 'e', 'i'), ('c', 'f', 'j'))



往往会在循环迭代的时候使用到 zip 函数：


```python
for i, j, k in zip(L1, L2, L3):
    print(i, j, k)
```

    a d h
    b e i
    c f j


enumerate 是一种特殊的打包，它可以在迭代时绑定迭代元素的遍历序号：


```python
L = list('abcd') 
for index, value in enumerate(L):
     print(index, value)
```

    0 a
    1 b
    2 c
    3 d


用 zip 对象也能够简单地实现这个功能：


```python
for index, value in zip(range(len(L)), L):
    print(index, value)
```

    0 a
    1 b
    2 c
    3 d


当需要对两个列表建立字典映射时，可以利用 zip 对象：


```python
dict(zip(L1, L2))
```




    {'a': 'd', 'b': 'e', 'c': 'f'}



*zip也可以解压，


```python
zipped = list(zip(L1, L2, L3)) 
zipped 
[('a', 'd', 'h'), ('b', 'e', 'i'), ('c', 'f', 'j')]

```




    [('a', 'd', 'h'), ('b', 'e', 'i'), ('c', 'f', 'j')]




```python
list(zip(*zipped)) # 三个元组分别对应原来的列表 
```




    [('a', 'b', 'c'), ('d', 'e', 'f'), ('h', 'i', 'j')]



好神奇，竟然排序排回来了。。。


```python
print(*zipped)
```

    ('a', 'd', 'h') ('b', 'e', 'i') ('c', 'f', 'j')


从上面可以看到，`*zipped`是`zipped`把[]去掉。

## 二、Numpy基础

Numpy的介绍

### 1.np数组的构造

np数组的一般构造方法


```python
import numpy as np 
np.array([1,2,3])
```




    array([1, 2, 3])



【a】等差数列

<br>（1）`np.linspace`
<br>前两个是起始和终止值，第三个参数是样本个数，然后在样本中平均分配等差间隔。


```python
np.linspace(1,5,11) # 起始、终止（包含）、样本个数
```




    array([1. , 1.4, 1.8, 2.2, 2.6, 3. , 3.4, 3.8, 4.2, 4.6, 5. ])



(2)`np.arange`
<br>下面这个例子中，1是起始值，5是终止值，3是公差。


```python
np.arange(1,5,3)
```




    array([1, 4])



【b】特殊矩阵

（1）`np.zeros`


```python
 np.zeros((2,3)) # 传入元组表示各维度大小
```




    array([[0., 0., 0.],
           [0., 0., 0.]])



（2）`np.eye`


```python
 np.eye(3) # 3*3的单位矩阵
```




    array([[1., 0., 0.],
           [0., 1., 0.],
           [0., 0., 1.]])




```python
 np.eye(3, k=1) # 偏移主对角线1个单位的伪单位矩阵
```




    array([[0., 1., 0.],
           [0., 0., 1.],
           [0., 0., 0.]])



（3）`np.full`


```python
np.full((2,3), 10) # 元组传入大小，10表示填充数值
```




    array([[10, 10, 10],
           [10, 10, 10]])




```python
np.full((2,3), [1,2,3]) # 通过传入列表填充每列的值
```




    array([[1, 2, 3],
           [1, 2, 3]])



【c】随机矩阵

（1）`np.random.rand`均匀分布


```python
np.random.rand(3) # 生成服从0-1均匀分布的三个随机数
```




    array([0.89609636, 0.64305318, 0.37473099])




```python
 np.random.rand(3, 3) # 注意这里传入的不是元组，每个维度大小分开输入
```




    array([[0.68480021, 0.92730877, 0.09528802],
           [0.17015629, 0.16567809, 0.80791883],
           [0.10539095, 0.52640496, 0.92706816]])



 a 到 b 上的均匀分布：


```python
 a, b = 5, 15 
(b - a) * np.random.rand(3) + a
```




    array([10.73676607,  5.97725124, 12.84889321])



(2)`np.random.randn`正态分布


```python
 np.random.randn(3)
```




    array([1.60908541, 0.74440489, 1.26493857])




```python
np.random.randn(2, 2)
```




    array([[-0.36944552,  0.46580673],
           [-0.07691842, -0.02519079]])



对于服从方差为 σ2 均值为 μ 的一元正态分布可以如下生成：


```python
sigma, mu = 2.5, 3
mu + np.random.randn(3) * sigma
```




    array([5.36579779, 2.8600031 , 0.48137809])



（3）`np.random.randint`

可以指定生成随机整数的最小值最大值和维度大小：


```python
low, high, size = 5, 15, (2,2)
np.random.randint(low, high, size)
```




    array([[ 8,  5],
           [13, 14]])



（4）`np.random.choice`

可以从给定的列表中，以一定概率和方式抽取结果，当不指定概率时为均匀采样，默认抽取方式
为有放回抽样


```python
 my_list = ['a', 'b', 'c', 'd']
np.random.choice(my_list, 2, replace=False, p=[0.1, 0.7, 0.1 ,0.1])
```




    array(['c', 'a'], dtype='<U1')




```python
np.random.choice(my_list, (3,3))
```




    array([['d', 'b', 'a'],
           ['a', 'c', 'b'],
           ['a', 'c', 'd']], dtype='<U1')



当返回的元素个数与原列表相同时，等价于使用 permutation 函数，即打散原列表：


```python
np.random.permutation(my_list)
```




    array(['a', 'b', 'd', 'c'], dtype='<U1')




```python
最后，需要提到的是随机种子，它能够固定随机数的输出结果：
```


```python
np.random.seed(1)
np.random.rand()
```




    0.417022004702574




```python
np.random.seed(0)
np.random.rand()
```




    0.5488135039273248



### 2. np数组的变形与合并

【a】转置： T


```python
np.zeros((2,3)).T
```




    array([[0., 0.],
           [0., 0.],
           [0., 0.]])



【b】合并操作

（1）`r_`上下合并


```python
np.r_[np.zeros((2,3)),np.zeros((2,3))]
```




    array([[0., 0., 0.],
           [0., 0., 0.],
           [0., 0., 0.],
           [0., 0., 0.]])



（2）`c_`左右合并


```python
np.c_[np.zeros((2,3)),np.zeros((2,3))]
```




    array([[0., 0., 0., 0., 0., 0.],
           [0., 0., 0., 0., 0., 0.]])



一维数组和二维数组进行合并时，应当把其视作列向量，在长度匹配的情况下只能够使用左右合并的 c_
操作：

【c】维度变换： reshape

reshape 能够帮助用户把原数组按照新的维度重新排列。在使用时有两种模式，分别为 C 模式和 F 模式，
分别以逐行和逐列的顺序进行填充读取。


```python
 target = np.arange(8).reshape(2,4) #2行 4列
 target
```




    array([[0, 1, 2, 3],
           [4, 5, 6, 7]])




```python
target.reshape((4,2), order='C') # 按照行读取和填充
```




    array([[0, 1],
           [2, 3],
           [4, 5],
           [6, 7]])




```python
target.reshape((4,2), order='F') # 按照列读取和填充
```




    array([[0, 2],
           [4, 6],
           [1, 3],
           [5, 7]])



特别地，由于被调用数组的大小是确定的，reshape允许有一个维度存在空缺，此时只需填充-1即可


```python
target.reshape((4,-1)) #4行 自动分配列数
```




    array([[0, 1],
           [2, 3],
           [4, 5],
           [6, 7]])



n*1 大小的数组转为1维数组


```python
target = np.ones((3,1))
target
```




    array([[1.],
           [1.],
           [1.]])




```python
target.reshape(-1)
```




    array([1., 1., 1.])



### 3. np数组的切片与索引


```python
target = np.arange(9).reshape(3,3)
target
```




    array([[0, 1, 2],
           [3, 4, 5],
           [6, 7, 8]])



下面这个例子，可以分成两步来理解。第一步，[:-1]是取数组从开始到倒数第二行；第二步[0,2]是取第一行中，0和2开头的数组。


```python
target[:-1,[0,2] ]
```




    array([[0, 2],
           [3, 5]])



利用 np.ix_ 在对应的维度上使用布尔索引


```python
np.ix([行索引],[列索引])
```


```python
target[np.ix_([False, False, True], [True, False, True])]
```




    array([[6, 8]])




```python
target[np.ix_([1,2], [True, False, True])]
```




    array([[3, 5],
           [6, 8]])



维数为一的时候，无需使用np.ix_

### 4. 常用函数

【a】 where

where 是一种条件函数，可以指定满足条件与不满足条件位置对应的填充值：


```python
a = np.array([-1,1,-1,0])
np.where(a>0, a, 5) # 对应位置为True时填充a对应元素，否则填充5
```




    array([5, 1, 5, 5])



【b】 nonzero, argmax, argmin

（1）`nonzero`返回非零数的**索引**


```python
 a = np.array([-2,-5,0,1,3,-1])
np.nonzero(a)
```




    (array([0, 1, 3, 4, 5], dtype=int64),)



（2）`argmax`返回最大数的**索引**


```python
a.argmax()
```




    4



（3）`argmin`返回最小数的**索引**


```python
a.argmin()
```




    1



【c】 any, all

（1）`any` 指当序列至少 存在一个 True 或非零元素时返回 True ，否则返回 False


```python
 a = np.array([0,1])
a.any()
```




    True



（2）`all`指当序列元素 全为 True 或非零元素时返回 True ，否则返回 False


```python
 a.all()
```




    False



【d】 cumprod, cumsum, diff

（1）`cumprod`累乘


```python
a = np.array([1,2,3,5])
a.cumprod()
```




    array([ 1,  2,  6, 30], dtype=int32)



（2）`cumsum`累加


```python
a = np.array([1,2,3,5])
a.cumsum()
```




    array([ 1,  3,  6, 11], dtype=int32)



（3）`diff`表示和前一个元素做差，然后添加到数组中


```python
a = np.array([1,2,3,5])
np.diff(a)
```




    array([1, 1, 2])



【e】 统计函数

常用的统计函数包括 max, min, mean, median, std, var, sum, quantile ，其中分位数计算是全局方法，因此不能通过 array.quantile 的方法调用：


```python
target = np.arange(5)
target.max()
```




    4




```python
np.quantile(target, 0.5) # 0.5分位数
```




    2.0



但是对于含有缺失值的数组，它们返回的结果也是缺失值，如果需要略过缺失值，必须使用 nan* 类型的函数，上述的几个统计函数都有对应的 nan* 函数。


```python
target = np.array([1, 2, np.nan])
target
```




    array([ 1.,  2., nan])




```python
target.max() #最大的竟然是nan...
```




    nan




```python
np.nanmax(target)
```




    2.0




```python
np.nanquantile(target, 0.5)
```




    1.5



协方差 cov


```python
target1 = np.array([1,3,5,9])
target2 = np.array([1,5,3,-9])
np.cov(target1, target2)
```




    array([[ 11.66666667, -16.66666667],
           [-16.66666667,  38.66666667]])



相关系数corrcoef


```python
np.corrcoef(target1, target2)
```




    array([[ 1.        , -0.78470603],
           [-0.78470603,  1.        ]])



### 5. 向量与矩阵的计算


```python
【a】向量内积： dot
```

$$a·b=\sum_{i}{a_i}{b_i}$$


```python
a = np.array([1,2,3])
b = np.array([1,3,5])
a.dot(b)
```




    22



【b】向量范数和矩阵范数： np.linalg.norm

在矩阵范数的计算中，最重要的是 ord 参数，可选值如下：

|  ord  | norm for matrices                                            | norm for vectors                                             |
| :---: | ------------------------------------------------------------ | ------------------------------------------------------------ |
| None  | Frobenius norm | 2-norm  |
| ‘fro’ | Frobenius norm                                               | -                                                            |
| ‘nuc’ | nuclear norm                                                 | -                                                            |
|  inf  | max(sum(abs(x), axis=1))                                     | max(abs(x))                                                  |
| -inf  | min(sum(abs(x), axis=1))                                     | min(abs(x))                                                  |
|   0   | -                                                            | sum(x != 0)                                                  |
|   1   | max(sum(abs(x), axis=0))                                     | as below                                                     |
|  -1   | min(sum(abs(x), axis=0))                                     | as below                                                     |
|   2   | 2-norm (largest sing. value)                                 | as below                                                     |
|  -2   | smallest singular value                                      | as below                                                     |
| other | -                                                            | sum(abs(x)**ord)**(1./ord)                                   |


```python
martix_target = np.arange(4).reshape(-1,2)
martix_target
```




    array([[0, 1],
           [2, 3]])




```python
np.linalg.norm(martix_target, 'fro')
```




    3.7416573867739413




```python
np.linalg.norm(martix_target, np.inf)
```




    5.0




```python
np.linalg.norm(martix_target, 2)
```




    3.702459173643833




```python
vector_target = np.arange(4)
vector_target
```




    array([0, 1, 2, 3])




```python
np.linalg.norm(vector_target, np.inf)
```




    3.0




```python
np.linalg.norm(vector_target, 2)
```




    3.7416573867739413




```python
np.linalg.norm(vector_target, 3)
```




    3.3019272488946263



【c】矩阵乘法： @

$$
  \left[
 \begin{matrix}
  A_{m\times p}B_{p\times n}
  \end{matrix}
  \right]_{ij}=\sum_{k=1}^P{A_{ik}B_{kj}}
$$



```python
a = np.arange(4).reshape(-1,2)
a
```




    array([[0, 1],
           [2, 3]])




```python
b = np.arange(-4,0).reshape(-1,2)
b
```




    array([[-4, -3],
           [-2, -1]])




```python
a@b
```




    array([[ -2,  -1],
           [-14,  -9]])



# 三、练习

Ex1：改进矩阵计算的性能
<br>
**太难了**

Ex2：连续整数的最大长度


```python
a=np.array([1,2,2,4,5,6])
b=np.diff(a)
c=np.where(b==1, b, 0) # 对应位置为True时填充b对应元素，否则填充0
print(b) #相减之后的数组
print(c) 
#快吐了 想了一个多小时了 思路打不开 休息休息再写
```

    [1 0 2 1 1]
    [1 0 0 1 1]


# 四、总结

痛并快乐着。。。学习新知识的过程不是一帆风顺的，打破固有的认知需要一定的努力，加油吧。